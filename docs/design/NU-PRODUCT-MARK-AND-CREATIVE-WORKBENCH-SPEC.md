# N.U Product Mark & Creative Workbench — Design Specification

**Status:** Owner-approved canonical product mark  
**Version:** 0.1.0  
**Default project language:** English  
**Approval:** Owner approved the exact master SVG supplied in the project conversation; canonical source archived in `assets/icon/approved/NU-product-mark-approved.svg`

## 1. Product identity

The mark identifies one N.U product/module within a growing family of products. It must not imply antivirus, endpoint protection, a security shield, or a general-purpose platform.

The product's current role is a browser add-on intended to support a defined compatibility operation for legacy Chrome 109 environments. The mark identifies the product, not every technical capability of the N.U ecosystem.

## 2. Icon design constraints

- Use exactly one standard, regular geometric hexagon.
- Place the exact lettering **N.U** at the visual center. Preserve the dot.
- Do not use a shield silhouette, lock, checkmark, side modules, puzzle-piece cluster, or extra pictograms.
- Keep the background transparent. The mark must work as a standalone foreground glyph.
- Maintain recognition at small toolbar sizes. Avoid fine details, tiny text, and multiple nested contours.
- The visual hierarchy is: N.U lettering first, hexagon second, restrained light treatment third.

### Color roles

| Role | Preferred colors | Use |
|---|---|---|
| N.U atmosphere | Magenta, purple, deep violet | Restrained identity atmosphere; not a filled background |
| Material accent | Gold / warm metallic | Optional tiny highlight only; do not add if it harms clarity |
| Future-facing edge light | Neon cyan / turquoise and phosphor green | Thin outline, restrained glow, small edge highlights |
| Lettering | White / cool near-white | High-contrast N.U lettering |

The first draft uses one hexagonal outline with a magenta-to-cyan-to-neon-green gradient and a restrained cyan glow. No background fill is included. Gold is intentionally omitted from the first pass to preserve visual focus.

## 3. Approved canonical asset

The owner has approved the exact SVG source supplied for this product. Its verbatim master is archived at `assets/icon/approved/NU-product-mark-approved.svg`. This is the canonical identity asset for this product and all of its versions.

Do not redraw, recolor, alter proportions, or substitute another mark without a new explicit owner approval. Platform-specific PNG/ICO exports and size variants must be generated from this master and archived with their build notes. The historical review candidate at `assets/icon/NU-product-mark-draft.svg` is retained for traceability and is not the canonical source.

Production packaging still requires technical preparation: SVG text currently uses a system font. Convert the approved N.U lettering to vector paths or create verified raster exports to avoid font substitution, without changing the approved visual design. Test the generated assets at 16, 24, 32, 48, 64, 128 and 256 px on light and dark backgrounds before wiring them into a release package.

## 4. Small-size acceptance checks

Review at 16, 24, 32, 48, 64, 128 and 256 px on both light and dark browser chrome backgrounds. At 16 and 24 px:
- N.U must remain identifiable;
- the dot between N and U must remain visible;
- the hexagon must not visually collapse;
- glow must not blur the lettering;
- transparent corners must remain transparent.

A draft that fails any of these checks must be simplified before approval.

## 5. Asset preparation and release gate

1. The exact master SVG is owner-approved and archived as the canonical source.
2. Convert the lettering to paths or generate verified raster exports while preserving the approved design.
3. Generate required PNG sizes and ICO from the canonical master; archive outputs and build notes.
4. Test in the actual extension, installer and Windows shell contexts, including light/dark chrome and small-size legibility.
5. Only after those technical checks may the production manifest and public package reference the generated assets.

Owner approval of the design does not by itself mean platform exports have been generated, tested, merged to the default branch, or included in a public release.

## 6. Creative Workbench — companion module brief

The Vector Icon Workbench and the N.U Drawing / Pixel-Art Workbench are distinct tools that share an export pipeline.

### User experience

- Open to an uncluttered blank canvas. The first pointer/touch stroke should work immediately.
- Reveal a discoverable tool drawer containing brush, eraser, line, shape, selection, fill, text, layers, and pixel-art tools.
- Provide adjustable size, opacity, hardness, spacing, smoothing, blend mode, color, palette, and pressure where supported.
- Include both color and monochrome modes. Every tool must behave consistently in both modes.
- Implement eraser opacity and fading as predictable, testable brush behavior; the reported current fading/eraser behavior is a known defect, not an accepted feature.
- Provide top-level workspace tabs: Draw, Pixel Art, SVG Code, Preview/Test, and Export.
- Convert artwork to editable SVG markup, show the generated source, and allow copying it into the SVG code/testing workspace.
- Provide undo/redo, zoom/pan, clear canvas confirmation, and local export.
- Keep the icon-specific editor lightweight; do not force the full painting workspace into the icon-mark workflow.

### Technical quality gates

- No user artwork is uploaded without an explicit action.
- SVG export must sanitize active content and reject scripts, event-handler attributes, external resource loads, and unsafe URL schemes.
- Test brush opacity, eraser, fading, monochrome mode, color mode, undo/redo, layers, SVG round-trip, and small-size export.
- Keyboard and pointer/touch interaction must be usable.
- Document known limitations and supported browsers before public release.

## 7. Repository and release policy

This branch is a design/specification review checkpoint. It does not publish an executable product, does not alter the current extension icon, and does not claim compatibility beyond the separately verified test matrix.

All public-facing product documentation should be English-first. Translations are additional user-facing editions, not the source of truth.
