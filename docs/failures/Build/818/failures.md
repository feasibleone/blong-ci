# Failed tests

_feasibleone/blong · workflow Build · build #818_

[Full run](https://github.com/feasibleone/blong/actions/runs/50631083455) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › blong int-adapter › kafka telemetry burst latency › burstsOfTraffic › Broker: Not leader for partition** — `../../core/blong-gogo/src/adapter/impl/kafka/topics.ts:58`

  The raw stream around it:

  ```tap
  2026-12-20T13:49:41.210Z error kafka.telemetry(kafka) error telemetry.topic.offsets flow=01MA9VDP0H80466MTZ52081Q2N/kafka telemetry burst latency#0 leg=tel…
  error  Error: Broker: Not leader for partition
  Error: Broker: Not leader for partition
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/adapter/impl/kafka/topics.ts:58:41)
  at /home/runner/work/blong/blong/common/temp/node_modules/.pnpm/node-rdkafka@3.6.1/node_modules/node-rdkafka/lib/client.js:419:9
  2026-12-20T13:49:41.215Z error Watch flow=01MA9VDP0H80466MTZ52081Q2N/kafka telemetry burst latency#0 intent=test.kafka.perf step burstsOfTraffic failed: Br…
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

- 🟡 flaky **records.play.ts › Documents and awards › cleanup sport document** — `new`
  - trace: `traces/53556304-adcf-4691-9ff7-e86b7f7d14c9-attachment.zip`
