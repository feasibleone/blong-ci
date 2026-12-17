# Failed tests

_feasibleone/blong · workflow Build · build #792_

[Full run](https://github.com/feasibleone/blong/actions/runs/50114435653) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-17T18:04:54.518Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MA2JVCVHDA6FDT6N69Q2BYWC]
    connection: {"requests":{},"waiting":{}}
  2026-12-17T18:04:54.518Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MA2JVCVNG53S8RTXVT2FR85B]
    connection: {"requests":{},"waiting":{}}
  2026-12-17T18:04:54.526Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA2JVCVPEKN4HJXKVNP7EYY6]
  2026-12-17T18:04:54.529Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA2JVCVXAN1TV1Z05QNJ4YV8]
  2026-12-17T18:04:54.529Z warn  registry operation "stop ports" took 8039ms [lukaot://t/8d177b73d298 p=01MA2JVCW1N1KHTX58YDP1HFEB]
    label: stop ports
    elapsedMs: 8039
    progress: {"done":7,"total":7}
  not ok 2 - timeout!
    ---
    signal: null
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240023.309ms
  not ok 4 - kafka.test.ts # time=240023.309ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-sport

- 🟡 flaky **reference.play.ts › Reference › cleanup sport sport** — `new`
  - trace: `traces/c3a4544a-62c8-45fa-95e8-5292eb82437a-attachment.zip`
