# Failed tests

_feasibleone/blong · workflow Build · build #860_

[Full run](https://github.com/feasibleone/blong/actions/runs/51859642496) | [Allure report](index.html)

**92 failing test(s) in 10 package(s)**

## blong-access

- 🔴 failed **policy.play.ts › Access Policy › browse access policy** — `new`
  - trace: `traces/c8dde6d2-dbbb-4eca-b880-376abcaf2dd0-attachment.zip`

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
      ok 10 - short ids and native answer prompts handle long repeated markers # time=2.264ms
  
      1..10
      # time=110.621ms
  ok 2 - copilotSession.test.ts # time=110.621ms
  
  # Subtest: model/schema.test.ts
      1..0 # no tests found
  not ok 3 - model/schema.test.ts # time=2693.609ms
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
  - trace: `traces/34d3bf3d-01c6-4c92-b2db-639d64a5f280-attachment.zip`
- 🔴 failed **subscription.play.ts › Gateway Subscription › create gateway subscription** — `new`
  - trace: `traces/84804294-3059-4677-a2b8-f0e91c66b68c-attachment.zip`
- 🔴 failed **application.play.ts › Gateway Application › edit gateway application** — `new`
  - trace: `traces/7ed95730-e84f-455b-8f7c-851fa45b6c73-attachment.zip`
- 🔴 failed **subscription.play.ts › Gateway Subscription › edit gateway subscription** — `new`
  - trace: `traces/448330f1-9f30-414f-96c5-26e57789896e-attachment.zip`

## blong-marine

- 🔴 failed **species.play.ts › Marine Species › browse marine species** — `new`
  - trace: `traces/0f3b951c-4254-42ac-b95b-7788cda6a5a8-attachment.zip`
- 🔴 failed **coral.play.ts › Marine Coral › create marine coral** — `new`
  - trace: `traces/59eed637-52ec-4340-a1dd-6f22fb21e48a-attachment.zip`
- 🔴 failed **species.play.ts › Marine Species › create marine species** — `new`
  - trace: `traces/fe5d998a-561c-4e54-8aec-e297b3cb95b7-attachment.zip`
- 🔴 failed **coral.play.ts › Marine Coral › edit marine coral** — `new`
  - trace: `traces/3b41b6e2-a8f5-4d6b-a646-9f873a44d64f-attachment.zip`
- 🔴 failed **species.play.ts › Marine Species › edit marine species** — `new`
  - trace: `traces/8e9e7d2b-2a26-4513-9481-6d2b28b8cdc4-attachment.zip`

## blong-party

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl diagnostics › A table with nothing wrong reports nothing › matrixReportsNothing_s2 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  at Module.withCapability (/home/runner/work/blong/blong/core/lukaot/src/context.ts:286:24)
  at withCapability (/home/runner/work/blong/blong/core/lukaot/src/attachable.ts:109:50)
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/responseContext.ts:252:17)
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  reqId: req-l
  method: party.person.find
  2026-12-25T23:10:49.168Z error Watch flow=01MAQQH6HEQ3ERQN11P7ZY3A4A/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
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
      ../../common/temp/node_modules/.pnpm/p-queue@10.0.0/node_modules/p-queue/dist/index.js:521:36
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl diagnostics › A wrong matrix cell is marked where the reader looks › matrixMismatchIsInItsCell_s0 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  at Module.withCapability (/home/runner/work/blong/blong/core/lukaot/src/context.ts:286:24)
  at withCapability (/home/runner/work/blong/blong/core/lukaot/src/attachable.ts:109:50)
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/responseContext.ts:252:17)
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  reqId: req-l
  method: party.person.find
  2026-12-25T23:10:49.168Z error Watch flow=01MAQQH6HEQ3ERQN11P7ZY3A4A/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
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
      ../../common/temp/node_modules/.pnpm/p-queue@10.0.0/node_modules/p-queue/dist/index.js:521:36
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix › The party.consent.get matrix — explicit mode, where a rule is the only way in › assert the party.consent.get matrix_s2 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  at Module.withCapability (/home/runner/work/blong/blong/core/lukaot/src/context.ts:286:24)
  at withCapability (/home/runner/work/blong/blong/core/lukaot/src/attachable.ts:109:50)
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/responseContext.ts:252:17)
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  reqId: req-l
  method: party.person.find
  2026-12-25T23:10:49.168Z error Watch flow=01MAQQH6HEQ3ERQN11P7ZY3A4A/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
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
      ../../common/temp/node_modules/.pnpm/p-queue@10.0.0/node_modules/p-queue/dist/index.js:521:36
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix › The party.person.get access matrix › assert the party.person.get matrix_s0 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  at Module.withCapability (/home/runner/work/blong/blong/core/lukaot/src/context.ts:286:24)
  at withCapability (/home/runner/work/blong/blong/core/lukaot/src/attachable.ts:109:50)
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/responseContext.ts:252:17)
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  reqId: req-l
  method: party.person.find
  2026-12-25T23:10:49.168Z error Watch flow=01MAQQH6HEQ3ERQN11P7ZY3A4A/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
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
      ../../common/temp/node_modules/.pnpm/p-queue@10.0.0/node_modules/p-queue/dist/index.js:521:36
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix application › The party.organization.get application matrix › assert the party.organization.get matrix_s2 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  at Module.withCapability (/home/runner/work/blong/blong/core/lukaot/src/context.ts:286:24)
  at withCapability (/home/runner/work/blong/blong/core/lukaot/src/attachable.ts:109:50)
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/responseContext.ts:252:17)
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  reqId: req-l
  method: party.person.find
  2026-12-25T23:10:49.168Z error Watch flow=01MAQQH6HEQ3ERQN11P7ZY3A4A/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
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
      ../../common/temp/node_modules/.pnpm/p-queue@10.0.0/node_modules/p-queue/dist/index.js:521:36
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix application › The party.person.get application matrix › assert the party.person.get matrix_s0 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  at Module.withCapability (/home/runner/work/blong/blong/core/lukaot/src/context.ts:286:24)
  at withCapability (/home/runner/work/blong/blong/core/lukaot/src/attachable.ts:109:50)
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/responseContext.ts:252:17)
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  reqId: req-l
  method: party.person.find
  2026-12-25T23:10:49.168Z error Watch flow=01MAQQH6HEQ3ERQN11P7ZY3A4A/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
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
      ../../common/temp/node_modules/.pnpm/p-queue@10.0.0/node_modules/p-queue/dist/index.js:521:36
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix application › The party.unit.get application matrix › assert the party.unit.get matrix_s1 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  at Module.withCapability (/home/runner/work/blong/blong/core/lukaot/src/context.ts:286:24)
  at withCapability (/home/runner/work/blong/blong/core/lukaot/src/attachable.ts:109:50)
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/responseContext.ts:252:17)
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  reqId: req-l
  method: party.person.find
  2026-12-25T23:10:49.168Z error Watch flow=01MAQQH6HEQ3ERQN11P7ZY3A4A/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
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
      ../../common/temp/node_modules/.pnpm/p-queue@10.0.0/node_modules/p-queue/dist/index.js:521:36
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix service › The party.organization.get service-account matrix › assert the party.organization.get matrix_s2 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  at Module.withCapability (/home/runner/work/blong/blong/core/lukaot/src/context.ts:286:24)
  at withCapability (/home/runner/work/blong/blong/core/lukaot/src/attachable.ts:109:50)
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/responseContext.ts:252:17)
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  reqId: req-l
  method: party.person.find
  2026-12-25T23:10:49.168Z error Watch flow=01MAQQH6HEQ3ERQN11P7ZY3A4A/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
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
      ../../common/temp/node_modules/.pnpm/p-queue@10.0.0/node_modules/p-queue/dist/index.js:521:36
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix service › The party.person.get service-account matrix › assert the party.person.get matrix_s0 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  at Module.withCapability (/home/runner/work/blong/blong/core/lukaot/src/context.ts:286:24)
  at withCapability (/home/runner/work/blong/blong/core/lukaot/src/attachable.ts:109:50)
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/responseContext.ts:252:17)
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  reqId: req-l
  method: party.person.find
  2026-12-25T23:10:49.168Z error Watch flow=01MAQQH6HEQ3ERQN11P7ZY3A4A/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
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
      ../../common/temp/node_modules/.pnpm/p-queue@10.0.0/node_modules/p-queue/dist/index.js:521:36
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```

- 🔴 failed **index.test.ts › blong-party registration flow (browser) › acl matrix service › The party.unit.get service-account matrix › assert the party.unit.get matrix_s1 › Cannot parse value as binary(16): "uuid"** — `../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts:40`

  The raw stream around it:

  ```tap
  at Module.withCapability (/home/runner/work/blong/blong/core/lukaot/src/context.ts:286:24)
  at withCapability (/home/runner/work/blong/blong/core/lukaot/src/attachable.ts:109:50)
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/responseContext.ts:252:17)
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  reqId: req-l
  method: party.person.find
  2026-12-25T23:10:49.168Z error Watch flow=01MAQQH6HEQ3ERQN11P7ZY3A4A/acl matrix#0 intent=test.acl.matrix step assert the party.person.get matrix_s0 failed:…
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
      ../../common/temp/node_modules/.pnpm/p-queue@10.0.0/node_modules/p-queue/dist/index.js:521:36
    at:
      fileName: ../../core/blong-gogo/src/codec/adapter/jsonrpc/receive.ts
      lineNumber: 40
      columnNumber: 33
  ```


## blong-realm

- 🔴 failed **orchestrator/doc/blongDocFind.test.ts › the gateway declaration carries the standard find result shape › listParamsOf is not a function** — `gateway/blong/blongDocFind.ts:12`

  The raw stream around it:

  ```tap
  ok 2 - a missing inventory falls back to one Local row without a warning # time=1.908ms
  
  # Subtest: a malformed inventory warns and falls back to the Local row
  ok 1 - should be equivalent
  ok 2 - the malformed file is reported rather than hidden
  ok 3 - should match pattern
  1..3
  ok 3 - a malformed inventory warns and falls back to the Local row # time=2.396ms
  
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
  - trace: `traces/38c55abc-a854-4033-841b-bd818a54237f-attachment.zip`
