# Failed tests

_feasibleone/blong · workflow Build · build #726_

[Full run](https://github.com/feasibleone/blong/actions/runs/46163280607) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-11-28T16:23:44.983Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M8HFGGJM5PT4KFNEFPWZYD4X]
    connection: {"requests":{},"waiting":{}}
  2026-11-28T16:23:44.983Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M8HFGGJPQ0KZRWN3BCWYAFKD]
    connection: {"requests":{},"waiting":{}}
  2026-11-28T16:23:44.991Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M8HFGGJQ5WQNK0AP7DW290DZ]
  2026-11-28T16:23:44.993Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M8HFGGJZQZ7Z5WYRQCG59SNM]
  2026-11-28T16:23:44.993Z warn  registry operation "stop ports" took 11337ms [lukaot://t/8d177b73d298 p=01M8HFGGK16KFFG9VA3DVP8PGP]
    label: stop ports
    elapsedMs: 11337
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240040.892ms
  not ok 4 - kafka.test.ts # time=240040.892ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-sport

- 🟡 flaky **portal.play.ts › portal carries the sport menu** — `new`
  - trace: `traces/2543d749-6462-4f17-a39d-19185838566a-attachment.zip`
