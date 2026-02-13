# SecretStorage

Obsidian 1.11.4+ provides `SecretStorage` for secure key management. Without it, API keys stored via `this.saveData()` end up as plaintext in `data.json`.

## Feature Detection

```typescript
function hasSecretStorage(app: App): boolean {
  return (
    "secretStorage" in app &&
    app.secretStorage != null &&
    typeof app.secretStorage.getSecret === "function"
  )
}
```

Always feature-detect first — older Obsidian versions don't have `secretStorage` on the `App` object. When unavailable, gracefully degrade by keeping keys in plaintext settings (the pre-1.11.4 behavior).

## API

```typescript
interface SecretStorage {
  setSecret(id: string, value: string): Promise<void>
  getSecret(id: string): Promise<string | null>
  listSecrets(): Promise<string[]>
}
```

Access via `app.secretStorage`.

## Secret ID Convention

Use a consistent naming format:

```
{plugin-id}-{category}-{provider}-apikey
```

Examples:
- `my-plugin-ai-openai-apikey`
- `my-plugin-ai-anthropic-apikey`
- `my-plugin-voice-openai-apikey`

## Extract / Resolve Pattern

### On Save: Extract keys from settings, store in SecretStorage

```typescript
function extractAndStoreSecrets(app: App, settings: AppSettings): AppSettings {
  if (!hasSecretStorage(app)) return settings

  const result = structuredClone(settings)

  for (const [provider, config] of Object.entries(result.aiConfig.providers)) {
    if (config.apiKey) {
      app.secretStorage.setSecret(
        `my-plugin-ai-${provider}-apikey`,
        config.apiKey
      )
      config.apiKey = ""  // Clear from settings
    }
  }

  return result
}
```

### On Load: Resolve keys from SecretStorage back into settings

```typescript
function resolveSecrets(app: App, settings: AppSettings): AppSettings {
  if (!hasSecretStorage(app)) return settings

  const result = structuredClone(settings)

  for (const [provider, config] of Object.entries(result.aiConfig.providers)) {
    const secret = app.secretStorage.getSecret(
      `my-plugin-ai-${provider}-apikey`
    )
    if (secret) {
      config.apiKey = secret
    }
  }

  return result
}
```

### Where to Call

- **`loadSettings()`**: After loading from disk, call `resolveSecrets()` before returning to the UI.
- **`saveSettings()`**: Call `extractAndStoreSecrets()` before writing to `data.json`.
- **Settings repository adapter**: Intercept in `loadSettings()` and `saveSettings()` methods.

## One-Time Migration

When first upgrading to SecretStorage, existing users have plaintext keys in `data.json`. Migrate them once:

```typescript
// In plugin loadSettings()
if (this.settings._settingsVersion < CURRENT_SETTINGS_VERSION) {
  // Move existing plaintext keys to SecretStorage
  this.settings.appSetting = extractAndStoreSecrets(
    this.app,
    this.settings.appSetting
  )
  this.settings._settingsVersion = CURRENT_SETTINGS_VERSION
  await this.saveSettings()  // Persists cleaned settings (keys removed)
}
```

Use `_settingsVersion` to ensure this runs exactly once.

## Provider Type Mismatch

If your providers have different shapes (e.g., one has `baseUrl`, another doesn't), avoid iterating with a shared loop. Handle each provider type individually:

```typescript
// Don't: iterate providers generically when shapes differ
// Do: handle each provider separately
if (settings.voiceConfig.providers.openai.apiKey) {
  app.secretStorage.setSecret("my-plugin-voice-openai-apikey",
    settings.voiceConfig.providers.openai.apiKey)
  settings.voiceConfig.providers.openai.apiKey = ""
}
if (settings.voiceConfig.providers.gemini.apiKey) {
  app.secretStorage.setSecret("my-plugin-voice-gemini-apikey",
    settings.voiceConfig.providers.gemini.apiKey)
  settings.voiceConfig.providers.gemini.apiKey = ""
}
```

This avoids TypeScript union/intersection type issues when providers have different fields.

## Testing

Mock `SecretStorage` with a simple `Map`:

```typescript
class MockSecretStorage {
  private store = new Map<string, string>()

  setSecret(id: string, value: string) { this.store.set(id, value) }
  getSecret(id: string): string | null { return this.store.get(id) ?? null }
  listSecrets(): string[] { return Array.from(this.store.keys()) }
}
```

Add to your mock `App` class:

```typescript
class MockApp {
  secretStorage = new MockSecretStorage()
  // ... other mocks
}
```

Test the round-trip: `extractAndStoreSecrets()` → verify keys cleared → `resolveSecrets()` → verify keys restored.
