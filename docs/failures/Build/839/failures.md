# Failed tests

_feasibleone/blong · workflow Build · build #839_

[Full run](https://github.com/feasibleone/blong/actions/runs/51317014469) | [Allure report](index.html)

**38 failing test(s) in 20 package(s)**

## blong-access

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/realm/blong-access
      2026-12-23T11:30:15.225Z warn  Watch event conformance.problem conformance: handler browser/test/test/testAuthorizationFlow.ts: 'handler' has no allowed pl…
      2026-12-23T11:30:15.231Z warn  Watch event conformance.problem conformance: handler browser/test/test/testSessionFlow.ts: 'handler' has no allowed placemen…
      2026-12-23T11:30:15.638Z info  Registry event discovery.summary discovery: [object Object],[object Object],[object Object] realm(s), [object Object],[objec…
      2026-12-23T11:30:15.640Z warn  Registry event conformance.problem conformance: handler browser/test/test/testAuthorizationFlow.ts: 'handler' has no allowed…
      2026-12-23T11:30:15.641Z warn  Registry event conformance.problem conformance: handler browser/test/test/testSessionFlow.ts: 'handler' has no allowed place…
      1..0 # no tests found
  not ok 2 - index.test.ts # time=6003.347ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-access
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-access/index.test.ts
    jobId: 0
  ```


## blong-blob

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
        cwd: /home/runner/work/blong/blong/realm/blong-blob
      2026-12-23T11:28:52.665Z warn  SystemDebug systemDebug is enabled — introspection endpoints are active; do not enable in production [lukaot://t/bfa84b83f77…
      2026-12-23T11:28:53.953Z warn  Watch event conformance.problem conformance: handler browser/test/test/testAuthorizationFlow.ts: 'handler' has no allowed pl…
      2026-12-23T11:28:53.959Z warn  Watch event conformance.problem conformance: handler browser/test/test/testSessionFlow.ts: 'handler' has no allowed placemen…
      2026-12-23T11:28:54.101Z warn  Watch event conformance.problem conformance: handler browser/test/test/testPortalScope.ts: 'handler' has no allowed placemen…
      2026-12-23T11:28:55.140Z info  Registry event discovery.summary discovery: [object Object],[object Object],[object Object],[object Object] realm(s), [objec…
      2026-12-23T11:28:55.146Z warn  Registry event conformance.problem conformance: handler browser/test/test/testAuthorizationFlow.ts: 'handler' has no allowed…
      2026-12-23T11:28:55.146Z warn  Registry event conformance.problem conformance: handler browser/test/test/testSessionFlow.ts: 'handler' has no allowed place…
      2026-12-23T11:28:55.147Z warn  Registry event conformance.problem conformance: handler browser/test/test/testPortalScope.ts: 'handler' has no allowed place…
      1..0 # no tests found
  not ok 5 - index.test.ts # time=9736.076ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-blob
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-blob/index.test.ts
    jobId: 1
  ```


## blong-cucumber

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-23T11:25:56.846Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/core/blong-cucumber
      2026-12-23T11:25:57.340Z warn  SystemDebug systemDebug is enabled — introspection endpoints are active; do not enable in production [lukaot://t/bfa84b83f77…
      2026-12-23T11:25:57.734Z warn  Watch event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (browser…
      2026-12-23T11:25:57.773Z info  Registry event discovery.summary discovery: [object Object] realm(s), [object Object],[object Object],[object Object],[objec…
      2026-12-23T11:25:57.775Z warn  Registry event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (brow…
      1..0 # no tests found
  not ok 1 - index.test.ts # time=5508.718ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/core/blong-cucumber
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/core/blong-cucumber/index.test.ts
    exitCode: 1
  ```


## blong-dev

- 🔴 failed **src/repo/runtimeImportGuard.test.ts › no deployed source imports another platform package › the artifact carries only its own packages and the image supplies @feasibleone/blong and @feasibleone/blong-fn — inject helpers through lib or reach a published subpath, and keep the reasoning in memory** — `src/repo/runtimeImportGuard.test.ts:180`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,3 @@
  -Array []
  +Array [
  +  "realm/blong-fs/source/testSupport.ts:12:@feasibleone/blong-mle",
  +]
  ```


  The raw stream around it:

  ```tap
  1..1
  ok 2 - the guard reports a package’s source ignored by the root file, not by its own # time=17.823ms
  
  1..2
  # time=155.669ms
  ok 66 - src/repo/ignoredSourceGuard.test.ts # time=155.669ms
  
  # Subtest: src/repo/runtimeImportGuard.test.ts
  # Subtest: no deployed source imports another platform package
  ok 1 - the repository root is above the working directory
  not ok 2 - the artifact carries only its own packages and the image supplies @feasibleone/blong and @feasibleone/blong-fn — inject helpers through lib …
    ---
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,3 @@
      -Array []
      +Array [
      +  "realm/blong-fs/source/testSupport.ts:12:@feasibleone/blong-mle",
      +]
    at:
      fileName: src/repo/runtimeImportGuard.test.ts
      lineNumber: 180
  ```


## blong-eip

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/demo/blong-eip
      2026-12-23T11:25:37.355Z warn  SystemDebug systemDebug is enabled — introspection endpoints are active; do not enable in production [lukaot://t/bfa84b83f77…
      2026-12-23T11:25:37.546Z warn  Watch event conformance.problem conformance: orchestrator test/mockDispatch.ts: 'orchestrator' does not belong here (browser…
      2026-12-23T11:25:37.604Z warn  Watch event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (browser…
      2026-12-23T11:25:37.763Z info  Registry event discovery.summary discovery: [object Object] realm(s), [object Object],[object Object],[object Object],[objec…
      2026-12-23T11:25:37.766Z warn  Registry event conformance.problem conformance: orchestrator test/mockDispatch.ts: 'orchestrator' does not belong here (brow…
      2026-12-23T11:25:37.768Z warn  Registry event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (brow…
      1..0 # no tests found
  not ok 1 - index.test.ts # time=4254.426ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/demo/blong-eip
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/demo/blong-eip/index.test.ts
    exitCode: 1
  ```


## blong-gateway

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-23T11:24:52.285Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/realm/blong-gateway
      2026-12-23T11:24:52.506Z warn  SystemDebug systemDebug is enabled — introspection endpoints are active; do not enable in production [lukaot://t/bfa84b83f77…
      2026-12-23T11:24:53.089Z warn  Watch event conformance.problem conformance: handler browser/test/test/testMeterHttpFlow.ts: 'handler' has no allowed placem…
      2026-12-23T11:24:53.967Z info  Registry event discovery.summary discovery: [object Object],[object Object],[object Object] realm(s), [object Object],[objec…
      2026-12-23T11:24:53.970Z warn  Registry event conformance.problem conformance: handler browser/test/test/testMeterHttpFlow.ts: 'handler' has no allowed pla…
      1..0 # no tests found
  not ok 1 - index.test.ts # time=5444.935ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-gateway
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-gateway/index.test.ts
    exitCode: 1
  ```


## blong-int-adapter

- 🔴 failed **blob.test.ts › blong int-adapter › blob store on s3 › cleanup › getaddrinfo EAI_AGAIN rpc-blob** — `../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js:868`

  The raw stream around it:

  ```tap
  2026-12-23T11:22:53.756Z info  Server listening at http://10.1.0.166:38823 [lukaot://t/66dfd34d2658 p=01MAHA7KDWTCV43XFVDNJDEVC2]
  2026-12-23T11:22:53.757Z info  Server listening at http://172.18.0.1:38823 [lukaot://t/66dfd34d2658 p=01MAHA7KDWTCV43XFVDNJDEVC3]
  2026-12-23T11:22:53.758Z warn  gateway gateway listening at random port 38823 [lukaot://t/9d26c0d66b06 p=01MAHA7KDXSPPDZ1RQHYYCCK99]
  2026-12-23T11:22:53.951Z warn  RpcClientImpl event remote.methodNotFound flow=01MAHA7KHNYMQM9QCVCNQGNKCZ/blob store on s3#0 leg=blob.upload.prepare#1 inten…
  2026-12-23T11:22:53.982Z error Watch flow=01MAHA7KHNYMQM9QCVCNQGNKCZ/blob store on s3#0 intent=test.blobStorageS3 step upload failed: getaddrinfo EAI_AGAIN…
  step: upload
  reason: getaddrinfo EAI_AGAIN rpc-blob
  # Subtest: blong int-adapter
  # Subtest: blob store on s3
  # Subtest: upload
  not ok 1 - getaddrinfo EAI_AGAIN rpc-blob
    ---
    stack: |
      ClientRequest.<anonymous> (../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js:868:107)
    at:
      fileName: ../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js
      lineNumber: 868
      columnNumber: 107
      typeName: ClientRequest
      methodName: <anonymous>
      functionName: ClientRequest.<anonymous>
    type: RequestError
    code: EAI_AGAIN
  ```

- 🔴 failed **blob.test.ts › blong int-adapter › blob store on s3 › missing › getaddrinfo EAI_AGAIN rpc-blob** — `../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js:868`

  The raw stream around it:

  ```tap
  2026-12-23T11:22:53.756Z info  Server listening at http://10.1.0.166:38823 [lukaot://t/66dfd34d2658 p=01MAHA7KDWTCV43XFVDNJDEVC2]
  2026-12-23T11:22:53.757Z info  Server listening at http://172.18.0.1:38823 [lukaot://t/66dfd34d2658 p=01MAHA7KDWTCV43XFVDNJDEVC3]
  2026-12-23T11:22:53.758Z warn  gateway gateway listening at random port 38823 [lukaot://t/9d26c0d66b06 p=01MAHA7KDXSPPDZ1RQHYYCCK99]
  2026-12-23T11:22:53.951Z warn  RpcClientImpl event remote.methodNotFound flow=01MAHA7KHNYMQM9QCVCNQGNKCZ/blob store on s3#0 leg=blob.upload.prepare#1 inten…
  2026-12-23T11:22:53.982Z error Watch flow=01MAHA7KHNYMQM9QCVCNQGNKCZ/blob store on s3#0 intent=test.blobStorageS3 step upload failed: getaddrinfo EAI_AGAIN…
  step: upload
  reason: getaddrinfo EAI_AGAIN rpc-blob
  # Subtest: blong int-adapter
  # Subtest: blob store on s3
  # Subtest: upload
  not ok 1 - getaddrinfo EAI_AGAIN rpc-blob
    ---
    stack: |
      ClientRequest.<anonymous> (../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js:868:107)
    at:
      fileName: ../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js
      lineNumber: 868
      columnNumber: 107
      typeName: ClientRequest
      methodName: <anonymous>
      functionName: ClientRequest.<anonymous>
    type: RequestError
    code: EAI_AGAIN
  ```

- 🔴 failed **blob.test.ts › blong int-adapter › blob store on s3 › read › getaddrinfo EAI_AGAIN rpc-blob** — `../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js:868`

  The raw stream around it:

  ```tap
  2026-12-23T11:22:53.756Z info  Server listening at http://10.1.0.166:38823 [lukaot://t/66dfd34d2658 p=01MAHA7KDWTCV43XFVDNJDEVC2]
  2026-12-23T11:22:53.757Z info  Server listening at http://172.18.0.1:38823 [lukaot://t/66dfd34d2658 p=01MAHA7KDWTCV43XFVDNJDEVC3]
  2026-12-23T11:22:53.758Z warn  gateway gateway listening at random port 38823 [lukaot://t/9d26c0d66b06 p=01MAHA7KDXSPPDZ1RQHYYCCK99]
  2026-12-23T11:22:53.951Z warn  RpcClientImpl event remote.methodNotFound flow=01MAHA7KHNYMQM9QCVCNQGNKCZ/blob store on s3#0 leg=blob.upload.prepare#1 inten…
  2026-12-23T11:22:53.982Z error Watch flow=01MAHA7KHNYMQM9QCVCNQGNKCZ/blob store on s3#0 intent=test.blobStorageS3 step upload failed: getaddrinfo EAI_AGAIN…
  step: upload
  reason: getaddrinfo EAI_AGAIN rpc-blob
  # Subtest: blong int-adapter
  # Subtest: blob store on s3
  # Subtest: upload
  not ok 1 - getaddrinfo EAI_AGAIN rpc-blob
    ---
    stack: |
      ClientRequest.<anonymous> (../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js:868:107)
    at:
      fileName: ../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js
      lineNumber: 868
      columnNumber: 107
      typeName: ClientRequest
      methodName: <anonymous>
      functionName: ClientRequest.<anonymous>
    type: RequestError
    code: EAI_AGAIN
  ```

- 🔴 failed **blob.test.ts › blong int-adapter › blob store on s3 › record › getaddrinfo EAI_AGAIN rpc-blob** — `../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js:868`

  The raw stream around it:

  ```tap
  2026-12-23T11:22:53.756Z info  Server listening at http://10.1.0.166:38823 [lukaot://t/66dfd34d2658 p=01MAHA7KDWTCV43XFVDNJDEVC2]
  2026-12-23T11:22:53.757Z info  Server listening at http://172.18.0.1:38823 [lukaot://t/66dfd34d2658 p=01MAHA7KDWTCV43XFVDNJDEVC3]
  2026-12-23T11:22:53.758Z warn  gateway gateway listening at random port 38823 [lukaot://t/9d26c0d66b06 p=01MAHA7KDXSPPDZ1RQHYYCCK99]
  2026-12-23T11:22:53.951Z warn  RpcClientImpl event remote.methodNotFound flow=01MAHA7KHNYMQM9QCVCNQGNKCZ/blob store on s3#0 leg=blob.upload.prepare#1 inten…
  2026-12-23T11:22:53.982Z error Watch flow=01MAHA7KHNYMQM9QCVCNQGNKCZ/blob store on s3#0 intent=test.blobStorageS3 step upload failed: getaddrinfo EAI_AGAIN…
  step: upload
  reason: getaddrinfo EAI_AGAIN rpc-blob
  # Subtest: blong int-adapter
  # Subtest: blob store on s3
  # Subtest: upload
  not ok 1 - getaddrinfo EAI_AGAIN rpc-blob
    ---
    stack: |
      ClientRequest.<anonymous> (../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js:868:107)
    at:
      fileName: ../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js
      lineNumber: 868
      columnNumber: 107
      typeName: ClientRequest
      methodName: <anonymous>
      functionName: ClientRequest.<anonymous>
    type: RequestError
    code: EAI_AGAIN
  ```

- 🔴 failed **blob.test.ts › blong int-adapter › blob store on s3 › remove › getaddrinfo EAI_AGAIN rpc-blob** — `../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js:868`

  The raw stream around it:

  ```tap
  2026-12-23T11:22:53.756Z info  Server listening at http://10.1.0.166:38823 [lukaot://t/66dfd34d2658 p=01MAHA7KDWTCV43XFVDNJDEVC2]
  2026-12-23T11:22:53.757Z info  Server listening at http://172.18.0.1:38823 [lukaot://t/66dfd34d2658 p=01MAHA7KDWTCV43XFVDNJDEVC3]
  2026-12-23T11:22:53.758Z warn  gateway gateway listening at random port 38823 [lukaot://t/9d26c0d66b06 p=01MAHA7KDXSPPDZ1RQHYYCCK99]
  2026-12-23T11:22:53.951Z warn  RpcClientImpl event remote.methodNotFound flow=01MAHA7KHNYMQM9QCVCNQGNKCZ/blob store on s3#0 leg=blob.upload.prepare#1 inten…
  2026-12-23T11:22:53.982Z error Watch flow=01MAHA7KHNYMQM9QCVCNQGNKCZ/blob store on s3#0 intent=test.blobStorageS3 step upload failed: getaddrinfo EAI_AGAIN…
  step: upload
  reason: getaddrinfo EAI_AGAIN rpc-blob
  # Subtest: blong int-adapter
  # Subtest: blob store on s3
  # Subtest: upload
  not ok 1 - getaddrinfo EAI_AGAIN rpc-blob
    ---
    stack: |
      ClientRequest.<anonymous> (../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js:868:107)
    at:
      fileName: ../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js
      lineNumber: 868
      columnNumber: 107
      typeName: ClientRequest
      methodName: <anonymous>
      functionName: ClientRequest.<anonymous>
    type: RequestError
    code: EAI_AGAIN
  ```

- 🔴 failed **blob.test.ts › blong int-adapter › blob store on s3 › upload › getaddrinfo EAI_AGAIN rpc-blob** — `../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js:868`

  The raw stream around it:

  ```tap
  2026-12-23T11:22:53.756Z info  Server listening at http://10.1.0.166:38823 [lukaot://t/66dfd34d2658 p=01MAHA7KDWTCV43XFVDNJDEVC2]
  2026-12-23T11:22:53.757Z info  Server listening at http://172.18.0.1:38823 [lukaot://t/66dfd34d2658 p=01MAHA7KDWTCV43XFVDNJDEVC3]
  2026-12-23T11:22:53.758Z warn  gateway gateway listening at random port 38823 [lukaot://t/9d26c0d66b06 p=01MAHA7KDXSPPDZ1RQHYYCCK99]
  2026-12-23T11:22:53.951Z warn  RpcClientImpl event remote.methodNotFound flow=01MAHA7KHNYMQM9QCVCNQGNKCZ/blob store on s3#0 leg=blob.upload.prepare#1 inten…
  2026-12-23T11:22:53.982Z error Watch flow=01MAHA7KHNYMQM9QCVCNQGNKCZ/blob store on s3#0 intent=test.blobStorageS3 step upload failed: getaddrinfo EAI_AGAIN…
  step: upload
  reason: getaddrinfo EAI_AGAIN rpc-blob
  # Subtest: blong int-adapter
  # Subtest: blob store on s3
  # Subtest: upload
  not ok 1 - getaddrinfo EAI_AGAIN rpc-blob
    ---
    stack: |
      ClientRequest.<anonymous> (../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js:868:107)
    at:
      fileName: ../../common/temp/node_modules/.pnpm/got@14.6.6/node_modules/got/dist/source/core/index.js
      lineNumber: 868
      columnNumber: 107
      typeName: ClientRequest
      methodName: <anonymous>
      functionName: ClientRequest.<anonymous>
    type: RequestError
    code: EAI_AGAIN
  ```

- 🔴 failed **kafka.test.ts › kafka.test.ts** — `kafka.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T11:23:13.371Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T11:23:14.451Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T11:23:14.695Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      2026-12-23T11:23:14.696Z warn  Registry event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5886.041ms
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
    jobId: 0
  ```

- 🔴 failed **keycloak.test.ts › keycloak.test.ts** — `keycloak.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T11:23:13.371Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T11:23:14.451Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T11:23:14.695Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      2026-12-23T11:23:14.696Z warn  Registry event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5886.041ms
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
    jobId: 0
  ```

- 🔴 failed **mongodb.test.ts › mongodb.test.ts** — `mongodb.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T11:23:13.371Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T11:23:14.451Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T11:23:14.695Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      2026-12-23T11:23:14.696Z warn  Registry event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5886.041ms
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
    jobId: 0
  ```

- 🔴 failed **mysql.test.ts › mysql.test.ts** — `mysql.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T11:23:13.371Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T11:23:14.451Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T11:23:14.695Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      2026-12-23T11:23:14.696Z warn  Registry event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5886.041ms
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
    jobId: 0
  ```

- 🔴 failed **redis.test.ts › redis.test.ts** — `redis.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T11:23:13.371Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T11:23:14.451Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T11:23:14.695Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      2026-12-23T11:23:14.696Z warn  Registry event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5886.041ms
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
    jobId: 0
  ```

- 🔴 failed **s3.test.ts › s3.test.ts** — `s3.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T11:23:13.371Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T11:23:14.451Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T11:23:14.695Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      2026-12-23T11:23:14.696Z warn  Registry event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5886.041ms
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
    jobId: 0
  ```

- 🔴 failed **vault.test.ts › vault.test.ts** — `vault.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: vault.test.ts
      2026-12-23T11:23:13.371Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-adapter
      2026-12-23T11:23:14.451Z warn  Watch event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put in…
      2026-12-23T11:23:14.695Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      2026-12-23T11:23:14.696Z warn  Registry event conformance.problem conformance: plain-module test/fixtures/secret.ts: probably a generic source code was put…
      1..0 # no tests found
  not ok 11 - vault.test.ts # time=5886.041ms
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
    jobId: 0
  ```


## blong-int-runtime

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-23T11:22:38.591Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-runtime
      2026-12-23T11:22:38.966Z warn  SystemDebug systemDebug is enabled — introspection endpoints are active; do not enable in production [lukaot://t/bfa84b83f77…
      2026-12-23T11:22:39.302Z warn  Watch event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (browser…
      2026-12-23T11:22:39.399Z info  Registry event discovery.summary discovery: [object Object] realm(s), [object Object],[object Object],[object Object],[objec…
      2026-12-23T11:22:39.401Z warn  Registry event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (brow…
      1..0 # no tests found
  not ok 1 - index.test.ts # time=4499.071ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-int-runtime
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-int-runtime/index.test.ts
    exitCode: 1
  ```


## blong-int-sql

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-int-sql
      2026-12-23T11:22:32.558Z warn  SystemDebug systemDebug is enabled — introspection endpoints are active; do not enable in production [lukaot://t/bfa84b83f77…
      2026-12-23T11:22:32.859Z warn  Watch event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (browser…
      2026-12-23T11:22:32.895Z warn  Watch event conformance.problem conformance: plain-module adapter/sql/withDeadlockTimeout.ts: probably a generic source code…
      2026-12-23T11:22:33.265Z info  Registry event discovery.summary discovery: [object Object] realm(s), [object Object],[object Object],[object Object],[objec…
      2026-12-23T11:22:33.266Z warn  Registry event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (brow…
      2026-12-23T11:22:33.267Z warn  Registry event conformance.problem conformance: plain-module adapter/sql/withDeadlockTimeout.ts: probably a generic source c…
      1..0 # no tests found
  not ok 1 - index.test.ts # time=4706.657ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-int-sql
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-int-sql/index.test.ts
    exitCode: 1
  ```


## blong-kopi

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
        argv: []
        cwd: /home/runner/work/blong/blong/core/blong-kopi
      2026-12-23T11:22:26.964Z warn  Watch event conformance.problem conformance: handler browser/test/test/testAuthorizationFlow.ts: 'handler' has no allowed pl…
      2026-12-23T11:22:26.972Z warn  Watch event conformance.problem conformance: handler browser/test/test/testSessionFlow.ts: 'handler' has no allowed placemen…
      2026-12-23T11:22:27.008Z warn  Watch event conformance.problem conformance: handler browser/test/test/test$Object.flow.ts: 'handler' has no allowed placeme…
      2026-12-23T11:22:27.236Z info  Registry event discovery.summary discovery: [object Object],[object Object],[object Object],[object Object] realm(s), [objec…
      2026-12-23T11:22:27.238Z warn  Registry event conformance.problem conformance: handler browser/test/test/testAuthorizationFlow.ts: 'handler' has no allowed…
      2026-12-23T11:22:27.238Z warn  Registry event conformance.problem conformance: handler browser/test/test/testSessionFlow.ts: 'handler' has no allowed place…
      2026-12-23T11:22:27.238Z warn  Registry event conformance.problem conformance: handler browser/test/test/test$Object.flow.ts: 'handler' has no allowed plac…
      1..0 # no tests found
  not ok 1 - index.test.ts # time=4264.633ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/core/blong-kopi
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/core/blong-kopi/index.test.ts
    exitCode: 1
  ```


## blong-kukum

- 🔴 failed **e2e.test.ts › the realm runs its server and browser tests over the added entity › the added browser group ran** — `e2e.test.ts:196`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -/e2e flow browser › addGadget$/m
  +"# e2e-realm: 0 passed, 1 failed (1 total)"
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
      @@ -1,1 +1,1 @@
      -/e2e flow browser › addGadget$/m
      +"# e2e-realm: 0 passed, 1 failed (1 total)"
    at:
      fileName: e2e.test.ts
      lineNumber: 196
      columnNumber: 11
      typeName: Test
  ```

- 🔴 failed **e2e.test.ts › the realm runs its server and browser tests over the added entity › the added server test ran: add** — `e2e.test.ts:194`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -/(^| › )addGadget$/m
  +"# e2e-realm: 0 passed, 1 failed (1 total)"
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
      +1
    ...
  
  not ok 5 - the added server test ran: add
    ---
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,1 @@
      -/(^| › )addGadget$/m
      +"# e2e-realm: 0 passed, 1 failed (1 total)"
    at:
      fileName: e2e.test.ts
      lineNumber: 194
      columnNumber: 11
      typeName: Test
  ```

- 🔴 failed **e2e.test.ts › the realm runs its server and browser tests over the added entity › the added server test ran: find** — `e2e.test.ts:195`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -/(^| › )findGadget$/m
  +"# e2e-realm: 0 passed, 1 failed (1 total)"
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
      @@ -1,1 +1,1 @@
      -/(^| › )findGadget$/m
      +"# e2e-realm: 0 passed, 1 failed (1 total)"
    at:
      fileName: e2e.test.ts
      lineNumber: 195
      columnNumber: 11
      typeName: Test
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
  ok 1 - the fixtures are regenerated from the templates on every run # time=34.815ms
  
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
  +1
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


## blong-party

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-23T11:19:21.808Z warn  Registry event conformance.problem conformance: lib browser/test/test/aclFixture.ts: 'lib' has no allowed placement in 'brow…
      2026-12-23T11:19:21.808Z warn  Registry event conformance.problem conformance: lib browser/test/test/aclMatrix.ts: 'lib' has no allowed placement in 'brows…
      2026-12-23T11:19:21.809Z warn  Registry event conformance.problem conformance: lib browser/test/test/aclSteps.ts: 'lib' has no allowed placement in 'browse…
      2026-12-23T11:19:21.809Z warn  Registry event conformance.problem conformance: handler browser/test/test/testAclDiagnostics.ts: 'handler' has no allowed pl…
      2026-12-23T11:19:21.810Z warn  Registry event conformance.problem conformance: handler browser/test/test/testAclMatrix.ts: 'handler' has no allowed placeme…
      2026-12-23T11:19:21.810Z warn  Registry event conformance.problem conformance: handler browser/test/test/testAclMatrixApplication.ts: 'handler' has no allo…
      2026-12-23T11:19:21.810Z warn  Registry event conformance.problem conformance: handler browser/test/test/testAclMatrixService.ts: 'handler' has no allowed …
      2026-12-23T11:19:21.810Z warn  Registry event conformance.problem conformance: handler browser/test/test/testPhoto.ts: 'handler' has no allowed placement i…
      2026-12-23T11:19:21.810Z warn  Registry event conformance.problem conformance: handler browser/test/test/testRegistrationFlow.ts: 'handler' has no allowed …
      1..0 # no tests found
  not ok 1 - index.test.ts # time=8507.777ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-party
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-party/index.test.ts
    exitCode: 1
  ```


## blong-realm

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
          test('the blong.doc model declares the API docs card page', async t => {
  
          ^
              const build = (modelFactory as unknown as () => () => Promise<DocModel>)();
              const spec = await build();
        ...
  
      1..1
      # time=109.434ms
  not ok 2 - meta/model/blongDocModel.test.ts # time=109.434ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/core/blong-realm
    externalID: meta/model/blongDocModel.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/core/blong-realm/meta/model/blongDocModel.test.ts
    jobId: 2
  ```

- 🔴 failed **meta/model/blongDocModel.test.ts › the blong.doc model declares the API docs card page › should be equal** — `meta/model/blongDocModel.test.ts:34`

  ```
  assertion failed (===)
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -docName
  +doc.docName
  ```


  The raw stream around it:

  ```tap
  # Subtest: meta/model/blongDocModel.test.ts
  # Subtest: the blong.doc model declares the API docs card page
  ok 1 - should be equal
  ok 2 - should be equal
  ok 3 - should be equal
  ok 4 - should be equal
  ok 5 - should be equal
  ok 6 - should be equal
  ok 7 - should be equal
  not ok 8 - should be equal
    ---
    compare: ===
    at:
      fileName: meta/model/blongDocModel.test.ts
      lineNumber: 34
      columnNumber: 7
      typeName: Test
    stack: |
      Test.<anonymous> (meta/model/blongDocModel.test.ts:34:7)
    source: |2
          t.equal(spec.menu?.icon, 'pi pi-book');
          t.equal(spec.keyField, 'docId');
  ```


## blong-sim-api

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-23T11:19:00.158Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-sim-api
      2026-12-23T11:19:00.581Z warn  SystemDebug systemDebug is enabled — introspection endpoints are active; do not enable in production [lukaot://t/bfa84b83f77…
      2026-12-23T11:19:01.013Z warn  Watch event conformance.problem conformance: orchestrator server/test/testDispatch.ts: 'orchestrator' does not belong here (…
      2026-12-23T11:19:01.037Z info  Registry event discovery.summary discovery: [object Object],[object Object] realm(s), [object Object],[object Object],[objec…
      2026-12-23T11:19:01.038Z warn  Registry event conformance.problem conformance: orchestrator server/test/testDispatch.ts: 'orchestrator' does not belong her…
      1..0 # no tests found
  not ok 1 - index.test.ts # time=5879.728ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-sim-api
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-sim-api/index.test.ts
    jobId: 1
  ```


## blong-sim-tcp

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-23T11:18:52.270Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-sim-tcp
      2026-12-23T11:18:52.682Z warn  SystemDebug systemDebug is enabled — introspection endpoints are active; do not enable in production [lukaot://t/bfa84b83f77…
      2026-12-23T11:18:53.337Z warn  Watch event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (browser…
      2026-12-23T11:18:53.385Z info  Registry event discovery.summary discovery: [object Object] realm(s), [object Object],[object Object],[object Object],[objec…
      2026-12-23T11:18:53.387Z warn  Registry event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (brow…
      1..0 # no tests found
  not ok 1 - index.test.ts # time=5688.821ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-sim-tcp
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-sim-tcp/index.test.ts
    exitCode: 1
  ```


## blong-sport

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      [mock-google] listening on http://localhost:9350
      2026-12-23T11:18:44.229Z warn  server operation "start blob" took 1338ms [lukaot://t/b3bc4faa98b9]
        label: start blob
        elapsedMs: 1338
        progress: {"done":1,"total":1}
      2026-12-23T11:18:45.572Z info  Registry event discovery.summary discovery: [object Object],[object Object],[object Object],[object Object] realm(s), [objec…
      2026-12-23T11:18:45.574Z warn  Registry event conformance.problem conformance: handler browser/test/test/testAuthorizationFlow.ts: 'handler' has no allowed…
      2026-12-23T11:18:45.575Z warn  Registry event conformance.problem conformance: handler browser/test/test/testSessionFlow.ts: 'handler' has no allowed place…
      2026-12-23T11:18:45.575Z warn  Registry event conformance.problem conformance: handler browser/test/test/testAthlete.flow.ts: 'handler' has no allowed plac…
      1..0 # no tests found
  not ok 1 - index.test.ts # time=11740.621ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-sport
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-sport/index.test.ts
    exitCode: 1
  ```


## blong-ticket

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
        argv: []
        cwd: /home/runner/work/blong/blong/realm/blong-ticket
      2026-12-23T11:17:34.980Z warn  Watch event conformance.problem conformance: handler browser/test/test/testAuthorizationFlow.ts: 'handler' has no allowed pl…
      2026-12-23T11:17:35.012Z warn  Watch event conformance.problem conformance: handler browser/test/test/testSessionFlow.ts: 'handler' has no allowed placemen…
      2026-12-23T11:17:35.064Z warn  Watch event conformance.problem conformance: handler browser/test/test/testTicket.flow.ts: 'handler' has no allowed placemen…
      2026-12-23T11:17:36.343Z info  Registry event discovery.summary discovery: [object Object],[object Object],[object Object],[object Object] realm(s), [objec…
      2026-12-23T11:17:36.345Z warn  Registry event conformance.problem conformance: handler browser/test/test/testAuthorizationFlow.ts: 'handler' has no allowed…
      2026-12-23T11:17:36.346Z warn  Registry event conformance.problem conformance: handler browser/test/test/testSessionFlow.ts: 'handler' has no allowed place…
      2026-12-23T11:17:36.346Z warn  Registry event conformance.problem conformance: handler browser/test/test/testTicket.flow.ts: 'handler' has no allowed place…
      1..0 # no tests found
  not ok 1 - index.test.ts # time=6493.761ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-ticket
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-ticket/index.test.ts
    jobId: 1
  ```


## config-hot-reload

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-23T11:17:21.504Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/core/config-hot-reload
      2026-12-23T11:17:21.888Z warn  SystemDebug systemDebug is enabled — introspection endpoints are active; do not enable in production [lukaot://t/bfa84b83f77…
      2026-12-23T11:17:22.318Z warn  Watch event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (browser…
      2026-12-23T11:17:22.421Z info  Registry event discovery.summary discovery: [object Object] realm(s), [object Object],[object Object],[object Object],[objec…
      2026-12-23T11:17:22.423Z warn  Registry event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (brow…
      1..0 # no tests found
  not ok 1 - index.test.ts # time=4795.848ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/core/config-hot-reload
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/core/config-hot-reload/index.test.ts
    exitCode: 1
  ```


## framework

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: nscfg/index.test.ts
      2026-12-23T11:16:15.514Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/framework
      2026-12-23T11:16:16.026Z warn  Watch event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (browser…
      2026-12-23T11:16:16.042Z info  Registry event discovery.summary discovery: [object Object] realm(s), [object Object],[object Object],[object Object],[objec…
      2026-12-23T11:16:16.043Z warn  Registry event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (brow…
      1..0 # no tests found
  not ok 2 - nscfg/index.test.ts # time=4817.895ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/framework
    externalID: nscfg/index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/framework/nscfg/index.test.ts
    exitCode: 1
  ```

- 🔴 failed **nscfg/index.test.ts › nscfg/index.test.ts** — `nscfg/index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: nscfg/index.test.ts
      2026-12-23T11:16:15.514Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/framework
      2026-12-23T11:16:16.026Z warn  Watch event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (browser…
      2026-12-23T11:16:16.042Z info  Registry event discovery.summary discovery: [object Object] realm(s), [object Object],[object Object],[object Object],[objec…
      2026-12-23T11:16:16.043Z warn  Registry event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (brow…
      1..0 # no tests found
  not ok 2 - nscfg/index.test.ts # time=4817.895ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/framework
    externalID: nscfg/index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/framework/nscfg/index.test.ts
    exitCode: 1
  ```


## handler-test-poc

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/demo/handler-test-poc
      2026-12-23T11:17:15.258Z warn  SystemDebug systemDebug is enabled — introspection endpoints are active; do not enable in production [lukaot://t/bfa84b83f77…
      2026-12-23T11:17:15.927Z warn  Watch event conformance.problem conformance: orchestrator test/mockDispatch.ts: 'orchestrator' does not belong here (browser…
      2026-12-23T11:17:16.030Z warn  Watch event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (browser…
      2026-12-23T11:17:16.309Z info  Registry event discovery.summary discovery: [object Object],[object Object],[object Object] realm(s), [object Object],[objec…
      2026-12-23T11:17:16.311Z warn  Registry event conformance.problem conformance: orchestrator test/mockDispatch.ts: 'orchestrator' does not belong here (brow…
      2026-12-23T11:17:16.312Z warn  Registry event conformance.problem conformance: orchestrator test/testDispatch.ts: 'orchestrator' does not belong here (brow…
      1..0 # no tests found
  not ok 1 - index.test.ts # time=5488.207ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/demo/handler-test-poc
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/demo/handler-test-poc/index.test.ts
    exitCode: 1
  ```

