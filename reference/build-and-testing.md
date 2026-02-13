# Build & Testing

## Vite Build Setup

Obsidian plugins must output **CommonJS** (not ESM). Here's the essential Vite config:

```typescript
// vite.config.ts
import { defineConfig } from "vite"
import react from "@vitejs/plugin-react"

const isProduction = process.env.NODE_ENV === "production"

export default defineConfig({
  plugins: [react()],
  build: {
    lib: {
      entry: "src/main.ts",
      formats: ["cjs"],
      fileName: () => "main.js",
    },
    outDir: isProduction
      ? "dist"
      : "ExampleVault/.obsidian/plugins/my-plugin",
    sourcemap: isProduction ? false : "inline",
    minify: isProduction,
    rollupOptions: {
      external: [
        "obsidian",
        "electron",
        "@codemirror/autocomplete",
        "@codemirror/collab",
        "@codemirror/commands",
        "@codemirror/language",
        "@codemirror/lint",
        "@codemirror/search",
        "@codemirror/state",
        "@codemirror/view",
        "@lezer/common",
        "@lezer/highlight",
        "@lezer/lr",
        // Node builtins
        "path", "fs", "os", "crypto", "child_process",
      ],
      output: {
        globals: { obsidian: "obsidian" },
      },
    },
  },
})
```

**Key points:**
- `formats: ["cjs"]` — Obsidian loads plugins via `require()`.
- Dev output goes to `ExampleVault/.obsidian/plugins/{id}/` for instant reload.
- All Obsidian APIs, Electron, CodeMirror, and Node builtins must be external — they're provided at runtime.
- `styles.css` is generated alongside `main.js` automatically.

### Dev Workflow

1. Run `pnpm dev` (Vite watch mode).
2. Open `ExampleVault/` in Obsidian.
3. Enable your plugin in Community Plugins settings.
4. Changes rebuild automatically → reload plugin in Obsidian (Ctrl+P → "Reload app without saving").

## Testing Strategy

### Mocking the Obsidian API

Create a comprehensive mock at `tests/mocks/obsidian.ts`:

```typescript
// Core classes
export class App {
  vault = new Vault()
  metadataCache = new MetadataCache()
  workspace = new Workspace()
  fileManager = new FileManager()
  secretStorage = new SecretStorage()
}

export class Vault {
  private files = new Map<string, string>()
  getMarkdownFiles(): TFile[] { /* ... */ }
  cachedRead(file: TFile): Promise<string> { /* ... */ }
  process(file: TFile, fn: (content: string) => string): Promise<string> { /* ... */ }
  getAbstractFileByPath(path: string): TAbstractFile | null { /* ... */ }
  on(event: string, callback: Function): EventRef { /* ... */ }
  offref(ref: EventRef): void { /* ... */ }
}

export class TFile {
  path: string
  name: string
  basename: string
  extension: string
  constructor(path: string) {
    this.path = path
    this.name = path.split("/").pop()!
    this.basename = this.name.replace(/\.[^.]+$/, "")
    this.extension = this.name.split(".").pop()!
  }
}

// SecretStorage mock
export class SecretStorage {
  private store = new Map<string, string>()
  setSecret(id: string, value: string) { this.store.set(id, value) }
  getSecret(id: string): string | null { return this.store.get(id) ?? null }
  listSecrets(): string[] { return Array.from(this.store.keys()) }
}

// Utility mocks
export class Notice {
  constructor(public message: string) {}
}

export function debounce<T extends (...args: unknown[]) => unknown>(
  fn: T, delay: number, resetTimer: boolean
): T & { cancel(): void } {
  const debounced = fn as T & { cancel(): void }
  debounced.cancel = () => {}
  return debounced
}

export function normalizePath(path: string): string {
  return path.replace(/\\/g, "/")
}
```

### Jest/Vitest Configuration

```javascript
// jest.config.cjs
module.exports = {
  preset: "ts-jest",
  testEnvironment: "jsdom",
  moduleNameMapper: {
    "^obsidian$": "<rootDir>/tests/mocks/obsidian.ts",
    "\\.(css|less|scss)$": "<rootDir>/tests/mocks/styleMock.ts",
  },
  transform: {
    "^.+\\.tsx?$": ["ts-jest", { tsconfig: "tsconfig.json" }],
  },
}
```

The critical line: `"^obsidian$": "<rootDir>/tests/mocks/obsidian.ts"` — redirects all `import ... from "obsidian"` to your mock.

### The jsdom MessageChannel Pitfall

**Problem:** Importing files that re-export React components from a UI library can trigger `react-dom/server` → `MessageChannel is not defined` error in jsdom.

**Example:**
```typescript
// BAD: This import chain triggers the error
import { DEFAULT_SETTINGS } from "../../src/settings"
// settings.tsx imports SettingsPage from "@my-lib/components"
// which imports react-dom/server → MessageChannel error

// GOOD: Define test data inline
const defaultSettings: AppSettings = {
  theme: "system",
  fontSize: "base",
  // ... all fields defined directly
}
```

**Rule:** In pure logic tests (migration, secret storage, parsing), never import from files that re-export UI components. Define test data inline.

### Test Structure

```
tests/
├── mocks/
│   ├── obsidian.ts      # Full Obsidian API mock
│   └── styleMock.ts     # CSS import mock (module.exports = {})
├── setup.ts             # Global test setup
├── unit/
│   ├── parser.test.ts         # Pure logic tests
│   ├── serializer.test.ts     # Round-trip tests
│   ├── migration.test.ts      # Settings migration
│   └── secretStorage.test.ts  # Extract/resolve tests
├── e2e/
│   └── vault.test.ts          # Vault integration tests
└── fixtures/
    └── sampleData.ts          # Shared test fixtures
```

### What to Test

| Category | What to test | How |
|----------|-------------|-----|
| Parsing | Markdown → structured data | Unit tests with sample markdown |
| Serialization | Structured data → markdown round-trip | Unit tests comparing output |
| Migration | Old settings shape → new shape | Unit tests with v1 data |
| SecretStorage | Extract → resolve round-trip | Unit tests with mock SecretStorage |
| Deep merge | Nested defaults + partial saved | Unit tests with edge cases |
| Vault integration | Full file read → parse → serialize → write | E2E tests with ExampleVault |

### Testing Migration Idempotency

```typescript
it("is idempotent", () => {
  const first = migrateV1ToV2(oldSettings)
  const second = migrateV1ToV2(first)
  expect(second).toEqual(first)
})

it("handles fresh install (no saved data)", () => {
  const result = migrateSettings(undefined, defaults)
  expect(result).toEqual(defaults)
})

it("handles empty saved data", () => {
  const result = migrateSettings({}, defaults)
  expect(result.newField).toBeDefined()  // Defaults applied
})
```
