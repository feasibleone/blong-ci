# Failed tests

_feasibleone/blong · workflow Build · build #760_

[Full run](https://github.com/feasibleone/blong/actions/runs/48578807097) | [Allure report](index.html)

**3 failing test(s) in 2 package(s)**

## blong-int-adapter

- 🔴 failed **mysql.test.ts › mysql.test.ts** — `mysql.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      ok 1 - blong int-adapter # time=469.877ms
  
      2026-12-10T15:44:43.918Z info  codec.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a]
      2026-12-10T15:44:43.918Z info  core.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9GA1PCEJ8RPE0RPVA6K4FFS]
      2026-12-10T15:44:43.919Z info  s3.testDispatch(dispatch) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9GA1PCEJ8RPE0RPVA6K4FFT]
      2026-12-10T15:44:43.919Z info  s3.storage(s3) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9GA1PCFH76BGH4ZB9SWNRB4]
      1..1
      # time=2570.296ms
  ok 9 - s3.test.ts # time=2570.296ms
  
  not ok 10 - timeout!
    ---
    expired: kafka.test.ts
    ...
  
  # ERROR: incomplete statements coverage (81.65%)
  # ERROR: incomplete branches coverage (88.28%)
  # ERROR: incomplete functions coverage (91.25%)
  # ERROR: incomplete lines coverage (81.65%)
  # { total: 135, pass: 132, fail: 3 }
  # time=254010.15ms
  ```

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-12-10T15:45:07.899Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9GA2DSSJHD1KTRZE4A8N569]
    connection: {"requests":{},"waiting":{}}
  2026-12-10T15:45:07.899Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M9GA2DSV1J6BF6CNJHNAHPG6]
    connection: {"requests":{},"waiting":{}}
  2026-12-10T15:45:08.536Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9GA2DSV1J6BF6CNJHNAHPG7]
  2026-12-10T15:45:08.536Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M9GA2EDRQH4P49KTZRMREE8E]
  2026-12-10T15:45:08.537Z warn  registry operation "stop ports" took 9913ms [lukaot://t/8d177b73d298 p=01M9GA2EDRQH4P49KTZRMREE8F]
    label: stop ports
    elapsedMs: 9913
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240035.15ms
  not ok 4 - kafka.test.ts # time=240035.15ms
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
  not ok 1 - index.test.ts # time=5412.412ms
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

