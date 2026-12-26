# Failed tests

_feasibleone/blong · workflow Build · build #861_

[Full run](https://github.com/feasibleone/blong/actions/runs/51920131455) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › blong int-adapter › kafka telemetry burst latency › burstsOfTraffic › Broker: Not leader for partition** — `../../core/blong-gogo/src/adapter/impl/kafka/topics.ts:58`

  The raw stream around it:

  ```tap
  2026-12-26T08:31:26.888Z error kafka.telemetry(kafka) error telemetry.topic.offsets flow=01MARQK9K9PN2NR379CRY46T6F/kafka telemetry burst latency#0 leg=tel…
  error  Error: Broker: Not leader for partition
  Error: Broker: Not leader for partition
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/adapter/impl/kafka/topics.ts:58:41)
  at /home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@feasibleone+node-rdkafka@3.8.0/node_modules/@feasibleone/node-rdkafka/lib/client.js:42…
  2026-12-26T08:31:26.898Z error Watch flow=01MARQK9K9PN2NR379CRY46T6F/kafka telemetry burst latency#0 intent=test.kafka.perf step burstsOfTraffic failed: Br…
  step: burstsOfTraffic
  reason: Broker: Not leader for partition
  # Subtest: burstsOfTraffic
  not ok 1 - Broker: Not leader for partition
    ---
    stack: |
      <anonymous> (../../core/blong-gogo/src/adapter/impl/kafka/topics.ts:58:41)
      ../../common/temp/node_modules/.pnpm/@feasibleone+node-rdkafka@3.8.0/node_modules/@feasibleone/node-rdkafka/lib/client.js:423:9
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

- 🟡 flaky **bgModels.play.ts › bg create result +3 (empty form)** — `new`
  - trace: `traces/c2ed1abd-8e7f-4859-9fa4-623793ea394f-attachment.zip`
