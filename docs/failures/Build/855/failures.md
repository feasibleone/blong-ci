# Failed tests

_feasibleone/blong · workflow Build · build #855_

[Full run](https://github.com/feasibleone/blong/actions/runs/51842108224) | [Allure report](index.html)

**91 failing test(s) in 10 package(s)**

## blong-access

- 🔴 failed **policy.play.ts › Access Policy › browse access policy** — `new`
  - trace: `traces/78dcd072-48fe-4a15-a1ec-57880b30cde3-attachment.zip`

## blong-agent

- 🔴 failed **ticketSessions.play.ts › a ticket lists the agent session it was worked in** — `new`

## blong-fn

- 🔴 failed **model/schema.test.ts › model/schema.test.ts** — `model/schema.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
          ok 4 - one answered question
          1..4
      ok 10 - short ids and native answer prompts handle long repeated markers # time=1.93ms
  
      1..10
      # time=111.047ms
  ok 2 - copilotSession.test.ts # time=111.047ms
  
  # Subtest: model/schema.test.ts
      1..0 # no tests found
  not ok 3 - model/schema.test.ts # time=2461.377ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/core/blong-fn
    externalID: model/schema.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/core/blong-fn/model/schema.test.ts
    jobId: 0
  ```


## blong-gateway

- 🔴 failed **application.play.ts › Gateway Application › create gateway application** — `new`
  - trace: `traces/12b8b521-1922-492b-8c0b-14b2679e03d1-attachment.zip`
- 🔴 failed **subscription.play.ts › Gateway Subscription › create gateway subscription** — `new`
  - trace: `traces/6721a107-087a-4c04-84ea-a9bbf9db4d8c-attachment.zip`
- 🔴 failed **application.play.ts › Gateway Application › edit gateway application** — `new`
  - trace: `traces/df77bf77-a5ce-411c-8c4d-695e8982a70c-attachment.zip`
- 🔴 failed **subscription.play.ts › Gateway Subscription › edit gateway subscription** — `new`
  - trace: `traces/78ff158a-b22e-43b1-aafa-607255d78933-attachment.zip`

## blong-marine

- 🔴 failed **species.play.ts › Marine Species › browse marine species** — `new`
  - trace: `traces/7efe8ea0-a795-4735-891e-d19025681024-attachment.zip`
- 🔴 failed **coral.play.ts › Marine Coral › create marine coral** — `new`
  - trace: `traces/00381a1a-8e7a-43ff-bfdd-2359097e0ba1-attachment.zip`
- 🔴 failed **species.play.ts › Marine Species › create marine species** — `new`
  - trace: `traces/777ba30d-6b49-47b3-85ec-3534445f09ec-attachment.zip`
- 🔴 failed **coral.play.ts › Marine Coral › edit marine coral** — `new`
  - trace: `traces/dfd89fde-cf8b-4de4-b2aa-0e23c059cb9b-attachment.zip`
- 🔴 failed **species.play.ts › Marine Species › edit marine species** — `new`
  - trace: `traces/1f10e9fa-e110-420b-8075-72e215d9f97e-attachment.zip`

## blong-party

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl diagnostics › A table with nothing wrong reports nothing › matrixReportsNothing_s2 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  reqId: req-l
  method: party.person.find
  2026-12-25T20:36:48.906Z warn  Watch operation "run test groups" still running (1000ms) [lukaot://t/780ec60fa385]
  label: run test groups
  elapsedMs: 1000
  progress: {"done":1,"total":6}
  2026-12-25T20:36:48.909Z error Watch flow=01MAQEQ8N34Q56D24Y1QN8Z2W7/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
  step: assert the party.person.get matrix_s0
  reason: Cannot parse value as binary(16): "uuid"
  # Subtest: assert the party.person.get matrix_s0
  not ok 1 - Cannot parse value as binary(16): "uuid"
    ---
    stack: |
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40:33)
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/mle/ready.ts:352:26)
      receive (../../core/blong-gogo/src/loop.ts:549:28)
      decodeReceive (../../core/blong-gogo/src/loop.ts:537:12)
      <anonymous> (../../core/blong-gogo/src/loop.ts:77:17)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl diagnostics › A wrong matrix cell is marked where the reader looks › matrixMismatchIsInItsCell_s0 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  reqId: req-l
  method: party.person.find
  2026-12-25T20:36:48.906Z warn  Watch operation "run test groups" still running (1000ms) [lukaot://t/780ec60fa385]
  label: run test groups
  elapsedMs: 1000
  progress: {"done":1,"total":6}
  2026-12-25T20:36:48.909Z error Watch flow=01MAQEQ8N34Q56D24Y1QN8Z2W7/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
  step: assert the party.person.get matrix_s0
  reason: Cannot parse value as binary(16): "uuid"
  # Subtest: assert the party.person.get matrix_s0
  not ok 1 - Cannot parse value as binary(16): "uuid"
    ---
    stack: |
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40:33)
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/mle/ready.ts:352:26)
      receive (../../core/blong-gogo/src/loop.ts:549:28)
      decodeReceive (../../core/blong-gogo/src/loop.ts:537:12)
      <anonymous> (../../core/blong-gogo/src/loop.ts:77:17)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix › The party.consent.get matrix — explicit mode, where a rule is the only way in › assert the party.consent.get matrix_s2 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  reqId: req-l
  method: party.person.find
  2026-12-25T20:36:48.906Z warn  Watch operation "run test groups" still running (1000ms) [lukaot://t/780ec60fa385]
  label: run test groups
  elapsedMs: 1000
  progress: {"done":1,"total":6}
  2026-12-25T20:36:48.909Z error Watch flow=01MAQEQ8N34Q56D24Y1QN8Z2W7/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
  step: assert the party.person.get matrix_s0
  reason: Cannot parse value as binary(16): "uuid"
  # Subtest: assert the party.person.get matrix_s0
  not ok 1 - Cannot parse value as binary(16): "uuid"
    ---
    stack: |
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40:33)
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/mle/ready.ts:352:26)
      receive (../../core/blong-gogo/src/loop.ts:549:28)
      decodeReceive (../../core/blong-gogo/src/loop.ts:537:12)
      <anonymous> (../../core/blong-gogo/src/loop.ts:77:17)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix › The party.person.get access matrix › assert the party.person.get matrix_s0 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  reqId: req-l
  method: party.person.find
  2026-12-25T20:36:48.906Z warn  Watch operation "run test groups" still running (1000ms) [lukaot://t/780ec60fa385]
  label: run test groups
  elapsedMs: 1000
  progress: {"done":1,"total":6}
  2026-12-25T20:36:48.909Z error Watch flow=01MAQEQ8N34Q56D24Y1QN8Z2W7/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
  step: assert the party.person.get matrix_s0
  reason: Cannot parse value as binary(16): "uuid"
  # Subtest: assert the party.person.get matrix_s0
  not ok 1 - Cannot parse value as binary(16): "uuid"
    ---
    stack: |
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40:33)
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/mle/ready.ts:352:26)
      receive (../../core/blong-gogo/src/loop.ts:549:28)
      decodeReceive (../../core/blong-gogo/src/loop.ts:537:12)
      <anonymous> (../../core/blong-gogo/src/loop.ts:77:17)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix application › The party.organization.get application matrix › assert the party.organization.get matrix_s2 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  reqId: req-l
  method: party.person.find
  2026-12-25T20:36:48.906Z warn  Watch operation "run test groups" still running (1000ms) [lukaot://t/780ec60fa385]
  label: run test groups
  elapsedMs: 1000
  progress: {"done":1,"total":6}
  2026-12-25T20:36:48.909Z error Watch flow=01MAQEQ8N34Q56D24Y1QN8Z2W7/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
  step: assert the party.person.get matrix_s0
  reason: Cannot parse value as binary(16): "uuid"
  # Subtest: assert the party.person.get matrix_s0
  not ok 1 - Cannot parse value as binary(16): "uuid"
    ---
    stack: |
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40:33)
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/mle/ready.ts:352:26)
      receive (../../core/blong-gogo/src/loop.ts:549:28)
      decodeReceive (../../core/blong-gogo/src/loop.ts:537:12)
      <anonymous> (../../core/blong-gogo/src/loop.ts:77:17)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix application › The party.person.get application matrix › assert the party.person.get matrix_s0 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  reqId: req-l
  method: party.person.find
  2026-12-25T20:36:48.906Z warn  Watch operation "run test groups" still running (1000ms) [lukaot://t/780ec60fa385]
  label: run test groups
  elapsedMs: 1000
  progress: {"done":1,"total":6}
  2026-12-25T20:36:48.909Z error Watch flow=01MAQEQ8N34Q56D24Y1QN8Z2W7/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
  step: assert the party.person.get matrix_s0
  reason: Cannot parse value as binary(16): "uuid"
  # Subtest: assert the party.person.get matrix_s0
  not ok 1 - Cannot parse value as binary(16): "uuid"
    ---
    stack: |
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40:33)
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/mle/ready.ts:352:26)
      receive (../../core/blong-gogo/src/loop.ts:549:28)
      decodeReceive (../../core/blong-gogo/src/loop.ts:537:12)
      <anonymous> (../../core/blong-gogo/src/loop.ts:77:17)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix application › The party.unit.get application matrix › assert the party.unit.get matrix_s1 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  reqId: req-l
  method: party.person.find
  2026-12-25T20:36:48.906Z warn  Watch operation "run test groups" still running (1000ms) [lukaot://t/780ec60fa385]
  label: run test groups
  elapsedMs: 1000
  progress: {"done":1,"total":6}
  2026-12-25T20:36:48.909Z error Watch flow=01MAQEQ8N34Q56D24Y1QN8Z2W7/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
  step: assert the party.person.get matrix_s0
  reason: Cannot parse value as binary(16): "uuid"
  # Subtest: assert the party.person.get matrix_s0
  not ok 1 - Cannot parse value as binary(16): "uuid"
    ---
    stack: |
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40:33)
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/mle/ready.ts:352:26)
      receive (../../core/blong-gogo/src/loop.ts:549:28)
      decodeReceive (../../core/blong-gogo/src/loop.ts:537:12)
      <anonymous> (../../core/blong-gogo/src/loop.ts:77:17)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix service › The party.organization.get service-account matrix › assert the party.organization.get matrix_s2 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  reqId: req-l
  method: party.person.find
  2026-12-25T20:36:48.906Z warn  Watch operation "run test groups" still running (1000ms) [lukaot://t/780ec60fa385]
  label: run test groups
  elapsedMs: 1000
  progress: {"done":1,"total":6}
  2026-12-25T20:36:48.909Z error Watch flow=01MAQEQ8N34Q56D24Y1QN8Z2W7/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
  step: assert the party.person.get matrix_s0
  reason: Cannot parse value as binary(16): "uuid"
  # Subtest: assert the party.person.get matrix_s0
  not ok 1 - Cannot parse value as binary(16): "uuid"
    ---
    stack: |
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40:33)
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/mle/ready.ts:352:26)
      receive (../../core/blong-gogo/src/loop.ts:549:28)
      decodeReceive (../../core/blong-gogo/src/loop.ts:537:12)
      <anonymous> (../../core/blong-gogo/src/loop.ts:77:17)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix service › The party.person.get service-account matrix › assert the party.person.get matrix_s0 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  reqId: req-l
  method: party.person.find
  2026-12-25T20:36:48.906Z warn  Watch operation "run test groups" still running (1000ms) [lukaot://t/780ec60fa385]
  label: run test groups
  elapsedMs: 1000
  progress: {"done":1,"total":6}
  2026-12-25T20:36:48.909Z error Watch flow=01MAQEQ8N34Q56D24Y1QN8Z2W7/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
  step: assert the party.person.get matrix_s0
  reason: Cannot parse value as binary(16): "uuid"
  # Subtest: assert the party.person.get matrix_s0
  not ok 1 - Cannot parse value as binary(16): "uuid"
    ---
    stack: |
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40:33)
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/mle/ready.ts:352:26)
      receive (../../core/blong-gogo/src/loop.ts:549:28)
      decodeReceive (../../core/blong-gogo/src/loop.ts:537:12)
      <anonymous> (../../core/blong-gogo/src/loop.ts:77:17)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix service › The party.unit.get service-account matrix › assert the party.unit.get matrix_s1 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  reqId: req-l
  method: party.person.find
  2026-12-25T20:36:48.906Z warn  Watch operation "run test groups" still running (1000ms) [lukaot://t/780ec60fa385]
  label: run test groups
  elapsedMs: 1000
  progress: {"done":1,"total":6}
  2026-12-25T20:36:48.909Z error Watch flow=01MAQEQ8N34Q56D24Y1QN8Z2W7/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
  step: assert the party.person.get matrix_s0
  reason: Cannot parse value as binary(16): "uuid"
  # Subtest: assert the party.person.get matrix_s0
  not ok 1 - Cannot parse value as binary(16): "uuid"
    ---
    stack: |
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40:33)
      AdapterBase.receive (../../core/blong-gogo/src/codec/adapter/mle/ready.ts:352:26)
      receive (../../core/blong-gogo/src/loop.ts:549:28)
      decodeReceive (../../core/blong-gogo/src/loop.ts:537:12)
      <anonymous> (../../core/blong-gogo/src/loop.ts:77:17)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```


## blong-realm

- 🔴 failed **orchestrator/doc/blongDocFind.test.ts › the gateway declaration carries the standard find result shape › listParamsOf is not a function** — `gateway/blong/blongDocFind.ts:12`

  The raw stream around it:

  ```tap
  ok 2 - a missing inventory falls back to one Local row without a warning # time=1.278ms
  
  # Subtest: a malformed inventory warns and falls back to the Local row
  ok 1 - should be equivalent
  ok 2 - the malformed file is reported rather than hidden
  ok 3 - should match pattern
  1..3
  ok 3 - a malformed inventory warns and falls back to the Local row # time=2.173ms
  
  # Subtest: the gateway declaration carries the standard find result shape
  not ok 1 - listParamsOf is not a function
    ---
    stack: |
      blongDocFind (gateway/blong/blongDocFind.ts:12:29)
      Test.<anonymous> (orchestrator/doc/blongDocFind.test.ts:116:20)
    at:
      fileName: gateway/blong/blongDocFind.ts
      lineNumber: 12
      columnNumber: 29
      functionName: blongDocFind
    type: TypeError
    tapCaught: returnedPromiseRejection
    source: >2
  ```


## blong-sport

- 🔴 failed **athleteTabs.play.ts › Athlete tabs › athlete editor tabs** — `new`
  - trace: `traces/793f2720-242b-4e79-8bc0-5b6688d10d08-attachment.zip`
- 🔴 failed **documentFile.play.ts › Sport document file › attaches a PDF, serves it back, and removes it** — `new`
  - trace: `traces/77b41d55-cb6c-4c40-b12e-edda7295e625-attachment.zip`
- 🔴 failed **olympic.play.ts › Olympic › browse sport campaign** — `new`
  - trace: `traces/1a61d4f5-dfe8-4704-bb4e-06a5255a52c3-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › browse sport coaching** — `new`
  - trace: `traces/b39bd40d-7a55-4fd8-923d-9c0f4124b44c-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › browse sport competition** — `new`
  - trace: `traces/fe20676d-7a35-4226-beab-61aeed7404c7-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › browse sport support** — `new`
  - trace: `traces/1b60e2eb-2d88-40fc-b2ca-308d694ccf5f-attachment.zip`
