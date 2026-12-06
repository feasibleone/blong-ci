# Failed tests

_feasibleone/blong · workflow Build · build #750_

[Full run](https://github.com/feasibleone/blong/actions/runs/47650219008) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-agent

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      ✖ anAnswerResumesASuspendedSessionExactlyOnce (32.405834ms)
        agentCheckpointMissing: Session fdb1fe5e-4c4e-460a-a39b-8dd400c57190 has no checkpoint to resume from
            at handler (/home/runner/work/blong/blong/core/blong-gogo/src/error.ts:194:35)
            at AdapterBase.agentSessionResume (/home/runner/work/blong/blong/realm/blong-agent/orchestrator/session/agentSessionResume.ts:73:41)
            at process.processTicksAndRejections (node:internal/process/task_queues:104:5)
            at async AdapterBase.agentAnswerReceive (/home/runner/work/blong/blong/realm/blong-agent/orchestrator/answer/agentAnswerReceive.ts:112:30)
            at async answered (/home/runner/work/blong/blong/core/blong-gogo/src/AdapterBase.ts:510:32)
            at async exec (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:347:24)
            at async <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:50:27)
            at async file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/p-queue@9.1.0/node_modules/p-queue/dist/index.js:394:36 {
          sessionId: 'fdb1fe5e-4c4e-460a-a39b-8dd400c57190',
          statusCode: 409,
          type: 'agentCheckpointMissing',
          method: [ 'agent.answer.receive', 'agent.answer.receive' ]
        }
  not ok 1 - index.test.ts # time=24905.275ms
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

