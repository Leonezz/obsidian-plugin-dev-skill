# Theme Detection & Typed Event Bus

## Theme Detection

Obsidian toggles `theme-dark` and `theme-light` classes on `document.body`. Use a MutationObserver to detect changes:

```typescript
// In plugin onload()
private themeObserver: MutationObserver | undefined

setupThemeObserver() {
  this.settings.systemInDarkMode =
    document.body.classList.contains("theme-dark")

  this.themeObserver = new MutationObserver(() => {
    const isDarkMode = document.body.classList.contains("theme-dark")
    this.settings.systemInDarkMode = isDarkMode
    this.bus.emit("system:themeChange", { isDarkMode })
  })

  this.themeObserver.observe(document.body, {
    attributes: true,
    attributeFilter: ["class"],
  })
}

onunload() {
  this.themeObserver?.disconnect()
}
```

**Rules:**
- Only observe the `class` attribute to minimize observer overhead.
- Store the initial dark mode state on load (before the observer starts).
- Emit events via a typed bus so React components subscribe reactively.
- Disconnect the observer in `onunload()` — this is NOT auto-managed by Obsidian.

### Consuming in React

```typescript
useEffect(() => {
  return plugin.bus.on("system:themeChange", ({ isDarkMode }) => {
    setIsDarkMode(isDarkMode)
  })
}, [plugin])
```

The unsubscribe function returned by `bus.on()` integrates directly with `useEffect` cleanup.

## Typed Event Bus

A lightweight, type-safe pub/sub for plugin-internal communication:

```typescript
type Events = {
  "system:themeChange": { isDarkMode: boolean }
  "data:refresh": undefined
  "settings:updated": { key: string }
}

type EventHandler<T> = (payload: T) => void

class TypedBus<E extends Record<string, unknown>> {
  private listeners = new Map<keyof E, Set<EventHandler<unknown>>>()

  on<K extends keyof E>(event: K, handler: EventHandler<E[K]>): () => void {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set())
    }
    const handlers = this.listeners.get(event)!
    handlers.add(handler as EventHandler<unknown>)

    // Return unsubscribe function
    return () => {
      handlers.delete(handler as EventHandler<unknown>)
    }
  }

  emit<K extends keyof E>(event: K, payload: E[K]): void {
    const handlers = this.listeners.get(event)
    if (!handlers) return

    for (const handler of handlers) {
      try {
        handler(payload)
      } catch (error) {
        console.error(`Event handler error for "${String(event)}":`, error)
      }
    }
  }
}
```

### Design Decisions

**Return unsubscribe from `on()`**: This pattern integrates perfectly with React `useEffect` cleanup — no need to track handler references separately.

**Error isolation**: Wrap handler calls in try/catch so one failing subscriber doesn't prevent others from receiving the event.

**Type-safe payloads**: Define your event map as a TypeScript type. `emit("system:themeChange", { isDarkMode: true })` is type-checked at compile time.

**No wildcard matching needed for most plugins**: Keep it simple. If you need wildcards, add a `prefix` parameter to `on()`.

### Usage Pattern

```typescript
// In plugin
class MyPlugin extends Plugin {
  bus = new TypedBus<Events>()

  async onload() {
    this.setupThemeObserver()  // emits to bus
  }
}

// In React component
function MyComponent({ plugin }: { plugin: MyPlugin }) {
  const [isDark, setIsDark] = useState(plugin.settings.systemInDarkMode)

  useEffect(() => {
    return plugin.bus.on("system:themeChange", ({ isDarkMode }) => {
      setIsDark(isDarkMode)
    })
  }, [plugin])

  // ...
}
```

### When to Use the Event Bus

- **Theme changes**: Plugin detects → bus emits → React components react.
- **Settings updates**: Settings tab saves → bus emits → views refresh.
- **Data refresh triggers**: External event → bus emits → all views reload.
- **Cross-component communication**: When components don't share a common parent in the React tree.

### When NOT to Use It

- **Parent-child React state**: Use props and callbacks.
- **Shared React state**: Use React context or a state manager.
- **One-time data passing**: Just pass as constructor/prop arguments.
