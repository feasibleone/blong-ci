# Failed tests

_feasibleone/blong · workflow Build · build #738_

[Full run](https://github.com/feasibleone/blong/actions/runs/47091924396) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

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
  not ok 14 - test/lukaot.reach.test.ts # time=16089.117ms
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

- 🟡 flaky **olympic.play.ts › Olympic › create sport cycle** — `new`
  - trace: `traces/a1d00fef-6a6b-4bc9-a0a7-64e011194669-attachment.zip`
