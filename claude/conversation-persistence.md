# Jan's Conversation History Persistence

## Overview

Jan uses a **hybrid storage approach**:
- **Desktop (Linux/macOS/Windows)**: File-based storage with JSON + JSONL
- **Mobile (Android/iOS)**: SQLite database

## Storage Format

### Desktop: File-Based Storage

**Format**:
- **Thread Metadata**: JSON (`thread.json`)
- **Messages**: JSONL - JSON Lines format (`messages.jsonl`)

**Why JSONL for Messages?**
- Efficient for appending new messages without rewriting the entire file
- Supports streaming/reading line-by-line
- Better for large conversation histories
- Each message is a complete JSON object on its own line

### Mobile: SQLite Database

**Database Name**: `jan.db`

**Tables**:
- `threads` - Stores thread metadata as JSON strings
- `messages` - Stores messages as JSON strings with thread_id foreign key

**Indexes**:
- `idx_messages_thread_id` - Optimized lookup by thread
- `idx_messages_created_at` - Optimized chronological queries

## Directory Structure

### Desktop Folder Layout

```
<jan-data-folder>/
├── threads/                      # Root threads directory
│   ├── <thread-id-1>/           # Individual thread directory (UUID)
│   │   ├── thread.json          # Thread metadata and assistants
│   │   └── messages.jsonl       # All messages for this thread
│   ├── <thread-id-2>/
│   │   ├── thread.json
│   │   └── messages.jsonl
│   └── <thread-id-3>/
│       ├── thread.json
│       └── messages.jsonl
└── ...other-folders/            # Models, downloads, etc.
```

### Data Folder Location by Platform

**Default Paths**:
- **Linux**: `~/.config/jan/data` or `~/.local/share/jan`
- **macOS**: `~/Library/Application Support/Jan/data`
- **Windows**: `%APPDATA%\Jan\data`

**Configurable**: Via `AppConfiguration.data_folder` (stored in `~/.config/jan/config.json`)

## Data Structure

### Thread Data Structure

**File**: `<thread-id>/thread.json`

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",  // UUID v4
  "object": "thread",
  "title": "Machine Learning Discussion",
  "assistants": [
    {
      "id": "jan",
      "name": "Jan",
      "model": {
        "id": "jan-v1-4b",
        "engine": "llamacpp"
      },
      "instructions": "You are a helpful assistant",
      "tools": null
    }
  ],
  "created": 1704110400,           // Unix timestamp (seconds)
  "updated": 1704110400,           // Unix timestamp (seconds)
  "metadata": {
    "order": 1,
    "is_favorite": false,
    "model_provider": "llamacpp",
    "model_id": "jan-v1-4b"
  }
}
```

**Key Fields**:
- `id`: UUID v4 (auto-generated on creation)
- `title`: Human-readable conversation title
- `assistants`: Array of assistant info (model, instructions, tools)
- `created/updated`: Unix timestamps
- `metadata`: Custom fields including favorite status, ordering

### Message Data Structure

**File**: `<thread-id>/messages.jsonl`

Each line is a complete JSON object:

```json
{
  "id": "msg-12345678-abcd-1234-5678-abcdef012345",  // UUID
  "object": "message",
  "thread_id": "550e8400-e29b-41d4-a716-446655440000",
  "assistant_id": "jan",
  "role": "user",
  "content": [
    {
      "type": "text",
      "text": {
        "value": "What is machine learning?",
        "annotations": []
      }
    }
  ],
  "status": "ready",
  "created_at": 1704110400,
  "completed_at": 1704110400,
  "attachments": null,
  "metadata": null,
  "type": null,
  "error_code": null,
  "tool_call_id": null
}
```

**Message Status Enum**:
- `ready` - Message fully loaded
- `pending` - Message still loading
- `error` - Message loaded with error
- `stopped` - Message streaming was cancelled

**Content Types**:
- `text` - Text message with value and annotations
- `image_url` - Image reference with URL and detail level

## CRUD Operations

### Create Thread

**Tauri Command**: `create_thread(thread: serde_json::Value)`

**Location**: `src-tauri/src/core/threads/commands.rs:65-86`

**Process**:
1. Generate UUID v4 for thread ID
2. Create directory: `<data-folder>/threads/<uuid>/`
3. Write thread metadata to `thread.json` (pretty-printed JSON)
4. Return thread with assigned ID

```rust
let uuid = Uuid::new_v4().to_string();
thread["id"] = serde_json::Value::String(uuid.clone());
let thread_dir = get_thread_dir(app_handle.clone(), &uuid);
fs::create_dir_all(&thread_dir)?;
let path = get_thread_metadata_path(app_handle.clone(), &uuid);
let data = serde_json::to_string_pretty(&thread)?;
fs::write(path, data)?;
```

### Create Message

**Tauri Command**: `create_message(message: serde_json::Value)`

**Location**: `src-tauri/src/core/threads/commands.rs:153-199`

**Process**:
1. **Acquire per-thread lock** to prevent race conditions
2. Extract `thread_id` and generate message UUID if missing
3. Open `messages.jsonl` in **append mode**
4. Serialize message to JSON and write as single line
5. Flush to disk

```rust
let lock = get_lock_for_thread(&thread_id).await;
let _guard = lock.lock().await;
let mut file = fs::OpenOptions::new()
    .create(true)
    .append(true)
    .open(path)?;
