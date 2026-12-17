# Failed tests

_feasibleone/blong · workflow Build · build #793_

[Full run](https://github.com/feasibleone/blong/actions/runs/50127269234) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › blong int-adapter › kafka telemetry burst latency › burstsOfTraffic › Broker: Not leader for partition** — `../../core/blong-gogo/src/adapter/impl/kafka/topics.ts:58`

  The raw stream around it:

  ```tap
  2026-12-17T18:58:29.825Z error kafka.telemetry(kafka) error telemetry.topic.offsets flow=01MA2NWZF0X0SF40ZV0XJJNMM6/kafka telemetry burst latency#0 leg=tel…
  error  Error: Broker: Not leader for partition
  Error: Broker: Not leader for partition
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/adapter/impl/kafka/topics.ts:58:41)
  at /home/runner/work/blong/blong/common/temp/node_modules/.pnpm/node-rdkafka@3.6.1/node_modules/node-rdkafka/lib/client.js:419:9
  2026-12-17T18:58:29.837Z error Watch flow=01MA2NWZF0X0SF40ZV0XJJNMM6/kafka telemetry burst latency#0 intent=test.kafka.perf step burstsOfTraffic failed: Br…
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

