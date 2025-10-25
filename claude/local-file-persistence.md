# Jan's Local File Persistence Strategy

## Overview

Jan uses a comprehensive **file-based storage system** for all application data on desktop platforms. This document covers all data persisted as local files (not using a database, except for vector search).

## Root Data Directory

All data is stored under a configurable data folder:

**Default Locations**:
- **Linux**: `~/.local/share/Jan/data` (or `~/.config/jan`)
- **macOS**: `~/Library/Application Support/Jan/data`
- **Windows**: `%APPDATA%\Jan\data`

**Configuration**: Set in `settings.json` at the application configuration root

## Complete Directory Structure

```
<data_folder>/
├── threads/                      # Conversation threads
│   └── {thread_id}/
│       ├── thread.json
│       └── messages.jsonl
├── assistants/                   # Assistant configurations
│   └── {assistant_id}/
│       └── assistant.json
├── llamacpp/                     # LLaMA.cpp models and backends
│   ├── models/
│   │   └── {model_id}/
│   │       ├── model.gguf       # Binary model file
│   │       ├── mmproj.gguf      # Optional multimodal projector
│   │       └── model.yml        # Model metadata
│   ├── backends/
│   │   └── {version}/
│   │       └── {backend_type}/  # cuda, vulkan, cpu, etc.
│   └── lib/
├── db/                           # Vector databases (SQLite)
│   └── attachments_{thread_id}.db
├── extensions/
│   └── extensions.json          # Active extensions list
├── logs/
│   └── app.log                  # Application logs
├── .uvx/                        # Python package cache
├── .npx/                        # Node package cache
└── mcp_config.json              # MCP server configurations
```

## 1. Threads & Conversations

See [conversation-persistence.md](./conversation-persistence.md) for detailed information.

**Summary**:
- **Location**: `<data_folder>/threads/`
- **Format**: JSON + JSONL
- **Structure**: One directory per thread with `thread.json` and `messages.jsonl`

## 2. Assistants Configuration

**Location**: `<data_folder>/assistants/`

**File Format**: JSON

**Structure**:
```
<data_folder>/assistants/
├── {assistant_id}/
│   └── assistant.json      # Full assistant configuration
├── jan/
│   └── assistant.json      # Default Jan assistant
```

**Configuration Example**:
```json
{
  "id": "jan",
  "name": "Jan",
  "description": "A helpful assistant",
  "instructions": "You are a helpful assistant",
  "model": {
    "id": "jan-v1-4b",
    "engine": "llamacpp"
  },
  "tools": [
    {
      "type": "retrieval",
      "enabled": true,
      "settings": {
        "top_k": 2,
        "chunk_size": 1024,
        "chunk_overlap": 64,
        "retrieval_template": "Context:\n{CONTEXT}\n---\nQuestion: {QUESTION}"
      }
    }
  ],
  "file_ids": [],
  "metadata": {}
}
```

**RAG/Retrieval Tool Settings**:
- `top_k`: Number of chunks to retrieve (default 2)
- `chunk_size`: 1024 tokens
- `chunk_overlap`: 64 tokens
- `retrieval_template`: Custom prompt template

**Code Location**: `extensions/assistant-extension/src/index.ts`

## 3. Models & Model Configuration

**Location**: `<data_folder>/llamacpp/models/`

**File Format**: GGUF (binary) + YAML

### Model Directory Structure

```
<data_folder>/llamacpp/
├── models/
│   ├── {model_id}/
│   │   ├── model.gguf              # Main model file (binary)
│   │   ├── mmproj.gguf             # Multimodal projector (optional)
│   │   └── model.yml               # Model metadata & configuration
```

### Model Configuration (model.yml)

```yaml
model_path: /path/to/model.gguf
mmproj_path: /path/to/mmproj.gguf  # Optional
name: Model Name
size_bytes: 4831838208
sha256: abc123...
mmproj_sha256: def456...           # Optional
mmproj_size_bytes: 1234567         # Optional
```

**Fields**:
- `model_path`: Absolute path to GGUF file
- `mmproj_path`: Optional multimodal projector path
- `name`: User-friendly model name
- `size_bytes`: File size for validation
- `sha256`: Hash for integrity verification
- `mmproj_*`: Hash and size for multimodal projector

### Backend Structure

```
<data_folder>/llamacpp/
├── backends/
│   ├── {version}/                 # e.g., "0.1.0"
│   │   ├── cuda-cu12.0/          # CUDA backend
│   │   ├── vulkan/               # Vulkan backend
│   │   ├── cpu/                  # CPU backend
│   │   └── metal/                # Metal backend (macOS)
└── lib/                          # Shared libraries
```

**Backend Types**:
- CPU
- CUDA (various CUDA versions)
- Vulkan
- Metal (macOS)
- OpenCL

**Code Locations**:
- `extensions/llamacpp-extension/src/index.ts` (models management)
- `extensions/llamacpp-extension/src/backend.ts` (backend management)

## 4. Extensions Configuration

**Location**: `<data_folder>/extensions/extensions.json`

**File Format**: JSON

