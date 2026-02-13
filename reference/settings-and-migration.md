# Settings & Migration

## Two-Layer Architecture

Separate plugin-level settings from app-level settings:

```typescript
interface MyPluginSettings {
  appSetting: AppSettings        // The data model your UI consumes
  systemInDarkMode: boolean      // Plugin-level UI state
  _settingsVersion?: number      // For migration tracking
}
```

- **Plugin-level**: UI state, version tracking, plugin-specific flags not relevant to the UI library.
- **App-level**: The settings your UI components read and write. If you use an external component library, this is the shape it expects.

## Deep Merge (Not Object.assign)

`Object.assign({}, defaults, saved)` is shallow — it replaces entire nested objects. When you add new nested keys in a plugin update, users who upgrade lose the new defaults.

```typescript
function deepMergeSettings<T extends Record<string, unknown>>(
  defaults: T,
  saved: Partial<T>
): T {
  const result = { ...defaults }
  for (const key of Object.keys(saved)) {
    const savedVal = (saved as Record<string, unknown>)[key]
    const defaultVal = (defaults as Record<string, unknown>)[key]

    if (
      savedVal !== null &&
      typeof savedVal === "object" &&
      !Array.isArray(savedVal) &&
      defaultVal !== null &&
      typeof defaultVal === "object" &&
      !Array.isArray(defaultVal)
    ) {
      ;(result as Record<string, unknown>)[key] = deepMergeSettings(
        defaultVal as Record<string, unknown>,
        savedVal as Record<string, unknown>
      )
    } else if (savedVal !== undefined) {
      ;(result as Record<string, unknown>)[key] = savedVal
    }
  }
  return result
}
```

**Behavior:**
- Nested objects: recursively merged (saved values override, missing keys filled from defaults).
- Arrays: replaced entirely (not merged element-by-element).
- Primitives: saved value wins if present, default otherwise.
- Unknown keys in saved data: preserved (forward compatibility).

## Migration Pipeline

When your settings shape changes between versions:

```typescript
function migrateSettings(
  raw: Partial<AppSettings> | undefined,
  defaults: AppSettings
): AppSettings {
  if (!raw) return { ...defaults }

  // 1. Shape migration FIRST
  const migrated = migrateV1ToV2(raw as AppSettings)

  // 2. Deep merge with defaults SECOND
  return deepMergeSettings(defaults, migrated as Partial<AppSettings>)
}
```

### Critical Ordering

Run shape migrations **BEFORE** deep merge. If you deep-merge first:
1. Defaults fill in the new structured field (e.g., `voiceConfig`).
2. The migration condition ("field doesn't exist yet") becomes false.
3. Old flat fields never get converted.

### Shape Migration Example

Converting flat fields to a structured object:

```typescript
function migrateV1ToV2(settings: AppSettings): AppSettings {
  const raw = settings as AppSettings & {
    enableFeature?: boolean
    featureProvider?: string
  }

  // Only migrate if new structure doesn't exist yet
  if (!("featureConfig" in raw && raw.featureConfig)) {
    ;(settings as Record<string, unknown>).featureConfig = {
      enabled: raw.enableFeature ?? true,
      activeProvider: raw.featureProvider ?? "default",
      providers: { /* defaults */ },
    }
  }

  // Clean up old fields
  delete (settings as Record<string, unknown>).enableFeature
  delete (settings as Record<string, unknown>).featureProvider

  return settings
}
```

### Migration Rules

1. **Idempotent**: Running a migration twice must produce the same result.
2. **One-way**: Old → new only. Don't try to support downgrading.
3. **Additive**: Add missing providers/fields without removing existing user data.
4. **Testable**: Migrations are pure functions — easy to unit test.

## Version Tracking

```typescript
export const CURRENT_SETTINGS_VERSION = 2

interface MyPluginSettings {
  appSetting: AppSettings
  _settingsVersion?: number
}
```

On load:

```typescript
async loadSettings() {
  const raw = await this.loadData()
  const appSetting = migrateSettings(raw?.appSetting, DEFAULT_SETTINGS.appSetting)

  this.settings = {
    appSetting,
    _settingsVersion: raw?._settingsVersion,
    // ... other fields
  }

  // One-time migration on first upgrade
  if (
    this.settings._settingsVersion === undefined ||
    this.settings._settingsVersion < CURRENT_SETTINGS_VERSION
  ) {
    this.settings.appSetting = runOneTimeMigration(this.app, this.settings.appSetting)
    this.settings._settingsVersion = CURRENT_SETTINGS_VERSION
    await this.saveSettings()
  }
}
```

Use `_settingsVersion` to:
- Detect fresh installs (undefined) vs upgrades (< CURRENT_SETTINGS_VERSION).
- Run one-time migrations (e.g., moving API keys to SecretStorage) exactly once.
- Avoid re-running expensive migrations on every load.

## Settings Repository Pattern

If you use an external component library, create an adapter:

```typescript
class SettingsRepo implements SettingsRepository {
  constructor(private plugin: MyPlugin) {}

  loadSettings(): AppSettings {
    const settings = { ...this.plugin.settings.appSetting }
    // Intercept: resolve secrets before returning to UI
    return resolveSecrets(this.plugin.app, settings)
  }

  saveSettings(settings: AppSettings): void {
    // Intercept: strip secrets before persisting
    const cleaned = extractAndStoreSecrets(this.plugin.app, settings)
    this.plugin.settings.appSetting = cleaned
    void this.plugin.saveSettings()
  }
}
```

This adapter layer is the right place to intercept load/save for SecretStorage, validation, or any other cross-cutting concern.