let data = serde_json::to_string(&message)?;
writeln!(file, "{data}")?;
file.flush()?;
```

**Thread-Safe Design**: Uses `tokio::sync::Mutex` per thread

### List Threads

**Tauri Command**: `list_threads()`

**Process**:
1. Scan `<data-folder>/threads/` directory
2. Read `thread.json` from each subdirectory
3. Parse JSON and return array

### List Messages

**Tauri Command**: `list_messages(thread_id: String)`

**Process**:
1. Read `messages.jsonl` line-by-line
2. Parse each line as JSON
3. Return array of ThreadMessage objects

**Order**: Messages returned in file order (chronological by creation)

### Modify Message

**Tauri Command**: `modify_message(message: serde_json::Value)`

**Process**:
1. **Acquire per-thread lock**
2. Read entire `messages.jsonl` file
3. Find message by ID and replace
4. **Rewrite entire file** with updated message

**Performance Note**: Full file rewrite on each update

### Delete Message

**Tauri Command**: `delete_message(thread_id: String, message_id: String)`

**Process**:
1. **Acquire per-thread lock**
2. Read entire `messages.jsonl`
3. Filter out message by ID
4. Rewrite file with remaining messages

### Delete Thread

**Tauri Command**: `delete_thread(thread_id: String)`

**Process**:
- Remove entire thread directory recursively
- Deletes both `thread.json` and `messages.jsonl`

## Concurrency & Thread Safety

### Desktop Implementation

**Global Per-Thread Lock Map**:

**Location**: `src-tauri/src/core/threads/helpers.rs`

```rust
static MESSAGE_LOCKS: OnceLock<Mutex<HashMap<String, Arc<Mutex<()>>>>> = OnceLock::new();

