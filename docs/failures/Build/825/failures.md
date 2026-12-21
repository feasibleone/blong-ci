# Failed tests

_feasibleone/blong · workflow Build · build #825_

[Full run](https://github.com/feasibleone/blong/actions/runs/50829813488) | [Allure report](index.html)

**2 failing test(s) in 1 package(s)**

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
  ok 2 - the guard reports a package’s source ignored by the root file, not by its own # time=47.17ms
  
  1..2
  # time=205.925ms
  ok 66 - src/repo/ignoredSourceGuard.test.ts # time=205.925ms
  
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

- 🔴 failed **src/artifact/deploy.test.ts › sport and agent deploy trees carry no dev content or browser-only packages › rush deploy --scenario sport succeeds  [31mERROR: File does not exist:[39m [31m/home/runner/work/blong/blong/realm/blong-gateway/.playwright/results/.playwright-artifacts-1/traces/ac532acff830614ed5fe-0b40bce4ee13758f37d0-recording18.network[39m [31mENOENT: no such file or directory, lstat[39m [31m'/home/runner/work/blong/blong/realm/blong-gateway/.playwright/results/.playwright-artifacts-1/traces/ac532acff830614ed5fe-0b40bce4ee13758f37d0-recording18.network'[39m** — `src/artifact/deploy.test.ts:104`

  ```
  assertion failed (===)
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -0
  +1
  ```


  The raw stream around it:

  ```tap
  ok 1 - run `blong-dev artifact sync` to regenerate stale scenarios
  1..1
  ok 5 - the repository scenarios are in sync with the policy # time=49.089ms
  
  1..5
  # time=93.587ms
  ok 1 - src/artifact/artifactPolicy.test.ts # time=93.587ms
  
  # Subtest: src/artifact/deploy.test.ts
  # Subtest: sport and agent deploy trees carry no dev content or browser-only packages
  not ok 1 - rush deploy --scenario sport succeeds  [31mERROR: File does not exist:[39m [31m/home/runner/work/blong/blong/realm/blong-gateway/.playwri…
    ---
    compare: ===
    at:
      fileName: src/artifact/deploy.test.ts
      lineNumber: 104
      columnNumber: 15
      typeName: Test
    stack: |
      Test.<anonymous> (src/artifact/deploy.test.ts:104:15)
      src/artifact/deploy.test.ts:60:1
    source: |2
                      {cwd: root, encoding: 'utf8', maxBuffer: 64 * 1024 * 1024},
  ```

