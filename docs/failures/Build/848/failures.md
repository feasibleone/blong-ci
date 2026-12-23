# Failed tests

_feasibleone/blong · workflow Build · build #848_

[Full run](https://github.com/feasibleone/blong/actions/runs/51376348701) | [Allure report](index.html)

**4 failing test(s) in 3 package(s)**

## blong-access

- 🔴 failed **capability.play.ts › Access Capability › create access capability** — `new`
  - trace: `traces/6d3e4932-6000-40c8-a0d5-1828b4352c32-attachment.zip`
- 🔴 failed **capability.play.ts › Access Capability › edit access capability** — `new`
  - trace: `traces/8c9fe988-b71d-4b38-8086-acd083c97078-attachment.zip`

## blong-kukum

- 🔴 failed **index.test.ts › kukum meta endpoints over the gateway › engine.ts has no lint errors** — `index.test.ts:79`

  ```
  assertion failed (===)
  --- expected
  +++ actual
  @@ -1,1 +1,1 @@
  -0
  +10
  ```


  The raw stream around it:

  ```tap
  ok 6 - kukum.method.find responded 200
  ok 7 - method.find reached the live registry
  ok 8 - method.find reports the kukum handler group
  ok 9 - kukum.tree.find responded 200
  ok 10 - tree.find reached the live registry
  ok 11 - tree.find reports at least one realm
  ok 12 - kukum.instruction.find responded 200
  ok 13 - instruction.find returns a file list
  ok 14 - kukum.source.check responded 200
  ok 15 - source.check returned a diagnostics report
  not ok 16 - engine.ts has no lint errors
    ---
    compare: ===
    at:
      fileName: index.test.ts
      lineNumber: 79
      columnNumber: 10
      typeName: Test
    stack: |
      Test.<anonymous> (index.test.ts:79:10)
    source: >2
          };
          test.ok(checked.diagnostics, 'source.check returned a diagnostics report');
  ```


## blong-sport

- 🟡 flaky **records.play.ts › Documents and awards › cleanup sport document** — `new`
  - trace: `traces/75764a3f-3ca1-484d-a8d5-157089a54c92-attachment.zip`
