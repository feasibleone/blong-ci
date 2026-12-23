# Failed tests

_feasibleone/blong · workflow Build · build #845_

[Full run](https://github.com/feasibleone/blong/actions/runs/51342739243) | [Allure report](index.html)

**5 failing test(s) in 3 package(s)**

## blong-agent

- 🔴 failed **byok.test.ts › agent byok lifecycle › agent byok lifecycle › theExecutionRunsAndReportsIsolation › the runtime environment CI_REPORTS_BASE names no production endpoint** — `../../core/blong-chain/executor.ts:469`

  ```
  simple
  ```


  The raw stream around it:

  ```tap
  # Subtest: theDraftIsCreatedApprovedAndCommitted
  1..0
  ok 1 - theDraftIsCreatedApprovedAndCommitted # time=6561.216ms
  
  2026-12-23T13:49:48.167Z info  agent.agentDispatch(dispatch) session 301eaac3-6f51-4d36-8676-554476692008 runs native: opened as native [lukaot://t/7ceb809…
  decision  agentEngineMode -> native (of native, step)
  2026-12-23T13:49:53.764Z error Watch flow=01MAHJMCKQJ9FHN7NBE4P0WVBC/agent byok lifecycle#0 intent=test.agent.byok step theExecutionRunsAndReportsIsolation…
  step: theExecutionRunsAndReportsIsolation
  reason: the runtime environment CI_REPORTS_BASE names no production endpoint
  # Subtest: theExecutionRunsAndReportsIsolation
  not ok 1 - the runtime environment CI_REPORTS_BASE names no production endpoint
    ---
    stack: |
      call (../../core/blong-chain/executor.ts:469:28)
      Proxy.<anonymous> (../../core/blong-chain/executor.ts:498:44)
      theExecutionRunsAndReportsIsolation (server/test/test/testAgentByok.ts:618:32)
      executeStepFn (../../core/blong-chain/executor.ts:1005:34)
      Test.<anonymous> (../../core/blong-chain/executor.ts:1174:17)
    at:
      fileName: ../../core/blong-chain/executor.ts
      lineNumber: 469
      columnNumber: 28
      functionName: call
  ```


## blong-int-adapter

- 🔴 failed **mysql.test.ts › mysql.test.ts** — `mysql.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: mysql.test.ts
      2026-12-23T13:43:28.054Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T13:43:28.813Z warn  Watch event conformance.problem conformance: model meta/model/sqlAssignModel.ts: public model 'sql.assign' has no schema.pro…
      2026-12-23T13:43:28.828Z warn  Watch event conformance.problem conformance: model meta/model/sqlDocModel.ts: public model 'sql.doc' has no schema.propertie…
      2026-12-23T13:43:29.113Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      1..0 # no tests found
  not ok 8 - mysql.test.ts # time=3877.257ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-int-adapter
    externalID: mysql.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-int-adapter/mysql.test.ts
    jobId: 0
  ```


## blong-sport

- 🟡 flaky **records.play.ts › Documents and awards › browse sport document** — `new`
  - trace: `traces/35858aed-212b-46de-a96b-307f36fcdeea-attachment.zip`
- 🟡 flaky **olympic.play.ts › Olympic › edit sport cycle** — `new`
  - trace: `traces/124365b0-ebdf-4298-99c4-a92b2392b80c-attachment.zip`
- 🟡 flaky **portal.play.ts › portal carries the sport menu** — `intermittent`
  - trace: `traces/add34ada-d5f0-40eb-9302-1d8d91dd870c-attachment.zip`
