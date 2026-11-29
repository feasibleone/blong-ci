# Failed tests

_feasibleone/blong · workflow Build · build #731_

[Full run](https://github.com/feasibleone/blong/actions/runs/46300626846) | [Allure report](index.html)

**3 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › blong int-adapter › kafka telemetry burst latency › burstsOfTraffic › Broker: Not leader for partition** — `../../core/blong-gogo/src/adapter/impl/kafka/topics.ts:58`

  The raw stream around it:

  ```tap
  2026-11-29T19:44:28.536Z error kafka.telemetry(kafka) error telemetry.topic.offsets flow=01M8MDC7SAFBEG39NDN6G2762C/kafka telemetry burst latency#0 leg=tel…
  error  Error: Broker: Not leader for partition
  Error: Broker: Not leader for partition
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/adapter/impl/kafka/topics.ts:58:41)
  at /home/runner/work/blong/blong/common/temp/node_modules/.pnpm/node-rdkafka@3.6.1/node_modules/node-rdkafka/lib/client.js:419:9
  2026-11-29T19:44:28.540Z error Watch flow=01M8MDC7SAFBEG39NDN6G2762C/kafka telemetry burst latency#0 intent=test.kafka.perf step burstsOfTraffic failed: Br…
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


## blong-sport

- 🟡 flaky **olympic.play.ts › Olympic › cleanup sport cycle** — `new`
  - trace: `traces/0954c25b-9fee-4ea8-837f-7180db750d1d-attachment.zip`
- 🟡 flaky **reference.play.ts › Reference › cleanup sport sport** — `new`
  - trace: `traces/642ec831-1e49-4fc5-9a89-9a027b42b103-attachment.zip`
