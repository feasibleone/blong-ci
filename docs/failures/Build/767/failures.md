# Failed tests

_feasibleone/blong · workflow Build · build #767_

[Full run](https://github.com/feasibleone/blong/actions/runs/48987352273) | [Allure report](index.html)

**3 failing test(s) in 3 package(s)**

## blong-agent

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      ✖ aNativeSessionRecordsItsEngineIdAndEvents (104.335863ms)
        AssertionError [ERR_ASSERTION]: the native ticket is claimed
            at call (/home/runner/work/blong/blong/core/blong-chain/executor.ts:469:28)
            at Proxy.<anonymous> (/home/runner/work/blong/blong/core/blong-chain/executor.ts:498:44)
            at aNativeSessionRecordsItsEngineIdAndEvents (/home/runner/work/blong/blong/realm/blong-agent/server/test/test/testAgentSession.ts:478:28)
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
  not ok 1 - index.test.ts # time=46878.001ms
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


## blong-party

- 🟡 flaky **profile.play.ts › Party user profile › shows personal details and allows editing the profile and password** — `new`
  - trace: `traces/a19951c6-44b5-4882-94e7-3edebcf72fb6-attachment.zip`

## blong-sport

- 🟡 flaky **portal.play.ts › portal carries the sport menu** — `new`
  - trace: `traces/ea8283a9-e7d6-43be-a3aa-f718723336dc-attachment.zip`
