# Failed tests

_feasibleone/blong · workflow Build · build #784_

[Full run](https://github.com/feasibleone/blong/actions/runs/49846739577) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-dev

- 🔴 failed **src/publish/publishGuard.test.ts › no publishing package hides a declared entry point from its tarball › @feasibleone/blong publishes every entry point it declares and has** — `src/publish/publishGuard.test.ts:33`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,3 @@
  -Array []
  +Array [
  +  "schedule.ts",
  +]
  ```


  The raw stream around it:

  ```tap
  1..5
  # time=71.605ms
  ok 51 - src/publish/packedTarball.test.ts # time=71.605ms
  
  # Subtest: src/publish/publishGuard.test.ts
  # Subtest: no publishing package hides a declared entry point from its tarball
  ok 1 - the repository root is above the working directory
  ok 2 - at least one package declares ci-publish, else this check proves nothing
  ok 3 - @feasibleone/blong could be packed
  not ok 4 - @feasibleone/blong publishes every entry point it declares and has
    ---
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,3 @@
      -Array []
      +Array [
      +  "schedule.ts",
      +]
    at:
      fileName: src/publish/publishGuard.test.ts
      lineNumber: 33
  ```