pub async fn get_lock_for_thread(thread_id: &str) -> Arc<Mutex<()>> {
    let locks = MESSAGE_LOCKS.get_or_init(|| Mutex::new(HashMap::new()));
    let mut locks = locks.lock().await;
    let lock = locks
        .entry(thread_id.to_string())
        .or_insert_with(|| Arc::new(Mutex::new(())))
        .clone();
    lock
}
```

**Benefits**:
- Prevents concurrent writes to same `messages.jsonl` file
- Different threads can write to different conversation files in parallel
- Ensures JSONL file consistency (no corruption)

### Mobile Implementation (SQLite)

**Connection Pool**:
- Max 5 concurrent connections
- SQLite handles locking natively
- Foreign key constraints cascade deletions

## Indexing & Organization

### Desktop (File-Based)

**Organization**:
- Thread directories use UUID as folder name
- No additional indexing (filesystem based)
- **No built-in search** - scans all thread directories on list

### Mobile (SQLite)

**Indexes Created**:
```sql
CREATE INDEX idx_messages_thread_id ON messages(thread_id);
CREATE INDEX idx_messages_created_at ON messages(created_at);
```

**Performance**:
- Fast thread lookup by ID
- Chronological message queries optimized

## Key Code Locations

| Component | Location | Purpose |
|-----------|----------|---------|
| **Thread Commands** | `src-tauri/src/core/threads/commands.rs` | CRUD operations |
| **Thread Helpers** | `src-tauri/src/core/threads/helpers.rs` | File I/O and locking |
| **Mobile Database** | `src-tauri/src/core/threads/db.rs` | SQLite implementation |
| **Thread Utils** | `src-tauri/src/core/threads/utils.rs` | Path generation |
| **Thread Types** | `core/src/types/thread/threadEntity.ts` | TypeScript types |
| **Message Types** | `core/src/types/message/messageEntity.ts` | TypeScript types |
| **Extension Interface** | `core/src/browser/extensions/conversational.ts` | Abstract base class |
| **Web Service** | `web-app/src/services/threads/default.ts` | Frontend service |

## Storage Comparison

| Aspect | Desktop | Mobile |
|--------|---------|--------|
| **Storage** | File system (JSON/JSONL) | SQLite database |
| **Location** | `<data>/threads/<uuid>/` | `<app-data>/jan.db` |
| **Thread File** | `thread.json` | `threads` table |
| **Message File** | `messages.jsonl` | `messages` table |
| **Concurrency** | Per-thread async mutex | SQLite native locking |
| **Atomicity** | No transactions | ACID guaranteed |
| **Indexes** | None | thread_id, created_at |
| **Scalability** | Filesystem dependent | Database engine dependent |
| **Format** | JSON/JSONL (text) | Binary (SQLite) |

## Best Practices for Tauri Apps

### Why This Architecture Works Well

1. **Efficient Appending**: JSONL allows appending new messages without file rewrites
2. **Thread Safety**: Per-thread locks prevent corruption while allowing parallel operations
3. **Human Readable**: JSON/JSONL is easy to debug and inspect
4. **No Database Dependency**: No need for SQLite on desktop (simpler deployment)
5. **Streaming Support**: Can process messages incrementally

### Recommendations for Your App

1. **Use JSONL for Append-Heavy Data**:
   - Perfect for chat messages, logs, events
   - Better than rewriting JSON arrays

2. **Implement Per-Resource Locks**:
   ```rust
   use tokio::sync::Mutex;
   use std::collections::HashMap;
   use std::sync::Arc;

   static RESOURCE_LOCKS: OnceLock<Mutex<HashMap<String, Arc<Mutex<()>>>>> = OnceLock::new();

   async fn get_lock(resource_id: &str) -> Arc<Mutex<()>> {
       // Similar pattern to Jan's implementation
   }
   ```

3. **Separate Metadata from Content**:
   - `metadata.json` for small, frequently accessed data
   - `content.jsonl` for large, sequential data

4. **Consider SQLite for Complex Queries**:
   - If you need filtering, sorting, or joins
   - Jan uses SQLite for vector search (RAG)

5. **Use Pretty JSON for Config, Compact for Data**:
   - `thread.json` uses pretty printing (human readable)
   - `messages.jsonl` uses compact format (efficiency)

### Example Implementation

```rust
use std::fs::{File, OpenOptions};
use std::io::{BufWriter, Write};
use serde_json;

// Append to JSONL file
pub async fn append_message(thread_id: &str, message: &Message) -> Result<(), Error> {
    let lock = get_lock_for_thread(thread_id).await;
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

## Conclusion

Jan's conversation persistence strategy is well-designed for desktop chat applications:
- Simple file-based storage
- Efficient appending with JSONL
- Thread-safe concurrent access
- Human-readable format
- No database dependency

This architecture is a great reference for Tauri apps that need to persist conversational or event-based data.
