# Failed tests

_feasibleone/blong · workflow Build · build #804_

[Full run](https://github.com/feasibleone/blong/actions/runs/50392719525) | [Allure report](index.html)

**5 failing test(s) in 3 package(s)**

## blong-kustomize

- 🔴 failed **index.test.ts › kustomize flow (server) › plan find › planIsDeterministic › plan** — `../../core/blong-chain/executor.ts:952`

  ```
  assertion failed (===)
  --- expected
  +++ actual
  @@ -8,45 +8,45 @@
           "docRealm": "blong",
           "docUrl": "/documentation/blong",
           "docVersion": "1.0.0",
         },
         Object {
           "docDeployment": "kustomize",
           "docId": "identity",
           "docName": "identity",
           "docRealm": "kustomize",
           "docUrl": "/documentation/identity",
  -        "docVersion": "0.16.0",
  +        "docVersion": "0.17.0",
         },
         Object {
           "docDeployment": "kustomize",
           "docId": "kustomize",
           "docName": "kustomize",
           "docRealm": "kustomize",
           "docUrl": "/documentation/kustomize",
  -        "docVersion": "0.16.0",
  +        "docVersion": "0.17.0",
         },
         Object {
           "docDeployment": "kustomize",
           "docId": "login",
           "docName": "login",
           "docRealm": "kustomize",
           "docUrl": "/documentation/login",
  -        "docVersion": "0.16.0",
  +        "docVersion": "0.17.0",
         },
         Object {
           "docDeployment": "kustomize",
           "docId": "session",
           "docName": "session",
           "docRealm": "kustomize",
           "docUrl": "/documentation/session",
  -        "doc
  ```


  The raw stream around it:

  ```tap
  # Subtest: aRealmDeclaresItsOwnRole
  1..0
  ok 2 - aRealmDeclaresItsOwnRole # time=2.031ms
  
  # Subtest: theOperatorIsAnotherTree
  1..0
  ok 3 - theOperatorIsAnotherTree # time=1.481ms
  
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
            "docVersion": "1.0.0",
          },
  ```

- 🔴 failed **index.test.ts › kustomize flow (server) › tree generate › objectsAreFingerprinted › generatedTree** — `../../core/blong-chain/executor.ts:952`

  ```
  assertion failed (===)
  --- expected
  +++ actual
  @@ -162,57 +162,57 @@
                   "docRealm": "blong",
                   "docDeployment": "kustomize",
                   "docVersion": "1.0.0",
                   "docUrl": "/documentation/blong"
                 },
                 {
                   "docId": "identity",
                   "docName": "identity",
                   "docRealm": "kustomize",
                   "docDeployment": "kustomize",
  -                "docVersion": "0.16.0",
  +                "docVersion": "0.17.0",
                   "docUrl": "/documentation/identity"
                 },
                 {
                   "docId": "kustomize",
                   "docName": "kustomize",
                   "docRealm": "kustomize",
                   "docDeployment": "kustomize",
  -                "docVersion": "0.16.0",
  +                "docVersion": "0.17.0",
                   "docUrl": "/documentation/kustomize"
                 },
                 {
                   "docId": "login",
                   "docName": "login",
                   "docRealm": "kustomize",
                   "docDeployment": "kustomize",
  -                "docVersion": "0.16.0",
  +                "docVersion": "0.17.0",
  ```


  The raw stream around it:

  ```tap
  1..1
  ok 42 - theVersionLabelIsTheSuitesOwn # time=3.879ms
  
  # Subtest: aVolumeIsNamedAfterItsArtifact
  ok 1 - volumeIdentity
  1..1
  ok 43 - aVolumeIsNamedAfterItsArtifact # time=0.966ms
  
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

- 🔴 failed **portal.play.ts › portal carries the sport menu** — `intermittent`
  - trace: `traces/cc3edfb7-896f-4964-8463-6df11a1c77ff-attachment.zip`

## blong-suite

- 🔴 failed **../../../demo/blong-marine/test/species.play.ts › Marine Species › browse marine species** — `new`
  - trace: `traces/a6347126-576b-4a57-aaab-7c8e9a23821d-attachment.zip`
- 🔴 failed **../../../demo/blong-marine/test/portal.play.ts › open and close browse tab** — `new`
  - trace: `traces/6dfa2a0b-f062-4786-8421-c295d8ce647f-attachment.zip`
