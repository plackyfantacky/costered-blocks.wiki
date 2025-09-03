# Developers & Contributors

This page covers local development, coding standards, contribution workflow, testing, and release discipline.

---

## Philosophy
- HTML/CSS first; attribute-first storage
- Play nicely with `theme.json`, do not fight it
- Headless-friendly by design

## Licensing of Contributions

This project is dual-licensed under **MIT** and **GPL-2.0-or-later**.  
By contributing, you agree that your contributions may be distributed under **both** licenses.

## AI-Assisted Contributions

You may use AI assistants to help write docs or code, but **you are responsible for the result**.

Minimum requirements:
1) **Human review:** You must understand, review, and be able to explain every line you submit. Run the code, test the behavior, and trim unused output.
2) **Licensing:** Do not paste or submit AI output that reproduces proprietary or license-incompatible material. All contributions must be GPL2 or MIT compatible. If you drew on a third-party source, include attribution and confirm the license.
3) **Privacy & security:** Do not paste secrets, access tokens, client data, or unpublished vulnerabilities into AI prompts. Sanitize examples.
4) **Standards:** AI-assisted code must follow this project’s Coding Standards (inspired by the Gutenberg Storybook Contributor Guidelines), prefer **JS/JSX over TypeScript**, and keep **WordPress dependencies external** (use WP script handles rather than bundling React/WP packages).
5) **No fabrication:** Do not fabricate benchmarks, citations, or API behavior. If the tool guessed, you must verify.

Maintainers may ask for clarifications or close PRs that appear to be unreviewed AI dumps. TL;DR No slop please.

<br>
<br>

# Local Development

## Requirements
- Node 18+ (LTS recommended)
- WordPress 6.7+ test site
- PHP 8.2+

## Setup
```bash
git clone https://github.com/yourusername/costered-blocks.git costered-blocks
cd costered-blocks
npm install
npm run watch      #runs esbuild in a 'watch' context and compiles unminified files from ./src to ./js (and ./css)
# or
npm run build      #clears the ./js and ./css directories, compiles and minifies.
```

In `wp-config.php` for a non-minified React (so therefore you get full error messages instead of links):

```php
define('SCRIPT_DEBUG', true);
```

## Repository Layout (high level)
| Path | Description |
| --- | --- |
| `./node/` | Build scripts. |
| `./php/` | Server side PHP hooks and filters. |
| `./src/` | Dev root. Contains `config.js` |
| `./src/assets/icons` |  Just icons for now. Will add other assets later. |
| `./src/components/` | Directory for most components. Use `@components` to import from here. 
| `./src/components/composite/` | Components that have any level of complexity beyond simple controls should go in here. |
| `./src/editor/tabs` | Files for each tab panel. To add a new tab, export your `<Panel>` component, import it with `@tabs` in `./src/editor/tabs/SidebarTabs.jsx` and add it to the `tabs` array on line 15. |
| `./src/filters/` | Anything that uses `addFilter` from `@wordpress/hooks`. |
| `./src/hooks/` | Custom hooks. Keep it to one hook per file. Add your custom hook to `./src/hooks/index.js` to import them with `@hooks`. |

If you need to add your own directories, and would like to alias them to make importing cleaner, edit the below section in `./node/dev.config.mjs`.

```javascript
plugins: [
    pathAlias({
        '@editor': path.resolve(pluginRoot, 'src/editor'),
        '@tabs': path.resolve(pluginRoot, 'src/editor/tabs'),
        '@components': path.resolve(pluginRoot, 'src/components'),
        '@assets': path.resolve(pluginRoot, 'src/assets'),
        '@hooks': path.resolve(pluginRoot, 'src/hooks'),
        '@filters': path.resolve(pluginRoot, 'src/filters'),
        '@config': path.resolve(pluginRoot, 'src/config.js'),
    }),
    ...
],
```

## Adding icons
I've included a script in `./node/svgr-convert.mjs` that reads the `./src/assets/icons/raw` directory for SVG files, transforms them into JSX, and adds them to `./src/assets/icons/index.js`.

Run the command: 

```bash
npm run svgr:convert
```

As use them with:

```javascript
import { IconName } from "@assets/icons"
```

