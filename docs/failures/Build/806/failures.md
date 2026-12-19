# Failed tests

_feasibleone/blong · workflow Build · build #806_

[Full run](https://github.com/feasibleone/blong/actions/runs/50413876655) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-agent

- 🔴 failed **index.test.ts › timeout!** — `index.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
    writeDropped: 3716
  2026-12-19T00:27:13.888Z info  gateway.meter(redis) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA5V45K02DNGZYQX8A6ES5AR]
    writeDropped: 3716
  2026-12-19T00:27:13.888Z info  gateway.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA5V45K02DNGZYQX8A6ES5AS]
    writeDropped: 3716
  2026-12-19T00:27:13.888Z info  testRealm.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA5V45K02DNGZYQX8A6ES5AT]
    writeDropped: 3716
  2026-12-19T00:27:13.890Z info  ticket.githubWebhook(githubWebhook) event adapter.disconnected [lukaot://t/138199503b3d]
    connection: {"requests":{},"waiting":{}}
    writeDropped: 3716
  not ok 3 - timeout!
    ---
    signal: null
    expired: TAP
    test: TAP
    ...
  
  1..3
  # time=180019.119ms
  not ok 1 - index.test.ts # time=180019.119ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/realm/blong-agent
  ```


## blong-int-adapter

- 🔴 failed **kafka.test.ts › blong int-adapter › kafka telemetry burst latency › burstsOfTraffic › Broker: Not leader for partition** — `../../core/blong-gogo/src/adapter/impl/kafka/topics.ts:58`

  The raw stream around it:

  ```tap
  2026-12-19T00:19:44.941Z error kafka.telemetry(kafka) error telemetry.topic.offsets flow=01MA5TNY06JR3Q2ZD61SX0VHRZ/kafka telemetry burst latency#0 leg=tel…
  error  Error: Broker: Not leader for partition
  Error: Broker: Not leader for partition
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/adapter/impl/kafka/topics.ts:58:41)
  at /home/runner/work/blong/blong/common/temp/node_modules/.pnpm/node-rdkafka@3.6.1/node_modules/node-rdkafka/lib/client.js:419:9
  2026-12-19T00:19:44.945Z error Watch flow=01MA5TNY06JR3Q2ZD61SX0VHRZ/kafka telemetry burst latency#0 intent=test.kafka.perf step burstsOfTraffic failed: Br…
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