- 🔴 failed **documentFile.play.ts › Sport document file › attaches a PDF, serves it back, and removes it** — `new`
  - trace: `traces/838f7c11-2633-4e05-976e-e33786b72ece-attachment.zip`
- 🔴 failed **olympic.play.ts › Olympic › browse sport campaign** — `new`
  - trace: `traces/dff86e41-dd99-4fdd-a9f8-a9ebad73da6c-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › browse sport coaching** — `new`
  - trace: `traces/52ff1e4b-b390-4e7f-bb9f-1e92529cffa4-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › browse sport competition** — `new`
  - trace: `traces/4efdb290-4ce4-40bc-be0a-f2e799d09b30-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › browse sport support** — `new`
  - trace: `traces/5d6d98ca-ef5b-4716-b9de-b976c0079d40-attachment.zip`
- 🔴 failed **deletion.play.ts › Deletion modes › cascade: the rows that refer to the record go without asking** — `new`
  - trace: `traces/163ed3f3-1cdc-4e47-a432-b78b9cf16707-attachment.zip`
- 🔴 failed **multiCrud.play.ts › Athlete multi-crud › create sends added rows and transitions to edit with server keys** — `new`
  - trace: `traces/6235c30e-6369-4a5b-ae71-a5e46eaaaa2e-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › create sport affiliation** — `new`
  - trace: `traces/8b6f1886-238b-44ec-9cbd-865c45071689-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › create sport area** — `new`
  - trace: `traces/7fc36eed-ee2e-4595-a77d-a7fbcc23ad0e-attachment.zip`
- 🔴 failed **athleteTabs.play.ts › Athlete tabs › create sport attachment** — `new`
  - trace: `traces/6afa32a6-b0d3-4b07-9df5-e848aac90db2-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › create sport attachment** — `new`