<br>
<br>

# Coding Standards

These standards are inspired by the Gutenberg Storybook Contributor Guidelines:
https://wordpress.github.io/gutenberg/?path=/docs/components-contributing-guidelines--docs

## General
- Indentation: **4 spaces**.
- Prefer **HEREDOC** (PHP) and **template literals** (JS) over string concatenation.
- Avoid `ob_start` unless there is no viable alternative.
- If a function is only used by a single hook/filter, use **closures** rather than naming a global function:
    ```php
    add_action('init', function () {
        // …
    });
    ```

## PHP (WordPress)
- **I18n**: wrap all user-visible strings with `__()`, `_x()`, etc., using the plugin text domain.
- **Escaping**: escape on output (`esc_html()`, `esc_attr()`, `wp_kses_post()`); never echo raw user data.
- **Markup**: prefer HEREDOC for readability, then escape the final output:
    ```php
    $html = <<<HTML
    <div class="costered-panel" data-block="{$block_name}">
        {$content}
    </div>
    HTML;
    echo wp_kses_post( $html );
    ```
- **Enqueueing**: register scripts with explicit WordPress handles for dependencies (see “Externalising dependencies” below). Do not print inline `<script>` blocks that depend on editor globals.

## JavaScript / React (Editor)
- **Language**: this codebase is **JavaScript/JSX-first**. Prefer JSX over TypeScript.  
  If contributors submit TS, it may be requested to convert to JS/JSX or provide minimal JSDoc types.
- **Components**: use `@wordpress/components` primitives where possible; prefer **controlled inputs**.
- **Hooks discipline**: never call hooks conditionally; guard with early returns **before** any hooks run. Keep hook order stable when toggling modes.
- **DOM output**: avoid `dangerouslySetInnerHTML`. Favour structured data and component composition.
- **State updates**: use the project’s attribute helpers. Example:
    ```js
    import { useAttrSetter } from '@hooks';

    export default function DisplayControls({ clientId, updateBlockAttributes }) {
        const { set } = useAttrSetter(updateBlockAttributes, clientId);
        const setDisplay = useCallback((v) => set('display', v), [set]);
        // …
    }
    ```
- **Children**: avoid `Children.map`/`cloneElement` in hot paths to prevent unnecessary re-renders. Where possible, use [Compound Components](https://kentcdodds.com/blog/compound-components-with-react-hooks) rather than passing children as props, e.g:
    ```html
    <select>
        <option value="value1">key1</option>
        <option value="value2">key2</option>
        <option value="value3">key3</option>
    </select>
    ```

- **Strings**: for JS UI text, use `@wordpress/i18n` (`__`, `_x`) with the plugin text domain.

## Externalising WordPress and React dependencies
Keep WordPress and React packages **external**; rely on core-provided globals and script handles.

The file `./node/dev.config.mjs` is the script that handles watching/building in this plugin. If you need to add/remove anything, modify this:

```javascript
const globalsMap = {
    "@wordpress/components": "wp.components",
    "@wordpress/compose": "wp.compose",
    "@wordpress/api-fetch": "wp.apiFetch",
    "@wordpress/edit-post": "wp.editPost",
    "@wordpress/element": "wp.element",
    "@wordpress/plugins": "wp.plugins",
    "@wordpress/editor": "wp.editor",
    "@wordpress/block-editor": "wp.blockEditor",
    "@wordpress/blocks": "wp.blocks",
    "@wordpress/hooks": "wp.hooks",
    "@wordpress/i18n": "wp.i18n",
    ...
};
```

This ensures smaller bundles, compatibility with the editor runtime, and eliminates duplicate React copies.

## Accessibility and UX
- Provide labels and `aria-*` attributes for composite controls.
- Ensure keyboard operability (tab order, focus rings, escape to close popovers).
- Keep help text concise; use consistent terminology across tabs.

## Documentation in code
- Public utilities and hooks should include **JSDoc** (JS) or brief docblocks (PHP) describing purpose, parameters, and return values.
- Keep modules focused; avoid side effects at import time.

## Testing
Automated tests are not yet in place. Short-term, I rely on a manual [QA checklist](./QA.md), but will implement something structued and automatic soon.
