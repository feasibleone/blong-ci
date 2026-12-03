# Failed tests

_feasibleone/blong · workflow Build · build #739_

[Full run](https://github.com/feasibleone/blong/actions/runs/47102996836) | [Allure report](index.html)

**4 failing test(s) in 3 package(s)**

## blong-agent

- 🔴 failed **test/lukaot.reach.test.ts › test/lukaot.reach.test.ts** — `test/lukaot.reach.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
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
  not ok 14 - test/lukaot.reach.test.ts # time=19498.863ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-agent
    externalID: test/lukaot.reach.test.ts
    command: /opt/hostedtoolcache/node/24.22.3/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-agent/test/lukaot.reach.test.ts
    jobId: 0
  ```


## blong-sport

- 🔴 failed **portal.play.ts › portal carries the sport menu** — `new`
  - trace: `traces/8dd6528d-fb91-4614-91b9-60554a580280-attachment.zip`
- 🟡 flaky **documentFile.play.ts › Sport document file › attaches a PDF, serves it back, and removes it** — `new`
  - trace: `traces/a767ec8d-228e-483d-b901-33b064e967c0-attachment.zip`

## blong-party

- 🟡 flaky **profile.play.ts › Party user profile › shows personal details and allows editing the profile and password** — `new`
  - trace: `traces/92d96ea4-ff12-42be-8764-812aad429505-attachment.zip`
