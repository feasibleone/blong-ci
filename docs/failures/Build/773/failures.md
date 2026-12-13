# Failed tests

_feasibleone/blong · workflow Build · build #773_

[Full run](https://github.com/feasibleone/blong/actions/runs/49130488487) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-13T16:21:08.329Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9R3AGK5GKPDMPYZH3NFM4H2]
    connection: {"requests":{},"waiting":{}}
  2026-12-13T16:21:08.330Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9R3AGK93V1PXE0JSQM8XR31]
    connection: {"requests":{},"waiting":{}}
  2026-12-13T16:21:08.336Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9R3AGKA2YQN0NG6RAQS6PY8]
  2026-12-13T16:21:08.337Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9R3AGKG51MZV1F0NJ92QXFT]
  2026-12-13T16:21:08.338Z warn  registry operation "stop ports" took 8954ms [lukaot://t/8d177b73d298 p=01M9R3AGKH9F6VGY8H5HTQF3AQ]
    label: stop ports
    elapsedMs: 8954
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240031.92ms
  not ok 4 - kafka.test.ts # time=240031.92ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```

