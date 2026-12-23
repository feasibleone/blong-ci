# Failed tests

_feasibleone/blong · workflow Build · build #838_

[Full run](https://github.com/feasibleone/blong/actions/runs/51261593130) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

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
  2026-12-23T06:24:33.572Z error Watch flow=01MAGS56HA5VK9NWVYBH8SZTY8/mysql schema lifecycle#0 intent=test.mysql.schemaLifecycle step referencedAndCascade f…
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


## blong-sport

- 🟡 flaky **bgModels.play.ts › open sport.discipline.browse +5** — `new`
  - trace: `traces/93f8e860-cf8c-409f-b665-914fd6bc7ea4-attachment.zip`