- 🔴 failed **deletion.play.ts › Deletion modes › cascade: the rows that refer to the record go without asking** — `new`
  - trace: `traces/a1a20f68-4158-4b70-895a-9a85469c58ee-attachment.zip`
- 🔴 failed **multiCrud.play.ts › Athlete multi-crud › create sends added rows and transitions to edit with server keys** — `new`
  - trace: `traces/5fd13ef4-9746-46b6-b9ec-a3c454c5c529-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › create sport affiliation** — `new`
  - trace: `traces/b878c0e5-9da5-4be7-a4cf-705b33231159-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › create sport area** — `new`
  - trace: `traces/c536984f-4c4d-4ddb-9b7d-11372a6696c8-attachment.zip`
- 🔴 failed **athleteTabs.play.ts › Athlete tabs › create sport attachment** — `new`
  - trace: `traces/74f2268a-73e0-4fb9-a68a-5505f23b4c6d-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › create sport attachment** — `new`
- 🔴 failed **records.play.ts › Documents and awards › create sport award** — `new`
  - trace: `traces/1623de3d-5a57-4e21-87c7-1b97b44b2868-attachment.zip`
- 🔴 failed **athleteTabs.play.ts › Athlete tabs › create sport campaign** — `new`
  - trace: `traces/45834292-b300-4b55-b11a-84a96a89ef1c-attachment.zip`
- 🔴 failed **olympic.play.ts › Olympic › create sport campaign** — `new`
- 🔴 failed **relationships.play.ts › Relationships › create sport coaching** — `new`
  - trace: `traces/69de3c5b-275d-4c5f-b392-bf5a35cb7dd1-attachment.zip`
- 🔴 failed **athleteTabs.play.ts › Athlete tabs › create sport competition** — `new`
  - trace: `traces/9f30975b-0f27-4bef-9fa5-741a0563d125-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › create sport competition** — `new`
  - trace: `traces/e22b521f-98bb-491f-a7a1-4498b4a4277f-attachment.zip`