- 🔴 failed **records.play.ts › Documents and awards › create sport award** — `new`
  - trace: `traces/dac07db6-147e-4b4a-b65b-a9ba56c6c861-attachment.zip`
- 🔴 failed **athleteTabs.play.ts › Athlete tabs › create sport campaign** — `new`
  - trace: `traces/bd1ad8c8-07a3-42b4-b3d7-46a6fbb00d5f-attachment.zip`
- 🔴 failed **olympic.play.ts › Olympic › create sport campaign** — `new`
- 🔴 failed **relationships.play.ts › Relationships › create sport coaching** — `new`
  - trace: `traces/ac580685-a03d-4757-9161-e97809806870-attachment.zip`
- 🔴 failed **athleteTabs.play.ts › Athlete tabs › create sport competition** — `new`
  - trace: `traces/91219f21-e253-40a8-96ed-6dd649440ae2-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › create sport competition** — `new`
  - trace: `traces/8ed342e7-6eb3-4366-881d-42e50d898c67-attachment.zip`
- 🔴 failed **multiCrud.play.ts › Athlete multi-crud › create sport competition** — `new`
  - trace: `traces/5f4c69fe-62a9-4444-8e60-de2a3ddd7cd8-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › create sport conferral** — `new`
- 🔴 failed **olympic.play.ts › Olympic › create sport cycle** — `new`
  - trace: `traces/f58c2ac2-5014-49c4-8c52-93115b160f70-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › create sport cycle** — `new`
  - trace: `traces/d06be29b-cb6f-486d-88c1-66163367a1ff-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › create sport discipline** — `new`
  - trace: `traces/fc98aefe-cf00-4cf8-98fe-4bee457d1fd5-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › create sport document** — `new`
  - trace: `traces/6f20e422-c122-4216-9225-b68a82738c94-attachment.zip`
- 🔴 failed **athleteTabs.play.ts › Athlete tabs › create sport edition** — `new`
  - trace: `traces/08192258-9288-41a0-a839-4b278f706f6b-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › create sport edition** — `new`
  - trace: `traces/37aad532-4267-487f-9ac7-8e0fdaf13cdc-attachment.zip`
