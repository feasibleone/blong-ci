# Failed tests

_feasibleone/blong · workflow Build · build #748_

[Full run](https://github.com/feasibleone/blong/actions/runs/47563114570) | [Allure report](index.html)

**3 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-05T20:27:25.551Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M93Y7QFD2C6Z3DEXZVVVD6C5]
    connection: {"requests":{},"waiting":{}}
  2026-12-05T20:27:25.554Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M93Y7QFFCJZ0C7W3DGMERDZ9]
    connection: {"requests":{},"waiting":{}}
  2026-12-05T20:27:26.545Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M93Y7QFJAW5DS5MZGVYGH0PB]
  2026-12-05T20:27:26.545Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M93Y7REHNJSGSCHHAZJXCH0V]
  2026-12-05T20:27:26.546Z warn  registry operation "stop ports" took 11379ms [lukaot://t/8d177b73d298 p=01M93Y7REHNJSGSCHHAZJXCH0W]
    label: stop ports
    elapsedMs: 11379
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240043.488ms
  not ok 4 - kafka.test.ts # time=240043.488ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-sport

- 🟡 flaky **reference.play.ts › Reference › cleanup sport discipline** — `new`
  - trace: `traces/c62e1376-4c6c-4834-b76b-52118614ddef-attachment.zip`
- 🟡 flaky **reference.play.ts › Reference › edit sport discipline** — `new`
  - trace: `traces/ea8e3720-feb8-4426-bdd6-44d6692e080a-attachment.zip`
