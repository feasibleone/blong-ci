# Failed tests

_feasibleone/blong · workflow Build · build #746_

[Full run](https://github.com/feasibleone/blong/actions/runs/47391547727) | [Allure report](index.html)

**3 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-04T18:19:14.302Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M914G9FSNEZ0Y9ZWDHKF6WY7]
    connection: {"requests":{},"waiting":{}}
  2026-12-04T18:19:14.302Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M914G9FY6HDVMD1JM1YX9KDT]
    connection: {"requests":{},"waiting":{}}
  2026-12-04T18:19:14.890Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M914G9FY6HDVMD1JM1YX9KDV]
  2026-12-04T18:19:14.891Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M914GA2AT0V9174F6X6SJXCK]
  2026-12-04T18:19:14.891Z warn  registry operation "stop ports" took 9520ms [lukaot://t/8d177b73d298 p=01M914GA2BXWY7WDGKEZVAWGHN]
    label: stop ports
    elapsedMs: 9520
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240024.071ms
  not ok 4 - kafka.test.ts # time=240024.071ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-sport

- 🟡 flaky **documentFile.play.ts › Sport document file › attaches a PDF, serves it back, and removes it** — `new`
  - trace: `traces/cd26b221-a388-4b68-bb89-d2ecf811a830-attachment.zip`
- 🟡 flaky **portal.play.ts › portal carries the sport menu** — `new`
  - trace: `traces/2d94d6f0-73ba-4967-be09-b2b8e34c6235-attachment.zip`
