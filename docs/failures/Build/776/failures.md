# Failed tests

_feasibleone/blong · workflow Build · build #776_

[Full run](https://github.com/feasibleone/blong/actions/runs/49173233362) | [Allure report](index.html)

**3 failing test(s) in 2 package(s)**

## blong-agent

- 🔴 failed **index.test.ts › timeout!** — `index.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
    writeDropped: 2909
  2026-12-13T23:09:40.319Z info  gateway.meter(redis) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9RTPJ2Z8S932R3XDNEY828N]
    writeDropped: 2909
  2026-12-13T23:09:40.320Z info  gateway.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9RTPJ2Z8S932R3XDNEY828P]
    writeDropped: 2909
  2026-12-13T23:09:40.320Z info  testRealm.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9RTPJ30Z49641BJSVSAFYCK]
    writeDropped: 2909
  2026-12-13T23:09:40.322Z info  ticket.githubWebhook(githubWebhook) event adapter.disconnected [lukaot://t/138199503b3d]
    connection: {"requests":{},"waiting":{}}
    writeDropped: 2909
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=180018.196ms
  not ok 1 - index.test.ts # time=180018.196ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/realm/blong-agent
  ```


## blong-sport

- 🔴 failed **people.play.ts › People › create sport athlete** — `new`
  - trace: `traces/fb410372-ffe4-4da9-85a7-c549ae150347-attachment.zip`
- 🔴 failed **people.play.ts › People › edit sport athlete** — `new`
  - trace: `traces/46ab6ff9-66e9-459d-bf03-f7d2d20e92ec-attachment.zip`
