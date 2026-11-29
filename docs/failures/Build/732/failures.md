# Failed tests

_feasibleone/blong · workflow Build · build #732_

[Full run](https://github.com/feasibleone/blong/actions/runs/46312414918) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-11-29T21:53:36.220Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M8MMS6YTMGC9WWFX3QDVPSGX]
    connection: {"requests":{},"waiting":{}}
  2026-11-29T21:53:36.221Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M8MMS6YWX3HE1ADNPN8DJP41]
    connection: {"requests":{},"waiting":{}}
  2026-11-29T21:53:36.229Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M8MMS6YXMVMP2HBY0WCSVPQE]
  2026-11-29T21:53:36.230Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M8MMS6Z5RR4KV1N819TW3X46]
  2026-11-29T21:53:36.230Z warn  registry operation "stop ports" took 9663ms [lukaot://t/8d177b73d298 p=01M8MMS6Z6ZTX9G2M7P81A4AF7]
    label: stop ports
    elapsedMs: 9663
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240035.402ms
  not ok 4 - kafka.test.ts # time=240035.402ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-sport

- 🟡 flaky **bgModels.play.ts › bg create affiliation +5 (empty form)** — `new`
  - trace: `traces/cc88700c-b311-4219-938e-a7ee18152f30-attachment.zip`
