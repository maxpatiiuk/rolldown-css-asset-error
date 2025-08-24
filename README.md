# Rolldown fails on binary or svg CSS asset

If the CSS file references a binary asset, like a font or an image, rolldown
fails:

```sh
[UNLOADABLE_DEPENDENCY] Error: Could not load RealFont.woff2

    at normalizeErrors (node_modules/rolldown/dist/shared/src-D1dc6nJr.mjs:2270:18)
    at handleOutputErrors (node_modules/rolldown/dist/shared/src-D1dc6nJr.mjs:3006:34)
    at transformToRollupOutput (node_modules/rolldown/dist/shared/src-D1dc6nJr.mjs:3000:2)
    at RolldownBuild.write (node_modules/rolldown/dist/shared/src-D1dc6nJr.mjs:4207:10)
    at async bundleInner (node_modules/rolldown/dist/cli.mjs:1598:16)
    at async bundleWithConfig (node_modules/rolldown/dist/cli.mjs:1510:7)
    at async main (node_modules/rolldown/dist/cli.mjs:1748:3)
```

If the CSS file references an SVG asset, Rolldown fails with a parse error:

```sh
[PARSE_ERROR] Error: Unexpected token
   ╭─[ test.svg:1:1 ]
   │
 1 │ <svg version="1.1"
   │ ┬
   │ ╰──
───╯
```

## Reproduction

1. Clone this repo

   ```sh
   git clone https://github.com/maxpatiiuk/rolldown-css-asset-error
   cd rolldown-css-asset-error
   ```

2. Install dependencies

   ```sh
   npm install
   ```

3. Run rolldown

   ```sh
   npx rolldown -c
   ```

   See build errors.
