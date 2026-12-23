# Failed tests

_feasibleone/blong · workflow Build · build #840_

[Full run](https://github.com/feasibleone/blong/actions/runs/51324626512) | [Allure report](index.html)

**10 failing test(s) in 4 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › kafka.test.ts** — `kafka.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T12:12:18.857Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T12:12:19.884Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T12:12:20.054Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5274.679ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-int-adapter
    externalID: vault.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-int-adapter/vault.test.ts
    jobId: 1
  ```

- 🔴 failed **keycloak.test.ts › keycloak.test.ts** — `keycloak.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T12:12:18.857Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T12:12:19.884Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T12:12:20.054Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5274.679ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-int-adapter
    externalID: vault.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-int-adapter/vault.test.ts
    jobId: 1
  ```

- 🔴 failed **mongodb.test.ts › mongodb.test.ts** — `mongodb.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T12:12:18.857Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T12:12:19.884Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T12:12:20.054Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5274.679ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-int-adapter
    externalID: vault.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-int-adapter/vault.test.ts
    jobId: 1
  ```

- 🔴 failed **mysql.test.ts › mysql.test.ts** — `mysql.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T12:12:18.857Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T12:12:19.884Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T12:12:20.054Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5274.679ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-int-adapter
    externalID: vault.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-int-adapter/vault.test.ts
    jobId: 1
  ```

- 🔴 failed **redis.test.ts › redis.test.ts** — `redis.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T12:12:18.857Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T12:12:19.884Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T12:12:20.054Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5274.679ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-int-adapter
    externalID: vault.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-int-adapter/vault.test.ts
    jobId: 1
  ```

- 🔴 failed **s3.test.ts › s3.test.ts** — `s3.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T12:12:18.857Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T12:12:19.884Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T12:12:20.054Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5274.679ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-int-adapter
    externalID: vault.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-int-adapter/vault.test.ts
    jobId: 1
  ```

- 🔴 failed **vault.test.ts › vault.test.ts** — `vault.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T12:12:18.857Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T12:12:19.884Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T12:12:20.054Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5274.679ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-int-adapter
    externalID: vault.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-int-adapter/vault.test.ts
    jobId: 1
  ```


## blong-int-sql

- 🔴 failed **index.test.ts › blong int-sql › mysql schema lifecycle › referencedAndCascade › parent delete is refused while a child references it** — `mysql/test/test/testMysqlSchemaLifecycle.ts:91`

  ```
  simple
  ```


  The raw stream around it:

  ```tap
  at PacketParser.executeStart (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.6_@types+node@24.12.0/node_modules/mysql2/lib/pa…
  at Socket.<anonymous> (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.6_@types+node@24.12.0/node_modules/mysql2/lib/base/conn…
  at Socket.emit (node:events:514:28)
  at addChunk (node:internal/streams/readable:575:12)
  at readableAddChunkPushByteMode (node:internal/streams/readable:526:3)
  at Readable.push (node:internal/streams/readable:406:5)
  2026-12-23T12:11:39.542Z error Watch flow=01MAHD0RG1EA6RYH1YQDRYQHQ3/mysql schema lifecycle#0 intent=test.mysql.schemaLifecycle step referencedAndCascade f…
  step: referencedAndCascade
  reason: parent delete is refused while a child references it
  # Subtest: referencedAndCascade
  not ok 1 - parent delete is refused while a child references it
    ---
    stack: |
      referencedAndCascade (mysql/test/test/testMysqlSchemaLifecycle.ts:91:21)
      executeStepFn (../../core/blong-chain/executor.ts:1005:34)
      Test.<anonymous> (../../core/blong-chain/executor.ts:1174:17)
    at:
      fileName: mysql/test/test/testMysqlSchemaLifecycle.ts
      lineNumber: 91
      columnNumber: 21
      functionName: referencedAndCascade
    type: AssertionError
    generatedMessage: false
  ```


## framework

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-23T11:57:24.843Z warn  SystemDebug systemDebug is enabled — introspection endpoints are active; do not enable in production [lukaot://t/bfa84b83f77…
      2026-12-23T11:57:24.961Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/framework
      2026-12-23T11:57:25.185Z warn  Watch event conformance.problem conformance: handler orchestrator/access.ts: 'handler' does not belong here (a file at the o…
      2026-12-23T11:57:25.247Z warn  Watch event conformance.problem conformance: handler orchestrator/parking.ts: 'handler' does not belong here (a file at the …
      2026-12-23T11:57:25.513Z info  Registry event discovery.summary discovery: [object Object],[object Object],[object Object],[object Object],[object Object],…
      1..0 # no tests found
  not ok 1 - index.test.ts # time=5021.875ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/framework
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/framework/index.test.ts
    exitCode: 1
  ```


## blong-sport

- 🟡 flaky **reference.play.ts › Reference › browse sport sport** — `new`
  - trace: `traces/5ddcd332-ba65-41fc-b491-ced92646bc97-attachment.zip`
