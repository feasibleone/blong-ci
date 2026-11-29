# Failed tests

_feasibleone/blong · workflow Build · build #729_

[Full run](https://github.com/feasibleone/blong/actions/runs/46282253338) | [Allure report](index.html)

**2 failing test(s) in 2 package(s)**

## blong-lib

- 🔴 failed **index.test.ts › withProgress › reports a slow step less often as it goes on › and it has doubled its way up** — `index.test.ts:208`

  The raw stream around it:

  ```tap
  # Subtest: slowMs of zero disables the warning
  ok 1 - no warning when the margin is disabled
  1..1
  ok 8 - slowMs of zero disables the warning # time=31.912ms
  
  # Subtest: reports a slow step less often as it goes on
  ok 1 - a step is reported more than once
  ok 2 - but the reports thin out instead of filling the log
  ok 3 - each gap is at least as long as the one before it
  not ok 4 - and it has doubled its way up
    ---
    at:
      fileName: index.test.ts
      lineNumber: 208
      columnNumber: 11
      typeName: Test
    stack: |
      Test.<anonymous> (index.test.ts:208:11)
    source: >2
                  'each gap is at least as long as the one before it',
              );
              t.ok((gaps[gaps.length - 1] ?? 0) >= 4 * (gaps[0] ?? 1), 'and it has doubled its way up');
  ```


## blong-party

- 🟡 flaky **profile.play.ts › Party user profile › shows personal details and allows editing the profile and password** — `new`
  - trace: `traces/c6d9f694-d67d-4dc5-80c4-906a50c742a9-attachment.zip`
