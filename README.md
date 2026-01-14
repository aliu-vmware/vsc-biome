# Repro details

* Running `pnpm biome lint` from `packages/test` works fine, no lint errors.
* However, opening `packages/test/src/test.js` in vscode shows an error for use-iterable-callback-return
* Reproduced using plugin version 3.3.0