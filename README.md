# EDA Catalog Editor

`EDA Catalog Editor` is a native RedBlink Dune Docker Console addon for
reviewing, searching, locally editing, and exporting Easy Dune Admin's item
catalog.

It is intentionally permissionless: edits are stored in the browser until an
admin exports a full catalog or compact patch JSON. No RedBlink database,
server, or file permissions are requested.

## RedBlink Stack Compatibility

Target stack: RedBlink Dune Docker Console `v1.3.16` or newer.

The inspected RedBlink addon bridge does not yet expose addon-owned file storage
or persistent write actions. Until RedBlink publishes a `files:addon-data` style
bridge, this addon stays browser-local and export-based.

## Features

- Visual item selector built from `web/catalog.json`.
- Category and text filtering for the Easy Dune Admin catalog.
- Structured editor for common catalog fields: display name, category,
  tradeable flag, stack size, vendor price, tier, rarity, durability, schematic,
  augment, gradeable, and icon metadata.
- Browser-local edit persistence.
- Full catalog export.
- Compact patch export for review before merging catalog cleanup back into Easy
  Dune Admin.
- Full catalog or patch import for continuing local cleanup sessions.

## Files

```text
addon.json
web/index.html
web/catalog.json
web/base-unknown.png
web/base-schematic.png
web/base-augment.png
scripts/validate.js
scripts/package.sh
```

The addon package itself is only `addon.json` plus `web/`.

## Attribution And Assets

The bundled catalog is derived from Easy Dune Admin's catalog work, including
MIT-licensed item data research from IceHunter / Ryan Wilson's `dune-admin`
project where applicable. The fallback images are original Easy Dune Admin
placeholder assets.

Dune: Awakening game-art icons are not redistributed in this package.

## Validate

```bash
node scripts/validate.js
```

## Install

For normal users, install from RedBlink Console's Community Addons list after
the addon is listed there.

For private/local testing, copy `addon.json` and `web/` into:

```text
<redblink-stack>/runtime/addons/installed/eda-catalog-editor
```

Then let RedBlink Console enable the addon. It requests no permissions.

## Package

On Linux with `zip` installed:

```bash
bash scripts/package.sh
```

This creates:

```text
dist/eda-catalog-editor-<version>.zip
dist/eda-catalog-editor-<version>.zip.sha256
```
