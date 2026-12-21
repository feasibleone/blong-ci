# Failed tests

_feasibleone/blong · workflow Build · build #826_

[Full run](https://github.com/feasibleone/blong/actions/runs/50841737647) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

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
  ok 2 - the guard reports a package’s source ignored by the root file, not by its own # time=50.356ms
  
  1..2
  # time=268.939ms
  ok 66 - src/repo/ignoredSourceGuard.test.ts # time=268.939ms
  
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


## blong-access

- 🟡 flaky **profile.play.ts › Access user profile › opens the profile from the account menu, edits details and changes the password** — `new`
  - trace: `traces/bcc1ddd3-21b7-4605-8a8c-47a30a561bb4-attachment.zip`
