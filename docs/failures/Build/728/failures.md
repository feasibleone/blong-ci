# Failed tests

_feasibleone/blong · workflow Build · build #728_

[Full run](https://github.com/feasibleone/blong/actions/runs/46255215379) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-11-29T11:26:13.128Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M8KGWE43S7Z01W5S1XVBNJFJ]
    connection: {"requests":{},"waiting":{}}
  2026-11-29T11:26:13.128Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M8KGWE48GGWHCK24BP2XNE1K]
    connection: {"requests":{},"waiting":{}}
  2026-11-29T11:26:13.816Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M8KGWE48GGWHCK24BP2XNE1M]
  2026-11-29T11:26:13.816Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M8KGWESRG0GCG5F7A5CA8YCA]
  2026-11-29T11:26:13.816Z warn  registry operation "stop ports" took 10922ms [lukaot://t/8d177b73d298 p=01M8KGWESRG0GCG5F7A5CA8YCB]
    label: stop ports
    elapsedMs: 10922
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240060.12ms
  not ok 4 - kafka.test.ts # time=240060.12ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```

