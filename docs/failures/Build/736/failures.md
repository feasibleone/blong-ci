# Failed tests

_feasibleone/blong · workflow Build · build #736_

[Full run](https://github.com/feasibleone/blong/actions/runs/46948938925) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-02T19:42:34.876Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M8W4FEVT3QNPM2F76F18QFY2]
    connection: {"requests":{},"waiting":{}}
  2026-12-02T19:42:34.877Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M8W4FEVW632G8AZ3TDJRAS2K]
    connection: {"requests":{},"waiting":{}}
  2026-12-02T19:42:34.885Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M8W4FEVXZY2Q48DV4FTMXH5K]
  2026-12-02T19:42:34.885Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M8W4FEW5FPRA1YG4EZA61WHH]
  2026-12-02T19:42:34.886Z warn  registry operation "stop ports" took 9606ms [lukaot://t/8d177b73d298 p=01M8W4FEW5FPRA1YG4EZA61WHJ]
    label: stop ports
    elapsedMs: 9606
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240028.532ms
  not ok 4 - kafka.test.ts # time=240028.532ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-sport

- 🟡 flaky **documentFile.play.ts › Sport document file › attaches a PDF, serves it back, and removes it** — `new`
  - trace: `traces/596f58f2-4fe8-48d4-91fa-5c4252f1a4d9-attachment.zip`
