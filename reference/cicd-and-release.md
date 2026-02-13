# CI/CD & Release

## GitHub Actions Workflows

### Lint + Build (every push)

Runs on every push and PR to catch build/lint errors early:

```yaml
# .github/workflows/lint.yml
name: Lint & Build
on:
  push:
    branches: ["**"]
  pull_request:
    branches: ["**"]

jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [20.x, 22.x]
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: "pnpm"
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
      - run: pnpm lint
```

Testing across Node 20.x and 22.x catches compatibility issues.

### Test Suite (main branches)

Runs on pushes/PRs to main branches:

```yaml
# .github/workflows/test.yml
name: Test
on:
  push:
    branches: [master, main, develop]
  pull_request:
    branches: [master, main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20.x
          cache: "pnpm"
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm test:unit
      - run: pnpm test:e2e
      - run: pnpm test:coverage
      - uses: codecov/codecov-action@v4
        with:
          files: ./coverage/lcov.info
```

### Release (tag push)

Builds and creates a GitHub Release with the three files Obsidian needs:

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags: ["*"]

permissions:
  contents: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20.x
          cache: "pnpm"
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
      - uses: softprops/action-gh-release@v2
        with:
          files: |
            dist/main.js
            dist/styles.css
            dist/manifest.json
          generate_release_notes: true
```

**Release assets:** `main.js`, `styles.css`, `manifest.json` — the three files Obsidian requires.

**Important:** Add `permissions: contents: write` or the release step will fail silently.

## Version Bumping

Three files track the plugin version:

| File | Purpose |
|------|---------|
| `package.json` | npm version — source of truth |
| `manifest.json` | Obsidian reads this for `version` and `minAppVersion` |
| `versions.json` | Maps plugin versions → minimum Obsidian versions |

### version-bump.mjs

Automate syncing with a script:

```javascript
import { readFileSync, writeFileSync } from "fs"

const targetVersion = process.env.npm_package_version

// Update manifest.json
const manifest = JSON.parse(readFileSync("manifest.json", "utf8"))
const { minAppVersion } = manifest
manifest.version = targetVersion
writeFileSync("manifest.json", JSON.stringify(manifest, null, "\t"))

// Update versions.json if minAppVersion changed
const versions = JSON.parse(readFileSync("versions.json", "utf8"))
versions[targetVersion] = minAppVersion
writeFileSync("versions.json", JSON.stringify(versions, null, "\t"))
```

Wire it into `package.json`:

```json
{
  "scripts": {
    "version": "node version-bump.mjs && git add manifest.json versions.json"
  }
}
```

The `version` lifecycle hook runs automatically when you call `npm version patch`.

## Release Sequence

```bash
# 1. Bump version (triggers version-bump.mjs)
npm version patch   # or minor, major

# 2. Push commit + tag
git push && git push --tags

# 3. GitHub Actions triggers release.yml on tag push
#    → Builds → Creates GitHub Release with assets
```

## Community Plugin Submission

For initial release to the Obsidian community plugin list:

1. Build and test thoroughly.
2. Ensure `manifest.json` has valid `id`, `name`, `version`, `minAppVersion`, `description`, `author`, `authorUrl`.
3. Create a GitHub release with `main.js`, `styles.css`, `manifest.json` as assets.
4. Submit a PR to [obsidianmd/obsidian-releases](https://github.com/obsidianmd/obsidian-releases) adding your plugin to `community-plugins.json`:
   ```json
   {
     "id": "your-plugin-id",
     "name": "Your Plugin Name",
     "author": "Your Name",
     "description": "Short description ending with punctuation.",
     "repo": "your-github-username/your-plugin-repo"
   }
   ```
5. Pass the automated validation and manual review.

### Submission Rules

- Plugin ID: no "obsidian", can't end with "plugin".
- Plugin name: no "Obsidian", can't start with "Obsi" or end with "dian" or "Plugin".
- Description: no "Obsidian" or "This plugin", must end with `.?!)` punctuation.

**Key rule:** Don't update `manifest.json` version on the default branch until you're ready for Obsidian to see the update. The community plugin registry checks `manifest.json` on the default branch to detect new versions.
