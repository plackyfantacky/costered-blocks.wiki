# Costered Blocks – Manual QA Checklist

Run this before each release.

## Environment
- WordPress 6.x, SCRIPT_DEBUG=true
- New post with blocks: Group, Columns, Image, Paragraph

## Global
- Sidebar opens; Costered Blocks panel visible when a block is selected
- No console errors or warnings on load or when switching tabs

## Display Tab
- Toggle `block -> flex -> block` without errors
- Switching `block -> grid -> block` does not lose unrelated attributes

## Flexbox Tab (when display:flex)
- Set direction (row/column) and wrap; gaps reflected in editor
- Justify/Align controls update and persist after save/refresh

## Flex Item Tab (child within a flex container)
- Order accepts negative, zero, positive values
- Grow/Shrink/Basis changes persist; no hook-order errors

## Grid Tab (when display:grid)
- Define columns/rows; change gaps; values persist after refresh
- Template Areas (if enabled) updates CSS string correctly

## Dimensions Tab
- Width/Height in unit mode (e.g., `10rem`) save and rehydrate
- Toggle to text mode (e.g., `min(90vw, 70ch)`) saves/rehydrates
- Min/Max variants do not overwrite base dimensions

## Spacing Tab
- Directional margin/padding inputs work; shorthand vs longhand doesn’t conflict

## Interop
- If Core Layout is active, no infinite loops or duelling sources of truth

## Headless Note
- Confirm attributes visible via API (e.g., WPGraphQL) for one test block
