# Failed tests

_feasibleone/blong · workflow Build · build #780_

[Full run](https://github.com/feasibleone/blong/actions/runs/49622063000) | [Allure report](index.html)

**3 failing test(s) in 2 package(s)**

## blong-agent

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      ✖ aNativeSessionRecordsItsEngineIdAndEvents (167.627186ms)
        AssertionError [ERR_ASSERTION]: the native ticket is claimed
            at call (/home/runner/work/blong/blong/core/blong-chain/executor.ts:469:28)
            at Proxy.<anonymous> (/home/runner/work/blong/blong/core/blong-chain/executor.ts:498:44)
            at aNativeSessionRecordsItsEngineIdAndEvents (/home/runner/work/blong/blong/realm/blong-agent/server/test/test/testAgentSession.ts:559:28)
  … 2 line(s) skipped
            at async TestContext.<anonymous> (/home/runner/work/blong/blong/core/blong-chain/executor.ts:1174:17)
            at async Test.run (node:internal/test_runner/test:1409:7)
            at async Test.processPendingSubtests (node:internal/test_runner/test:974:7) {
          generatedMessage: false,
          code: 'ERR_ASSERTION',
          actual: false,
          expected: true,
          operator: '==',
          diff: 'simple'
        }
  not ok 1 - index.test.ts # time=30974.254ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-agent
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.22.3/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-agent/index.test.ts
    jobId: 1
  ```


## blong-sport

- 🔴 failed **portal.play.ts › portal carries the sport menu** — `recurring`
  - trace: `traces/5c5cc755-c0a9-4615-ae62-d3bed47ab4cb-attachment.zip`
- 🟡 flaky **records.play.ts › Documents and awards › create sport award** — `new`
  - trace: `traces/a6aa031e-a220-4e00-9f40-76814fabda68-attachment.zip`