- 🔴 failed **multiCrud.play.ts › Athlete multi-crud › create sport competition** — `new`
  - trace: `traces/b202b185-dfa0-4843-82d4-bf23f5605a3c-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › create sport conferral** — `new`
- 🔴 failed **olympic.play.ts › Olympic › create sport cycle** — `new`
  - trace: `traces/bac73bde-d264-49f7-b456-2ab03b0943db-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › create sport cycle** — `new`
  - trace: `traces/3e8454fe-4955-42de-bf4f-6a1ccf7d3a44-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › create sport discipline** — `new`
  - trace: `traces/0c91cec6-15ed-4592-90da-ade50af975d8-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › create sport document** — `new`
  - trace: `traces/9bbe0104-3988-4398-aa0b-48f7b00bdcb5-attachment.zip`
- 🔴 failed **athleteTabs.play.ts › Athlete tabs › create sport edition** — `new`
  - trace: `traces/392c2da9-f204-43c3-924a-94341ce3ce67-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › create sport edition** — `new`
  - trace: `traces/c066257a-bb6b-4246-b9ac-6bf886b0aadd-attachment.zip`
- 🔴 failed **multiCrud.play.ts › Athlete multi-crud › create sport edition** — `new`
  - trace: `traces/c432d69e-9e8a-4f27-8386-37ae8a555d5a-attachment.zip`
- 🔴 failed **athleteTabs.play.ts › Athlete tabs › create sport participation** — `new`
  - trace: `traces/e1d70181-4ab3-4a5d-8d65-1a81ee3a685e-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › create sport participation** — `new`
  - trace: `traces/72b67d54-8e94-40e3-9d17-e9bb86458a04-attachment.zip`
