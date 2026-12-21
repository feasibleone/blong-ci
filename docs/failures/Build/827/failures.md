# Failed tests

_feasibleone/blong · workflow Build · build #827_

[Full run](https://github.com/feasibleone/blong/actions/runs/50864334251) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-dev

- 🔴 failed **src/repo/runtimeImportGuard.test.ts › no deployed source imports another platform package › the artifact carries only its own packages and the image supplies @feasibleone/blong and @feasibleone/blong-fn — inject helpers through lib or reach a published subpath, and keep the reasoning in memory** — `src/repo/runtimeImportGuard.test.ts:180`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,3 @@
  -Array []
  +Array [
  +  "realm/blong-fs/testSupport.ts:12:@feasibleone/blong-mle",
  +]
  ```


  The raw stream around it:

  ```tap
  1..1
  ok 2 - the guard reports a package’s source ignored by the root file, not by its own # time=20.592ms
  
  1..2
  # time=92.506ms
  ok 66 - src/repo/ignoredSourceGuard.test.ts # time=92.506ms
  
  # Subtest: src/repo/runtimeImportGuard.test.ts
  # Subtest: no deployed source imports another platform package
  ok 1 - the repository root is above the working directory
  not ok 2 - the artifact carries only its own packages and the image supplies @feasibleone/blong and @feasibleone/blong-fn — inject helpers through lib …
    ---
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,3 @@
      -Array []
      +Array [
      +  "realm/blong-fs/testSupport.ts:12:@feasibleone/blong-mle",
      +]
    at:
      fileName: src/repo/runtimeImportGuard.test.ts
      lineNumber: 180
  ```

