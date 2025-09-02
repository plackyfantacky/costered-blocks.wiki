# Getting Started

This page helps you install **Costered Blocks**, enable it, and see where to find the controls.

---

## Requirements
- A recent **WordPress 6.7 site with the **Block Editor** enabled.
- PHP 8.3 or greater

Costered Blocks saves styles as block **attributes**. If you remove the plugin later, your blocks keep their styling data.

---

## Installation

### Option A — Install from a Release (recommended)
1. Download the latest `costered-blocks.zip` from **Releases**.
2. In WordPress: **Plugins → Add New → Upload Plugin** → choose the ZIP → **Install Now**.
3. Click **Activate**.

### Option B — Install via WP-CLI
```bash
# From your WordPress root
wp plugin install https://github.com/yourusername/costered-blocks/releases/latest/download/costered-blocks.zip --activate