- 🔴 failed **multiCrud.play.ts › Athlete multi-crud › create sport edition** — `new`
  - trace: `traces/97d54612-b7bb-43f4-a57a-bafe290840a0-attachment.zip`
- 🔴 failed **athleteTabs.play.ts › Athlete tabs › create sport participation** — `new`
  - trace: `traces/72354a2f-f2bd-42af-9463-ead106519f74-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › create sport participation** — `new`
  - trace: `traces/6218d828-6a16-4416-ab2a-8a4c4f11bc9c-attachment.zip`
- 🔴 failed **multiCrud.play.ts › Athlete multi-crud > participation row 1 › create sport participation** — `new`
  - trace: `traces/c0482732-21e7-48a1-a37e-c8dd05844632-attachment.zip`
- 🔴 failed **multiCrud.play.ts › Athlete multi-crud > participation row 2 › create sport participation** — `new`
  - trace: `traces/3bfa68b9-98a7-43b8-83f2-0d741c2f0bdc-attachment.zip`
- 🔴 failed **olympic.play.ts › Olympic › create sport qualification** — `new`
- 🔴 failed **competition.play.ts › Competition › create sport result** — `new`
  - trace: `traces/ccf8e08e-8d53-415a-b787-1c8ac5647baf-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › create sport sport** — `new`
  - trace: `traces/1665c0f4-d911-41f5-9b50-e604acfbadfb-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › create sport support** — `new`
  - trace: `traces/fb369b68-4dc8-4521-b86b-0fb20fe44ad9-attachment.zip`
- 🔴 failed **deletion.play.ts › Deletion modes › deactivate: the record is hidden, not removed** — `new`
  - trace: `traces/99af24b0-e343-4230-aba9-0b6c19b42243-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › edit sport affiliation** — `new`
  - trace: `traces/869d08be-6187-4832-af8d-e38877f4ffa0-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › edit sport area** — `new`
  - trace: `traces/fb640d4a-b764-4160-bf28-7c3f741d299d-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › edit sport attachment** — `new`
  - trace: `traces/4f7ae0d8-4911-4148-bae0-a5c010bac477-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › edit sport award** — `intermittent`
  - trace: `traces/49d5cb7e-5b27-4af4-8030-584492d77326-attachment.zip`
- 🔴 failed **olympic.play.ts › Olympic › edit sport campaign** — `new`
  - trace: `traces/4362622a-d7a7-42ff-a5c3-ddab9fb15ef4-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › edit sport coaching** — `new`
  - trace: `traces/77db2f5a-e539-4456-b23d-cd9b15cbb1e2-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › edit sport competition** — `new`
  - trace: `traces/6abf7d7c-551c-4875-968c-c4ce337499ea-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › edit sport conferral** — `new`
  - trace: `traces/997e5b86-70fa-40df-a21e-58a622fc8b89-attachment.zip`
