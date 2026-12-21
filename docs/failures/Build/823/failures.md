# Failed tests

_feasibleone/blong · workflow Build · build #823_

[Full run](https://github.com/feasibleone/blong/actions/runs/50751105571) | [Allure report](index.html)

**1 failing test(s) in 1 package(s)**

## blong-dev

- 🔴 failed **src/artifact/deploy.test.ts › sport and agent deploy trees carry no dev content or browser-only packages › rush deploy --scenario agent succeeds  [31mERROR: File does not exist:[39m [31m/home/runner/work/blong/blong/realm/blong-gateway/.playwright/results/.playwright-artifacts-1/traces/screencast/page@9cedb7cc62f90dde7f4f6dd7a9a7ce0b-1797839646504.jpeg[39m [31mENOENT: no such file or directory, lstat[39m [31m'/home/runner/work/blong/blong/realm/blong-gateway/.playwright/results/.playwright-artifacts-1/traces/screencast/page@9cedb7cc62f90dde7f4f6dd7a9a7ce0b-1797839646504.jpeg'[39m** — `src/artifact/deploy.test.ts:104`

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
  ok 14 - sport: @feasibleone/blong-kustomize carries no devDependencies
  ok 15 - sport: @feasibleone/blong-log carries no devDependencies
  ok 16 - sport: @feasibleone/blong-login carries no devDependencies
  ok 17 - sport: @feasibleone/blong-party carries no devDependencies
  ok 18 - sport: @feasibleone/blong-realm carries no devDependencies
  ok 19 - sport: @feasibleone/blong-server carries no devDependencies
  ok 20 - sport: @feasibleone/blong-sport carries no devDependencies
  ok 21 - sport: @feasibleone/blong-viewer carries no devDependencies
  ok 22 - sport common/temp/node_modules has no browser-only packages
  # sport after: total 79.3 MB, common/temp/node_modules 25.2 MB, main dist 41.1 MB
  not ok 23 - rush deploy --scenario agent succeeds  [31mERROR: File does not exist:[39m [31m/home/runner/work/blong/blong/realm/blong-gateway/.playwr…
    ---
    compare: ===
    at:
      fileName: src/artifact/deploy.test.ts
      lineNumber: 104
      columnNumber: 15
      typeName: Test
    stack: |
      Test.<anonymous> (src/artifact/deploy.test.ts:104:15)
      src/artifact/deploy.test.ts:60:1
    source: |2
                      {cwd: root, encoding: 'utf8', maxBuffer: 64 * 1024 * 1024},
  ```

