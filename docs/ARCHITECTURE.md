# Architecture

Each independently reusable JavaScript module registers a custom element with its own native form controls, state, inline CSS and original SVG. No external runtime dependencies or remote assets.

```mermaid
flowchart LR
  A[Native input or keyboard gesture] --> B[Validate and update local state]
  B --> C[Render botanical mechanism]
  B --> D[ElementInternals form value]
  B --> E[Input or change event]
  F[Native form reset] --> B
  G[Reduced motion preference] --> C
```

- **State:** Canonical local values are exposed through component properties and `ElementInternals`; display derives from those values, never the reverse.
- **Artwork:** Each control has its own inline paths, geometry and motion. Reduced motion removes transitions without changing state.
- **Gallery:** Dynamically imports the standalone modules visible in current search/page results. Independent demo routes expose the actual submitted value and reset.
- **Files:** Local file controls use bounded browser APIs, object URLs or UTF-8 decoding; they do not send data to a server. Export creates a local Blob download.
- **Distribution:** Individual package and umbrella archive contain real source, not screenshot-only placeholders. GitHub Pages uses Actions.
