# Vault Events & File Operations

## Vault Event Subscriptions

### In React Components

Use `useEffect` with proper cleanup via `offref()`:

```typescript
useEffect(() => {
  const reload = debounce(() => void refreshData(), 1000, false)

  const modifyRef = app.vault.on("modify", (file) => {
    if (file.name.endsWith(".md")) {
      cache.invalidateFile(file.path)
      reload()
    }
  })
  const deleteRef = app.vault.on("delete", reload)
  const renameRef = app.vault.on("rename", reload)

  return () => {
    app.vault.offref(modifyRef)
    app.vault.offref(deleteRef)
    app.vault.offref(renameRef)
    reload.cancel()
  }
}, [app])
```

**Rules:**
- Use `vault.on()` → `vault.offref()` — never use `off()` directly.
- Always debounce — vault events fire rapidly during bulk operations (e.g., syncing, batch renames).
- Filter by `.md` extension in `modify` to skip irrelevant changes (CSS, JSON, etc.).
- Cancel the debounce timer on cleanup to prevent stale calls after unmount.
- Import `debounce` from the `obsidian` package — no external dependency needed.

### In Plugin onload()

For auto-cleanup, use `registerEvent()`:

```typescript
async onload() {
  this.registerEvent(
    this.app.vault.on("modify", (file) => {
      if (file instanceof TFile && file.extension === "md") {
        this.handleFileChange(file)
      }
    })
  )
}
// No manual cleanup needed — registerEvent handles it
```

### Available Vault Events

| Event | Fires when | Callback args |
|-------|-----------|---------------|
| `create` | New file created | `(file: TAbstractFile)` |
| `modify` | File content changed | `(file: TAbstractFile)` |
| `delete` | File deleted | `(file: TAbstractFile)` |
| `rename` | File renamed/moved | `(file: TAbstractFile, oldPath: string)` |

## File Operations

### Reading Files

```typescript
// Preferred: cached read (fast, uses Obsidian's cache)
const content = await vault.cachedRead(file)

// For metadata: use metadataCache (no file read needed)
const cache = app.metadataCache.getFileCache(file)
const frontmatter = cache?.frontmatter
const listItems = cache?.listItems  // includes tasks
```

### Modifying Files

```typescript
// For background modifications (not active in editor): use vault.process()
await vault.process(file, (content) => {
  // content is the current file text
  // return the new file text
  return content.replace(/old/g, "new")
})

// For active file edits (cursor visible): use Editor API
const editor = app.workspace.activeEditor?.editor
if (editor) {
  editor.replaceRange("new text", { line: 5, ch: 0 }, { line: 5, ch: 10 })
}

// For frontmatter: use processFrontMatter
await app.fileManager.processFrontMatter(file, (fm) => {
  fm.tags = [...(fm.tags || []), "new-tag"]
})
```

**Rules:**
- `vault.process()` is atomic — it reads and writes in one operation, preventing race conditions.
- Never use `vault.modify()` on files that may be open in the editor — it doesn't preserve cursor/undo state.
- `processFrontMatter` handles YAML parsing/serialization for you.

### Deleting Files

```typescript
// Send to Obsidian trash (respects user's trash preference)
await app.fileManager.trashFile(file)

// Never use vault.delete() directly — trashFile respects user settings
```

### File Lookup

```typescript
// Direct lookup by path (preferred — O(1))
const file = vault.getAbstractFileByPath("notes/my-file.md")
if (file instanceof TFile) {
  // safe to use as TFile
}

// Get all markdown files
const mdFiles = vault.getMarkdownFiles()

// Never iterate all files when you know the path — use direct lookup
```

## File-Level Caching

When your plugin processes vault files into structured data, use per-file caching:

```typescript
class DataRepository {
  private fileCache = new Map<string, ProcessedData[]>()

  invalidateFile(path: string) {
    this.fileCache.delete(path)
  }

  async loadAll(): Promise<ProcessedData[]> {
    const files = vault.getMarkdownFiles()
    const results = await Promise.all(
      files.map(f => {
        if (this.fileCache.has(f.path)) {
          return this.fileCache.get(f.path)!
        }
        return this.processFile(f).then(data => {
          this.fileCache.set(f.path, data)
          return data
        })
      })
    )
    return results.flat()
  }
}
```

**Rules:**
- Invalidate per-file from vault `modify` events — granular, not a full cache wipe.
- Use `Promise.all()` for parallel file reading.
- Wire invalidation into your vault event handler: `modify` → `invalidateFile(path)` → debounced reload.

## Markdown Parsing Pipeline

For plugins that extract structured data from markdown, use a chainable transform pipeline:

```
Raw markdown → metadataCache →
  parser1 →    // Format A (e.g., emoji-based markers)
  parser2 →    // Format B (e.g., inline fields [key:: value])
  parser3 →    // Format C (e.g., dates from daily note filenames)
  ...
```

**Rules:**
- Each parser is a pure function: `(item: T) => T`.
- Never mutate — always spread to create new objects.
- Centralize regex patterns in a single class or module.
- Keep parsers composable — each handles one format, can be reordered or skipped.

## Markdown Serialization

When writing structured data back to markdown:
- Preserve original line structure (indentation, list markers, surrounding content).
- Only update changed fields — don't rewrite the entire line.
- Use `vault.process(file, fn)` for atomic read-modify-write.
- Map internal state back to original format (e.g., status → checkbox marker, priority → emoji symbol).
- Maintain a reverse lookup from your internal representation to the original syntax.
