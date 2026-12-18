# Failed tests

_feasibleone/blong · workflow Build · build #802_

[Full run](https://github.com/feasibleone/blong/actions/runs/50385965024) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-18T21:20:12.575Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MA5GDQ8XZYFF5GE54SFR2EXN]
    connection: {"requests":{},"waiting":{}}
  2026-12-18T21:20:12.576Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MA5GDQ8ZGAWKR76CDMHP7KJT]
    connection: {"requests":{},"waiting":{}}
  2026-12-18T21:20:13.460Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA5GDQ90PSD6QWTE4F4QQ2Q8]
  2026-12-18T21:20:13.460Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA5GDR4M5FFX6TB4AKHKCJBH]
  2026-12-18T21:20:13.460Z warn  registry operation "stop ports" took 10035ms [lukaot://t/8d177b73d298 p=01MA5GDR4M5FFX6TB4AKHKCJBJ]
    label: stop ports
    elapsedMs: 10035
    progress: {"done":7,"total":7}
  not ok 2 - timeout!
    ---
    signal: null
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240010.473ms
  not ok 4 - kafka.test.ts # time=240010.473ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```