**Structure**:
```json
[
  {
    "url": "extension-url",
    "name": "extension-name",
    "productName": "Extension Product Name",
    "_active": true,
    "description": "Extension description",
    "version": "1.0.0"
  }
]
```

**Code Location**: `src-tauri/src/core/extensions/commands.rs`

## 5. MCP (Model Context Protocol) Configuration

**Location**: `<data_folder>/mcp_config.json`

**File Format**: JSON

**Structure**:
```json
{
  "mcpServers": {
    "server-name": {
      "command": "uvx|npx|command",
      "args": ["arg1", "arg2"],
      "env": {
        "API_KEY": "value",
        "ENV_VAR": "value"
      },
      "active": true
    },
    "exa": {
      "command": "npx",
      "args": ["-y", "exa-mcp-server"],
      "env": {
        "EXA_API_KEY": "YOUR_API_KEY_HERE"
      },
      "active": false
    }
  }
}
```

**Supported Package Managers**:
- `uvx` - UV Python package manager
- `npx` - Node package manager (via Bun)

**Code Locations**:
- `src-tauri/src/core/mcp/helpers.rs`
- `src-tauri/src/core/mcp/commands.rs`

## 6. Application Settings/Configuration

**Location**: `<config_root>/settings.json`

**File Format**: JSON

**Structure**:
```json
{
  "data_folder": "/path/to/data/folder"
}
```

**Purpose**:
- Application-level configuration
- Allows users to change data folder location
- Stored in platform-specific app config directory (separate from data folder)

**Code Locations**:
- `src-tauri/src/core/app/models.rs`
- `src-tauri/src/core/app/constants.rs`

## 7. Vector Database (RAG/Attachments)

**Location**: `<data_folder>/db/`

**File Format**: SQLite with sqlite-vec extension

**Structure**:
```
<data_folder>/db/
├── attachments_{thread_id}.db      # Vector database per thread
```

**Database Contents**:
- File metadata (id, path, name, type, size, chunk_count)
- Vector embeddings of text chunks
- Chunk text and metadata
- Supports Approximate Nearest Neighbor (ANN) search

**Collections**: Named `attachments_{thread_id}`

**Features**:
- Chunking and embedding of documents
- Semantic search via vector similarity
- File deduplication based on name and path

**Code Location**: `src-tauri/plugins/tauri-plugin-vector-db/src/`

## 8. Logs

**Location**: `<data_folder>/logs/app.log`

**File Format**: Plain text

**Contents**:
- Application log output
- System, extension, and runtime logs
- Plain text format with timestamps

**Code Locations**:
- `src-tauri/src/lib.rs`
- `src-tauri/src/core/system/commands.rs`

## 9. Package Manager Caches

**Locations**:
- `<data_folder>/.uvx/` - UV Python package manager cache
- `<data_folder>/.npx/` - Bun/NPX package manager cache

**Purpose**:
- Package installation caches for MCP server setup
- Environment variables:
  - `UV_CACHE_DIR` points to `.uvx/`
  - `BUN_INSTALL` points to `.npx/`

**Note**: Excluded from data folder migrations (kept in original location)

**Code Location**: `src-tauri/src/core/mcp/helpers.rs:614-633`

## 10. Browser Storage (Extension Settings)

**Location**: Browser localStorage

**Format**: JSON (stored as string)

**Usage**:
- Each extension can store settings in browser localStorage
- Key: extension name
- Value: JSON string of settings object
- Persists extension-specific configurations

**Code Location**: `core/src/browser/extension.ts` (BaseExtension class)

## File Format Summary

| Data Type | Format | Encoding | Human Readable | Compression |
|-----------|--------|----------|----------------|-------------|
| Thread metadata | JSON | UTF-8 | Yes | None |
| Messages | JSONL | UTF-8 | Yes | None |
| Assistants | JSON | UTF-8 | Yes | None |
| Models config | YAML | UTF-8 | Yes | None |
| Model files | GGUF | Binary | No | Variable |
| Extensions list | JSON | UTF-8 | Yes | None |
| MCP config | JSON | UTF-8 | Yes | None |
| App settings | JSON | UTF-8 | Yes | None |
| Vector DB | SQLite | Binary | No | sqlite-vec |
| Logs | Text | UTF-8 | Yes | None |

## Key Design Patterns

### 1. Thread-Safe Concurrent Access

**Per-Resource Locks**:
- Global lock map for thread-based resources
- Prevents race conditions during concurrent writes
- Uses async tokio mutexes

```rust
static MESSAGE_LOCKS: OnceLock<Mutex<HashMap<String, Arc<Mutex<()>>>>> = OnceLock::new();
```

### 2. File Organization

**Principles**:
- Clear hierarchical directory structure
- IDs (threads, assistants, models) as directory names
- Metadata and content separated by file type
- Self-contained resource directories

### 3. Configuration Validation

**Security Measures**:
- Path normalization and canonicalization
- Scope checking (files must be under data folder)
- File validation before processing
- Support for external paths with integrity verification (SHA256)

### 4. Cross-Platform Compatibility

