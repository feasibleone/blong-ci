# Failed tests

_feasibleone/blong · workflow Build · build #853_

[Full run](https://github.com/feasibleone/blong/actions/runs/51830884238) | [Allure report](index.html)

**27 failing test(s) in 13 package(s)**

## blong-agent

- 🔴 failed **byok.test.ts › byok.test.ts** — `byok.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      1..11
      # time=21.104ms
  ok 23 - src/pages/agentSession/toolGrouping.test.ts # time=21.104ms
  
  # Subtest: test/lukaot.reach.test.ts
      Acquire connection error: AggregateError [ECONNREFUSED]:
          at internalConnectMultiple (node:net:1492:18)
          at afterConnectMultiple (node:net:2161:7)
      1..0 # no tests found
  not ok 24 - test/lukaot.reach.test.ts # time=34665.26ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-agent
    externalID: test/lukaot.reach.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-agent/test/lukaot.reach.test.ts
    jobId: 0
  ```

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      1..11
      # time=21.104ms
  ok 23 - src/pages/agentSession/toolGrouping.test.ts # time=21.104ms
  
  # Subtest: test/lukaot.reach.test.ts
      Acquire connection error: AggregateError [ECONNREFUSED]:
          at internalConnectMultiple (node:net:1492:18)
          at afterConnectMultiple (node:net:2161:7)
      1..0 # no tests found
  not ok 24 - test/lukaot.reach.test.ts # time=34665.26ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-agent
    externalID: test/lukaot.reach.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-agent/test/lukaot.reach.test.ts
    jobId: 0
  ```

- 🔴 failed **test/lukaot.reach.test.ts › test/lukaot.reach.test.ts** — `test/lukaot.reach.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      1..11
      # time=21.104ms
  ok 23 - src/pages/agentSession/toolGrouping.test.ts # time=21.104ms
  
  # Subtest: test/lukaot.reach.test.ts
      Acquire connection error: AggregateError [ECONNREFUSED]:
          at internalConnectMultiple (node:net:1492:18)
          at afterConnectMultiple (node:net:2161:7)
      1..0 # no tests found
  not ok 24 - test/lukaot.reach.test.ts # time=34665.26ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-agent
    externalID: test/lukaot.reach.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-agent/test/lukaot.reach.test.ts
    jobId: 0
  ```


## blong-blob

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-25T19:07:09.050Z info  browser.config(dispatch) event adapter.start [lukaot://r/01MAQ9K3VTZ12CTM2YPM48HQBX lukaot://t/9f94c3f4e5f8 p=01MAQ9K3VS4BMN…
      2026-12-25T19:07:09.051Z info  blob.store(dispatch) event adapter.start [lukaot://r/01MAQ9K3VV81CBYGSNRTMHNNJW lukaot://t/9f94c3f4e5f8 p=01MAQ9K3VTZ12CTM2Y…
      2026-12-25T19:07:09.054Z info  blob.blobDispatch(dispatch) event adapter.start [lukaot://r/01MAQ9K3VY0D3CA58FMZ3VM2C7 lukaot://t/9f94c3f4e5f8 p=01MAQ9K3VV8…
      2026-12-25T19:07:09.057Z info  blob.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ9K3W1HX7ANAEXN54F6FGG lukaot://t/9f94c3f4e5f8 p=01MAQ9K3VY0…
      2026-12-25T19:07:09.060Z info  testRealm.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ9K3W4G5VCEEAXM4PGGRVN lukaot://t/9f94c3f4e5f8 p=01MAQ9…
      2026-12-25T19:07:09.060Z info  codec.testDispatch(dispatch) event adapter.ready [lukaot://t/583240bd108c p=01MAQ9K3W4G5VCEEAXM4PGGRVN]
      Acquire connection error: AggregateError [ECONNREFUSED]:
          at internalConnectMultiple (node:net:1492:18)
          at afterConnectMultiple (node:net:2161:7)
      1..0 # no tests found
  not ok 5 - index.test.ts # time=6074.636ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-blob
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-blob/index.test.ts
    jobId: 1
  ```


## blong-chat

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-25T19:06:05.021Z info  chat.viber(viber) event adapter.start [lukaot://r/01MAQ9H5AX9K6RDZCH9N1ZZ4BX lukaot://t/9f94c3f4e5f8 p=01MAQ9H5AP1AHKF5GQC05…
      2026-12-25T19:06:05.031Z info  chat.chatDispatch(dispatch) event adapter.start [lukaot://r/01MAQ9H5B7EGDZQD39XR4EKC69 lukaot://t/9f94c3f4e5f8 p=01MAQ9H5AX9…
      2026-12-25T19:06:05.033Z info  chat.slackSim(webhook) event adapter.start [lukaot://r/01MAQ9H5B9EGTPXF8ACMR7TZJ8 lukaot://t/9f94c3f4e5f8 p=01MAQ9H5B7EGDZQD…
      2026-12-25T19:06:05.036Z info  chat.viberSim(webhook) event adapter.start [lukaot://r/01MAQ9H5BCVCK0V571MQADS3WF lukaot://t/9f94c3f4e5f8 p=01MAQ9H5B9EGTPXF…
      2026-12-25T19:06:05.041Z info  chat.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ9H5BHKKD8J2K2QM9DHKFS lukaot://t/9f94c3f4e5f8 p=01MAQ9H5BCV…
      2026-12-25T19:06:05.041Z info  codec.testDispatch(dispatch) event adapter.ready [lukaot://t/583240bd108c p=01MAQ9H5BHKKD8J2K2QM9DHKFS]
      Acquire connection error: AggregateError [ECONNREFUSED]:
          at internalConnectMultiple (node:net:1492:18)
          at afterConnectMultiple (node:net:2161:7)
      1..0 # no tests found
  not ok 2 - index.test.ts # time=6343.444ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-chat
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-chat/index.test.ts
    jobId: 2
  ```


## blong-feedback

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-25T19:04:04.641Z info  blong.observer(http) event adapter.start [lukaot://r/01MAQ9DFS13XG0VRMCERF607ZX lukaot://t/9f94c3f4e5f8 p=01MAQ9DFS0BPWYQB5D…
      2026-12-25T19:04:04.641Z info  blong.blong(dispatch) event adapter.start [lukaot://r/01MAQ9DFS13XG0VRMCERF607ZZ lukaot://t/9f94c3f4e5f8 p=01MAQ9DFS13XG0VRM…
      2026-12-25T19:04:04.643Z info  blong.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ9DFS3HKFNA62ZGST7NBCT lukaot://t/9f94c3f4e5f8 p=01MAQ9DFS1…
      2026-12-25T19:04:04.643Z info  browser.config(dispatch) event adapter.start [lukaot://r/01MAQ9DFS3HKFNA62ZGST7NBCW lukaot://t/9f94c3f4e5f8 p=01MAQ9DFS3HKFN…
      2026-12-25T19:04:04.644Z info  feedback.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ9DFS4DE3JCHK9BMR6Q097 lukaot://t/9f94c3f4e5f8 p=01MAQ9D…
      2026-12-25T19:04:04.644Z info  codec.testDispatch(dispatch) event adapter.ready [lukaot://t/583240bd108c p=01MAQ9DFS4DE3JCHK9BMR6Q097]
      Acquire connection error: AggregateError [ECONNREFUSED]:
          at internalConnectMultiple (node:net:1492:18)
          at afterConnectMultiple (node:net:2161:7)
      1..0 # no tests found
  not ok 1 - index.test.ts # time=3952.159ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-feedback
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-feedback/index.test.ts
    exitCode: 1
  ```


## blong-fs

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-25T19:03:57.407Z info  blong.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ9D8PY3Q2E48N12YDPNB3C lukaot://t/9f94c3f4e5f8 p=01MAQ9D8PX…
      2026-12-25T19:03:57.407Z info  fs.k8s(dispatch) event adapter.start [lukaot://r/01MAQ9D8PZ6ZVMMZR4ZXV776K3 lukaot://t/9f94c3f4e5f8 p=01MAQ9D8PY3Q2E48N12YDP…
      2026-12-25T19:03:57.409Z info  fs.fsDispatch(dispatch) event adapter.start [lukaot://r/01MAQ9D8Q1R6QTE9PAMD7HDY9D lukaot://t/9f94c3f4e5f8 p=01MAQ9D8PZ6ZVMM…
      2026-12-25T19:03:57.410Z info  fs.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ9D8Q27FJZ42A85B8TDY95 lukaot://t/9f94c3f4e5f8 p=01MAQ9D8Q1R6Q…
      2026-12-25T19:03:57.412Z info  testRealm.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ9D8Q4D9VX3J4452J367CA lukaot://t/9f94c3f4e5f8 p=01MAQ9…
      2026-12-25T19:03:57.412Z info  codec.testDispatch(dispatch) event adapter.ready [lukaot://t/583240bd108c p=01MAQ9D8Q4D9VX3J4452J367CA]
      Acquire connection error: AggregateError [ECONNREFUSED]:
          at internalConnectMultiple (node:net:1492:18)
          at afterConnectMultiple (node:net:2161:7)
      1..0 # no tests found
  not ok 1 - index.test.ts # time=3935.327ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-fs
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-fs/index.test.ts
    exitCode: 1
  ```


## blong-int-adapter

- 🔴 failed **(unparsed) › tap exited with code 1 without reporting a failing test**

  ```
  tap exited with code 1 and its own report names no failing test, which is what a run killed by an expired budget or a crash looks like; see tap.raw.tap in the same directory for the reason.
  ```


  The raw stream around it:

  ```tap
              const platform = await load(server, 'int-adapter', config, ['microservice', 'integration'].concat(intents));
              await platform.start({});
              await tap.test('blong int-adapter', async test => {
          --------------^
                  await platform.test(test);
              });
        ...
  
      1..1
      # time=3700.377ms
  not ok 11 - vault.test.ts # time=3700.377ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/test/blong-int-adapter
    externalID: vault.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/test/blong-int-adapter/vault.test.ts
    jobId: 0
  ```


## blong-kopi

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-25T18:58:41.371Z info  blong.blong(dispatch) event adapter.start [lukaot://r/01MAQ93M2V369NGG4PXR37M7F5 lukaot://t/9f94c3f4e5f8 p=01MAQ93M2V369NGG4…
      2026-12-25T18:58:41.374Z info  blong.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ93M2YSTT7HADP3JKZ1KGE lukaot://t/9f94c3f4e5f8 p=01MAQ93M2V…
      2026-12-25T18:58:41.375Z info  browser.config(dispatch) event adapter.start [lukaot://r/01MAQ93M2ZMXFACW0DGN25AD1B lukaot://t/9f94c3f4e5f8 p=01MAQ93M2YSTT7…
      2026-12-25T18:58:41.377Z info  $subject.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ93M31FN9Z0ZTB1QBZ5R86 lukaot://t/9f94c3f4e5f8 p=01MAQ93…
      2026-12-25T18:58:41.379Z info  testRealm.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ93M33BB4BD2JQSHHQ1KNM lukaot://t/9f94c3f4e5f8 p=01MAQ9…
      2026-12-25T18:58:41.379Z info  codec.testDispatch(dispatch) event adapter.ready [lukaot://t/583240bd108c p=01MAQ93M33BB4BD2JQSHHQ1KNM]
      Acquire connection error: AggregateError [ECONNREFUSED]:
          at internalConnectMultiple (node:net:1492:18)
          at afterConnectMultiple (node:net:2161:7)
      1..0 # no tests found
  not ok 1 - index.test.ts # time=4664.913ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/core/blong-kopi
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/core/blong-kopi/index.test.ts
    exitCode: 1
  ```


## blong-kukum

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-25T18:58:54.953Z info  blong.observer(http) event adapter.start [lukaot://r/01MAQ941B9QBCA8JDEZWCRVJSA lukaot://t/9f94c3f4e5f8 p=01MAQ941B9QBCA8JDE…
      2026-12-25T18:58:54.954Z info  blong.blong(dispatch) event adapter.start [lukaot://r/01MAQ941BA8BMQQT4FC7T1E3AE lukaot://t/9f94c3f4e5f8 p=01MAQ941B9QBCA8JD…
      2026-12-25T18:58:54.955Z info  blong.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ941BBB05X886AN92QEH2Q lukaot://t/9f94c3f4e5f8 p=01MAQ941BA…
      2026-12-25T18:58:54.955Z info  browser.config(dispatch) event adapter.start [lukaot://r/01MAQ941BBB05X886AN92QEH2S lukaot://t/9f94c3f4e5f8 p=01MAQ941BBB05X…
      2026-12-25T18:58:54.957Z info  kukum.kukum(dispatch) event adapter.start [lukaot://r/01MAQ941BD4TKVZEF34XW920GN lukaot://t/9f94c3f4e5f8 p=01MAQ941BBB05X886…
      2026-12-25T18:58:54.957Z info  codec.testDispatch(dispatch) event adapter.ready [lukaot://t/583240bd108c p=01MAQ941BD4TKVZEF34XW920GN]
      Acquire connection error: AggregateError [ECONNREFUSED]:
          at internalConnectMultiple (node:net:1492:18)
          at afterConnectMultiple (node:net:2161:7)
      1..0 # no tests found
  not ok 6 - index.test.ts # time=3792.134ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/core/blong-kukum
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/core/blong-kukum/index.test.ts
    exitCode: 1
  ```

- 🔴 failed **e2e.test.ts › the realm runs its server and browser tests over the added entity › the added browser group ran** — `e2e.test.ts:197`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -/e2e flow browser › addGadget$/m
  +"# e2e-realm: 0 passed, 1 failed (1 total)"
  ```


  The raw stream around it:

  ```tap
      Test.<anonymous> (e2e.test.ts:196:11)
    source: >2
              const names = [summary, ...passed].join('\n');
              t.match(names, /(^| › )addGadget$/m, 'the added server test ran: add');
              t.match(names, /(^| › )findGadget$/m, 'the added server test ran: find');
      ----------^
              t.match(names, /e2e flow browser › addGadget$/m, 'the added browser group ran');
          },
    ...
  
  not ok 7 - the added browser group ran
    ---
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,1 @@
      -/e2e flow browser › addGadget$/m
      +"# e2e-realm: 0 passed, 1 failed (1 total)"
    at:
      fileName: e2e.test.ts
      lineNumber: 197
      columnNumber: 11
      typeName: Test
  ```

- 🔴 failed **e2e.test.ts › the realm runs its server and browser tests over the added entity › the added server test ran: add** — `e2e.test.ts:195`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -/(^| › )addGadget$/m
  +"# e2e-realm: 0 passed, 1 failed (1 total)"
  ```


  The raw stream around it:

  ```tap
              const names = [summary, ...passed].join('\n');
              t.match(names, /(^| › )addGadget$/m, 'the added server test ran: add');
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,1 @@
      -0
      +1
    ...
  
  not ok 5 - the added server test ran: add
    ---
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,1 @@
      -/(^| › )addGadget$/m
      +"# e2e-realm: 0 passed, 1 failed (1 total)"
    at:
      fileName: e2e.test.ts
      lineNumber: 195
      columnNumber: 11
      typeName: Test
  ```

- 🔴 failed **e2e.test.ts › the realm runs its server and browser tests over the added entity › the added server test ran: find** — `e2e.test.ts:196`

  ```
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -/(^| › )findGadget$/m
  +"# e2e-realm: 0 passed, 1 failed (1 total)"
  ```


  The raw stream around it:

  ```tap
      Test.<anonymous> (e2e.test.ts:195:11)
    source: >2
              t.equal(failed, 0, 'the report records no failing test');
              const names = [summary, ...passed].join('\n');
              t.match(names, /(^| › )addGadget$/m, 'the added server test ran: add');
      ----------^
              t.match(names, /(^| › )findGadget$/m, 'the added server test ran: find');
              t.match(names, /e2e flow browser › addGadget$/m, 'the added browser group ran');
    ...
  
  not ok 6 - the added server test ran: find
    ---
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,1 @@
      -/(^| › )findGadget$/m
      +"# e2e-realm: 0 passed, 1 failed (1 total)"
    at:
      fileName: e2e.test.ts
      lineNumber: 196
      columnNumber: 11
      typeName: Test
  ```

- 🔴 failed **e2e.test.ts › the realm runs its server and browser tests over the added entity › the realm suite exits 0** — `e2e.test.ts:180`

  ```
  assertion failed (===)
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -0
  +1
  ```


  The raw stream around it:

  ```tap
  ok 2 - regenerated meta/type/gadget.ts
  ok 3 - regenerated server/test/test/testGadget.ts
  ok 4 - regenerated browser/test/test/testGadget.flow.ts
  ok 5 - regenerated meta/model/e2eGadgetModel.ts
  ok 6 - every generated test group was registered
  ok 7 - the committed baselines survived the regeneration
  1..7
  ok 1 - the fixtures are regenerated from the templates on every run # time=41.279ms
  
  # Subtest: the realm runs its server and browser tests over the added entity
  not ok 1 - the realm suite exits 0
    ---
    compare: ===
    at:
      fileName: e2e.test.ts
      lineNumber: 180
      columnNumber: 11
      typeName: Test
    stack: |
      Test.<anonymous> (e2e.test.ts:180:11)
    source: >2
              }
  ```

- 🔴 failed **e2e.test.ts › the realm runs its server and browser tests over the added entity › the report records no failing test** — `e2e.test.ts:193`

  ```
  assertion failed (===)
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -0
  +1
  ```


  The raw stream around it:

  ```tap
    diff: |
      --- expected
      +++ actual
      @@ -1,1 +1,1 @@
      -0
      +1
    ...
  
  ok 2 - no tap failures in the console output
  ok 3 - the tap leg reported into the package (the report holds every runner that did)
  not ok 4 - the report records no failing test
    ---
    compare: ===
    at:
      fileName: e2e.test.ts
      lineNumber: 193
      columnNumber: 11
      typeName: Test
    stack: |
      Test.<anonymous> (e2e.test.ts:193:11)
    source: >2
                  'the tap leg reported into the package (the report holds every runner that did)',
              );
  ```


## blong-kustomize

- 🔴 failed **index.test.ts › kustomize flow (server) › plan find › planDescribesTheSuite › Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)** — `../../core/blong-gogo/src/error.ts:194`

  The raw stream around it:

  ```tap
  at async AdapterBase.handle (/home/runner/work/blong/blong/core/blong-gogo/src/AdapterBase.ts:564:23)
  at async exec (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:347:24)
  at async <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:50:27)
  at async run (file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
  type: k8s.failed
  2026-12-25T18:58:31.238Z error Watch flow=01MAQ93A40H1FMMD8C6KZDJ7W2/plan find#0 intent=test.plan.find step planDescribesTheSuite failed: Kubernetes API er…
  step: planDescribesTheSuite
  reason: Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
  # Subtest: plan find
  # Subtest: planDescribesTheSuite
  not ok 1 - Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
    ---
    stack: |
      Object.handler (../../core/blong-gogo/src/error.ts:194:35)
      AdapterBase.exec (../../core/blong-gogo/src/adapter/server/k8s.ts:1103:48)
      answered (../../core/blong-gogo/src/AdapterBase.ts:524:32)
      AdapterBase.handle (../../core/blong-gogo/src/AdapterBase.ts:564:23)
      exec (../../core/blong-gogo/src/loop.ts:347:24)
      <anonymous> (../../core/blong-gogo/src/loop.ts:50:27)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/error.ts
      lineNumber: 194
  ```

- 🔴 failed **index.test.ts › kustomize flow (server) › plan find › planIsDeterministic › Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)** — `../../core/blong-gogo/src/error.ts:194`

  The raw stream around it:

  ```tap
  at async AdapterBase.handle (/home/runner/work/blong/blong/core/blong-gogo/src/AdapterBase.ts:564:23)
  at async exec (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:347:24)
  at async <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:50:27)
  at async run (file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
  type: k8s.failed
  2026-12-25T18:58:31.238Z error Watch flow=01MAQ93A40H1FMMD8C6KZDJ7W2/plan find#0 intent=test.plan.find step planDescribesTheSuite failed: Kubernetes API er…
  step: planDescribesTheSuite
  reason: Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
  # Subtest: plan find
  # Subtest: planDescribesTheSuite
  not ok 1 - Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
    ---
    stack: |
      Object.handler (../../core/blong-gogo/src/error.ts:194:35)
      AdapterBase.exec (../../core/blong-gogo/src/adapter/server/k8s.ts:1103:48)
      answered (../../core/blong-gogo/src/AdapterBase.ts:524:32)
      AdapterBase.handle (../../core/blong-gogo/src/AdapterBase.ts:564:23)
      exec (../../core/blong-gogo/src/loop.ts:347:24)
      <anonymous> (../../core/blong-gogo/src/loop.ts:50:27)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/error.ts
      lineNumber: 194
  ```

- 🔴 failed **index.test.ts › kustomize flow (server) › plan find › theOperatorIsAnotherTree › Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)** — `../../core/blong-gogo/src/error.ts:194`

  The raw stream around it:

  ```tap
  at async AdapterBase.handle (/home/runner/work/blong/blong/core/blong-gogo/src/AdapterBase.ts:564:23)
  at async exec (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:347:24)
  at async <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:50:27)
  at async run (file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
  type: k8s.failed
  2026-12-25T18:58:31.238Z error Watch flow=01MAQ93A40H1FMMD8C6KZDJ7W2/plan find#0 intent=test.plan.find step planDescribesTheSuite failed: Kubernetes API er…
  step: planDescribesTheSuite
  reason: Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
  # Subtest: plan find
  # Subtest: planDescribesTheSuite
  not ok 1 - Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
    ---
    stack: |
      Object.handler (../../core/blong-gogo/src/error.ts:194:35)
      AdapterBase.exec (../../core/blong-gogo/src/adapter/server/k8s.ts:1103:48)
      answered (../../core/blong-gogo/src/AdapterBase.ts:524:32)
      AdapterBase.handle (../../core/blong-gogo/src/AdapterBase.ts:564:23)
      exec (../../core/blong-gogo/src/loop.ts:347:24)
      <anonymous> (../../core/blong-gogo/src/loop.ts:50:27)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/error.ts
      lineNumber: 194
  ```

- 🔴 failed **index.test.ts › kustomize flow (server) › tree generate › aBaseAndItsOverlayMaterializeToTheFlatTree › Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)** — `../../core/blong-gogo/src/error.ts:194`

  The raw stream around it:

  ```tap
  at async AdapterBase.handle (/home/runner/work/blong/blong/core/blong-gogo/src/AdapterBase.ts:564:23)
  at async exec (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:347:24)
  at async <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:50:27)
  at async run (file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
  type: k8s.failed
  2026-12-25T18:58:31.238Z error Watch flow=01MAQ93A40H1FMMD8C6KZDJ7W2/plan find#0 intent=test.plan.find step planDescribesTheSuite failed: Kubernetes API er…
  step: planDescribesTheSuite
  reason: Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
  # Subtest: plan find
  # Subtest: planDescribesTheSuite
  not ok 1 - Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
    ---
    stack: |
      Object.handler (../../core/blong-gogo/src/error.ts:194:35)
      AdapterBase.exec (../../core/blong-gogo/src/adapter/server/k8s.ts:1103:48)
      answered (../../core/blong-gogo/src/AdapterBase.ts:524:32)
      AdapterBase.handle (../../core/blong-gogo/src/AdapterBase.ts:564:23)
      exec (../../core/blong-gogo/src/loop.ts:347:24)
      <anonymous> (../../core/blong-gogo/src/loop.ts:50:27)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/error.ts
      lineNumber: 194
  ```

- 🔴 failed **index.test.ts › kustomize flow (server) › tree generate › aSplitTreeComposesToTheFlatTree › Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)** — `../../core/blong-gogo/src/error.ts:194`

  The raw stream around it:

  ```tap
  at async AdapterBase.handle (/home/runner/work/blong/blong/core/blong-gogo/src/AdapterBase.ts:564:23)
  at async exec (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:347:24)
  at async <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:50:27)
  at async run (file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
  type: k8s.failed
  2026-12-25T18:58:31.238Z error Watch flow=01MAQ93A40H1FMMD8C6KZDJ7W2/plan find#0 intent=test.plan.find step planDescribesTheSuite failed: Kubernetes API er…
  step: planDescribesTheSuite
  reason: Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
  # Subtest: plan find
  # Subtest: planDescribesTheSuite
  not ok 1 - Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
    ---
    stack: |
      Object.handler (../../core/blong-gogo/src/error.ts:194:35)
      AdapterBase.exec (../../core/blong-gogo/src/adapter/server/k8s.ts:1103:48)
      answered (../../core/blong-gogo/src/AdapterBase.ts:524:32)
      AdapterBase.handle (../../core/blong-gogo/src/AdapterBase.ts:564:23)
      exec (../../core/blong-gogo/src/loop.ts:347:24)
      <anonymous> (../../core/blong-gogo/src/loop.ts:50:27)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/error.ts
      lineNumber: 194
  ```

- 🔴 failed **index.test.ts › kustomize flow (server) › tree generate › aSplitTreeKeepsTheArtifactOutOfTheBase › Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)** — `../../core/blong-gogo/src/error.ts:194`

  The raw stream around it:

  ```tap
  at async AdapterBase.handle (/home/runner/work/blong/blong/core/blong-gogo/src/AdapterBase.ts:564:23)
  at async exec (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:347:24)
  at async <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:50:27)
  at async run (file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
  type: k8s.failed
  2026-12-25T18:58:31.238Z error Watch flow=01MAQ93A40H1FMMD8C6KZDJ7W2/plan find#0 intent=test.plan.find step planDescribesTheSuite failed: Kubernetes API er…
  step: planDescribesTheSuite
  reason: Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
  # Subtest: plan find
  # Subtest: planDescribesTheSuite
  not ok 1 - Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
    ---
    stack: |
      Object.handler (../../core/blong-gogo/src/error.ts:194:35)
      AdapterBase.exec (../../core/blong-gogo/src/adapter/server/k8s.ts:1103:48)
      answered (../../core/blong-gogo/src/AdapterBase.ts:524:32)
      AdapterBase.handle (../../core/blong-gogo/src/AdapterBase.ts:564:23)
      exec (../../core/blong-gogo/src/loop.ts:347:24)
      <anonymous> (../../core/blong-gogo/src/loop.ts:50:27)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/error.ts
      lineNumber: 194
  ```

- 🔴 failed **index.test.ts › kustomize flow (server) › tree generate › aWrittenTreeReadsBackAsItself › Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)** — `../../core/blong-gogo/src/error.ts:194`

  The raw stream around it:

  ```tap
  at async AdapterBase.handle (/home/runner/work/blong/blong/core/blong-gogo/src/AdapterBase.ts:564:23)
  at async exec (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:347:24)
  at async <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:50:27)
  at async run (file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
  type: k8s.failed
  2026-12-25T18:58:31.238Z error Watch flow=01MAQ93A40H1FMMD8C6KZDJ7W2/plan find#0 intent=test.plan.find step planDescribesTheSuite failed: Kubernetes API er…
  step: planDescribesTheSuite
  reason: Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
  # Subtest: plan find
  # Subtest: planDescribesTheSuite
  not ok 1 - Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
    ---
    stack: |
      Object.handler (../../core/blong-gogo/src/error.ts:194:35)
      AdapterBase.exec (../../core/blong-gogo/src/adapter/server/k8s.ts:1103:48)
      answered (../../core/blong-gogo/src/AdapterBase.ts:524:32)
      AdapterBase.handle (../../core/blong-gogo/src/AdapterBase.ts:564:23)
      exec (../../core/blong-gogo/src/loop.ts:347:24)
      <anonymous> (../../core/blong-gogo/src/loop.ts:50:27)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/error.ts
      lineNumber: 194
  ```

- 🔴 failed **index.test.ts › kustomize flow (server) › tree generate › theSerializedTreeIgnoresKeyOrder › Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)** — `../../core/blong-gogo/src/error.ts:194`

  The raw stream around it:

  ```tap
  at async AdapterBase.handle (/home/runner/work/blong/blong/core/blong-gogo/src/AdapterBase.ts:564:23)
  at async exec (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:347:24)
  at async <anonymous> (/home/runner/work/blong/blong/core/blong-gogo/src/loop.ts:50:27)
  at async run (file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
  type: k8s.failed
  2026-12-25T18:58:31.238Z error Watch flow=01MAQ93A40H1FMMD8C6KZDJ7W2/plan find#0 intent=test.plan.find step planDescribesTheSuite failed: Kubernetes API er…
  step: planDescribesTheSuite
  reason: Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
  # Subtest: plan find
  # Subtest: planDescribesTheSuite
  not ok 1 - Kubernetes API error: Error: HTTP protocol is not allowed when skipTLSVerify is not set or false (status none)
    ---
    stack: |
      Object.handler (../../core/blong-gogo/src/error.ts:194:35)
      AdapterBase.exec (../../core/blong-gogo/src/adapter/server/k8s.ts:1103:48)
      answered (../../core/blong-gogo/src/AdapterBase.ts:524:32)
      AdapterBase.handle (../../core/blong-gogo/src/AdapterBase.ts:564:23)
      exec (../../core/blong-gogo/src/loop.ts:347:24)
      <anonymous> (../../core/blong-gogo/src/loop.ts:50:27)
      run (../../common/temp/node_modules/.pnpm/p-queue@9.3.5/node_modules/p-queue/dist/index.js:406:36)
    at:
      fileName: ../../core/blong-gogo/src/error.ts
      lineNumber: 194
  ```


## blong-realm

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-25T18:54:36.328Z info  access.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ8W4S8N3N0XNHJ5VRDSK82 lukaot://t/9f94c3f4e5f8 p=01MAQ8W4S…
      2026-12-25T18:54:36.329Z info  browser.config(dispatch) event adapter.start [lukaot://r/01MAQ8W4S9RMGF5C3ZKT6CNTST lukaot://t/9f94c3f4e5f8 p=01MAQ8W4S8N3N0…
      2026-12-25T18:54:36.329Z info  blong.observer(http) event adapter.start [lukaot://r/01MAQ8W4S9RMGF5C3ZKT6CNTSW lukaot://t/9f94c3f4e5f8 p=01MAQ8W4S9RMGF5C3Z…
      2026-12-25T18:54:36.330Z info  blong.blong(dispatch) event adapter.start [lukaot://r/01MAQ8W4SAEKPGZ3PBN6E70662 lukaot://t/9f94c3f4e5f8 p=01MAQ8W4S9RMGF5C3…
      2026-12-25T18:54:36.331Z info  blong.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ8W4SBZQ7H2880ASR4D9QK lukaot://t/9f94c3f4e5f8 p=01MAQ8W4SA…
      2026-12-25T18:54:36.331Z info  codec.testDispatch(dispatch) event adapter.ready [lukaot://t/583240bd108c p=01MAQ8W4SBZQ7H2880ASR4D9QK]
      Acquire connection error: AggregateError [ECONNREFUSED]:
          at internalConnectMultiple (node:net:1492:18)
          at afterConnectMultiple (node:net:2161:7)
      1..0 # no tests found
  not ok 1 - index.test.ts # time=4469.181ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/core/blong-realm
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/core/blong-realm/index.test.ts
    jobId: 1
  ```


## blong-sport

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-25T18:54:21.083Z info  blob.blobDispatch(dispatch) event adapter.start [lukaot://r/01MAQ8VNWV5JYGH5Z3TQRZWPN8 lukaot://t/9f94c3f4e5f8 p=01MAQ8VNWR6…
      2026-12-25T18:54:21.085Z info  blob.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ8VNWW5Q3QN4CHGFXCPM92 lukaot://t/9f94c3f4e5f8 p=01MAQ8VNWV5…
      2026-12-25T18:54:21.087Z info  sport.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ8VNWYTGTQWTJ6G665DFJ3 lukaot://t/9f94c3f4e5f8 p=01MAQ8VNWW…
      2026-12-25T18:54:21.088Z info  feedback.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ8VNX0FZY0CW256M143ECE lukaot://t/9f94c3f4e5f8 p=01MAQ8V…
      2026-12-25T18:54:21.090Z info  testRealm.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ8VNX2SVSQGW21DYRWWZ9X lukaot://t/9f94c3f4e5f8 p=01MAQ8…
      2026-12-25T18:54:21.090Z info  codec.testDispatch(dispatch) event adapter.ready [lukaot://t/583240bd108c p=01MAQ8VNX2SVSQGW21DYRWWZ9X]
      Acquire connection error: AggregateError [ECONNREFUSED]:
          at internalConnectMultiple (node:net:1492:18)
          at afterConnectMultiple (node:net:2161:7)
      1..0 # no tests found
  not ok 1 - index.test.ts # time=4935.005ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-sport
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-sport/index.test.ts
    exitCode: 1
  ```


## blong-ticket

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-25T18:52:04.756Z info  ticket.githubWebhook(githubWebhook) event adapter.start [lukaot://r/01MAQ8QGRMYP5ST32C8AD9DTQE lukaot://t/9f94c3f4e5f8 p=01M…
      2026-12-25T18:52:04.760Z info  ticket.schedule(dispatch) event adapter.start [lukaot://r/01MAQ8QGRR668MYFMJMP3WQPT2 lukaot://t/9f94c3f4e5f8 p=01MAQ8QGRMYP5…
      2026-12-25T18:52:04.762Z info  ticket.ticketDispatch(dispatch) event adapter.start [lukaot://r/01MAQ8QGRT5CWDP3ZRK3ZRQ5HE lukaot://t/9f94c3f4e5f8 p=01MAQ8Q…
      2026-12-25T18:52:04.764Z info  ticket.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ8QGRWVDY3Q4TYCSB6M80F lukaot://t/9f94c3f4e5f8 p=01MAQ8QGR…
      2026-12-25T18:52:04.766Z info  testRealm.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ8QGRY9YV5137E8R4R81K3 lukaot://t/9f94c3f4e5f8 p=01MAQ8…
      2026-12-25T18:52:04.767Z info  codec.testDispatch(dispatch) event adapter.ready [lukaot://t/583240bd108c p=01MAQ8QGRY9YV5137E8R4R81K3]
      Acquire connection error: AggregateError [ECONNREFUSED]:
          at internalConnectMultiple (node:net:1492:18)
          at afterConnectMultiple (node:net:2161:7)
      1..0 # no tests found
  not ok 1 - index.test.ts # time=4563.095ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-ticket
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-ticket/index.test.ts
    jobId: 1
  ```


## blong-viewer

- 🔴 failed **index.test.ts › index.test.ts** — `index.test.ts`

  ```
  test process exited with code 1
  ```


  The raw stream around it:

  ```tap
      2026-12-25T18:51:56.093Z info  blong.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ8Q89X9T16KZT6PPFCFKX9 lukaot://t/9f94c3f4e5f8 p=01MAQ8Q89W…
      2026-12-25T18:51:56.093Z info  browser.config(dispatch) event adapter.start [lukaot://r/01MAQ8Q89X9T16KZT6PPFCFKXB lukaot://t/9f94c3f4e5f8 p=01MAQ8Q89X9T16…
      2026-12-25T18:51:56.094Z info  viewer.log(dispatch) event adapter.start [lukaot://r/01MAQ8Q89YB7EDC0K3Z2CNGWHP lukaot://t/9f94c3f4e5f8 p=01MAQ8Q89X9T16KZT6…
      2026-12-25T18:51:56.097Z info  viewer.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ8Q8A0QSXPGNBNK5MPKT6H lukaot://t/9f94c3f4e5f8 p=01MAQ8Q89…
      2026-12-25T18:51:56.099Z info  testRealm.testDispatch(dispatch) event adapter.start [lukaot://r/01MAQ8Q8A3B53YG27F8AB93QZP lukaot://t/9f94c3f4e5f8 p=01MAQ8…
      2026-12-25T18:51:56.099Z info  codec.testDispatch(dispatch) event adapter.ready [lukaot://t/583240bd108c p=01MAQ8Q8A3B53YG27F8AB93QZP]
      Acquire connection error: AggregateError [ECONNREFUSED]:
          at internalConnectMultiple (node:net:1492:18)
          at afterConnectMultiple (node:net:2161:7)
      1..0 # no tests found
  not ok 2 - index.test.ts # time=4154.995ms
    ---
    stdio: pipe
    cwd: /home/runner/work/blong/blong/realm/blong-viewer
    externalID: index.test.ts
    command: /opt/hostedtoolcache/node/24.24.0/x64/bin/node
    args:
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+typescript@3.5.14_@swc+core@1.15.21_@tapjs+core@4.6.2_@swc+core@1.15.…
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+mock@4.4.12_@tapjs+core@4.6.2_@swc+core@1.15.21_@types+node@24.19.5_/…
      - --enable-source-maps
      - --import=file:///home/runner/work/blong/blong/common/temp/node_modules/.pnpm/@tapjs+processinfo@3.1.13/node_modules/@tapjs/processinfo/dist/esm/import.mjs
      - /home/runner/work/blong/blong/realm/blong-viewer/index.test.ts
    jobId: 0
  ```

