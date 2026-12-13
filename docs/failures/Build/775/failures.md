# Failed tests

_feasibleone/blong · workflow Build · build #775_

[Full run](https://github.com/feasibleone/blong/actions/runs/49164192221) | [Allure report](index.html)

**3 failing test(s) in 2 package(s)**

## blong-dev

- 🔴 failed **src/publish/publishGuard.test.ts › no publishing package hides a declared entry point from its tarball › @feasibleone/blong publishes every entry point it declares and has** — `src/publish/publishGuard.test.ts:33`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,3 @@
  -Array []
  +Array [
  +  "chat.ts",
  +]
  ```


  The raw stream around it:

  ```tap
  1..5
  # time=42.928ms
  ok 50 - src/publish/packedTarball.test.ts # time=42.928ms
  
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
      +  "chat.ts",
      +]
    at:
      fileName: src/publish/publishGuard.test.ts
      lineNumber: 33
  ```


## blong-sport

- 🟡 flaky **records.play.ts › Documents and awards › create sport document** — `new`
  - trace: `traces/61ac60c9-0dd1-46ee-857b-03a453501ac6-attachment.zip`
- 🟡 flaky **deletion.play.ts › Deletion modes › deactivate: the record is hidden, not removed** — `new`
  - trace: `traces/838c32fb-cff1-4450-acee-075d0b6a1771-attachment.zip`
