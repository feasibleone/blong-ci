# Failed tests

_feasibleone/blong · workflow Build · build #828_

[Full run](https://github.com/feasibleone/blong/actions/runs/50882641058) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-21T20:04:55.325Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MAD3A0WTAHKR1201RFJAT36S]
    connection: {"requests":{},"waiting":{}}
  2026-12-21T20:04:55.329Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MAD3A0WXQDCJATEC893CN1KQ]
    connection: {"requests":{},"waiting":{}}
  2026-12-21T20:04:55.338Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MAD3A0X1SDPDC4AM6605G3EQ]
  2026-12-21T20:04:55.338Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MAD3A0XAF0F4N15BCNSVXWBC]
  2026-12-21T20:04:55.338Z warn  registry operation "stop ports" took 9306ms [lukaot://t/8d177b73d298 p=01MAD3A0XAF0F4N15BCNSVXWBD]
    label: stop ports
    elapsedMs: 9306
    progress: {"done":7,"total":7}
  not ok 2 - timeout!
    ---
    signal: null
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240036.752ms
  not ok 4 - kafka.test.ts # time=240036.752ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-sport

- 🟡 flaky **portal.play.ts › portal carries the sport menu** — `new`
  - trace: `traces/a62646c5-5646-43db-8b16-f65022040906-attachment.zip`
