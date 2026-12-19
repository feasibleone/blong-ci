# Failed tests

_feasibleone/blong · workflow Build · build #809_

[Full run](https://github.com/feasibleone/blong/actions/runs/50500837448) | [Allure report](index.html)

**10 failing test(s) in 3 package(s)**

## blong-int-adapter

- 🔴 failed **mysql.test.ts › blong int-adapter › mysql schema › callSyntheticProcedure › Knex Error: no operation for listActive in sql.item.listActive** — `../../core/blong-gogo/src/error.ts:194`

  The raw stream around it:

  ```tap
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  at Module.withCapability (/home/runner/work/blong/blong/core/lukaot/src/context.ts:286:24)
  at withCapability (/home/runner/work/blong/blong/core/lukaot/src/attachable.ts:109:50)
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/responseContext.ts:252:17)
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  type: knex.generic
  2026-12-19T15:13:51.272Z error Watch flow=01MA7DVKPA776HTVH231J39MYQ/mysql schema#0 intent=test.mysql.schema step callSyntheticProcedure failed: Knex Error…
  step: callSyntheticProcedure
  reason: Knex Error: no operation for listActive in sql.item.listActive
  # Subtest: callSyntheticProcedure
  not ok 1 - Knex Error: no operation for listActive in sql.item.listActive
    ---
    stack: |
      Object.handler (../../core/blong-gogo/src/error.ts:194:35)
      AdapterBase.exec (../../core/blong-gogo/src/adapter/server/knex.ts:1995:40)
      run (../../core/blong-gogo/src/AdapterBase.ts:506:39)
      answered (../../core/blong-gogo/src/AdapterBase.ts:524:38)
      <anonymous> (../../core/blong-gogo/src/responseContext.ts:259:28)
      Module.withCapability (../../core/lukaot/src/context.ts:286:24)
      withCapability (../../core/lukaot/src/attachable.ts:109:50)
      <anonymous> (../../core/blong-gogo/src/responseContext.ts:252:17)
    at:
      fileName: ../../core/blong-gogo/src/error.ts
  ```

- 🔴 failed **mysql.test.ts › blong int-adapter › mysql schema › dropTable › Knex Error: no operation for listActive in sql.item.listActive** — `../../core/blong-gogo/src/error.ts:194`

  The raw stream around it:

  ```tap
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  at Module.withCapability (/home/runner/work/blong/blong/core/lukaot/src/context.ts:286:24)
  at withCapability (/home/runner/work/blong/blong/core/lukaot/src/attachable.ts:109:50)
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/responseContext.ts:252:17)
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  type: knex.generic
  2026-12-19T15:13:51.272Z error Watch flow=01MA7DVKPA776HTVH231J39MYQ/mysql schema#0 intent=test.mysql.schema step callSyntheticProcedure failed: Knex Error…
  step: callSyntheticProcedure
  reason: Knex Error: no operation for listActive in sql.item.listActive
  # Subtest: callSyntheticProcedure
  not ok 1 - Knex Error: no operation for listActive in sql.item.listActive
    ---
    stack: |
      Object.handler (../../core/blong-gogo/src/error.ts:194:35)
      AdapterBase.exec (../../core/blong-gogo/src/adapter/server/knex.ts:1995:40)
      run (../../core/blong-gogo/src/AdapterBase.ts:506:39)
      answered (../../core/blong-gogo/src/AdapterBase.ts:524:38)
      <anonymous> (../../core/blong-gogo/src/responseContext.ts:259:28)
      Module.withCapability (../../core/lukaot/src/context.ts:286:24)
      withCapability (../../core/lukaot/src/attachable.ts:109:50)
      <anonymous> (../../core/blong-gogo/src/responseContext.ts:252:17)
    at:
      fileName: ../../core/blong-gogo/src/error.ts
  ```

- 🔴 failed **mysql.test.ts › blong int-adapter › mysql schema › verifyIdempotency › Knex Error: no operation for listActive in sql.item.listActive** — `../../core/blong-gogo/src/error.ts:194`

  The raw stream around it:

  ```tap
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  at Module.withCapability (/home/runner/work/blong/blong/core/lukaot/src/context.ts:286:24)
  at withCapability (/home/runner/work/blong/blong/core/lukaot/src/attachable.ts:109:50)
  at <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/responseContext.ts:252:17)
  at AsyncLocalStorage.run (node:internal/async_local_storage/async_context_frame:66:14)
  type: knex.generic
  2026-12-19T15:13:51.272Z error Watch flow=01MA7DVKPA776HTVH231J39MYQ/mysql schema#0 intent=test.mysql.schema step callSyntheticProcedure failed: Knex Error…
  step: callSyntheticProcedure
  reason: Knex Error: no operation for listActive in sql.item.listActive
  # Subtest: callSyntheticProcedure
  not ok 1 - Knex Error: no operation for listActive in sql.item.listActive
    ---
    stack: |
      Object.handler (../../core/blong-gogo/src/error.ts:194:35)
      AdapterBase.exec (../../core/blong-gogo/src/adapter/server/knex.ts:1995:40)
      run (../../core/blong-gogo/src/AdapterBase.ts:506:39)
      answered (../../core/blong-gogo/src/AdapterBase.ts:524:38)
      <anonymous> (../../core/blong-gogo/src/responseContext.ts:259:28)
      Module.withCapability (../../core/lukaot/src/context.ts:286:24)
      withCapability (../../core/lukaot/src/attachable.ts:109:50)
      <anonymous> (../../core/blong-gogo/src/responseContext.ts:252:17)
    at:
      fileName: ../../core/blong-gogo/src/error.ts
  ```


## blong-kukum

- 🔴 failed **e2e.test.ts › the Playwright leg drives the model page against committed baselines › the Playwright suite exits 0** — `e2e.test.ts:285`

  ```
  assertion failed (===)
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -0
  +1
  ```


  The raw stream around it:

  ```tap
  # [browser] error: Failed to load resource: the server responded with a status of 500 (Internal Server Error) (http://localhost:5291/rpc/e2e/gadget/add…
  # [browser] error: [blong] e2e.gadget.add failed {params: Array(1), error: knex.procedure: Database procedure failed: add requires gadgetId
  #     at AdapterBase.receive (http:/…} (http://localhost:5291/s/@fs/home/runner/work/blong/blong/core/blong-browser/src/context/BlongContext.tsx:101)
  # [browser] error: [blong] error dialog knex.procedure Database procedure failed: add requires gadgetId {type: knex.procedure, message: Database proced…
  # (node:31398) Warning: The 'NO_COLOR' env is ignored due to the 'FORCE_COLOR' env being set.
  # (Use `node --trace-warnings ...` to show where the warning was created)
  # [browser] error: Failed to load resource: the server responded with a status of 401 (Unauthorized) (http://localhost:5291/rpc/browser/config/get:0)
  # (node:31832) Warning: The 'NO_COLOR' env is ignored due to the 'FORCE_COLOR' env being set.
  # (Use `node --trace-warnings ...` to show where the warning was created)
  # [browser] error: Failed to load resource: the server responded with a status of 401 (Unauthorized) (http://localhost:5291/rpc/browser/config/get:0)
  not ok 2 - the Playwright suite exits 0
    ---
    compare: ===
    at:
      fileName: e2e.test.ts
      lineNumber: 285
      columnNumber: 11
      typeName: Test
    stack: |
      Test.<anonymous> (e2e.test.ts:285:11)
    source: >2
                  t.comment(`Playwright exited ${status}. Last lines of its output:\n${tail}`);
              }
  ```

- 🔴 failed **e2e.test.ts › the realm runs its server and browser tests over the added entity › the added browser group ran** — `e2e.test.ts:196`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,10 @@
  -/e2e flow browser › addGadget$/m
  +String(
  +  # e2e-realm: 7 passed, 4 failed (11 total)
  +  e2e flow (server) › e2e flow › login
  +  e2e flow (server) › e2e flow › addWidget
  +  e2e flow (server) › e2e flow › findWidget
  +  e2e flow (browser) › e2e flow browser › httpNoAuth
  +  e2e flow (browser) › e2e flow browser › httpAuthDeny
  +  e2e flow (browser) › e2e flow browser › httpAuthPass
  +  e2e flow (browser) › e2e flow browser › login
  +)
  ```


  The raw stream around it:

  ```tap
      Test.<anonymous> (e2e.test.ts:195:11)
    source: >2
              const names = [summary, ...passed].join('\n');
              t.match(names, /(^| › )addGadget$/m, 'the added server test ran: add');
              t.match(names, /(^| › )findGadget$/m, 'the added server test ran: find');
      ----------^
              t.match(names, /e2e flow browser › addGadget$/m, 'the added browser group ran');
          },
    ...
  
  not ok 7 - the added browser group ran
    ---
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,10 @@
      -/e2e flow browser › addGadget$/m
      +String(
      +  # e2e-realm: 7 passed, 4 failed (11 total)
      +  e2e flow (server) › e2e flow › login
      +  e2e flow (server) › e2e flow › addWidget
      +  e2e flow (server) › e2e flow › findWidget
      +  e2e flow (browser) › e2e flow browser › httpNoAuth
  ```

- 🔴 failed **e2e.test.ts › the realm runs its server and browser tests over the added entity › the added server test ran: add** — `e2e.test.ts:194`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,10 @@
  -/(^| › )addGadget$/m
  +String(
  +  # e2e-realm: 7 passed, 4 failed (11 total)
  +  e2e flow (server) › e2e flow › login
  +  e2e flow (server) › e2e flow › addWidget
  +  e2e flow (server) › e2e flow › findWidget
  +  e2e flow (browser) › e2e flow browser › httpNoAuth
  +  e2e flow (browser) › e2e flow browser › httpAuthDeny
  +  e2e flow (browser) › e2e flow browser › httpAuthPass
  +  e2e flow (browser) › e2e flow browser › login
  +)
  ```


  The raw stream around it:

  ```tap
              const names = [summary, ...passed].join('\n');
              t.match(names, /(^| › )addGadget$/m, 'the added server test ran: add');
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,1 @@
      -0
      +4
    ...
  
  not ok 5 - the added server test ran: add
    ---
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,10 @@
      -/(^| › )addGadget$/m
      +String(
      +  # e2e-realm: 7 passed, 4 failed (11 total)
      +  e2e flow (server) › e2e flow › login
      +  e2e flow (server) › e2e flow › addWidget
      +  e2e flow (server) › e2e flow › findWidget
      +  e2e flow (browser) › e2e flow browser › httpNoAuth
  ```

- 🔴 failed **e2e.test.ts › the realm runs its server and browser tests over the added entity › the added server test ran: find** — `e2e.test.ts:195`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,10 @@
  -/(^| › )findGadget$/m
  +String(
  +  # e2e-realm: 7 passed, 4 failed (11 total)
  +  e2e flow (server) › e2e flow › login
  +  e2e flow (server) › e2e flow › addWidget
  +  e2e flow (server) › e2e flow › findWidget
  +  e2e flow (browser) › e2e flow browser › httpNoAuth
  +  e2e flow (browser) › e2e flow browser › httpAuthDeny
  +  e2e flow (browser) › e2e flow browser › httpAuthPass
  +  e2e flow (browser) › e2e flow browser › login
  +)
  ```


  The raw stream around it:

  ```tap
      Test.<anonymous> (e2e.test.ts:194:11)
    source: >2
              t.equal(failed, 0, 'the report records no failing test');
              const names = [summary, ...passed].join('\n');
              t.match(names, /(^| › )addGadget$/m, 'the added server test ran: add');
      ----------^
              t.match(names, /(^| › )findGadget$/m, 'the added server test ran: find');
              t.match(names, /e2e flow browser › addGadget$/m, 'the added browser group ran');
    ...
  
  not ok 6 - the added server test ran: find
    ---
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,10 @@
      -/(^| › )findGadget$/m
      +String(
      +  # e2e-realm: 7 passed, 4 failed (11 total)
      +  e2e flow (server) › e2e flow › login
      +  e2e flow (server) › e2e flow › addWidget
      +  e2e flow (server) › e2e flow › findWidget
      +  e2e flow (browser) › e2e flow browser › httpNoAuth
  ```

- 🔴 failed **e2e.test.ts › the realm runs its server and browser tests over the added entity › the realm suite exits 0** — `e2e.test.ts:179`

  ```
  assertion failed (===)
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -0
  +1
  ```


  The raw stream around it:

  ```tap
  ok 2 - regenerated meta/type/gadget.ts
  ok 3 - regenerated server/test/test/testGadget.ts
  ok 4 - regenerated browser/test/test/testGadget.flow.ts
  ok 5 - regenerated meta/model/e2eGadgetModel.ts
  ok 6 - every generated test group was registered
  ok 7 - the committed baselines survived the regeneration
  1..7
  ok 1 - the fixtures are regenerated from the templates on every run # time=45.51ms
  
  # Subtest: the realm runs its server and browser tests over the added entity
  not ok 1 - the realm suite exits 0
    ---
    compare: ===
    at:
      fileName: e2e.test.ts
      lineNumber: 179
      columnNumber: 11
      typeName: Test
    stack: |
      Test.<anonymous> (e2e.test.ts:179:11)
    source: >2
              }
  ```

- 🔴 failed **e2e.test.ts › the realm runs its server and browser tests over the added entity › the report records no failing test** — `e2e.test.ts:192`

  ```
  assertion failed (===)
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -0
  +4
  ```


  The raw stream around it:

  ```tap
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,1 @@
      -0
      +1
    ...
  
  ok 2 - no tap failures in the console output
  ok 3 - the tap leg reported into the package (the report holds every runner that did)
  not ok 4 - the report records no failing test
    ---
    compare: ===
    at:
      fileName: e2e.test.ts
      lineNumber: 192
      columnNumber: 11
      typeName: Test
    stack: |
      Test.<anonymous> (e2e.test.ts:192:11)
    source: >2
                  'the tap leg reported into the package (the report holds every runner that did)',
              );
  ```


## blong-sport

- 🟡 flaky **portal.play.ts › portal carries the sport menu** — `intermittent`
  - trace: `traces/d8cfbc9e-ed20-4b45-ad17-ed12246697c6-attachment.zip`