- 🔴 failed **multiCrud.play.ts › Athlete multi-crud > participation row 1 › create sport participation** — `new`
  - trace: `traces/068fcf5e-9770-4199-bf7a-219405f50982-attachment.zip`
- 🔴 failed **multiCrud.play.ts › Athlete multi-crud > participation row 2 › create sport participation** — `new`
  - trace: `traces/22da644e-184a-407c-96d0-75199fa7e115-attachment.zip`
- 🔴 failed **olympic.play.ts › Olympic › create sport qualification** — `new`
- 🔴 failed **competition.play.ts › Competition › create sport result** — `new`
  - trace: `traces/37979b92-020b-45d1-a806-0d37db4f7ce1-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › create sport sport** — `new`
  - trace: `traces/54254375-611d-4c77-8c84-264271012875-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › create sport support** — `new`
  - trace: `traces/2bafd4b6-deba-4bb0-a1e9-2dab65a02920-attachment.zip`
- 🔴 failed **deletion.play.ts › Deletion modes › deactivate: the record is hidden, not removed** — `new`
  - trace: `traces/b280a32b-1e0d-4a83-b0e2-5cd536c122fc-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › edit sport affiliation** — `new`
  - trace: `traces/2af22905-89af-45ba-8006-319fce2e04be-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › edit sport area** — `new`
  - trace: `traces/dd7365dc-48dc-47c4-8a3d-282c9a81007e-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › edit sport attachment** — `new`
  - trace: `traces/f2300be4-1bfa-4273-9fec-f2d61a480e93-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › edit sport award** — `recurring`
  - trace: `traces/f2673b9f-ee2d-4d5c-9179-1d00af3b57da-attachment.zip`
