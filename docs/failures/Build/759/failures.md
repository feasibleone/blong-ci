# Failed tests

_feasibleone/blong · workflow Build · build #759_

[Full run](https://github.com/feasibleone/blong/actions/runs/48358436253) | [Allure report](index.html)

**3 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **mysql.test.ts › mysql.test.ts** — `mysql.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      ok 1 - blong int-adapter # time=555.712ms
  
      2026-12-09T17:45:02.213Z info  codec.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a]
      2026-12-09T17:45:02.214Z info  core.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9DYH8G5HGM67NA46YQMSAWV]
      2026-12-09T17:45:02.214Z info  s3.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9DYH8G6CZ96QK6WFEE81VHR]
      2026-12-09T17:45:02.215Z info  s3.storage(s3) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9DYH8G6CZ96QK6WFEE81VHS]
      1..1
      # time=2886.464ms
  ok 9 - s3.test.ts # time=2886.464ms
  
  not ok 10 - timeout!
    ---
    expired: kafka.test.ts
    ...
  
  # ERROR: incomplete statements coverage (81.65%)
  # ERROR: incomplete branches coverage (88.28%)
  # ERROR: incomplete functions coverage (91.25%)
  # ERROR: incomplete lines coverage (81.65%)
  # { total: 135, pass: 132, fail: 3 }
  # time=254184.681ms
  ```

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-09T17:45:24.034Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9DYHXT1QR260XAWRE52RM53]
    connection: {"requests":{},"waiting":{}}
  2026-12-09T17:45:24.034Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9DYHXT26TMNW1AT34G9BF2E]
    connection: {"requests":{},"waiting":{}}
  2026-12-09T17:45:24.037Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9DYHXT26TMNW1AT34G9BF2F]
  2026-12-09T17:45:24.037Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9DYHXT54Y941DEK565SKC6P]
  2026-12-09T17:45:24.037Z warn  registry operation "stop ports" took 9084ms [lukaot://t/8d177b73d298 p=01M9DYHXT54Y941DEK565SKC6Q]
    label: stop ports
    elapsedMs: 9084
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240063.499ms
  not ok 4 - kafka.test.ts # time=240063.499ms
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
          at Connection._authPlugin (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.0_@types+node@24.12.0/node_modules/mysql2/lib/auth_…
          at Object.authSwitchRequestMoreData (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.0_@types+node@24.12.0/node_modules/mysql2…
          at ClientHandshake.handshakeResult (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.0_@types+node@24.12.0/node_modules/mysql2/…
          at ClientHandshake.execute (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.0_@types+node@24.12.0/node_modules/mysql2/lib/comm…
          at Connection.handlePacket (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.0_@types+node@24.12.0/node_modules/mysql2/lib/base…
          at PacketParser.onPacket (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.0_@types+node@24.12.0/node_modules/mysql2/lib/base/c…
          at PacketParser.executeStart (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.0_@types+node@24.12.0/node_modules/mysql2/lib/pa…
          at Socket.<anonymous> (/home/runner/work/blong/blong/common/temp/node_modules/.pnpm/mysql2@3.26.0_@types+node@24.12.0/node_modules/mysql2/lib/base/conn…
          at Socket.emit (node:events:514:28)
      1..0 # no tests found
  not ok 1 - index.test.ts # time=5483.507ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-int-sql
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.23.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-int-sql/index.test.ts
    exitCode: 1
  ```

