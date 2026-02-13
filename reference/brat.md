# Beta Releases with BRAT

[BRAT (Beta Reviewer's Auto-update Tool)](https://github.com/TfTHacker/obsidian42-brat) lets users install and auto-update Obsidian plugins directly from GitHub releases — no community plugin listing required.

## How It Works

- BRAT fetches `main.js`, `styles.css`, and `manifest.json` directly from **GitHub Release assets** — not the repo root.
- Users add a beta plugin by pasting the GitHub repo URL into BRAT settings.
- BRAT auto-checks for updates on Obsidian startup.

## Developer Setup

**No special configuration required.** If your release workflow attaches `main.js`, `styles.css`, and `manifest.json` as release assets, BRAT works automatically.

Required release assets:
- `manifest.json` — Must contain valid `id`, `version`, `minAppVersion`
- `main.js` — Built plugin code
- `styles.css` — Optional but included if present

## Version Matching

BRAT validates three version sources and uses the **release tag as authoritative**:

| Source | Must match |
|--------|-----------|
| Release tag | `0.1.0-beta.1` |
| Release name | `0.1.0-beta.1` |
| `manifest.json` version | `0.1.0-beta.1` |

If they don't match, BRAT overrides `manifest.json` with the tag version and shows a warning.

## Beta Release Workflow

```bash
# 1. Bump to beta version
npm version prerelease --preid=beta  # 0.0.9 → 0.1.0-beta.0

# 2. Push tag (triggers release.yml)
git push && git push --tags

# 3. Optionally mark as pre-release in GitHub UI
#    BRAT installs it regardless of pre-release flag
```

Subsequent betas:
```bash
npm version prerelease --preid=beta  # 0.1.0-beta.0 → 0.1.0-beta.1
git push && git push --tags
```

## User Installation

1. Install BRAT from Obsidian Community Plugins.
2. In BRAT settings → "Add Beta Plugin" → paste repo URL (e.g., `username/my-plugin`).
3. BRAT downloads the latest release assets into `.obsidian/plugins/{id}/`.
4. Enable the plugin in Community Plugins settings.
5. BRAT auto-checks for updates on Obsidian startup.

## Install Modes

BRAT offers two modes:
- **Latest**: Auto-updates to the newest release on every Obsidian startup.
- **Frozen version**: Pins to a specific release, no auto-updates.

## Important Notes

- `manifest-beta.json` is **deprecated** since BRAT v1.1.0 — just use `manifest.json`.
- Don't update `manifest.json` version on the default branch until the release is ready — Obsidian's community plugin system watches the default branch.
- BRAT works with pre-release tags (`0.1.0-beta.0`) — useful for separating beta from stable channels.
- Beta users can be directed to install BRAT first, then add your repo URL.
- BRAT checks for updates by comparing the release tag against the installed version.

## Promoting Beta to Stable

When ready to promote a beta to stable:

```bash
# Reset to stable version (removes -beta.N suffix)
npm version minor  # 0.1.0-beta.3 → 0.1.0
git push && git push --tags
```

Both BRAT users and community plugin users will receive the update. BRAT users get it immediately; community plugin users get it when Obsidian checks for updates (usually within 24 hours).