- 🔴 failed **olympic.play.ts › Olympic › edit sport campaign** — `new`
  - trace: `traces/015c1884-2573-4c25-94db-95c7f55fc84b-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › edit sport coaching** — `new`
  - trace: `traces/57bdac08-7c72-4183-b734-9574d78c2957-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › edit sport competition** — `new`
  - trace: `traces/07319d2d-f09b-4c97-aa4e-172444d02b39-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › edit sport conferral** — `new`
  - trace: `traces/76e5237b-0f44-4d33-8477-bdcb01c7069c-attachment.zip`
- 🔴 failed **olympic.play.ts › Olympic › edit sport cycle** — `new`
- 🔴 failed **reference.play.ts › Reference › edit sport cycle** — `new`
  - trace: `traces/bdec0fae-2b00-4890-be87-23924638431c-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › edit sport discipline** — `new`
  - trace: `traces/923611b9-8d1e-417e-93c1-e62cdda100dc-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › edit sport document** — `new`
  - trace: `traces/e1c47762-7825-435f-bab3-8cf5115643ce-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › edit sport edition** — `new`
  - trace: `traces/2284d4e0-ae13-4d96-8c87-51a0c6e42abe-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › edit sport participation** — `new`
  - trace: `traces/10444866-0328-4a23-985f-21e5c35051ed-attachment.zip`
- 🔴 failed **olympic.play.ts › Olympic › edit sport qualification** — `new`
  - trace: `traces/ceec6759-e7c5-43a9-9ba5-30c26510b535-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › edit sport result** — `new`
  - trace: `traces/7411dda7-b92d-408e-82a4-d96c6cab1389-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › edit sport sport** — `new`
  - trace: `traces/06e0f860-7616-446b-8a31-584b0fd3e6ad-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › edit sport support** — `new`
  - trace: `traces/9bc4b3fc-530a-4ab4-b4ad-f3e897f5431d-attachment.zip`
