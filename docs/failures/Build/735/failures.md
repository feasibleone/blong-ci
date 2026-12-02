# Failed tests

_feasibleone/blong · workflow Build · build #735_

[Full run](https://github.com/feasibleone/blong/actions/runs/46910501333) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-browser

- 🔴 failed **core/blong-browser/src/browserBundle.test.ts › browser bundle › needs no unexpected node builtin** — `core/blong-browser/src/browserBundle.test.ts`

  ```
  AssertionError: a browser build needed node builtins; fix the import, or add the pair to ALLOWED_BUILTINS with a reason: expected [ …(109) ] to deeply equal []
      at /home/runner/work/blong/blong/core/blong-browser/src/browserBundle.test.ts:283:11
      at file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@vitest+runner@4.1.5/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
      at file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@vitest+runner@4.1.5/node_modules/@vitest/runner/dist/chunk-artifact.js:1903:26
      at file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@vitest+runner@4.1.5/node_modules/@vitest/runner/dist/chunk-artifact.js:2326:20
      at new Promise (<anonymous>)
      at runWithCancel (file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@vitest+runner@4.1.5/node_modules/@vitest/runner/dist/chunk-artifact.js:2323:10)
      at file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@vitest+runner@4.1.5/node_modules/@vitest/runner/dist/chunk-artifact.js:2305:20
      at new Promise (<anonymous>)
      at runWithTimeout (file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@vit
  ```

