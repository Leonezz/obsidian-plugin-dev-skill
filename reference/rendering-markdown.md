# Rendering Markdown in Custom Views

When your plugin displays markdown content in a custom React view (not Obsidian's native markdown renderer), you need to handle link syntax manually.

## Link Types in Obsidian

| Syntax | Type | Example |
|--------|------|---------|
| `[text](url)` | External link | `[Google](https://google.com)` |
| `[[filename]]` | Wikilink | `[[My Note]]` |
| `[[filename\|display]]` | Wikilink with alias | `[[My Note\|click here]]` |
| `[[filename#heading]]` | Header reference | `[[My Note#Section]]` |

## Parsing Strategy

Parse text into typed segments, then render each segment:

```typescript
type Segment =
  | { type: "text"; text: string }
  | { type: "external-link"; display: string; url: string }
  | { type: "wikilink"; path: string; display: string }

// Combined regex for all link types
const LINK_REGEX =
  /\[([^\]]+)\]\(([^)]+)\)|\[\[([^\]|]+)(?:\|([^\]]+))?\]\]/g

function parseSegments(text: string): Segment[] {
  const segments: Segment[] = []
  let lastIndex = 0

  for (const match of text.matchAll(LINK_REGEX)) {
    // Add plain text before this match
    if (match.index > lastIndex) {
      segments.push({ type: "text", text: text.slice(lastIndex, match.index) })
    }

    if (match[1] && match[2]) {
      // [text](url) — external link
      segments.push({
        type: "external-link",
        display: match[1],
        url: match[2],
      })
    } else if (match[3]) {
      // [[path]] or [[path|display]] — wikilink
      segments.push({
        type: "wikilink",
        path: match[3],
        display: match[4] || match[3],
      })
    }

    lastIndex = match.index + match[0].length
  }

  // Add remaining text
  if (lastIndex < text.length) {
    segments.push({ type: "text", text: text.slice(lastIndex) })
  }

  return segments
}
```

## Rendering Segments

```typescript
function createRenderTitle(app: App) {
  return function renderTitle(text: string): React.ReactNode {
    const segments = parseSegments(text)

    return segments.map((seg, i) => {
      switch (seg.type) {
        case "external-link":
          return (
            <a
              key={i}
              href={seg.url}
              target="_blank"
              rel="noopener noreferrer"
              className="external-link"
            >
              {seg.display}
            </a>
          )

        case "wikilink":
          return (
            <span
              key={i}
              className="internal-link"
              onClick={(e) => {
                e.stopPropagation()
                void app.workspace.openLinkText(seg.path, "")
              }}
            >
              {seg.display}
            </span>
          )

        default:
          return <span key={i}>{seg.text}</span>
      }
    })
  }
}
```

## Design Rules

**Separate parsing from rendering**: `parseSegments()` is a pure function — easy to test without React. The render function is a thin layer on top.

**Use `openLinkText()` for wikilinks**: Don't manually resolve file paths. `openLinkText` handles aliases, fuzzy matching, and creating new files if the target doesn't exist.

**Use CSS variables for link colors**: Respect the active theme:

```css
.my-plugin .internal-link {
  color: var(--link-color);
  cursor: pointer;
  text-decoration: var(--link-decoration);
}

.my-plugin .internal-link:hover {
  color: var(--link-color-hover);
  text-decoration: var(--link-decoration-hover);
}

.my-plugin .external-link {
  color: var(--link-external-color);
}
```

**Stop event propagation on link clicks**: If links are inside clickable containers (e.g., list items with their own click handler), call `e.stopPropagation()` to prevent the container's handler from firing.

**Return a higher-order function**: `createRenderTitle(app)` captures the `app` reference once, then returns a render function you can pass as a prop. Avoids threading `app` through every component.

## Testing

Test `parseSegments()` independently:

```typescript
it("parses mixed content with links", () => {
  const segments = parseSegments(
    "Check [[My Note|this]] and [Google](https://google.com) for info"
  )
  expect(segments).toEqual([
    { type: "text", text: "Check " },
    { type: "wikilink", path: "My Note", display: "this" },
    { type: "text", text: " and " },
    { type: "external-link", display: "Google", url: "https://google.com" },
    { type: "text", text: " for info" },
  ])
})
```

No React rendering needed for parsing tests — pure input/output.
