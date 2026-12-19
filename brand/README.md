# Approved N.U icon — package integration

The product owner has approved this SVG as the shared product-family icon master.

## Asset policy
- Source of truth: `brand/NU-product-module-mark.svg`.
- Generate PNG sizes 16, 32, 48, 128 and 256, plus a multi-resolution ICO using the N.U quality-gate pipeline in `N.U_G_S_Tools` (PR #85).
- Do not hand-edit derived outputs. Regenerate them from the SVG master.
- Preserve transparent background.
- Produce an outlined-text derivative for deterministic rendering on systems without Arial/Helvetica.

## Integration targets
When the actual product source is present, wire generated assets into:
- Chrome/Chromium extension manifest icon map (16/32/48/128 as supported).
- Extension toolbar/action icon assets.
- Desktop installer and executable icon resource.
- Product Center/catalog card artwork.

## Current repository inventory finding
At this point this repository contains governance/specification material, but no extension manifest, extension source tree, desktop installer project, or executable build definition was found in the inspected root and 01-SPECIFICATION tree. Therefore this commit stages the approved brand source and integration contract; it does not claim that a runnable product package has been rebuilt or that the icon has been embedded in a binary.

## Verification
The owner approval covers the visual master. CI-generated raster assets and cross-platform rendering checks remain separate. The 32-bit build's human-tested status must remain distinct from all unverified browser/OS/architecture combinations.