**Considerations**:
- Platform-specific data directories
- Path separator normalization
- Windows short path support for paths with spaces
- Conditional SQLite usage on mobile platforms

### 5. Migration & Backup

**Features**:
- Support for changing data folder location
- Recursive copy of all data files (excluding caches)
- Preservation of file permissions (Unix)

## Performance Considerations

### File Size Impact

- **Threads**: Minimal per-thread overhead (metadata ~1-2 KB, messages variable)
- **Models**: Can be multi-GB (GGUF files are large)
- **Vector DB**: Grows with indexed documents and embeddings

### Optimization Strategies

1. **JSONL Format**: Allows efficient line-by-line reading
2. **Async Locks**: Prevent data corruption during concurrent access
3. **Append-Only**: New messages don't require file rewrites
4. **Per-Thread Isolation**: Parallel operations on different threads

## Security & Scope Protection

### Validation Mechanisms

1. **Path Validation**: All file operations scope-checked against data folder
2. **File URL Handling**: `file://` protocol properly normalized
3. **Hash Verification**: Downloads validated with SHA256
4. **Permission Preservation**: Unix file permissions maintained on copy

### Security Concerns

See [secrets-storage.md](./secrets-storage.md) for detailed security analysis.

**Summary**:
- No encryption at rest
- API keys stored in plain text (localStorage, MCP config)
- No platform keychain integration

## Best Practices for Tauri Apps

### What Jan Does Well

1. **Simple File-Based Storage**: No database dependency for main data
2. **JSONL for Sequential Data**: Efficient appending without rewrites
3. **Thread Safety**: Per-resource locks prevent corruption
4. **Human Readable**: Easy to debug and inspect
5. **Clear Organization**: Hierarchical directory structure

### Recommendations

1. **Adopt JSONL for Append-Heavy Data**:
   - Perfect for logs, events, chat messages
   - Better than rewriting JSON arrays

2. **Implement Resource Locks**:
   ```rust
   use std::collections::HashMap;
   use std::sync::Arc;
   use tokio::sync::Mutex;
   use std::sync::OnceLock;

   static LOCKS: OnceLock<Mutex<HashMap<String, Arc<Mutex<()>>>>> = OnceLock::new();

   async fn get_lock(id: &str) -> Arc<Mutex<()>> {
       let locks = LOCKS.get_or_init(|| Mutex::new(HashMap::new()));
       let mut locks = locks.lock().await;
       locks.entry(id.to_string())
           .or_insert_with(|| Arc::new(Mutex::new(())))
           .clone()
   }
   ```

3. **Separate Metadata from Content**:
   - Small, frequently accessed: JSON (pretty-printed)
   - Large, sequential: JSONL (compact)

4. **Use SQLite for Complex Queries**:
   - When you need filtering, sorting, joins
   - Jan uses it for vector search

5. **Implement Path Validation**:
   ```rust
   pub fn validate_path(base: &Path, target: &Path) -> Result<PathBuf, Error> {
       let canonical_base = base.canonicalize()?;
       let canonical_target = target.canonicalize()?;

       if !canonical_target.starts_with(&canonical_base) {
           return Err(Error::InvalidPath);
       }

       Ok(canonical_target)
   }
   ```

6. **Consider Secure Storage for Secrets**:
   - Use platform keychains (Keychain, Credential Manager, secret-service)
   - Encrypt sensitive configuration files
   - See [secrets-storage.md](./secrets-storage.md) for details

### Example: Combined Approach

```rust
use std::fs::{File, OpenOptions};
use std::io::{BufWriter, Write};
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize)]
struct Resource {
    id: String,
    name: String,
    created: u64,
}

// Write metadata (pretty JSON)
pub async fn create_resource(resource: &Resource) -> Result<(), Error> {
    let path = format!("data/resources/{}/metadata.json", resource.id);
    std::fs::create_dir_all(format!("data/resources/{}", resource.id))?;

    let json = serde_json::to_string_pretty(&resource)?;
    std::fs::write(path, json)?;

    Ok(())
}

// Append to log (compact JSONL)
pub async fn log_event(resource_id: &str, event: &Event) -> Result<(), Error> {
    let lock = get_lock(resource_id).await;
    let _guard = lock.lock().await;

    let path = format!("data/resources/{}/events.jsonl", resource_id);
    let file = OpenOptions::new()
        .create(true)
        .append(true)
        .open(path)?;

    let mut writer = BufWriter::new(file);
    let json = serde_json::to_string(&event)?;
    writeln!(writer, "{}", json)?;
    writer.flush()?;

    Ok(())
}
```

## Conclusion

Jan's file-based persistence strategy is well-suited for desktop applications:

**Strengths**:
- Simple and transparent
- No database setup required
- Human-readable formats
- Efficient for append-heavy workloads
- Cross-platform compatible

**Considerations**:
- Limited query capabilities (no complex filtering without scanning)
- No encryption at rest
- File system performance dependent
- Manual concurrency management required

This architecture provides an excellent foundation for Tauri applications that need reliable, transparent data persistence without database complexity.
