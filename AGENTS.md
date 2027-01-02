# otel-resources-helm

Helm chart with the OpenTelemetry collector (a DaemonSet that reads pod logs, collects the metrics of
ServiceMonitors and PodMonitors, and receives OTLP) and the `Instrumentation`
resources for auto-instrumentation. GlueOps/k8s-monitoring-helm deploys it and pins the collector image.

- `templates/otel-collector.yaml`: collector config and `Instrumentation`
- `templates/otel-collector-rbac.yaml`: what the collector may read from the Kubernetes API
- `templates/target-allocator-rbac.yaml`: the same for the target allocator, which tells each collector what to collect
- `hack/release-check/`: test apps for the release check below
- `README.md` is generated: edit `README.md.gotmpl` and the comments in `values.yaml`

## Test

- Render: `docker run --rm -v "$PWD":/w -w /w alpine/helm:3.19.5 template . --set captain_domain=example.com`
- App names in the logs, in a clone of k8s-monitoring-helm: `hack/test-log-names/run.sh <path to this repo>`. Its CI runs the
  same test on every upgrade of this chart or the collector.
- After a Kubernetes minor upgrade, compare `service_name` of one Deployment with a name of over 47 characters and of one
  CronJob with their real names. The test uses fake pods, so it can't see a change in how Kubernetes builds names.

## Release check

Before you bump an agent image here, or the operator in k8s-monitoring-helm, read the breaking changes in its release notes.
Then test the pair of versions you will ship, as a broken agent only shows as missing data:

1. On a test cluster with the new versions: `kubectl -n <namespace> apply -f hack/release-check/apps.yaml`. For settings that
   aren't released yet, copy `default-unpinned` to that namespace, change the copy, and use its name in the `inject-*`
   annotations. Argo CD undoes changes to the shared one.
2. Wait 10 minutes and run both queries in Grafana. Each must list `python`, `node`, `java` and `dotnet`:
   - Requests: `sum by (job) (rate(span_metrics_calls_total{job=~".*/release-check-.*", span_kind="SPAN_KIND_SERVER"}[5m])) * 60`
   - Error lines: `sum by (service_name) (count_over_time({service_name=~"release-check-.*"} |= "failing on purpose" [10m]))`
3. Put both results in the PR, and delete the apps.

## Decisions

- `service_name` of pod logs is the name of the workload that owns the pod (see the README). Changing its meaning breaks
  customers' links, searches and alerts. For another name, such as the Argo CD app, add a separate label.
- The collector may list all pods of the cluster. That includes environment values written directly in the pod spec, not
  Secrets.
- The target allocator may read Secrets in all namespaces, and every collector gets the logins of all monitors. Monitors with a
  login need it, and a changed password is picked up. The collector's own service account can't read Secrets.
- `wait_for_metadata` stays `false`: a wrong name now and then is better than no logs.
- No alert for failed owner lookups, and no rules or annotation for tools that create pods directly, until someone needs it.
