# Failed tests

_feasibleone/blong · workflow Build · build #751_

[Full run](https://github.com/feasibleone/blong/actions/runs/47654306530) | [Allure report](index.html)

**4 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-06T13:46:05.335Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M95SNJMPWJXJWSG1HG757514]
    connection: {"requests":{},"waiting":{}}
  2026-12-06T13:46:05.336Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M95SNJMQ099J842VPHVESA4C]
    connection: {"requests":{},"waiting":{}}
  2026-12-06T13:46:05.738Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M95SNJMR5P3TDTSEM6HNFFED]
  2026-12-06T13:46:05.739Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M95SNK1AEEPYMK3RCSP9YDN1]
  2026-12-06T13:46:05.739Z warn  registry operation "stop ports" took 9468ms [lukaot://t/8d177b73d298 p=01M95SNK1BBJ062QZNT9MRADXS]
    label: stop ports
    elapsedMs: 9468
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240056.73ms
  not ok 4 - kafka.test.ts # time=240056.73ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-sport

- 🟡 flaky **reference.play.ts › Reference › cleanup sport discipline** — `new`
  - trace: `traces/58e27762-d66d-44a5-a7dd-e246047606e2-attachment.zip`
- 🟡 flaky **reference.play.ts › Reference › edit sport discipline** — `new`
  - trace: `traces/5e587496-f91f-447c-b572-fdb872851ceb-attachment.zip`
- 🟡 flaky **olympic.play.ts › Olympic › edit sport qualification** — `new`
  - trace: `traces/e8fe1c77-de68-4969-9b11-b8aba767a64b-attachment.zip`
