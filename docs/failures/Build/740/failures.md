# Failed tests

_feasibleone/blong · workflow Build · build #740_

[Full run](https://github.com/feasibleone/blong/actions/runs/47206215614) | [Allure report](index.html)

**3 failing test(s) in 2 package(s)**

## blong-agent

- 🔴 failed **test/lukaot.reach.test.ts › test/lukaot.reach.test.ts** — `test/lukaot.reach.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-agent/test/lukaot.reach.test.ts
    jobId: 0
    exitCode: 1
    signal: null
    ...
  
  not ok 12 - timeout!
    ---
    expired: index.test.ts
    ...
  
  # ERROR: incomplete statements coverage (49.36%)
  # ERROR: incomplete branches coverage (87.15%)
  # ERROR: incomplete functions coverage (34.46%)
  # ERROR: incomplete lines coverage (49.36%)
  # { total: 217, pass: 214, fail: 3 }
  # time=123924.326ms
  ```

- 🔴 failed **index.test.ts › timeout!** — `index.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
    writeDropped: 1389
  2026-12-03T21:52:06.535Z info  gateway.meter(redis) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M8YY9BC7B5HFQKMRR7SB47FR]
    writeDropped: 1389
  2026-12-03T21:52:06.536Z info  gateway.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M8YY9BC7B5HFQKMRR7SB47FS]
    writeDropped: 1389
  2026-12-03T21:52:06.536Z info  testRealm.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M8YY9BC883MCMFCPRZSA2TEH]
    writeDropped: 1389
  2026-12-03T21:52:06.537Z info  ticket.githubWebhook(githubWebhook) event adapter.disconnected [lukaot://t/138199503b3d]
    connection: {"requests":{},"waiting":{}}
    writeDropped: 1389
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=120033.593ms
  not ok 1 - index.test.ts # time=120033.593ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/realm/blong-agent
  ```


## blong-dev

- 🔴 failed **src/repo/runtimeImportGuard.test.ts › no realm, suite or demo source imports the runtime › the runtime is a binary, not a dependency — reach a helper through the package a realm may import (`@feasibleone/blong/…`), and keep the reasoning in memory** — `src/repo/runtimeImportGuard.test.ts:99`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,3 @@
  -Array []
  +Array [
  +  "realm/blong-agent/probe.ts:1",
  +]
  ```


  The raw stream around it:

  ```tap
  1..1
  ok 2 - the guard reports a package’s source ignored by the root file, not by its own # time=22.54ms
  
  1..2
  # time=94.959ms
  ok 51 - src/repo/ignoredSourceGuard.test.ts # time=94.959ms
  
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
      +  "realm/blong-agent/probe.ts:1",
      +]
    at:
      fileName: src/repo/runtimeImportGuard.test.ts
      lineNumber: 99
  ```

