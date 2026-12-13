# Failed tests

_feasibleone/blong · workflow Build · build #770_

[Full run](https://github.com/feasibleone/blong/actions/runs/49040356802) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-12T23:52:44.400Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9PARPKDFHXP9YZ57ZYCH3X5]
    connection: {"requests":{},"waiting":{}}
  2026-12-12T23:52:44.400Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9PARPKFYGKKBH5T25R7VZ4X]
    connection: {"requests":{},"waiting":{}}
  2026-12-12T23:52:44.978Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9PARPKGDRRXPDK1VSZ1EHEN]
  2026-12-12T23:52:44.978Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9PARQ5J2Z4C29G0EKN0QC5C]
  2026-12-12T23:52:44.979Z warn  registry operation "stop ports" took 9166ms [lukaot://t/8d177b73d298 p=01M9PARQ5J2Z4C29G0EKN0QC5D]
    label: stop ports
    elapsedMs: 9166
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240048.782ms
  not ok 4 - kafka.test.ts # time=240048.782ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```

