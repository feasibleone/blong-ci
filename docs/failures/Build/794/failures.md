# Failed tests

_feasibleone/blong · workflow Build · build #794_

[Full run](https://github.com/feasibleone/blong/actions/runs/50165798805) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-17T22:12:02.339Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MA30ZX518NVA8EDHK3MKN9C2]
    connection: {"requests":{},"waiting":{}}
  2026-12-17T22:12:02.340Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MA30ZX53MB4072EB2QT9X7G8]
    connection: {"requests":{},"waiting":{}}
  2026-12-17T22:12:02.982Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA30ZX54XA3GJ4WPBE917QB9]
  2026-12-17T22:12:02.982Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA30ZXS6SXK6GE5KQJSZH2AA]
  2026-12-17T22:12:02.983Z warn  registry operation "stop ports" took 8915ms [lukaot://t/8d177b73d298 p=01MA30ZXS6SXK6GE5KQJSZH2AB]
    label: stop ports
    elapsedMs: 8915
    progress: {"done":7,"total":7}
  not ok 2 - timeout!
    ---
    signal: null
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240018.469ms
  not ok 4 - kafka.test.ts # time=240018.469ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-sport

- 🟡 flaky **bgModels.play.ts › bg create result +3 (empty form)** — `new`
  - trace: `traces/9d493a61-330f-4c91-a77b-9376bb0aac8a-attachment.zip`
