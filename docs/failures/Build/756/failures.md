# Failed tests

_feasibleone/blong · workflow Build · build #756_

[Full run](https://github.com/feasibleone/blong/actions/runs/48324321581) | [Allure report](index.html)

**3 failing test(s) in 2 package(s)**

## blong-agent

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      ✖ aGateThatIsStoppedDeniesTheToolCall (5.326344ms)
        AssertionError [ERR_ASSERTION]: a session is open to gate
            at call (/home/runner/work/blong/blong/core/blong-chain/executor.ts:469:28)
            at Proxy.<anonymous> (/home/runner/work/blong/blong/core/blong-chain/executor.ts:498:44)
            at aGateThatIsStoppedDeniesTheToolCall (/home/runner/work/blong/blong/realm/blong-agent/server/test/test/testAgentSession.ts:373:28)
  … 2 line(s) skipped
            at async TestContext.<anonymous> (/home/runner/work/blong/blong/core/blong-chain/executor.ts:1174:17)
            at async Test.run (node:internal/test_runner/test:1409:7)
            at async Test.processPendingSubtests (node:internal/test_runner/test:974:7) {
          generatedMessage: false,
          code: 'ERR_ASSERTION',
          actual: '',
          expected: true,
          operator: '==',
          diff: 'simple'
        }
  not ok 15 - test/lukaot.reach.test.ts # time=19802.433ms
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
    jobId: 2
  ```

- 🔴 failed **test/lukaot.reach.test.ts › test/lukaot.reach.test.ts** — `test/lukaot.reach.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      ✖ aGateThatIsStoppedDeniesTheToolCall (5.326344ms)
        AssertionError [ERR_ASSERTION]: a session is open to gate
            at call (/home/runner/work/blong/blong/core/blong-chain/executor.ts:469:28)
            at Proxy.<anonymous> (/home/runner/work/blong/blong/core/blong-chain/executor.ts:498:44)
            at aGateThatIsStoppedDeniesTheToolCall (/home/runner/work/blong/blong/realm/blong-agent/server/test/test/testAgentSession.ts:373:28)
  … 2 line(s) skipped
            at async TestContext.<anonymous> (/home/runner/work/blong/blong/core/blong-chain/executor.ts:1174:17)
            at async Test.run (node:internal/test_runner/test:1409:7)
            at async Test.processPendingSubtests (node:internal/test_runner/test:974:7) {
          generatedMessage: false,
          code: 'ERR_ASSERTION',
          actual: '',
          expected: true,
          operator: '==',
          diff: 'simple'
        }
  not ok 15 - test/lukaot.reach.test.ts # time=19802.433ms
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
    jobId: 2
  ```


## blong-sport

- 🟡 flaky **reference.play.ts › Reference › browse sport sport** — `new`
  - trace: `traces/61318264-cb5c-4405-a673-7cf53a1399a2-attachment.zip`
