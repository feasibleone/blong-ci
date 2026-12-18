# Failed tests

_feasibleone/blong · workflow Build · build #798_

[Full run](https://github.com/feasibleone/blong/actions/runs/50338565889) | [Allure report](index.html)

**4 failing test(s) in 3 package(s)**

## blong-dev

- 🔴 failed **src/repo/runtimeImportGuard.test.ts › no realm, suite or demo source imports the runtime › the runtime is a binary, not a dependency — reach a helper through the package a realm may import (`@feasibleone/blong/…`), and keep the reasoning in memory** — `src/repo/runtimeImportGuard.test.ts:99`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,3 @@
  -Array []
  +Array [
  +  "realm/blong-analytics/index.ts:1",
  +]
  ```


  The raw stream around it:

  ```tap
  1..1
  ok 2 - the guard reports a package’s source ignored by the root file, not by its own # time=19.142ms
  
  1..2
  # time=93.666ms
  ok 60 - src/repo/ignoredSourceGuard.test.ts # time=93.666ms
  
  # Subtest: src/repo/runtimeImportGuard.test.ts
  # Subtest: no realm, suite or demo source imports the runtime
  ok 1 - the repository root is above the working directory
  not ok 2 - the runtime is a binary, not a dependency — reach a helper through the package a realm may import (`@feasibleone/blong/…`), and keep the rea…
    ---
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,3 @@
      -Array []
      +Array [
      +  "realm/blong-analytics/index.ts:1",
      +]
    at:
      fileName: src/repo/runtimeImportGuard.test.ts
      lineNumber: 99
  ```


## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-18T16:52:33.136Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MA513M7DBNR197KHB5C6QSDX]
    connection: {"requests":{},"waiting":{}}
  2026-12-18T16:52:33.138Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MA513M7GF3Y62ME2DDP678KF]
    connection: {"requests":{},"waiting":{}}
  2026-12-18T16:52:33.142Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA513M7J70CW85QH8P9G03FN]
  2026-12-18T16:52:33.142Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA513M7P005YDBXA46RPNVPQ]
  2026-12-18T16:52:33.142Z warn  registry operation "stop ports" took 9055ms [lukaot://t/8d177b73d298 p=01MA513M7P005YDBXA46RPNVPR]
    label: stop ports
    elapsedMs: 9055
    progress: {"done":7,"total":7}
  not ok 2 - timeout!
    ---
    signal: null
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240013.311ms
  not ok 4 - kafka.test.ts # time=240013.311ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-ticket

- 🔴 failed **ticket.play.ts › Ticket › create ticket ticket** — `new`
  - trace: `traces/0b5d1958-89af-425a-a05c-0ef32b99dfca-attachment.zip`
- 🔴 failed **ticket.play.ts › Ticket › edit ticket ticket** — `intermittent`
  - trace: `traces/44fd086e-9f8e-4ac4-9bfe-9a949d01fc2f-attachment.zip`
