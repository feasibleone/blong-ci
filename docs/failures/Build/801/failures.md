# Failed tests

_feasibleone/blong · workflow Build · build #801_

[Full run](https://github.com/feasibleone/blong/actions/runs/50381717658) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-18T20:56:19.797Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MA5F202GSDDMTCHKAA39Y8ET]
    connection: {"requests":{},"waiting":{}}
  2026-12-18T20:56:19.797Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MA5F202NNKM19NTZA7B9QC9G]
    connection: {"requests":{},"waiting":{}}
  2026-12-18T20:56:20.198Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA5F202NNKM19NTZA7B9QC9H]
  2026-12-18T20:56:20.198Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA5F20F61DJW23Y4ZNZ09EEH]
  2026-12-18T20:56:20.199Z warn  registry operation "stop ports" took 8650ms [lukaot://t/8d177b73d298 p=01MA5F20F61DJW23Y4ZNZ09EEJ]
    label: stop ports
    elapsedMs: 8650
    progress: {"done":7,"total":7}
  not ok 2 - timeout!
    ---
    signal: null
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240024.744ms
  not ok 10 - kafka.test.ts # time=240024.744ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```

