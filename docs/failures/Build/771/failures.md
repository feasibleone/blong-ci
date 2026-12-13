# Failed tests

_feasibleone/blong · workflow Build · build #771_

[Full run](https://github.com/feasibleone/blong/actions/runs/49045472009) | [Allure report](index.html)

**3 failing test(s) in 2 package(s)**

## blong-agent

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      ✖ aWaitingAnswerIsResumedAndAnnounced (28.854855ms)
        agentSessionNotFound: Session undefined does not exist
            at handler (/home/runner/work/blong/blong/core/blong-gogo/src/error.ts:194:35)
            at AdapterBase.agentSessionSuspend (/home/runner/work/blong/blong/realm/blong-agent/orchestrator/session/agentSessionSuspend.ts:46:39)
            at process.processTicksAndRejections (node:internal/process/task_queues:104:5)
            at async answered (/home/runner/work/blong/blong/core/blong-gogo/src/AdapterBase.ts:510:32)
            at async exec (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:347:24)
            at async <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:50:27)
            at async file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/p-queue@9.1.0/node_modules/p-queue/dist/index.js:394:36 {
          sessionId: 'undefined',
          statusCode: 404,
          type: 'agentSessionNotFound',
          method: [ 'agent.session.suspend', 'agent.session.suspend' ]
        }
  not ok 17 - test/lukaot.reach.test.ts # time=47486.547ms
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

- 🔴 failed **test/lukaot.reach.test.ts › test/lukaot.reach.test.ts** — `test/lukaot.reach.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      ✖ aWaitingAnswerIsResumedAndAnnounced (28.854855ms)
        agentSessionNotFound: Session undefined does not exist
            at handler (/home/runner/work/blong/blong/core/blong-gogo/src/error.ts:194:35)
            at AdapterBase.agentSessionSuspend (/home/runner/work/blong/blong/realm/blong-agent/orchestrator/session/agentSessionSuspend.ts:46:39)
            at process.processTicksAndRejections (node:internal/process/task_queues:104:5)
            at async answered (/home/runner/work/blong/blong/core/blong-gogo/src/AdapterBase.ts:510:32)
            at async exec (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:347:24)
            at async <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:50:27)
            at async file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/p-queue@9.1.0/node_modules/p-queue/dist/index.js:394:36 {
          sessionId: 'undefined',
          statusCode: 404,
          type: 'agentSessionNotFound',
          method: [ 'agent.session.suspend', 'agent.session.suspend' ]
        }
  not ok 17 - test/lukaot.reach.test.ts # time=47486.547ms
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

- 🟡 flaky **people.play.ts › People › create sport athlete** — `new`
  - trace: `traces/49993846-29d7-4e9e-8d38-63df407c8bee-attachment.zip`
