# Failed tests

_feasibleone/blong · workflow Build · build #812_

[Full run](https://github.com/feasibleone/blong/actions/runs/50510214656) | [Allure report](index.html)

**3 failing test(s) in 2 package(s)**

## blong-kustomize

- 🔴 failed **index.test.ts › kustomize flow (server) › plan find › planIsDeterministic › plan** — `../../core/blong-chain/executor.ts:952`

  ```
  assertion failed (===)
  --- expected
  +++ actual
  @@ -45,35 +45,38 @@
       "assets": Array [],
       "backingServiceRequest": Object {},
       "backingServices": Array [],
       "crd": undefined,
       "deployments": Array [
         Object {
           "layers": Array [
             "kustomize.orchestrator",
             "kustomize.gateway",
             "srv.orchestrator",
  +          "browser.serverConfig",
  +          "browser.gateway",
             "blong.adapter",
             "blong.orchestrator",
             "blong.gateway",
           ],
           "name": "kustomize",
           "namespaces": Array [
             "kustomize",
             "identity",
             "login",
             "session",
             "blong",
           ],
           "realms": Array [
             "kustomize",
             "srv",
  +          "browser",
             "blong",
           ],
           "replicas": 1,
           "resources": Object {
             "limits": Object {
               "cpu": "1",
               "memory": "512Mi",
             },
             "requests": Object {
               "cpu": "50m",
  @@ -104,20 +107,24 @@
           "version": "<realm version>",
         },
         "blong": Object {
           "name": "@feasibleone/blong-realm",
           "ve
  ```


  The raw stream around it:

  ```tap
  # Subtest: aRealmDeclaresItsOwnRole
  1..0
  ok 2 - aRealmDeclaresItsOwnRole # time=4.803ms
  
  # Subtest: theOperatorIsAnotherTree
  1..0
  ok 3 - theOperatorIsAnotherTree # time=1.675ms
  
  # Subtest: planIsDeterministic
  not ok 1 - plan
    ---
    found: |-
      Object {
        "apiDocs": Array [
          Object {
            "docDeployment": "kustomize",
            "docId": "blong",
            "docName": "blong",
            "docRealm": "blong",
            "docUrl": "/documentation/blong",
            "docVersion": "<realm version>",
          },
  ```

- 🔴 failed **index.test.ts › kustomize flow (server) › tree generate › objectsAreFingerprinted › generatedTree** — `../../core/blong-chain/executor.ts:952`

  ```
  assertion failed (===)
  --- expected
  +++ actual
  @@ -244,21 +244,21 @@
       "deployments/kustomize.yaml": String(
         apiVersion: apps/v1
         kind: Deployment
         metadata:
           labels:
             app.kubernetes.io/instance: kustomize
             app.kubernetes.io/managed-by: blong-kustomize
             app.kubernetes.io/name: blong-suite
             app.kubernetes.io/part-of: blong-suite
             app.kubernetes.io/version: 1.0.0
  -          blong.feasible.one/spec-hash: ecd7f967557d9dc2
  +          blong.feasible.one/spec-hash: 43121474b0330293
           name: kustomize
           namespace: blong-suite
         spec:
           replicas: 1
           selector:
             matchLabels:
               app.kubernetes.io/instance: kustomize
               app.kubernetes.io/part-of: blong-suite
           template:
             metadata:
  @@ -274,20 +274,22 @@
                 blong.feasible.one/namespace-login: "true"
                 blong.feasible.one/namespace-session: "true"
             spec:
               containers:
                 - args:
                     - /opt/deploy/suite/index.ts
                     - release
                     - --kustomize.orchestrator
                     - --kustomize.ga
  ```


  The raw stream around it:

  ```tap
  1..1
  ok 42 - theVersionLabelIsTheSuitesOwn # time=4.8ms
  
  # Subtest: aVolumeIsNamedAfterItsArtifact
  ok 1 - volumeIdentity
  1..1
  ok 43 - aVolumeIsNamedAfterItsArtifact # time=0.866ms
  
  # Subtest: objectsAreFingerprinted
  ok 1 - generatedFileCount
  not ok 2 - generatedTree
    ---
    found: >-
      Object {
        "cache/blong-suite-fill-1.0.0-node-a.yaml": String(
          apiVersion: batch/v1
          kind: Job
          metadata:
            labels:
              app.kubernetes.io/instance: blong-suite-fill-1.0.0-node-a
              app.kubernetes.io/managed-by: blong-kustomize
              app.kubernetes.io/name: blong-suite
              app.kubernetes.io/part-of: blong-suite
  ```


## blong-sport

- 🟡 flaky **portal.play.ts › portal carries the sport menu** — `intermittent`
  - trace: `traces/40975461-860f-4b07-8855-5da3c549ede1-attachment.zip`
