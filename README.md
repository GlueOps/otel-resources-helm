# otel-resources

![Version: 1.8.0](https://img.shields.io/badge/Version-1.8.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square)

OpenTelemetry Collector resources

## Install

```sh
helm install otel-resources oci://ghcr.io/glueops/otel-resources-helm/otel-resources --version 1.8.0
```

Every push to a branch also publishes a test chart, version `0.0.0-sha-<full commit>`, at the same address. It is deleted
after 5 days, so use it only to test.

## For app teams

### The app name in the logs

In Loki, `service_name` is the name of the Deployment, StatefulSet, DaemonSet, CronJob, KEDA ScaledJob or Argo Rollout that
the pod belongs to, or else of the Job. All containers of a pod share it. It is not the Argo CD app or the Helm release, and
labels or `OTEL_SERVICE_NAME` don't change it. Two namespaces can have the same name, so always search with both:

```logql
{k8s_namespace_name="shop", service_name="checkout"}
```

The collector asks Kubernetes for the owner. Where that gives nothing, it guesses the name from the pod name:

- Pods made by other tools. If the tool gives its pods random names, each run or pod gets its own name in the logs: Tekton,
  Argo Workflows, Airflow, Spark, GitLab runner, vcluster. Search these by namespace and `k8s_pod_name`.
- Lines read just after a collector starts, and new pods while the Kubernetes API is down. The guess is wrong for long names,
  as Kubernetes shortens their pod names, and for KEDA ScaledJobs, CronJob runs started from Argo CD and Jobs whose name
  ends in a date.

Also different: a CronJob run started with `kubectl` has the name of its Job, a Knative service gets a new name with each
release, an Argo CD hook with `generateName` gets one with each sync, and logs that apps send over OTLP carry the name the app
gives itself.

### URL parameters in traces

URL parameters can contain passwords, tokens and personal data, so traces don't show them:
`https://example.com/search?q=shoes` is stored as `https://example.com/search?REDACTED`.

To keep them for one app, set this environment variable on its container. It works with our agents and with your own
OpenTelemetry SDK:

```yaml
# Deployment: spec.template.spec.containers[].env
- name: OTEL_RESOURCE_ATTRIBUTES
  value: glueops.url_parameters=keep
```

- If the variable is already set, add it after a comma: `team=shop,glueops.url_parameters=keep`.
- Spelling and lower case matter. With a typo, the parameters stay hidden.
- Values of parameters whose names look secret, such as `token`, `password`, `code` or `email`, are always replaced with
  `REDACTED`. This goes by the name, so a secret under another name stays visible. Don't use `keep` for an app that has such
  secrets in its URLs.
- In error messages, all parameter values are hidden, even with `keep`.
- .NET: our agent hides the values itself. Also set `OTEL_DOTNET_EXPERIMENTAL_ASPNETCORE_DISABLE_URL_QUERY_REDACTION` and
  `OTEL_DOTNET_EXPERIMENTAL_HTTPCLIENT_DISABLE_URL_QUERY_REDACTION` to `true`.
- With our agents, the pod annotation `resource.opentelemetry.io/glueops.url_parameters: keep` does the same.

To check it, send a request and search in Grafana (Explore, Tempo) for `{ resource.glueops.url_parameters = "keep" }`.

Not covered: secrets in the path of a URL, in log lines and in Traefik's access logs.

### What the request metrics count

Request rates, error rates and response times (`span_metrics_*`) leave out metric scrapes and health checks from
Kubernetes, AWS load balancers and Google load balancers. They are recognized by their user agent, which anyone can fake, so
don't use these numbers to detect abuse. Their traces are still in Tempo.

Known issue: Next.js reports each request twice, once without a user agent, so its health checks still count. The table "Who
calls this app" and the apps' own `http_server_*` metrics also include health checks.

### Tracing .NET apps

Our agent works with .NET 10 and 11. Apps on .NET 8 or 9 run normally but send no traces.

- Alpine images also need the pod annotation `instrumentation.opentelemetry.io/otel-dotnet-auto-runtime: linux-musl-x64`.
  Without it, the app runs normally but sends no traces.
- The agent needs 40-60 MiB more memory per pod and makes the start slower: in our test 3 seconds instead of 0.4 with a CPU
  limit of 500m, and 9 seconds instead of 1 with 250m. If the app has a liveness probe, allow for that or add a startup probe.

### Apps with their own OpenTelemetry SDK, such as Go

**Known issue:** if such an app doesn't say which pod it is, all its pods write to the same metric series and the numbers are
wrong. Apps that use our agents are not affected.

**Required:** add this annotation to the pod template of every app that sends metrics with its own SDK. It installs nothing in
the app. It only sets the standard `OTEL_*` variables: the app's name, namespace and pod, and the address of the collector.

```yaml
# Deployment: spec.template.metadata.annotations
instrumentation.opentelemetry.io/inject-sdk: glueops-core-monitoring/default-unpinned
```

- The app's SDK has to read these variables. If the code sets its own resource, it must include them, in Go with
  `resource.WithFromEnv()`.
- The address is for OTLP over HTTP (port 4318). For gRPC, set `OTEL_EXPORTER_OTLP_ENDPOINT` yourself, with port 4317.
- Several processes in one pod, such as gunicorn workers, each need their own `service.instance.id`.

Without the annotation, set the pod name yourself:

```yaml
# Deployment: spec.template.spec.containers[].env
- name: POD_NAME
  valueFrom:
    fieldRef:
      fieldPath: metadata.name
- name: OTEL_RESOURCE_ATTRIBUTES
  value: service.instance.id=$(POD_NAME)
```

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| captain_domain | string | `""` |  |
| collector.cardinalityGuard.dropAttributeKeysRegex | string | `"(?i)^(.*[._-])?(user|session|request|trace|span|order|customer|cart|transaction|correlation|message|account|device)[._-]?id$|^(.*[._-])?(e?mail|email[._-]?address|user[._-]?name|uuid|guid)$|^(url\\.(full|path|query)|http\\.(url|target))$"` | data points with an attribute key matching this are dropped: per-entity IDs, e-mail addresses, user names and raw URLs as labels |
| collector.cardinalityGuard.maxAttributeValueLength | int | `256` | attribute values are cut to this many characters |
| collector.cardinalityGuard.maxAttributes | int | `20` | data points with more attributes than this are dropped |
| collector.cardinalityGuardian.epochSeconds | int | `300` | epoch length in seconds (minimum 10) |
| collector.cardinalityGuardian.maxNewValuesPerEpoch | int | `100` | more new distinct values than this for one metric attribute than in the previous epoch flags the attribute |
| collector.cardinalityGuardian.maxTrackers | int | `10000` | max (metric, attribute) pairs tracked per collector pod; new pairs past it are not checked |
| collector.cardinalityGuardian.mode | string | `"report"` | off | report (a copy of the metrics goes through the processor, Thanos Receive gets them unchanged; offenders show in the otelcol_processor_cardinality_* self-metrics) | drop (flagged data points are dropped) |
| collector.cardinalityGuardian.neverDropLabels | list | `["http.status_code","http.response.status_code","http.method","http.request.method","http.route","region"]` | attribute keys that are never flagged |
| collector.ipAggKafka.brokers | list | `["glueops-core-tempo-kafka.glueops-core-monitoring.svc.cluster.local:9092"]` | Kafka brokers |
| collector.ipAggKafka.enabled | bool | `true` | also export spans to Kafka for ip-agg-streams |
| collector.ipAggKafka.encoding | string | `"otlp_proto"` | otlp_proto (smaller) or otlp_json; must match ip-agg-streams' INPUT_FORMAT |
| collector.ipAggKafka.internalAddressRegex | string | `"^(10\\.|127\\.|169\\.254\\.|192\\.168\\.|172\\.(1[6-9]|2[0-9]|3[01])\\.|100\\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\\.|::1$|(?i:f[cd][0-9a-f]{2}|fe[89ab][0-9a-f]):)"` | client addresses that are not counted: private, carrier-grade NAT, loopback and link-local ranges |
| collector.ipAggKafka.keepAttributes | list | `["client.address","http.client_ip","net.peer.ip"]` | span attributes kept on the copy (the client IP, in ip-agg-streams' IP_ATTRIBUTES order). Every other span attribute (http.target, http.route, http.method, ...), the span name, span events and all resource and scope attributes are dropped before Kafka; Tempo still gets the full spans. |
| collector.ipAggKafka.queueMiB | int | `16` | in-memory queue cap in MiB for the Kafka exporter; spans past it are dropped for this copy only |
| collector.ipAggKafka.topic | string | `"otlp-spans-ip"` | topic ip-agg-streams reads. Auto-created with the broker's defaults if missing; ip-agg-streams applies its limits |
| collector.logExport.otlpQueueMiB | int | `8` | the same for logs that apps send over OTLP; past it, they are dropped |
| collector.logExport.queueMiB | int | `16` | in-memory queue cap in MiB of serialized logs; past it, reading the log files pauses |
| collector.logExport.retryMaxElapsedTime | string | `"1h"` | how long a failed log batch is retried before it is dropped; the batches behind it wait |
| collector.memoryLimitMiB | int | `512` | container memory limit of each collector pod (DaemonSet). memory_limiter and GOMEMLIMIT are derived from it. |
| collector.metricExport.queueBatches | int | `100` | batches kept while Thanos Receive is unreachable; newer ones are dropped |
| collector.remoteWriteEndpoint | string | `"http://glueops-core-thanos-receive-router.glueops-core-monitoring.svc:10908/api/v1/receive"` | Thanos Receive's remote-write address. It keeps the copies itself. |
| collector.resources.limits.cpu | string | `""` | None by default: a throttled collector drops data. The memory limit is memoryLimitMiB. |
| collector.resources.requests.cpu | string | `"50m"` |  |
| collector.resources.requests.memory | string | `"256Mi"` |  |
| collector.scrape.queueBatches | int | `300` | batches kept while Thanos Receive is unreachable; newer ones are dropped |
| collector.scrape.sampleLimit | int | `50000` | a target with more metrics than this is not collected at all, unless its monitor sets its own sampleLimit |
| collector.spanmetrics.aggregationCardinalityLimit | int | `2000` | max unique span-metric dimension combinations tracked per service, in each collector pod; extra combinations go to an otel.metric.overflow="true" series. 0 disables the limit. |
| collector.spanmetrics.seriesExpiration | string | `"1h"` | a dimension combination with no spans for this long is dropped, which frees its slot under aggregationCardinalityLimit and stops it being re-exported. Active combinations never expire. 0 keeps them until the pod restarts. Too short, and the limit no longer holds back an app with IDs in its span names. |
| collector.traceExport.queueMiB | int | `32` | in-memory queue cap in MiB of serialized spans (in-memory size is a few times larger); keep it well under memoryLimitMiB |
| collector.traceExport.retryMaxElapsedTime | string | `"10m"` | how long a failed trace batch is retried before it is dropped |
| instrumentation.images.apacheHttpd | string | `"ghcr.repo.gpkg.io/open-telemetry/opentelemetry-operator/autoinstrumentation-apache-httpd:1.0.4"` | Apache module image, tag only |
| instrumentation.images.dotnet | string | `"ghcr.repo.gpkg.io/open-telemetry/opentelemetry-operator/autoinstrumentation-dotnet:1.20.0"` | .NET agent image, tag only. Supports .NET 10 and 11, not 8 and 9 |
| instrumentation.images.java | string | `"ghcr.repo.gpkg.io/open-telemetry/opentelemetry-operator/autoinstrumentation-java:2.28.1"` | Java agent image, tag only |
| instrumentation.images.nginx | string | `"ghcr.repo.gpkg.io/open-telemetry/opentelemetry-operator/autoinstrumentation-apache-httpd:1.0.4"` | nginx module image, tag only (the Apache and nginx modules ship in the same image) |
| instrumentation.images.nodejs | string | `"ghcr.repo.gpkg.io/open-telemetry/opentelemetry-operator/autoinstrumentation-nodejs:0.76.0"` | Node.js agent image, tag only |
| instrumentation.images.python | string | `"ghcr.repo.gpkg.io/open-telemetry/opentelemetry-operator/autoinstrumentation-python:0.67b1"` | Python agent image, tag only |
| targetAllocator.nodeSelector | object | `{}` | nodes it may run on. The 2 pods need different nodes. |
| targetAllocator.resources | object | `{}` | CPU and memory of each of its 2 pods |
| targetAllocator.tolerations | list | `[]` |  |
