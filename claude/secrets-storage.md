# Jan's Secrets Storage Architecture

## Overview

**Critical Finding**: Jan does NOT use encrypted storage or system keychain integration for secrets. All API keys are stored in plain text.

## Storage Mechanism

### 1. Client-Side Storage (Browser)

Jan uses **Zustand with localStorage persistence** for storing API keys on the client side.

**Location**: `web-app/src/hooks/useLocalApiServer.ts`

```typescript
export const useLocalApiServer = create<LocalApiServerState>()(
  persist(
    (set) => ({
      apiKey: '',
      setApiKey: (value) => set({ apiKey: value }),
    }),
    {
      name: localStorageKey.settingLocalApiServer,  // 'setting-local-api-server'
      storage: createJSONStorage(() => localStorage),  // Plain localStorage
    }
  )
)
```

**Storage Details**:
- **Storage Type**: Browser's localStorage (unencrypted)
- **Format**: JSON string
- **Security**: NONE - plain text storage

### 2. Model Provider API Keys

**Location**: `web-app/src/hooks/useModelProvider.ts:128-129`

```typescript
{
  name: localStorageKey.modelProvider,  // 'model-provider'
  storage: createJSONStorage(() => localStorage),
}
```

**Provider Types Storing API Keys**:
- OpenAI
- Azure OpenAI
- Anthropic
- Cohere
- OpenRouter
- Mistral
- Groq
- Gemini
- HuggingFace

**Provider Object Structure**:
```typescript
type ProviderObject = {
  active: boolean
  provider: string
  api_key?: string  // ← PLAIN TEXT STORAGE
  base_url?: string
  settings: ProviderSetting[]
  models: Model[]
}
```

### 3. MCP Server Configuration

**Location**: `src-tauri/src/core/setup.rs:173`

MCP servers store API keys in environment variables within their configuration:

```rust
let result = add_server_config(
    app_handle,
    "exa".to_string(),
    serde_json::json!({
          "command": "npx",
          "args": ["-y", "exa-mcp-server"],
          "env": { "EXA_API_KEY": "YOUR_EXA_API_KEY_HERE" },  // ← PLAIN TEXT
          "active": false
    }),
);
```

**Configuration File**: `<appDataDir>/Jan/mcp_config.json`

## API Key Generation

### Local Server API Key Generation

**Location**: `src-tauri/utils/src/crypto.rs`

Jan provides utility functions for generating API keys:

```rust
/// Generate API key using HMAC-SHA256
pub fn generate_api_key(model_id: String, api_secret: String) -> Result<String, String> {
    let mut mac = HmacSha256::new_from_slice(api_secret.as_bytes())
        .map_err(|e| format!("Invalid key length: {}", e))?;
    mac.update(model_id.as_bytes());
    let result = mac.finalize();
    let code_bytes = result.into_bytes();
    let hash = general_purpose::STANDARD.encode(code_bytes);
    Ok(hash)
}
```

**Random Token Generation**:
```rust
pub fn generate_app_token() -> String {
    rand::thread_rng()
        .sample_iter(&Alphanumeric)
        .take(32)
        .map(char::from)
        .collect()
}
```

## API Key Validation

**Location**: `src-tauri/src/core/server/proxy.rs:251-283`

Bearer token validation in the local API proxy server:

```rust
if !is_whitelisted_path && !config.proxy_api_key.is_empty() {
    if let Some(authorization) = parts.headers.get(hyper::header::AUTHORIZATION) {
        let auth_str = authorization.to_str().unwrap_or("");

        if auth_str.strip_prefix("Bearer ") != Some(config.proxy_api_key.as_str()) {
            // Return 401 Unauthorized
            return Ok(Response::builder()
                .status(StatusCode::UNAUTHORIZED)
                .body(Body::from("Invalid or missing authorization token"))
                .unwrap());
        }
    }
}
```

## UI Components

### API Key Input Component

**Location**: `web-app/src/containers/ApiKeyInput.tsx`

Features:
- Password masking (show/hide toggle)
- Copy-to-clipboard button
- Validation on blur

