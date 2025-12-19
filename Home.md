## K8sUtils Documentation

### Invoke-HelmUpgrade Output

`Invoke-HelmUpgrade` generates quite a bit of output. When run in an Azure DevOp pipeline it will use the group functionality to collapse log and event output to keep the important information visible. When running locally, the output will be more verbose, but can show colorized output.

The function first dumps out its parameters.

```text
Calling Invoke-HelmUpgrade with:

Name                           Value
----                           -----
Chart                          oci://myco.azurecr.io/helm/myco-app
ChartName                      myco-app
ChartVersion                   3.1.0
DeploymentSelector             app=backendtemplate-api
DryRun                         False
Namespace                      default
PodTimeoutSecs                 240
PreHookJobName                 backendtemplate-api
PreHookTimeoutSecs
ReleaseName                    backendtemplate-api
SkipRollbackOnError            False
ValueFile                      /agent/_work/_temp/values.yaml
Verbose                        False
```

### Happy Path Output

This section shows the output when everything goes well.

It then invokes the `helm upgrade` and shows its output.

```text
[INF] ═════════════════════════════════════════════════════════════════════════════╕
[INF] ──────────────────── Helm upgrade waiting 120s prehook job 'backendtemplate-api'
Pulled: myco.azurecr.io/helm/myco-app:3.1.0
Digest: sha256:53d0fc7ab5a455434f1d86d92d8c649f5b6d606222f9ad8627096533908c6eec
Release "backendtemplate-api" has been upgraded. Happy Helming!
NAME: backendtemplate-api
LAST DEPLOYED: Wed Aug 28 17:07:55 2024
NAMESPACE: default
STATUS: deployed
REVISION: 106
NOTES:
This is a template for App services.
[INF] ────────────────────────────── End Helm upgrade OK. (exit code 0)
[INF] ═════════════════════════════════════════════════════════════════════════════╛
```

If you have a Helm pre-install hook job, it will get its events and logs. In AzDO, if it was successful, they will be collapsed. If it failed, the logs will be expanded. The hand emoji and all caps help indicate to the user that the context is collapsed. (Originally folks couldn't find the logs or event since it wasn't as obvious.)

![Hook Output](images/hook-output.png)

Then it will check the status of the pods in the deployment, dumping out their events and logs as it did for the pre-install hook job.

![PodOutput](images/pod-output.png)

For the console, it will use colorized output by default. Errors will be in red.

![ColorConsole](images/color-console.png)

At the end, the final status is output as JSON, which my sample YAML writes to the log, then checks for a successful deployment to set the exit code 1 if the deployment failed.

```json
{
  "ReleaseName": "backendtemplate-api",
  "Running": true,
  "PodStatuses": [
    {
      "PodName": "backendtemplate-api-deployment-77c5c5d447-jgcmt",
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
    "PodName": "backendtemplate-api-h76w9",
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

### Error Path Output

There are many ways that a deployment can fail. Some will show up in the Helm upgrade output, others in the events, or others will be shown in the pods' log.

Here's an example where the pod crashes and K8s gets a `Backoff` error. The dumped logs show the reason for the crash.

![Console Error](images/color-console-error.png)

