# Failed tests

_feasibleone/blong · workflow Build · build #791_

[Full run](https://github.com/feasibleone/blong/actions/runs/50076798446) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-17T14:59:51.888Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MA288JEDH37MS6PGT61PXYED]
    connection: {"requests":{},"waiting":{}}
  2026-12-17T14:59:51.888Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MA288JEGHPGNXVH9EP6JGMJN]
    connection: {"requests":{},"waiting":{}}
  2026-12-17T14:59:51.897Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA288JEGHPGNXVH9EP6JGMJP]
  2026-12-17T14:59:51.898Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA288JESCKF68DV7SQRNMNPS]
  2026-12-17T14:59:51.899Z warn  registry operation "stop ports" took 9170ms [lukaot://t/8d177b73d298 p=01MA288JETWGW69RBSGN5ZZRSY]
    label: stop ports
    elapsedMs: 9170
    progress: {"done":7,"total":7}
  not ok 2 - timeout!
    ---
    signal: null
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240021.232ms
  not ok 4 - kafka.test.ts # time=240021.232ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```