- 🔴 failed **olympic.play.ts › Olympic › edit sport cycle** — `new`
- 🔴 failed **reference.play.ts › Reference › edit sport cycle** — `new`
  - trace: `traces/ef2cd967-baf1-4a69-af8d-d5317ae2e88f-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › edit sport discipline** — `new`
  - trace: `traces/7a1c6f0a-50cf-4e4b-8499-5738846f6084-attachment.zip`
- 🔴 failed **records.play.ts › Documents and awards › edit sport document** — `new`
  - trace: `traces/c8f6137b-271c-48cd-83c8-c0dd72488df1-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › edit sport edition** — `new`
  - trace: `traces/9cec69b7-686e-4b2e-ba5d-2344505f28d4-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › edit sport participation** — `new`
  - trace: `traces/80084304-216e-4cd1-aa12-8f0d70a053d6-attachment.zip`
- 🔴 failed **olympic.play.ts › Olympic › edit sport qualification** — `new`
  - trace: `traces/3f195b15-6322-442b-92be-287ccc9be41e-attachment.zip`
- 🔴 failed **competition.play.ts › Competition › edit sport result** — `new`
  - trace: `traces/b45e56f6-0b0e-4943-923e-783543b17855-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › edit sport sport** — `new`
  - trace: `traces/9b4b42a0-abcf-4dcf-8c19-8f557b3d7cf0-attachment.zip`
- 🔴 failed **relationships.play.ts › Relationships › edit sport support** — `new`
  - trace: `traces/a88c9834-1050-4620-abc2-6fd1d12788c8-attachment.zip`
- 🔴 failed **deletion.play.ts › Deletion modes › prompt: the dialog names what goes with the record** — `new`
  - trace: `traces/e9345bdf-fd02-4a23-9418-6495e7080234-attachment.zip`
- 🔴 failed **reference.play.ts › Reference › purge the areas this spec created** — `new`
  - trace: `traces/19d6c07b-8d70-460d-b1e1-54ffaed447ef-attachment.zip`
- 🔴 failed **multiCrud.play.ts › Athlete multi-crud › renders the related Results detail and sends added/edited/deleted** — `new`
  - trace: `traces/1ce32bef-8e06-4b3c-8c78-91b3dee5f2c1-attachment.zip`
- 🟡 flaky **portal.play.ts › portal carries the sport menu** — `new`
  - trace: `traces/ce8b5de7-19df-4635-ad57-b6b1c4e253f4-attachment.zip`

## blong-suite

- 🔴 failed **../../../demo/blong-marine/test/species.play.ts › Marine Species › browse marine species** — `new`
  - trace: `traces/2500b357-610e-404e-ae52-fd935741c5a8-attachment.zip`
- 🔴 failed **../../../demo/blong-marine/test/coral.play.ts › Marine Coral › create marine coral** — `new`
  - trace: `traces/4bd98e9e-2113-43b4-b14f-949976bce142-attachment.zip`
- 🔴 failed **../../../demo/blong-marine/test/species.play.ts › Marine Species › create marine species** — `new`
  - trace: `traces/9c852bc3-7fcf-42ce-b5b0-f35e134c8852-attachment.zip`
- 🔴 failed **../../../demo/blong-marine/test/coral.play.ts › Marine Coral › edit marine coral** — `new`
  - trace: `traces/80175e4d-3a37-46aa-8076-6b72093000bb-attachment.zip`
- 🔴 failed **../../../demo/blong-marine/test/species.play.ts › Marine Species › edit marine species** — `new`
  - trace: `traces/ddb89d0a-6261-4370-9a01-225fb1d45f13-attachment.zip`

## blong-ticket

- 🔴 failed **ticket.play.ts › Ticket › browse ticket ticket** — `new`
- 🔴 failed **ticket.play.ts › Ticket › create ticket ticket** — `new`
  - trace: `traces/bf800986-88c0-4a42-a2e8-5d4353216792-attachment.zip`
- 🔴 failed **ticket.play.ts › Ticket › deletes a ticket from the browse page** — `new`
- 🔴 failed **ticketBoard.play.ts › Ticket board › draws a sprint in lanes of workflow states** — `new`
  - trace: `traces/0f67920d-ca85-4a52-84a2-4a0cb3d5a32a-attachment.zip`
- 🔴 failed **ticket.play.ts › Ticket › edit ticket ticket** — `new`
- 🔴 failed **ticketBoard.play.ts › Ticket board › refuses a move the workflow does not declare** — `new`
  - trace: `traces/80325f7b-a19c-400e-95d3-c2628eb19134-attachment.zip`
