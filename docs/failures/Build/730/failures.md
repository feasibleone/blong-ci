# Failed tests

_feasibleone/blong · workflow Build · build #730_

[Full run](https://github.com/feasibleone/blong/actions/runs/46290401576) | [Allure report](index.html)

**4 failing test(s) in 4 package(s)**

## blong-int-adapter

- 🔴 failed **kafka.test.ts › timeout!** — `kafka.test.ts`

  ```
  timeout: the run's own budget expired while this test was still running
  ```


  The raw stream around it:

  ```tap
  2026-11-29T18:02:31.361Z info  kafka.admin(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M8M7J31Y4H09D8ZMZZKXQ5MS]
    connection: {"requests":{},"waiting":{}}
  2026-11-29T18:02:31.363Z info  kafka.broker(kafka) event adapter.disconnected [lukaot://t/138199503b3d p=01M8M7J321TB01MNKAZ6BJP0GV]
    connection: {"requests":{},"waiting":{}}
  2026-11-29T18:02:32.164Z info  kafka.broker(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M8M7J323J60V3PEKAJJC84HT]
  2026-11-29T18:02:32.164Z info  kafka.telemetry(kafka) event adapter.stop [lukaot://t/0cc3bf136c8a p=01M8M7J3V4BW2F7M1EYJ8QAHYH]
  2026-11-29T18:02:32.164Z warn  registry operation "stop ports" took 10390ms [lukaot://t/8d177b73d298 p=01M8M7J3V4BW2F7M1EYJ8QAHYJ]
    label: stop ports
    elapsedMs: 10390
    progress: {"done":6,"total":6}
  not ok 2 - timeout!
    ---
    signal: SIGALRM
    expired: TAP
    test: TAP
    ...
  
  1..2
  # time=240035.769ms
  not ok 4 - kafka.test.ts # time=240035.769ms
  ---
  stdio: pipe
  cwd: /home/runner/work/blong/blong/test/blong-int-adapter
  ```


## blong-sim-tcp

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
  # Subtest: index.test.ts
      2026-11-29T17:50:24.307Z info  config event config.load [lukaot://t/23fe3fd5b18c]
        files: []
        env: ["BLONG_MASTER_KEY"]
        argv: []
        cwd: /home/runner/work/blong/blong/test/blong-sim-tcp
      2026-11-29T17:50:24.812Z warn  SystemDebug systemDebug is enabled — introspection endpoints are active; do not enable in production [lukaot://t/bfa84b83f77…
      2026-11-29T17:50:25.149Z info  codec.testDispatch(dispatch) event adapter.start [lukaot://t/9f94c3f4e5f8]
      2026-11-29T17:50:25.150Z info  payshield.payshieldSim(tcp) event adapter.start [lukaot://t/9f94c3f4e5f8]
      1..0 # no tests found
  not ok 1 - index.test.ts # time=6240.215ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-sim-tcp
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.22.3/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-sim-tcp/index.test.ts
    exitCode: 1
  ```


## blong-sport

- 🔴 failed **portal.play.ts › portal carries the sport menu** — `new`
  - trace: `traces/c6e98ac6-44f3-4753-8a39-d5b6e6e5edc9-attachment.zip`

## framework

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-11-29T17:44:49.784Z warn  browser operation "start codec" took 1172ms [lukaot://t/e819127059e3]
        label: start codec
        elapsedMs: 1172
        progress: {"done":1,"total":1}
      2026-11-29T17:44:50.940Z info  codec.testDispatch(dispatch) event adapter.start [lukaot://t/9f94c3f4e5f8]
      2026-11-29T17:44:50.952Z info  login.loginDispatch(dispatch) event adapter.start [lukaot://r/01M8M6HQG80HJKKYM9NKRKBFZQ lukaot://t/9f94c3f4e5f8]
      2026-11-29T17:44:50.954Z info  openapi.openapi(openapi) event adapter.start [lukaot://t/9f94c3f4e5f8]
      2026-11-29T17:44:50.956Z info  access.dispatch(dispatch) event adapter.start [lukaot://t/9f94c3f4e5f8]
      2026-11-29T17:44:50.957Z info  ctp.server(tcp) event adapter.start [lukaot://t/9f94c3f4e5f8]
      1..0 # no tests found
  not ok 1 - index.test.ts # time=11449.87ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/framework
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.22.3/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.12_@swc+core@1.15.21_@tapjs+core@4.6.0_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.10_@tapjs+core@4.6.0_@swc+core@1.15.21_@types+node@24.12.0_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.12/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/framework/index.test.ts
    exitCode: 1
  ```