```typescript
<Input
  type={showPassword ? 'text' : 'password'}
  value={inputValue}
  onChange={handleChange}
  onBlur={handleBlur}
  placeholder={t('common:enterApiKey')}
/>
```

## Storage Locations by Platform

### Browser Storage
```
Browser localStorage:
- Key: 'setting-local-api-server' → apiKey field
- Key: 'model-provider' → api_key fields in provider objects
```

### File System (Tauri)
```
Application Data Directory:
- <appDataDir>/Jan/mcp_config.json → MCP server configs with env vars
```

**Platform-Specific Paths**:
- **Windows**: `%APPDATA%/Jan/`
- **macOS**: `~/Library/Application Support/Jan/`
- **Linux**: `~/.config/Jan/` or `~/.local/share/Jan/`

## Tauri Plugin Configuration

**File**: `src-tauri/tauri.conf.json`

The application uses:
- **tauri-plugin-store** (v2) - For storing application-level configuration
- **NO encryption plugin**
- **NO keychain/keyring integration**

**Cargo Dependencies** (`src-tauri/Cargo.toml`):
```toml
tauri-plugin-store = "2"
tauri-plugin-http = { version = "2", features = ["unsafe-headers"] }
```

**Notably Missing**:
- No `tauri-plugin-keychain`
- No encryption libraries for at-rest data
- No credential management plugin

## Security Assessment

### What IS Secure

1. **In-Transit Encryption**: Uses standard HTTPS/TLS when communicating with remote APIs
2. **API Key Validation**: Bearer token validation in proxy requests
3. **Host Validation**: Trusted hosts list to prevent cross-origin proxy access
4. **Password Input Masking**: UI-level masking (cosmetic only)

### Vulnerabilities

1. **Plain Text Storage**: All API keys stored unencrypted in localStorage
2. **No Keychain Integration**: No platform-specific secure storage
   - Windows: No Windows Credential Manager
   - macOS: No Keychain integration
   - Linux: No secret-service integration
3. **XSS Risk**: If the web app is compromised, all stored credentials are accessible
4. **File System Access**: Anyone with file system access can read localStorage database
5. **Memory Access**: No memory encryption; keys visible in process memory
6. **Local File Access**: MCP configurations with API keys stored as plain JSON

## Best Practices for Tauri Apps

Based on Jan's implementation gaps, here are recommendations for your Tauri app:

### Recommended Approach

1. **System Keychain Integration**:
   ```rust
   // Use keyring-rs or tauri-plugin-keychain
   use keyring::Entry;

   let entry = Entry::new("my-app", "api-key")?;
   entry.set_password("secret-api-key")?;
   let password = entry.get_password()?;
   ```

2. **Encryption at Rest**:
   - Use AES-256 for localStorage data if keychain not available
   - Implement secure enclave on iOS/macOS
   - Use DPAPI on Windows

3. **Platform-Specific Security**:
   - **Windows**: Use DPAPI (Data Protection API)
   - **macOS**: Use Keychain Services
   - **Linux**: Use secret-service DBus interface

4. **Memory Security**:
   - Clear sensitive data from memory after use
   - Use secure string types (e.g., `secstr` crate)

5. **Configuration Audit**:
   - Add warnings for storing credentials in config files
   - Implement credential masking in logs
   - Validate permissions on config files

### Example Secure Implementation

```rust
// Use tauri-plugin-keychain (if available) or keyring-rs
use keyring::Entry;

#[tauri::command]
async fn store_api_key(service: String, key: String) -> Result<(), String> {
    let entry = Entry::new(&service, "api-key")
        .map_err(|e| e.to_string())?;
    entry.set_password(&key)
        .map_err(|e| e.to_string())?;
    Ok(())
}

#[tauri::command]
async fn get_api_key(service: String) -> Result<String, String> {
    let entry = Entry::new(&service, "api-key")
        .map_err(|e| e.to_string())?;
    entry.get_password()
        .map_err(|e| e.to_string())
}
```

## Conclusion

Jan prioritizes **simplicity and cross-platform compatibility over security**. While this may be acceptable for local development environments, it poses significant security risks for production use with real API keys to commercial services.

For a production Tauri app, implement proper platform-specific secure storage using system keychains or encrypted storage mechanisms.
