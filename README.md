# EFOS presets

Factory presets for the EFOS products. One folder per product, each with an `index.json` listing its presets.

- `videosynth/` : EFOS generative video synthesizer (`*.efos.json`, the same format as EXPORT in the PRESETS window)

`index.json` format: `{ "version": 1, "product": "...", "presets": [ { "id", "name", "file" } ] }`.

EFOS reads `videosynth/index.json` from `raw.githubusercontent.com`, so this repository must be public for that to work. User presets are not stored here: they stay with each user.
