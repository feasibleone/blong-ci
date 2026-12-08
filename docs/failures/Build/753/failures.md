# Failed tests

_feasibleone/blong · workflow Build · build #753_

[Full run](https://github.com/feasibleone/blong/actions/runs/48149508020) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-08T20:26:45.283Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9BNCN52GDR0CXY7BA0VVM6P]
    connection: {"requests":{},"waiting":{}}
  2026-12-08T20:26:45.284Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9BNCN53CKB26K58F1R787KJ]
    connection: {"requests":{},"waiting":{}}
  2026-12-08T20:26:46.026Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9BNCN54X0F54ADD89Z57WAA]
  2026-12-08T20:26:46.026Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9BNCNWAG85A6CAFFEXQFFGY]
  2026-12-08T20:26:46.026Z warn  registry operation "stop ports" took 9677ms [lukaot://t/8d177b73d298 p=01M9BNCNWAG85A6CAFFEXQFFGZ]
    label: stop ports
    elapsedMs: 9677
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240032.231ms
  not ok 4 - kafka.test.ts # time=240032.231ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-sport

- 🟡 flaky **reference.play.ts › Reference › cleanup sport discipline** — `new`
  - trace: `traces/fed1953b-9c74-4642-b8ff-79baa8b91412-attachment.zip`
