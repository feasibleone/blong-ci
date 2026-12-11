# Failed tests

_feasibleone/blong · workflow Build · build #761_

[Full run](https://github.com/feasibleone/blong/actions/runs/48777201627) | [Allure report](index.html)

**6 failing test(s) in 4 package(s)**

## blong-agent

- 🔴 failed **index.test.ts › timeout!** — `index.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
    writeDropped: 2015
  2026-12-11T12:23:50.083Z info  gateway.meter(redis) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9JGYJ23N13V1J4WWNFNCMBR]
    writeDropped: 2015
  2026-12-11T12:23:50.083Z info  gateway.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9JGYJ23N13V1J4WWNFNCMBS]
    writeDropped: 2015
  2026-12-11T12:23:50.083Z info  testRealm.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9JGYJ23N13V1J4WWNFNCMBT]
    writeDropped: 2015
  2026-12-11T12:23:50.086Z info  ticket.githubWebhook(githubWebhook) event adapter.disconnected [lukaot://t/138199503b3d]
    connection: {"requests":{},"waiting":{}}
    writeDropped: 2015
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=120017.215ms
  not ok 1 - index.test.ts # time=120017.215ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/realm/blong-agent
  ```


## blong-int-adapter

- 🔴 failed **mysql.test.ts › mysql.test.ts** — `mysql.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      ok 1 - blong int-adapter # time=348.766ms
  
      2026-12-11T12:16:17.969Z info  codec.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a]
      2026-12-11T12:16:17.969Z info  core.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9JGGRHHYHKDXHSJ3SF68N1K]
      2026-12-11T12:16:17.969Z info  s3.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9JGGRHHYHKDXHSJ3SF68N1M]
      2026-12-11T12:16:17.970Z info  s3.storage(s3) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9JGGRHHYHKDXHSJ3SF68N1N]
      1..1
      # time=1841.237ms
  ok 9 - s3.test.ts # time=1841.237ms
  
  not ok 10 - timeout!
    ---
    expired: kafka.test.ts
    ...
  
  # ERROR: incomplete statements coverage (81.65%)
  # ERROR: incomplete branches coverage (88.28%)
  # ERROR: incomplete functions coverage (91.25%)
  # ERROR: incomplete lines coverage (81.65%)
  # { total: 135, pass: 132, fail: 3 }
  # time=250773.527ms
  ```

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-11T12:16:47.011Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9JGHMX18CWQ90JBMHT9R15S]
    connection: {"requests":{},"waiting":{}}
  2026-12-11T12:16:47.011Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9JGHMX3PY4XXS76AKF39BHF]
    connection: {"requests":{},"waiting":{}}
  2026-12-11T12:16:47.606Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9JGHMX3PY4XXS76AKF39BHG]
  2026-12-11T12:16:47.607Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9JGHNFPM6T5JQPGQYQ5PG2M]
  2026-12-11T12:16:47.607Z warn  registry operation "stop ports" took 9869ms [lukaot://t/8d177b73d298 p=01M9JGHNFQZT2P836YJ3JB78BS]
    label: stop ports
    elapsedMs: 9869
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240044.481ms
  not ok 4 - kafka.test.ts # time=240044.481ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-int-sql

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
          at Connection._authPlugin (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.6_@types+node@24.12.0/node_modules/mysql2/lib/auth_…
          at Object.authSwitchRequestMoreData (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.6_@types+node@24.12.0/node_modules/mysql2…
          at ClientHandshake.handshakeResult (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.6_@types+node@24.12.0/node_modules/mysql2/…
          at ClientHandshake.execute (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.6_@types+node@24.12.0/node_modules/mysql2/lib/comm…
          at Connection.handlePacket (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.6_@types+node@24.12.0/node_modules/mysql2/lib/base…
          at PacketParser.onPacket (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.6_@types+node@24.12.0/node_modules/mysql2/lib/base/c…
          at PacketParser.executeStart (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.6_@types+node@24.12.0/node_modules/mysql2/lib/pa…
          at Socket.<anonymous> (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.6_@types+node@24.12.0/node_modules/mysql2/lib/base/conn…
          at Socket.emit (node:events:514:28)
      1..0 # no tests found
  not ok 1 - index.test.ts # time=3713.361ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-int-sql
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.22.3/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-int-sql/index.test.ts
    exitCode: 1
  ```


## blong-sport

- 🟡 flaky **bgModels.play.ts › bg create discipline +5 (empty form)** — `new`
  - trace: `traces/f97b7063-99d8-40d5-b0a4-b5a33f62ee4e-attachment.zip`
- 🟡 flaky **portal.play.ts › portal carries the sport menu** — `new`
  - trace: `traces/6a422bfd-eb64-4208-b1c8-e18d54a62387-attachment.zip`
