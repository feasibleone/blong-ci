# Failed tests

_feasibleone/blong · workflow Build · build #752_

[Full run](https://github.com/feasibleone/blong/actions/runs/48089355961) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-08T15:34:46.415Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9B4P0WAFFHG1H0N274H3K0H]
    connection: {"requests":{},"waiting":{}}
  2026-12-08T15:34:46.415Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9B4P0WE4RDQJVTD1NFJ8F6G]
    connection: {"requests":{},"waiting":{}}
  2026-12-08T15:34:47.070Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9B4P0WFTNHXF4HQMNR90ESN]
  2026-12-08T15:34:47.070Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9B4P1GXJC4KWZ9P4TG9EWRS]
  2026-12-08T15:34:47.070Z warn  registry operation "stop ports" took 10250ms [lukaot://t/8d177b73d298 p=01M9B4P1GYEX88VXGCRAQ01CDY]
    label: stop ports
    elapsedMs: 10250
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240019.813ms
  not ok 4 - kafka.test.ts # time=240019.813ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-sport

- 🟡 flaky **records.play.ts › Documents and awards › browse sport document** — `new`
  - trace: `traces/73e4dfb0-2357-40fb-8ab5-98fd0b054bdc-attachment.zip`
