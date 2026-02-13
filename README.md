# obsidian-plugin-dev

A Claude Code skill for Obsidian plugin development with TypeScript.

## What This Skill Covers

- **Plugin Lifecycle** — Load order, cleanup, view registration
- **React Integration** — Mount/unmount in ItemView, error boundaries, PluginSettingTab
- **Vault Events** — Event subscriptions, debouncing, file-level caching
- **Settings & Migration** — Deep merge, shape migration pipelines, version tracking
- **SecretStorage** — Secure key management for Obsidian >= 1.11.4
- **Theme & Events** — MutationObserver theme detection, typed event bus
- **Markdown Rendering** — Parsing and rendering wikilinks/external links in custom views
- **Build & Testing** — Vite CJS setup, mocking Obsidian API, jsdom pitfalls
- **CI/CD & Release** — GitHub Actions workflows, version bumping, community submission
- **Beta Releases** — BRAT integration for pre-release distribution

## Installation

### As a Claude Code Skill

Copy the `SKILL.md` and `reference/` directory into your project's `.claude/skills/obsidian-plugin-dev/` directory:

```bash
mkdir -p .claude/skills/obsidian-plugin-dev
cp SKILL.md .claude/skills/obsidian-plugin-dev/
cp -r reference .claude/skills/obsidian-plugin-dev/
```

Or install globally for all projects:

```bash
mkdir -p ~/.claude/skills/obsidian-plugin-dev
cp SKILL.md ~/.claude/skills/obsidian-plugin-dev/
cp -r reference ~/.claude/skills/obsidian-plugin-dev/
```

### As a Git Submodule

```bash
git submodule add https://github.com/YOUR_USERNAME/obsidian-plugin-dev-skill .claude/skills/obsidian-plugin-dev
```

## Structure

```
obsidian-plugin-dev-skill/
├── README.md                           # This file
├── SKILL.md                            # Main skill (quick reference + links)
└── reference/
    ├── lifecycle-and-react.md          # Plugin lifecycle, React mount/unmount
    ├── vault-events.md                 # Vault events, file ops, caching, parsing
    ├── settings-and-migration.md       # Deep merge, migration, version tracking
    ├── secret-storage.md               # SecretStorage extract/resolve pattern
    ├── theme-and-events.md             # Theme detection, typed event bus
    ├── rendering-markdown.md           # Link parsing and rendering
    ├── build-and-testing.md            # Vite config, mocking, jsdom pitfalls
    ├── cicd-and-release.md             # GitHub Actions, versioning, submission
    └── brat.md                         # BRAT beta release workflow
```

## Origin

Distilled from building the [Tasks Timeline](https://github.com/Leonezz/tasks-timeline-obsidian) Obsidian plugin — a React-based community plugin with vault integration, settings migration, and secure storage. Patterns are generalized for any Obsidian plugin project.

## License

MIT
