# Plugin Lifecycle & React Integration

## Plugin Lifecycle

### Load Order

The `onload()` method must follow a strict initialization order:

```typescript
class MyPlugin extends Plugin {
  settings: MyPluginSettings
  bus: TypedBus<Events>

  async onload() {
    // 1. Settings first — UI depends on these
    await this.loadSettings()

    // 2. UI entry points
    this.addRibbonIcon("dice", "Open my view", () => {
      this.activateView()
    })

    // 3. Settings tab
    this.addSettingTab(new MySettingTab(this.app, this))

    // 4. Register views (once, reused across activations)
    this.registerView(VIEW_TYPE, (leaf) => new MyView(leaf, this))

    // 5. DOM/vault observers
    this.setupThemeObserver()
  }

  onunload() {
    // Clean up everything that isn't auto-managed
    this.themeObserver?.disconnect()
  }
}
```

**Rules:**
- Settings must load before any UI renders — components may read settings immediately.
- Views are registered once and reused. Never re-register on each activation.
- Use `registerEvent()`, `registerDomEvent()`, `registerInterval()` wherever possible — Obsidian automatically cleans these up on unload.
- Only call `disconnect()` in `onunload()` for things you manage manually (MutationObserver, etc.).

### Automatic vs Manual Cleanup

| Registration Method | Auto-cleanup on unload? |
|---------------------|------------------------|
| `this.registerEvent(...)` | Yes |
| `this.addCommand(...)` | Yes |
| `this.registerDomEvent(...)` | Yes |
| `this.registerInterval(...)` | Yes |
| `new MutationObserver(...)` | **No** — disconnect manually |
| `vault.on(...)` inside React | **No** — offref in useEffect cleanup |
| `createRoot(...)` | **No** — unmount manually |

### Activating a View

```typescript
async activateView() {
  const { workspace } = this.app

  let leaf = workspace.getLeavesOfType(VIEW_TYPE)[0]
  if (!leaf) {
    const rightLeaf = workspace.getRightLeaf(false)
    if (rightLeaf) {
      await rightLeaf.setViewState({ type: VIEW_TYPE, active: true })
      leaf = rightLeaf
    }
  }

  if (leaf) {
    workspace.revealLeaf(leaf)
  }
}
```

Never detach leaves in `onunload()` — Obsidian manages leaf lifecycle.

## React Integration

### Mounting in an ItemView

```typescript
import { ItemView, WorkspaceLeaf } from "obsidian"
import { createRoot, Root } from "react-dom/client"
import React from "react"

export const VIEW_TYPE = "my-plugin-view"

class MyView extends ItemView {
  private root: Root | undefined
  private plugin: MyPlugin

  constructor(leaf: WorkspaceLeaf, plugin: MyPlugin) {
    super(leaf)
    this.plugin = plugin
  }

  getViewType(): string { return VIEW_TYPE }
  getDisplayText(): string { return "My Plugin" }

  async onOpen() {
    // children[0] is Obsidian's view header, children[1] is the content area
    const container = this.containerEl.children[1]
    this.root = createRoot(container!)
    this.root.render(
      <React.StrictMode>
        <ErrorBoundary>
          <App plugin={this.plugin} />
        </ErrorBoundary>
      </React.StrictMode>
    )
  }

  async onClose() {
    this.root?.unmount()
    this.root = undefined
  }
}
```

**Critical:** Mount to `containerEl.children[1]`, NOT `containerEl` itself. Index 0 is Obsidian's view header element.

### Unmount Helper

Extract a reusable helper to avoid leaks:

```typescript
export function unmountReactRoot(root: Root | undefined): undefined {
  root?.unmount()
  return undefined
}
```

Use in both `ItemView.onClose()` and `PluginSettingTab.hide()`:

```typescript
async onClose() {
  this.root = unmountReactRoot(this.root)
}
```

### Error Boundary

Always wrap your React app in an error boundary:

```typescript
class PluginErrorBoundary extends React.Component<
  { children: React.ReactNode },
  { hasError: boolean; error?: Error }
> {
  state = { hasError: false, error: undefined as Error | undefined }

  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error }
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    console.error("Plugin error:", error, info)
  }

  render() {
    if (this.state.hasError) {
      return (
        <div style={{ padding: "1em" }}>
          <h3>Something went wrong</h3>
          <p>{this.state.error?.message}</p>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      )
    }
    return this.props.children
  }
}
```

Without this, a crash in any React component would break the entire Obsidian workspace pane.

### React in PluginSettingTab

Same pattern, but mount in `display()` and unmount in `hide()`:

```typescript
class MySettingTab extends PluginSettingTab {
  private root: Root | undefined

  display() {
    const { containerEl } = this
    containerEl.empty()

    const wrapper = new Setting(containerEl)
    this.root = createRoot(wrapper.settingEl)
    this.root.render(
      <React.StrictMode>
        <SettingsPage
          settings={this.plugin.settings}
          onUpdate={(s) => {
            this.plugin.settings = s
            void this.plugin.saveSettings()
          }}
        />
      </React.StrictMode>
    )
  }

  hide() {
    this.root = unmountReactRoot(this.root)
  }
}
```
