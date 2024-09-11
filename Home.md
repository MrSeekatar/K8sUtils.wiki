# K8sUtils Sample Output <!-- omit in toc -->

- [Sample Output of Successful Run](#sample-output-of-successful-run)
  - [Dump of Parameters](#dump-of-parameters)
  - [Helm Upgrade Output](#helm-upgrade-output)
  - [PreHook Output](#prehook-output)
  - [Main Pod Output](#main-pod-output)
  - [Final Output](#final-output)
- [Sample Output from Failures](#sample-output-from-failures)
  - [Event](#event)
  - [Pod Crash](#pod-crash)

This wiki shows some of the output from K8sUtils runs in Azure DevOps and locally. There is quite a bit of output, especially for the events and logs. For Azure DevOps, it uses the `group` functionality to create a collapsed, expandable areas to cut down on the noise. Timestamps are not shown in Azure DevOps output since they can be toggled on in the UI.

The following sections show truncated output from each phase of the `Invoke-HelmUpgrade` run to give you an idea of what to expect. Output from `Get-JobStatus` will be similar to the pod output below.

## Sample Output of Successful Run

### Dump of Parameters

First is a dump of the input parameters to the K8sUtils run. (Collapsed in Azure DevOps)

```text
[2024-09-07 07:05:44Z INF] ══════════════════════════════════════════════════════════════════════════════╕
[2024-09-07 07:05:44Z INF] ────────────────────────────── Invoke-HelmUpgrade parameters
Invoke-HelmUpgrade parameters:
    ValueFile: minimal_values.yaml
    ChartName: minimal
    ReleaseName: test
    DeploymentSelector: app.kubernetes.io/instance=test,app.kubernetes.io/name=minimal
    Chart: .
    ChartVersion:
    Namespace: default
    PreHookJobName: test-prehook
    PodTimeoutSecs: 600
    PreHookTimeoutSecs: 15
    PollIntervalSec: 3
    SkipRollbackOnError: False
    DryRun: False
    ColorType: ANSI
    Helm extra params --set deployment.enabled=true,replicaCount=1
[2024-09-07 07:05:44Z INF] ══════════════════════════════════════════════════════════════════════════════╛
```

### Helm Upgrade Output

This is the output from the Helm upgrade command. Helm output is never collapsed.

```text
[INF] ═════════════════════════════════════════════════════════════════════════════╕
[INF] ──────────────────── Helm upgrade waiting 120s prehook job 'backendtemplate-api'
Pulled: loyal.azurecr.io/helm/loyal-app:3.1.0
Digest: sha256:53d0fc7ab5a455434f1d86d92d8c649f5b6d606222f9ad8627096533908c6eec
Release "backendtemplate-api" has been upgraded. Happy Helming!
NAME: backendtemplate-api
LAST DEPLOYED: Mon Sep  9 17:28:55 2024
NAMESPACE: default
STATUS: deployed
REVISION: 32
NOTES:
This is a template for Loyal App services.
This template covers all api deployments, ex. Guide, Connect, Empower, Dolores, etc.
To deploy a service, you need to provide values.yaml file with correct values.
[INF] ────────────────────────────── End Helm upgrade OK. (exit code 0)
[INF] ═════════════════════════════════════════════════════════════════════════════╛
```

### PreHook Output

After the Helm upgrade, if there was a Helm pre-install hook, that job is checked. This is output from a local run.

```text
[2024-09-07 07:05:50Z INF] Checking preHook job pod 1/1 preHook job pod test-prehook-4fsbw in Succeeded phase
[2024-09-07 07:05:50Z INF]        0/1 containers ready. 0s elapsed of 1s.
[2024-09-07 07:05:50Z INF] ────────────────────────────── preHook job pod test-prehook-4fsbw has all containers ready or completed. Status is Completed
[2024-09-07 07:05:50Z INF] ══════════════════════════════════════════════════════════════════════════════╕
[2024-09-07 07:05:50Z INF] ────────────────────────────── Events for preHook job pod test-prehook-4fsbw

type   reason    message                                                                  creationTimestamp
----   ------    -------                                                                  -----------------
Normal Scheduled Successfully assigned default/test-prehook-4fsbw to lima-rancher-desktop 9/10/2024 11:05:44 AM
Normal Pulled    Container image "minimal:latest" already present on machine              9/10/2024 11:05:45 AM
Normal Created   Created container minimal-as-init                                        9/10/2024 11:05:45 AM
Normal Started   Started container minimal-as-init                                        9/10/2024 11:05:45 AM
Normal Pulled    Container image "init-app:latest" already present on machine             9/10/2024 11:05:46 AM
Normal Created   Created container pre-install-upgrade-job                                9/10/2024 11:05:46 AM
Normal Started   Started container pre-install-upgrade-job                                9/10/2024 11:05:46 AM


[2024-09-07 07:05:50Z INF] ────────────────────────────── End events for preHook job pod test-prehook-4fsbw
[2024-09-07 07:05:50Z INF] ══════════════════════════════════════════════════════════════════════════════╛
[2024-09-07 07:05:50Z INF] ══════════════════════════════════════════════════════════════════════════════╕
[2024-09-07 07:05:50Z INF] ────────────────────────────── Logs for preHook job pod test-prehook-4fsbw
[pod/test-prehook-4fsbw/minimal-as-init] Minimal-API is starting up
...
[pod/test-prehook-4fsbw/pre-install-upgrade-job] Init/Hook app is done
[2024-09-07 07:05:51Z INF] ────────────────────────────── End logs for preHook job pod test-prehook-4fsbw
[2024-09-07 07:05:51Z INF] ══════════════════════════════════════════════════════════════════════════════╛
[2024-09-07 07:05:51Z INF] All preHook job pods (1/1) that matched selector job-name=test-prehook are running
```

In Azure DevOps, if everything is successful, the event and log output will be collapsed.

![PreHook text](/images/pre-hook.png)

### Main Pod Output

Similar to the pre-hook output, K8sUtils looks for all of the pods of the deployment and gets their events and logs. Here's a happy-path output in Azure DevOps.

```text
[INF] Looking for 1 pod with pod-template-hash=dd75cd7ff
[INF] Checking status of pods that match selector pod-template-hash=dd75cd7ff for 420s
[INF] Checking pod 1/1 pod backendtemplate-api-deployment-dd75cd7ff-clh4f in Running phase
[INF]        0/1 containers ready. 12s elapsed of 420s.
...
[INF] Checking pod 1/1 pod backendtemplate-api-deployment-dd75cd7ff-clh4f in Running phase
[INF]        1/1 containers ready. 17s elapsed of 420s.
[INF] pod backendtemplate-api-deployment-dd75cd7ff-clh4f has all containers ready or completed. Status is Running
[INF] ═════════════════════════════════════════════════════════════════════════════╕
 👈 CLICK ▸ TO EXPAND [INF] Events for pod backendtemplate-api-deployment-dd75cd7ff-clh4f
[INF] ═════════════════════════════════════════════════════════════════════════════╛
[INF] ═════════════════════════════════════════════════════════════════════════════╕
 👈 CLICK ▸ TO EXPAND [INF] Logs for pod backendtemplate-api-deployment-dd75cd7ff-clh4f
[INF] ═════════════════════════════════════════════════════════════════════════════╛
[INF] All pods (1/1) that matched selector pod-template-hash=dd75cd7ff are running

[INF] ═════════════════════════════════════════════════════════════════════════════╛
```

### Final Output

`Invoke-HelmUpgrade` returns an object with details about all of the pods that are in the deployment. In my sample Azure DevOps pipeline task, I convert that to JSON and log it.

```json
{
  "ReleaseName": "backendtemplate-api",
  "Running": true,
  "PodStatuses": [
    {
      "PodName": "backendtemplate-api-deployment-dd75cd7ff-clh4f",
      "Status": "Running",
      "ContainerStatuses": [
        {
          "ContainerName": "backendtemplate-api",
          "Status": "Running",
          "Reason": null
        }
      ],
      "InitContainerStatuses": null,
      "LastBadEvents": null,
      "PodLogFile": ""
    }
  ],
  "PreHookStatus": {
    "PodName": "backendtemplate-api-449fk",
    "Status": "Completed",
    "ContainerStatuses": [
      {
        "ContainerName": "backendtemplate-api-perses",
        "Status": "Completed",
        "Reason": null
      }
    ],
    "InitContainerStatuses": null,
    "LastBadEvents": null,
    "PodLogFile": ""
  },
  "RollbackStatus": "DeployedOk"
}
```

## Sample Output from Failures

### Event

If a pod doesn't start, the events are shown. Here's a bad image tag.

```text
[2024-09-07 10:35:04Z ERR] ────────────────────────────── Pod test-minimal-5474df86d-vn2n8 has 2 errors
[2024-09-07 10:35:05Z ERR] ══════════════════════════════════════════════════════════════════════════════╕ ERROR
[2024-09-07 10:35:05Z INF] ────────────────────────────── Events for pod test-minimal-5474df86d-vn2n8

type    reason            message                                                                            creationTimestamp
----    ------            -------                                                                            -----------------
Normal  Scheduled         Successfully assigned default/test-minimal-5474df86d-vn2n8 to lima-rancher-desktop 9/10/2024 2:35:02 PM
Warning ErrImageNeverPull Container image "minimal:badImage" is not present with pull policy of Never        9/10/2024 2:35:03 PM
Warning Failed            Error: ErrImageNeverPull                                                           9/10/2024 2:35:03 PM


[2024-09-07 10:35:05Z INF] ────────────────────────────── End events for pod test-minimal-5474df86d-vn2n8
[2024-09-07 10:35:05Z ERR] ══════════════════════════════════════════════════════════════════════════════╛
```

By default success messages are green and errors will be in red. For example:

![Error test](/images/error-text.png)

### Pod Crash

If a pod crashes, the event and logs will be shown. The logs below show that the events detected a back-off error and the logs of the pod are shown.

```text
[2024-09-07 10:39:44Z ERR] ────────────────────────────── Pod test-minimal-7949c7f76b-v4ngb has 1 errors
[2024-09-07 10:39:44Z ERR] ══════════════════════════════════════════════════════════════════════════════╕ ERROR
[2024-09-07 10:39:44Z INF] ────────────────────────────── Events for pod test-minimal-7949c7f76b-v4ngb

type    reason    message                                                                                                                         creationTimestamp
----    ------    -------                                                                                                                         -----------------
Normal  Scheduled Successfully assigned default/test-minimal-7949c7f76b-v4ngb to lima-rancher-desktop                                             9/10/2024 2:39:38 PM
Normal  Pulled    Container image "minimal:latest" already present on machine                                                                     9/10/2024 2:39:39 PM
Normal  Created   Created container minimal                                                                                                       9/10/2024 2:39:39 PM
Normal  Started   Started container minimal                                                                                                       9/10/2024 2:39:39 PM
Warning BackOff   Back-off restarting failed container minimal in pod test-minimal-7949c7f76b-v4ngb_default(17387121-3a1e-41b4-8f59-98971d74a57d) 9/10/2024 2:39:41 PM


[2024-09-07 10:39:44Z INF] ────────────────────────────── End events for pod test-minimal-7949c7f76b-v4ngb
[2024-09-07 10:39:44Z ERR] ══════════════════════════════════════════════════════════════════════════════╛
[2024-09-07 10:39:44Z ERR] ══════════════════════════════════════════════════════════════════════════════╕ ERROR
[2024-09-07 10:39:44Z INF] ────────────────────────────── Logs for pod test-minimal-7949c7f76b-v4ngb
Minimal-API is starting up
FailOnStart is set to True. RunCount is set to 0
Unhandled exception. System.Exception: >>>> Ow! FailOnStart is set to true! <<<<
   at Program.<Main>$(String[] args) in /src/minimal-api/Program.cs:line 99
[2024-09-07 10:39:44Z INF] ────────────────────────────── End logs for pod test-minimal-7949c7f76b-v4ngb
[2024-09-07 10:39:44Z ERR] ══════════════════════════════════════════════════════════════════════════════╛
```
