# Failed tests

_feasibleone/blong · workflow Build · build #832_

[Full run](https://github.com/feasibleone/blong/actions/runs/51082968792) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-22T14:52:20.873Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MAF3TD08CV2YEKS3E2XZQ5EG]
    connection: {"requests":{},"waiting":{}}
  2026-12-22T14:52:20.873Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01MAF3TD098RYH2AEQPARJ1KWH]
    connection: {"requests":{},"waiting":{}}
  2026-12-22T14:52:21.157Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MAF3TD098RYH2AEQPARJ1KWJ]
  2026-12-22T14:52:21.157Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MAF3TD95ZMCFS6R81H4WYS8D]
  2026-12-22T14:52:21.157Z warn  registry operation "stop ports" took 10215ms [lukaot://t/8d177b73d298 p=01MAF3TD95ZMCFS6R81H4WYS8E]
    label: stop ports
    elapsedMs: 10215
    progress: {"done":7,"total":7}
  not ok 2 - timeout!
    ---
    signal: null
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240038.484ms
  not ok 4 - kafka.test.ts # time=240038.484ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-kustomize

- 🔴 failed **index.test.ts › kustomize flow (server) › fill › aMountedCopyStartedAsAProgramFillsTheVolume › and the committed copy is what the minifier writes today, so editing the source without running sync-fill-module fails here** — `../../core/blong-chain/executor.ts:469`

  ```
  simple
  ```


  The raw stream around it:

  ```tap
  ok 9 - aStagedFillPublishesAWholeDirectory # time=2.363ms
  
  # Subtest: aFillThatCannotMeanItsSettingsIsRefused
  1..0
  ok 10 - aFillThatCannotMeanItsSettingsIsRefused # time=0.893ms
  
  2026-12-22T14:50:18.390Z error Watch flow=01MAF3PKGRJHQF4K65QDNVH2R5/fill#0 intent=test.fill step aMountedCopyStartedAsAProgramFillsTheVolume failed: and t…
  step: aMountedCopyStartedAsAProgramFillsTheVolume
  reason: and the committed copy is what the minifier writes today, so editing the source without running sync-fill-module fails here
  # Subtest: aMountedCopyStartedAsAProgramFillsTheVolume
  not ok 1 - and the committed copy is what the minifier writes today, so editing the source without running sync-fill-module fails here
    ---
    stack: >
      call (../../core/blong-chain/executor.ts:469:28)
  
      Proxy.<anonymous> (../../core/blong-chain/executor.ts:498:44)
  
      aMountedCopyStartedAsAProgramFillsTheVolume
      (server/test/test/testFill.ts:536:28)
  
      executeStepFn (../../core/blong-chain/executor.ts:1005:34)
  
      Test.<anonymous> (../../core/blong-chain/executor.ts:1174:17)
  ```

