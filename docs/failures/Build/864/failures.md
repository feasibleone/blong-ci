# Failed tests

_feasibleone/blong · workflow Build · build #864_

[Full run](https://github.com/feasibleone/blong/actions/runs/51935725436) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › blong int-adapter › kafka telemetry burst latency › burstsOfTraffic › Broker: Not leader for partition** — `../../core/blong-gogo/src/adapter/impl/kafka/topics.ts:58`

  The raw stream around it:

  ```tap
  2026-12-26T11:00:18.924Z error kafka.telemetry(kafka) error telemetry.topic.offsets flow=01MAS03W6G6KGSXVHQ2JA003TG/kafka telemetry burst latency#0 leg=tel…
  error  Error: Broker: Not leader for partition
  Error: Broker: Not leader for partition
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/adapter/impl/kafka/topics.ts:58:41)
  at /home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@feasibleone+node-rdkafka@3.8.0/node_modules/@feasibleone/node-rdkafka/lib/client.js:42…
  2026-12-26T11:00:18.929Z error Watch flow=01MAS03W6G6KGSXVHQ2JA003TG/kafka telemetry burst latency#0 intent=test.kafka.perf step burstsOfTraffic failed: Br…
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

