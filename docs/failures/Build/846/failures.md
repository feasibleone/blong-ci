# Failed tests

_feasibleone/blong · workflow Build · build #846_

[Full run](https://github.com/feasibleone/blong/actions/runs/51351725425) | [Allure report](index.html)

**4 failing test(s) in 3 package(s)**

## blong-access

- 🔴 failed **capability.play.ts › Access Capability › create access capability** — `new`
  - trace: `traces/552b8d85-b524-498c-bd05-54b9b8bad636-attachment.zip`
- 🔴 failed **capability.play.ts › Access Capability › edit access capability** — `new`
  - trace: `traces/5b1113e1-767e-40a8-a765-34ea546e20b0-attachment.zip`

## blong-agent

- 🔴 failed **byok.test.ts › agent byok lifecycle › agent byok lifecycle › theExecutionRunsAndReportsIsolation › the runtime environment CI_REPORTS_BASE names no production endpoint** — `../../core/blong-chain/executor.ts:469`

  ```
  simple
  ```


  The raw stream around it:

  ```tap
  # Subtest: theDraftIsCreatedApprovedAndCommitted
  1..0
  ok 1 - theDraftIsCreatedApprovedAndCommitted # time=6315.124ms
  
  2026-12-23T14:36:57.833Z info  agent.agentDispatch(dispatch) session 2a8c0375-95f7-48f3-b7e0-1e8441a3b936 runs native: opened as native [lukaot://t/7ceb809…
  decision  agentEngineMode -> native (of native, step)
  2026-12-23T14:37:04.027Z error Watch flow=01MAHNAR8WW3P77FQVQ4M78WRE/agent byok lifecycle#0 intent=test.agent.byok step theExecutionRunsAndReportsIsolation…
  step: theExecutionRunsAndReportsIsolation
  reason: the runtime environment CI_REPORTS_BASE names no production endpoint
  # Subtest: theExecutionRunsAndReportsIsolation
  not ok 1 - the runtime environment CI_REPORTS_BASE names no production endpoint
    ---
    stack: |
      call (../../core/blong-chain/executor.ts:469:28)
      Proxy.<anonymous> (../../core/blong-chain/executor.ts:498:44)
      theExecutionRunsAndReportsIsolation (server/test/test/testAgentByok.ts:618:32)
      executeStepFn (../../core/blong-chain/executor.ts:1005:34)
      Test.<anonymous> (../../core/blong-chain/executor.ts:1174:17)
    at:
      fileName: ../../core/blong-chain/executor.ts
      lineNumber: 469
      columnNumber: 28
      functionName: call
  ```


## blong-sport

- 🟡 flaky **reference.play.ts › Reference › cleanup the sport this spec created** — `new`
  - trace: `traces/b6659a4d-a95a-4989-a1a2-a214d9b7ba61-attachment.zip`
