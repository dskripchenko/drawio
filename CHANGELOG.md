# @dskripchenko/drawio

## 0.1.1

### Patch Changes

- 5daf1a4: Types for `require()` under `moduleResolution: node16` and `nodenext`: the build also writes `dist/index.d.cts` and `exports["."].require.types` points at it. Before, a CommonJS host read `index.d.ts` as ESM ("Masquerading as ESM"). CI now also runs on Node 26 and checks the package with publint and arethetypeswrong.

## 0.1.0

### Minor Changes

- 1ee6fd0: First release: draw.io files to SVG — compressed and plain pages, `.drawio.svg`, the general and flowchart shape libraries, connectors with straight, orthogonal, elbow and entity-relation routing and draw.io's arrowheads, containers, groups and layers; HTML labels read as safe styled text; vendor shapes and remote images as placeholders.
