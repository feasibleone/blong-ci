# Failed tests

_feasibleone/blong · workflow Build · build #778_

[Full run](https://github.com/feasibleone/blong/actions/runs/49403010350) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-14T22:23:22.342Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9VAEG758S55Z6MXW49AH5YN]
    connection: {"requests":{},"waiting":{}}
  2026-12-14T22:23:22.342Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9VAEG76VFQ64JSAK844QH7N]
    connection: {"requests":{},"waiting":{}}
  2026-12-14T22:23:23.180Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9VAEG76VFQ64JSAK844QH7P]
  2026-12-14T22:23:23.180Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9VAEH1CN9QE5W04056CAT0R]
  2026-12-14T22:23:23.180Z warn  registry operation "stop ports" took 9396ms [lukaot://t/8d177b73d298 p=01M9VAEH1CN9QE5W04056CAT0S]
    label: stop ports
    elapsedMs: 9396
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240028.239ms
  not ok 4 - kafka.test.ts # time=240028.239ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-sport

- 🟡 flaky **records.play.ts › Documents and awards › create sport award** — `new`
  - trace: `traces/b9b40ee5-cffa-4ad4-baf0-c38e80ddc76c-attachment.zip`
