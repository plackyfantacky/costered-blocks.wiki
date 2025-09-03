**Costered Blocks** is a WordPress plugin that enhances the Gutenberg editor with advanced layout and styling controls. It's also a silent protest against pretending `theme.json` is a substitute for CSS and the notion that developers can’t be trusted with stylesheets.
It’s designed to work seamlessly in both traditional **WordPress themes** and **headless WordPress** setups (via GraphQL or REST).

**Why it’s different**
- Styles are saved as **block attributes** → they _(should)_ persist even if the plugin is deactivated.
- Output is **theme-agnostic** and headless-friendly (easy to query, transform, and render elsewhere).
- A lightweight UI that **complements** `theme.json` rather than fighting it.

## Features at a glance
- **Display Controls** - Allowing you to specify `display:block`, `flex`, `grid`, `none` etc.
- **Flexbox Panel** - For controlling direction, wrap, gap, alignment, and order.
- **Grid Templates** - Columns/rows, gaps, and _(coming soon)_ template areas.
- **Spacing Controls** - Margin and padding with directional controls for fine control.
- **Dimensions Panel** - ACTUAL Width/height control, (and also min/max variants).
- **Input modes** - Toggle between `Unit` inputs (for `px`, `rem`, etc.) and plain-text inputs for custom values (e.g `calc(100vw-var(--something))`.
- **Simple and Direct** - All UI controls map directly map to CSS styles, and not some arbitrary name like "content-width".

---

## Who is this for?
- **Editors** who want reliable layout controls inside Gutenberg.
- **Developers** building **headless** frontends who need structured, queryable style data.  
- **Theme authors** who want a cooperative, non-intrusive control layer that respects `theme.json`.
- **Anyone** who just need to "make the logo bigger" without having to setup a toolchain or perform any arcane magic.

---

## Documentation

- [Getting Started](./Getting-Started) – Install, requirements, quick setup
- [Developing and Contributing](./Developing-and-Contributing) – Dev setup, coding conventions, PR guidelines
- [Roadmap](./Roadmap) – What’s next (v2/responsive mode, etc.)

<!-- -
(more documentation soon...)

 [Getting Started](./Getting-Started) – Install, requirements, quick setup  
- [Features](./Features) – High-level overview of what’s included  
- [Controls Reference](./Controls-Reference) – One page per tab:
  - [Display Controls](./Display-Controls)  
  - [Dimensions Controls](./Dimensions-Controls)  
  - [Spacing Controls](./Spacing-Controls)  
  - [Flexbox Controls](./Flexbox-Controls)  
  - [Flex Item Controls](./Flex-Item-Controls)  
  - [Grid Controls](./Grid-Controls)
- [User Preferences](./User-Preferences) – How preferences are stored and reset
- [Architecture & Development](./Architecture-&-Development) – Internals, hooks, and patterns
- [Extending Costered Blocks](./Extending-Costered-Blocks) – Add your own controls
- [Known Issues & Limitations](./Known-Issues-&-Limitations) – Caveats and workarounds

- [Contributing](./Contributing) – Dev setup, coding conventions, PR guidelines
- [FAQ](./FAQ) – Quick answers -->


---

## Screenshots

<img width="100%" src="https://github.com/user-attachments/assets/3dc8f254-cb9b-4b8c-9691-0cf52de630fe" alt="A screenshot of the Dimensions Panel in the block editor showing how modified attributes reflect in the editor preview." />

<img width="100%" src="https://github.com/user-attachments/assets/69d58d90-bf95-4e9a-8da4-058a32b0bfe6" alt="A screenshot of the Flexbox Panel in the block editor with the current blocks settings highlighted." />

---

## Project Links
- **Repository:** https://github.com/plackyfantacky/costered-blocks  
- **Releases:** https://github.com/plackyfantacky/costered-blocks/releases  
- **Changelog:** https://github.com/plackyfantacky/costered-blocks/blob/main/CHANGELOG.md