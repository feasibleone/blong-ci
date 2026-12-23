# Failed tests

_feasibleone/blong · workflow Build · build #844_

[Full run](https://github.com/feasibleone/blong/actions/runs/51341109703) | [Allure report](index.html)

**4 failing test(s) in 4 package(s)**

## blong-agent

- 🔴 failed **byok.test.ts › agent byok lifecycle › agent byok lifecycle › theExecutionRunsAndReportsIsolation › the runtime environment CI_REPORTS_BASE names no production endpoint** — `../../core/blong-chain/executor.ts:469`

  ```
  simple
  ```


  The raw stream around it:

  ```tap
  elapsedMs: 16003
  progress: {"done":0,"total":1}
  2026-12-23T13:48:12.590Z warn  Watch flow=01MAHJH5Z3F5QWD4HJJDFREVMQ/agent byok lifecycle#0 intent=test.agent.byok operation "run agent byok lifecycle" sti…
  label: run agent byok lifecycle
  elapsedMs: 16001
  progress: {"done":1,"total":2}
  2026-12-23T13:48:13.296Z error Watch flow=01MAHJH5Z3F5QWD4HJJDFREVMQ/agent byok lifecycle#0 intent=test.agent.byok step theExecutionRunsAndReportsIsolation…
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
      2026-12-23T13:39:18.911Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T13:39:19.904Z warn  Watch event conformance.problem conformance: model meta/model/sqlAssignModel.ts: public model 'sql.assign' has no schema.pro…
      2026-12-23T13:39:19.930Z warn  Watch event conformance.problem conformance: model meta/model/sqlDocModel.ts: public model 'sql.doc' has no schema.propertie…
      2026-12-23T13:39:20.446Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      1..0 # no tests found
  not ok 8 - mysql.test.ts # time=6250.369ms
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


## blong-int-sql

- 🔴 failed **index.test.ts › blong int-sql › mysql schema lifecycle › referencedAndCascade › parent delete is refused while a child references it** — `mysql/test/test/testMysqlSchemaLifecycle.ts:91`

  ```
  simple
  ```


  The raw stream around it:

  ```tap
  at PacketParser.executeStart (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.6_@types+node@24.12.0/node_modules/mysql2/lib/pa…
  at Socket.<anonymous> (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.6_@types+node@24.12.0/node_modules/mysql2/lib/base/conn…
  at Socket.emit (node:events:514:28)
  at addChunk (node:internal/streams/readable:575:12)
  at readableAddChunkPushByteMode (node:internal/streams/readable:526:3)
  at Readable.push (node:internal/streams/readable:406:5)
  2026-12-23T13:38:27.919Z error Watch flow=01MAHHZPQDQ28E2JFF5V3Y7DQ5/mysql schema lifecycle#0 intent=test.mysql.schemaLifecycle step referencedAndCascade f…
  step: referencedAndCascade
  reason: parent delete is refused while a child references it
  # Subtest: referencedAndCascade
  not ok 1 - parent delete is refused while a child references it
    ---
    stack: |
      referencedAndCascade (mysql/test/test/testMysqlSchemaLifecycle.ts:91:21)
      executeStepFn (../../core/blong-chain/executor.ts:1005:34)
      Test.<anonymous> (../../core/blong-chain/executor.ts:1174:17)
    at:
      fileName: mysql/test/test/testMysqlSchemaLifecycle.ts
      lineNumber: 91
      columnNumber: 21
      functionName: referencedAndCascade
    type: AssertionError
    generatedMessage: false
  ```


## blong-party

- 🟡 flaky **profile.play.ts › Party user profile › shows personal details and allows editing the profile and password** — `new`
  - trace: `traces/75bb181e-bc24-412a-a6b3-a888964015d2-attachment.zip`
