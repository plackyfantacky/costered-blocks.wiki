# Roadmap

This page outlines where **Costered Blocks** is heading. **No hard dates** and priorities will evolve with feedback and real-world use.  

> Philosophy: HTML/CSS first. Give the user full control. Headless-friendly. Complement `theme.json`, don’t replace it. Avoid magic; keep data portable.

---

## Recently Shipped (v1.1.0)
- Core tabs: **Display**, **Dimensions**, **Spacing**, **Flexbox**, **Flex Item**, **Grid**
- Attribute-first storage (styles persist even if the plugin is deactivated)
- Headless-safe: attributes are queryable via APIs
- Performance pass on common controls (memoized callbacks, lightweight renders)

---

## v1.2.0 (next version - soon<sup>TM</sup>)
- [ ] **Grid tab tweaks:** improving the UI a bit, adding grid-template-areas as a control option.
- [ ] **Grid Item tab:** simple + advanced controls for specifying where a block will sit within a grid layout.
- [ ] **CSS positioning:** because I'm sick of complaining "why this hasn't been implemented in core!?".

## v1.3.0 (future update - no ETA)
- [ ] **Transform panel:** add support for Translate, Scale, and Rotate to start with. Also adding a controls to chain multiple properties together.
- [ ] **core/image block width/height attribute:** known issue, but potentially a can of worms.

## v1.x.x (future updates)
- [ ] **Editor UX polish:** consistent labels/help text; clearer empty states
- [ ] **Popover & overlay behavior:** proper “click outside to close”; keyboard trap fixes (known issue)
- [ ] **A11y and i18n:** tab order, ARIA labelling for grouped controls, focus rings, label translations, RTL, etc.
- [ ] **Compatibility:** reduce friction with Core Layout controls when both are in play
- [ ] **FSE testing:** baby steps first.

<br>

# v2 dreams (no ETA)

## Responsive Breakpoints
- [ ] **Model Definition:** per-breakpoint style storage (non-destructive, attribute-first)
- [ ] **UI Design:** breakpoint switcher in the sidebar; inherit/override indicators
- [ ] **Interop:** plays nicely with `theme.json` responsive presets when present
- [ ] **Headless:** documented query shape + example fragments
- [ ] **Migration:** v1 → v2 attributes migration strategy (idempotent)

## Output to Stylesheet/JSON
- [ ] **File Handling:** create files in `wp-uploads` for CSS stylesheets and attribute JSON.
- [ ] **Block Unique ID:** implement a unique ID for every block sitewide (there isn't one natively). Big task.
- [ ] **Style Management:** handling block attribute → classnames, ensuring compatibility with responsive styles.

## WordPress Plugin Directory Submission
- Maybe one day.

<br>

# Anti-Goals (to keep scope sane)
- ❌ Becoming just another page builder
- ❌ Replacing `theme.json` (we complement, not compete)
- ❌ Hiding HTML/CSS fundamentals behind opaque abstractions
- ❌ Giving users barely any control and push users to a PRO version of this plugin

<br>

## Final Thoughts

If you rely on Costered Blocks in production, tell me what matters most. I made this plugin to reduce the amount of effort required for day-to-day ad-hoc tasks that I receive as a designer/developer in an agency/studio environment. If theres a task or feature that fits that theme, let me know and I may explore adding it.

Real feedback trumps theoretical priorities every time.