# otel-resources-helm

Helm chart with the OpenTelemetry collector (a DaemonSet that reads pod logs and receives OTLP) and the `Instrumentation`
resources for auto-instrumentation. GlueOps/k8s-monitoring-helm deploys it and pins the collector image.

- `templates/otel-collector.yaml`: collector config and `Instrumentation`
- `templates/otel-collector-rbac.yaml`: what the collector may read from the Kubernetes API
- `README.md` is generated: edit `README.md.gotmpl` and the comments in `values.yaml`

## Test

- Render: `docker run --rm -v "$PWD":/w -w /w alpine/helm:3.19.5 template . --set captain_domain=example.com`
- App names in the logs, in a clone of k8s-monitoring-helm: `hack/test-log-names/run.sh <path to this repo>`. Its CI runs the
  same test on every upgrade of this chart or the collector.
- After a Kubernetes minor upgrade, compare `service_name` of one Deployment with a name of over 47 characters and of one
  CronJob with their real names. The test uses fake pods, so it can't see a change in how Kubernetes builds names.

## Decisions

- `service_name` of pod logs is the name of the workload that owns the pod (see the README). Changing its meaning breaks
  customers' links, searches and alerts. For another name, such as the Argo CD app, add a separate label.
- The collector may list all pods of the cluster. That includes environment values written directly in the pod spec, not
  Secrets.
- `wait_for_metadata` stays `false`: a wrong name now and then is better than no logs.
- No alert for failed owner lookups, and no rules or annotation for tools that create pods directly, until someone needs it.
