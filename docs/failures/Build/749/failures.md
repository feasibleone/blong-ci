# Failed tests

_feasibleone/blong · workflow Build · build #749_

[Full run](https://github.com/feasibleone/blong/actions/runs/47643372103) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-agent

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
            at async Test.run (node:internal/test_runner/test:1409:7)
            at async TestExecutor.runInScope (/home/runner/work/blong/blong/core/blong-chain/executor.ts:1172:13)
            at async file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/p-queue@9.1.0/node_modules/p-queue/dist/index.js:394:36 {
          generatedMessage: false,
          code: 'ERR_ASSERTION',
          actual: '01M95KF9K6C6ENTBRZ9F3PFTBM',
          expected: '01M95KF9K6C6ENTBRZ9F3PFTBM',
          operator: '!=',
          diff: 'simple'
        }
  not ok 1 - index.test.ts # time=38891.444ms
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

