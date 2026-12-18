# Failed tests

_feasibleone/blong · workflow Build · build #796_

[Full run](https://github.com/feasibleone/blong/actions/runs/50327580387) | [Allure report](index.html)

**11 failing test(s) in 4 package(s)**

## blong-access

- 🔴 failed **capability.play.ts › Access Capability › create access capability** — `new`
  - trace: `traces/323febf6-d0fa-4d43-a68c-ce3428cc9947-attachment.zip`
- 🔴 failed **role.play.ts › Access Role › create access role** — `new`
  - trace: `traces/a1d0df2f-1a5d-4794-8f8f-86238c7e49ac-attachment.zip`
- 🔴 failed **user.play.ts › Access User › create access user** — `new`
  - trace: `traces/7507ac4b-8160-43ca-9d79-d47a980a5e1d-attachment.zip`
- 🔴 failed **capability.play.ts › Access Capability › edit access capability** — `new`
  - trace: `traces/e6dbb8c1-35ec-4374-8451-e045db52b1e2-attachment.zip`
- 🔴 failed **matrix.play.ts › Access Role · Record Access matrix › edit access role** — `new`
  - trace: `traces/7908c4d9-26fe-4910-8959-3758d86bccea-attachment.zip`
- 🔴 failed **role.play.ts › Access Role › edit access role** — `new`
  - trace: `traces/ca5a93c4-b2d7-4301-8eba-3cc7f5099ad0-attachment.zip`
- 🔴 failed **user.play.ts › Access User › edit access user** — `new`
  - trace: `traces/6ba6c5c6-7690-49b7-8510-6569e2015614-attachment.zip`

## blong-int-adapter

- 🔴 failed **kafka.test.ts › blong int-adapter › kafka telemetry burst latency › burstsOfTraffic › Broker: Not leader for partition** — `../../core/blong-gogo/src/adapter/impl/kafka/topics.ts:58`

  The raw stream around it:

  ```tap
  2026-12-18T15:58:33.864Z error kafka.telemetry(kafka) error telemetry.topic.offsets flow=01MA4Y07PB13Q0H794KCKZM958/kafka telemetry burst latency#0 leg=tel…
  error  Error: Broker: Not leader for partition
  Error: Broker: Not leader for partition
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/adapter/impl/kafka/topics.ts:58:41)
  at /home/runner/work/blong/blong/common/temp/node_modules/.pnpm/node-rdkafka@3.6.1/node_modules/node-rdkafka/lib/client.js:419:9
  2026-12-18T15:58:33.876Z error Watch flow=01MA4Y07PB13Q0H794KCKZM958/kafka telemetry burst latency#0 intent=test.kafka.perf step burstsOfTraffic failed: Br…
  step: burstsOfTraffic
  reason: Broker: Not leader for partition
  # Subtest: burstsOfTraffic
  not ok 1 - Broker: Not leader for partition
    ---
    stack: |
      <anonymous> (../../core/blong-gogo/src/adapter/impl/kafka/topics.ts:58:41)
      ../../common/temp/node_modules/.pnpm/node-rdkafka@3.6.1/node_modules/node-rdkafka/lib/client.js:419:9
    at:
      fileName: ../../core/blong-gogo/src/adapter/impl/kafka/topics.ts
      lineNumber: 58
      columnNumber: 41
      functionName: <anonymous>
    method:
      - telemetry.topic.offsets
      - telemetry.topic.offsets
  ```


## blong-kopi

- 🔴 failed **$subject.play.ts › $Object › create $subject $object** — `new`
  - trace: `traces/be5f409b-aa82-43b8-9ffb-fe2873c4b8a6-attachment.zip`
- 🔴 failed **$subject.play.ts › $Object › edit $subject $object** — `new`
  - trace: `traces/f15f227b-ed5c-4736-a4e8-abfaa11949e4-attachment.zip`

## blong-kukum

- 🔴 failed **e2e.test.ts › the Playwright leg drives the model page against committed baselines › the Playwright suite exits 0** — `e2e.test.ts:285`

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
  # [browser] error: Failed to load resource: the server responded with a status of 400 (Bad Request) (http://localhost:5291/rpc/e2e/widget/add:0)
  # [browser] error: [blong] e2e.widget.add failed {params: Array(2), error: gateway.validationFailed: The request does not match the schema: params.line…
  #     at …} (http://localhost:5291/s/@fs/home/runner/work/blong/blong/core/blong-browser/src/context/BlongContext.tsx:101)
  # [browser] error: [blong] error dialog gateway.validationFailed The request does not match the schema: params.line: must be array {type: gateway.valid…
  # (node:30605) Warning: The 'NO_COLOR' env is ignored due to the 'FORCE_COLOR' env being set.
  # (Use `node --trace-warnings ...` to show where the warning was created)
  # (node:30844) Warning: The 'NO_COLOR' env is ignored due to the 'FORCE_COLOR' env being set.
  # (Use `node --trace-warnings ...` to show where the warning was created)
  # (node:31048) Warning: The 'NO_COLOR' env is ignored due to the 'FORCE_COLOR' env being set.
  # (Use `node --trace-warnings ...` to show where the warning was created)
  not ok 2 - the Playwright suite exits 0
    ---
    compare: ===
    at:
      fileName: e2e.test.ts
      lineNumber: 285
      columnNumber: 11
      typeName: Test
    stack: |
      Test.<anonymous> (e2e.test.ts:285:11)
    source: >2
                  t.comment(`Playwright exited ${status}. Last lines of its output:\n${tail}`);
              }
  ```

