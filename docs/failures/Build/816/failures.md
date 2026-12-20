# Failed tests

_feasibleone/blong · workflow Build · build #816_

[Full run](https://github.com/feasibleone/blong/actions/runs/50616350562) | [Allure report](index.html)

**6 failing test(s) in 4 package(s)**

## blong-access

- 🔴 failed **matrix.play.ts › Access Role · Record Access matrix › edit access role** — `new`
  - trace: `traces/a36d0b36-e8d9-45f6-84fe-4caa99168160-attachment.zip`
- 🔴 failed **role.play.ts › Access Role › edit access role** — `new`
  - trace: `traces/44874982-b26b-4655-83bc-62058bd71510-attachment.zip`
- 🔴 failed **user.play.ts › Access User › edit access user** — `new`
  - trace: `traces/8bab857c-d062-4beb-8381-5880c7e18cb2-attachment.zip`

## blong-agent

- 🔴 failed **index.test.ts › timeout!** — `index.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
    writeDropped: 4214
  2026-12-20T11:31:59.450Z info  gateway.meter(redis) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA9KJ3ATV5XN8Q8S58MGDQ07]
    writeDropped: 4214
  2026-12-20T11:31:59.450Z info  gateway.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA9KJ3ATV5XN8Q8S58MGDQ08]
    writeDropped: 4214
  2026-12-20T11:31:59.450Z info  testRealm.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01MA9KJ3ATV5XN8Q8S58MGDQ09]
    writeDropped: 4214
  2026-12-20T11:31:59.451Z info  ticket.githubWebhook(githubWebhook) event adapter.disconnected [lukaot://t/138199503b3d]
    connection: {"requests":{},"waiting":{}}
    writeDropped: 4214
  not ok 3 - timeout!
    ---
    signal: null
    expired: TAP
    test: TAP
    ...
  
  1..3
  # time=180037.333ms
  not ok 1 - index.test.ts # time=180037.333ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/realm/blong-agent
  ```


## blong-commander

- 🔴 failed **explore.play.ts › keycloak-dev — realms and users** — `new`
  - trace: `traces/08ed73d9-b187-41f8-8c23-53ab6efa4db3-attachment.zip`

## blong-sport

- 🟡 flaky **bgModels.play.ts › bg create result +3 (empty form)** — `new`
  - trace: `traces/32370f25-df88-4108-afe6-c88ff2a1e975-attachment.zip`
