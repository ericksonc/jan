# Jan Tauri App - Best Practices Research

This directory contains research on how the Jan desktop application (a Tauri-based AI chat client) handles various aspects of local data storage and security.

## Overview

Jan is an open-source desktop AI chat application built with Tauri that allows users to run local LLMs. This research focuses on understanding their implementation patterns for building Tauri applications.

## Research Documents

### [1. Secrets Storage](./secrets-storage.md)

**Key Findings**:
- Jan stores all API keys in **plain text** (browser localStorage)
- No encryption at rest
- No system keychain integration
- MCP server credentials stored in JSON config files

**Best Practices Identified**:
- Use platform-specific keychains (Keychain, Credential Manager, secret-service)
- Implement encryption for sensitive data
- Use secure memory handling
- See document for code examples and recommendations

### [2. Conversation Persistence](./conversation-persistence.md)

**Key Findings**:
- **Desktop**: File-based storage (JSON + JSONL)
- **Mobile**: SQLite database
- JSONL format for efficient message appending
- Per-thread async locks for concurrency control
- Human-readable, debuggable format

**Architecture Highlights**:
```
<data>/threads/
├── {thread-uuid}/
│   ├── thread.json          # Metadata
│   └── messages.jsonl       # Messages (one per line)
```

**Best Practices**:
- JSONL for append-heavy sequential data
- Per-resource locks for thread safety
- Separate metadata (JSON) from content (JSONL)
- See document for implementation examples

### [3. Local File Persistence](./local-file-persistence.md)

**Complete Storage Overview**:
- **Threads**: JSON + JSONL
- **Assistants**: JSON configuration files
- **Models**: GGUF binary files with YAML metadata
- **Extensions**: JSON list
- **MCP Servers**: JSON configuration
- **Vector DB**: SQLite with sqlite-vec for RAG
- **Logs**: Plain text
- **Caches**: Python/Node package managers

**Directory Structure**:
```
<data_folder>/
├── threads/              # Conversations
├── assistants/           # Assistant configs
├── llamacpp/            # Models & backends
│   ├── models/
│   └── backends/
├── db/                  # Vector databases
├── extensions/          # Extensions list
├── logs/               # Application logs
└── mcp_config.json     # MCP configuration
```

**Best Practices**:
- Clear hierarchical organization
- Self-contained resource directories
- Path validation and scope checking
- Cross-platform compatibility
- See document for detailed implementation patterns

## Quick Takeaways for Tauri Apps

### What to Adopt

1. **JSONL for Sequential Data**
   - Efficient appending without file rewrites
   - Perfect for chat messages, logs, events

2. **Per-Resource Locks**
   - Thread-safe concurrent operations
   - Granular locking per resource ID
   - Uses async tokio mutexes

3. **File-Based Storage**
   - No database setup required
   - Human-readable and debuggable
   - Simple backup and migration

4. **Separation of Concerns**
   - Metadata in JSON (pretty-printed)
   - Content in JSONL (compact)
   - Binary data in dedicated files

5. **Path Validation**
   - Scope checking for security
   - Canonicalization and normalization
   - Platform-specific handling

### What to Improve

1. **Secrets Management**
   - **Don't**: Store API keys in plain text localStorage
   - **Do**: Use platform keychains (Keychain/Credential Manager/secret-service)
   - **Do**: Implement encryption at rest

2. **Secure Configuration**
   - Encrypt sensitive config files
   - Validate file permissions
   - Mask credentials in logs

3. **Memory Security**
   - Clear sensitive data from memory
   - Use secure string types
   - Implement proper key rotation

## Code Examples

### Secure Secret Storage

```rust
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

### JSONL Append with Locking

```rust
use std::fs::OpenOptions;
use std::io::{BufWriter, Write};
use tokio::sync::Mutex;
use std::collections::HashMap;
use std::sync::Arc;

static LOCKS: OnceLock<Mutex<HashMap<String, Arc<Mutex<()>>>>> = OnceLock::new();

async fn get_lock(id: &str) -> Arc<Mutex<()>> {
    let locks = LOCKS.get_or_init(|| Mutex::new(HashMap::new()));
    let mut locks = locks.lock().await;
    locks.entry(id.to_string())
        .or_insert_with(|| Arc::new(Mutex::new(())))
        .clone()
}

pub async fn append_message(thread_id: &str, message: &Message) -> Result<(), Error> {
    let lock = get_lock(thread_id).await;
    let _guard = lock.lock().await;

    let path = format!("data/threads/{}/messages.jsonl", thread_id);
    let file = OpenOptions::new()
        .create(true)
        .append(true)
        .open(path)?;

    let mut writer = BufWriter::new(file);
    let json = serde_json::to_string(&message)?;
    writeln!(writer, "{}", json)?;
    writer.flush()?;

    Ok(())
}
```

### Path Validation

```rust
use std::path::{Path, PathBuf};

pub fn validate_path(base: &Path, target: &Path) -> Result<PathBuf, Error> {
    let canonical_base = base.canonicalize()?;
    let canonical_target = target.canonicalize()?;

    if !canonical_target.starts_with(&canonical_base) {
        return Err(Error::InvalidPath("Path outside allowed scope"));
    }

    Ok(canonical_target)
}
```

## Platform Differences

### Desktop vs Mobile

| Aspect | Desktop | Mobile |
|--------|---------|--------|
| **Conversations** | File-based (JSON/JSONL) | SQLite |
| **Concurrency** | Per-thread locks | SQLite locking |
| **Storage Location** | Configurable data folder | App sandbox |
| **Secrets** | localStorage (plain text) | localStorage (plain text) |

### Platform-Specific Paths

| Platform | Data Folder |
|----------|-------------|
| **Linux** | `~/.local/share/Jan/data` |
| **macOS** | `~/Library/Application Support/Jan/data` |
| **Windows** | `%APPDATA%\Jan\data` |

## Dependencies

### Tauri Plugins Used

```toml
[dependencies]
tauri-plugin-store = "2"           # Key-value storage
tauri-plugin-http = "2"            # HTTP client
# NOT used: tauri-plugin-keychain  # ⚠️ Would improve security
```

### Recommended Additions

```toml
[dependencies]
keyring = "2"                      # System keychain integration
aes-gcm = "0.10"                  # Encryption at rest
secstr = "0.5"                    # Secure string handling
```

## Further Reading

- [Tauri Documentation](https://tauri.app/)
- [Tauri Security Guide](https://tauri.app/v1/guides/security/)
- [Jan GitHub Repository](https://github.com/janhq/jan)
- [sqlite-vec Documentation](https://github.com/asg017/sqlite-vec)

## Summary

Jan provides an excellent reference for building Tauri desktop applications with:
- Simple, transparent file-based storage
- Efficient JSONL format for sequential data
- Thread-safe concurrent access patterns
- Cross-platform compatibility
- Human-readable data formats

However, it lacks proper security for sensitive data. For production applications, implement:
- Platform keychain integration
- Encryption at rest
- Secure memory handling
- Proper credential management

These documents provide concrete examples and recommendations for building secure, efficient Tauri applications based on Jan's architecture.