- 🔴 failed **deletion.play.ts › Deletion modes › prompt: the dialog names what goes with the record** — `new`
  - trace: `traces/6554a34f-e9cb-4dfd-9a6e-ee0237347e1d-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › purge the areas this spec created** — `new`
  - trace: `traces/dc412c6e-ce10-41c1-a3d6-96e754c9d215-attachment.zip`
- 🔴 failed **multiCrud.play.ts › Athlete multi-crud › renders the related Results detail and sends added/edited/deleted** — `new`
  - trace: `traces/efb5ba74-a720-45f0-adf9-565edafb7c32-attachment.zip`

## blong-suite

- 🔴 failed **../../../demo/blong-marine/test/species.play.ts › Marine Species › browse marine species** — `new`
  - trace: `traces/89cea092-54e7-4565-a1b6-f37191c80c39-attachment.zip`
- 🔴 failed **../../../demo/blong-marine/test/coral.play.ts › Marine Coral › create marine coral** — `new`
  - trace: `traces/53d2c164-abe1-4664-9909-2d8690c67fea-attachment.zip`
- 🔴 failed **../../../demo/blong-marine/test/species.play.ts › Marine Species › create marine species** — `new`
  - trace: `traces/907af3f9-a00d-44e6-9c25-7e0f023eeb18-attachment.zip`
- 🔴 failed **../../../demo/blong-marine/test/coral.play.ts › Marine Coral › edit marine coral** — `new`
  - trace: `traces/1d73d703-559f-4800-b03e-8428e630e3ab-attachment.zip`
- 🔴 failed **../../../demo/blong-marine/test/species.play.ts › Marine Species › edit marine species** — `new`
  - trace: `traces/bdd7837f-f029-4fb2-a145-1d8dcc03dc27-attachment.zip`

## blong-ticket

- 🔴 failed **ticket.play.ts › Ticket › browse ticket ticket** — `new`
- 🔴 failed **ticket.play.ts › Ticket › create ticket ticket** — `new`
- 🔴 failed **ticket.play.ts › Ticket › deletes a ticket from the browse page** — `new`
- 🔴 failed **ticketBoard.play.ts › Ticket board › draws a sprint in lanes of workflow states** — `new`
  - trace: `traces/60021345-fef2-483e-8013-b1c58766acd6-attachment.zip`
- 🔴 failed **ticket.play.ts › Ticket › edit ticket ticket** — `new`
- 🔴 failed **ticketBoard.play.ts › Ticket board › refuses a move the workflow does not declare** — `new`
  - trace: `traces/b21ca417-d8b6-47d3-93f4-c587d4712d51-attachment.zip`
