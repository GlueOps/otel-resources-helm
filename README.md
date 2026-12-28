# otel-resources

![Version: 1.3.0](https://img.shields.io/badge/Version-1.3.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square)

OpenTelemetry Collector resources

## Install

```sh
helm install otel-resources oci://ghcr.io/glueops/otel-resources-helm/otel-resources --version 1.3.0
```

Every push to a branch also publishes a test chart, version `0.0.0-sha-<full commit>`, at the same address. It is deleted
after 5 days, so use it only to test.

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
| collector.cardinalityGuardian.mode | string | `"report"` | off | report (a copy of the metrics goes through the processor, Prometheus gets them unchanged; offenders show in the otelcol_processor_cardinality_* self-metrics) | drop (flagged data points are dropped) |
| collector.cardinalityGuardian.neverDropLabels | list | `["http.status_code","http.response.status_code","http.method","http.request.method","http.route","region"]` | attribute keys that are never flagged |
| collector.ipAggKafka.brokers | list | `["glueops-core-tempo-kafka.glueops-core-monitoring.svc.cluster.local:9092"]` | Kafka brokers |
| collector.ipAggKafka.enabled | bool | `true` | also export spans to Kafka for ip-agg-streams |
| collector.ipAggKafka.encoding | string | `"otlp_proto"` | otlp_proto (smaller) or otlp_json; must match ip-agg-streams' INPUT_FORMAT |
| collector.ipAggKafka.internalAddressRegex | string | `"^(10\\.|127\\.|169\\.254\\.|192\\.168\\.|172\\.(1[6-9]|2[0-9]|3[01])\\.|100\\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\\.|::1$|(?i:f[cd][0-9a-f]{2}|fe[89ab][0-9a-f]):)"` | client addresses that are not counted: private, carrier-grade NAT, loopback and link-local ranges. Visitors of apps that only record the proxy's address (Python and .NET ignore X-Forwarded-For) are not counted either. |
| collector.ipAggKafka.keepAttributes | list | `["client.address","http.client_ip","net.peer.ip"]` | span attributes kept on the copy (the client IP, in ip-agg-streams' IP_ATTRIBUTES order). Every other span attribute (http.target, http.route, http.method, ...), the span name, span events and all resource and scope attributes are dropped before Kafka; Tempo still gets the full spans. |
| collector.ipAggKafka.queueMiB | int | `16` | in-memory queue cap in MiB for the Kafka exporter; spans past it are dropped for this copy only |
| collector.ipAggKafka.topic | string | `"otlp-spans-ip"` | topic ip-agg-streams reads. Auto-created with the broker's defaults if missing; ip-agg-streams applies its limits |
| collector.logExport.otlpQueueMiB | int | `8` | the same for logs that apps send over OTLP; past it, they are dropped |
| collector.logExport.queueMiB | int | `16` | in-memory queue cap in MiB of serialized logs; past it, reading the log files pauses |
| collector.logExport.retryMaxElapsedTime | string | `"1h"` | how long a failed log batch is retried before it is dropped; the batches behind it wait |
| collector.memoryLimitMiB | int | `512` | container memory limit of each collector pod (DaemonSet). memory_limiter and GOMEMLIMIT are derived from it. |
| collector.metricExport.queueBatches | int | `100` | batches kept per Prometheus replica while it is unreachable; newer ones are dropped for that replica only |
| collector.remoteWriteEndpoints | list | `["http://prometheus-glueops-core-kps-prometheus-0.prometheus-operated.glueops-core-monitoring.svc:9090/api/v1/write","http://prometheus-glueops-core-kps-prometheus-1.prometheus-operated.glueops-core-monitoring.svc:9090/api/v1/write"]` | Prometheus remote-write endpoints; every metric is written to each one. One per kube-prometheus-stack replica (pod DNS through the operator's headless prometheus-operated Service), so both replicas hold the full data. |
| collector.resources.requests.cpu | string | `"50m"` |  |
| collector.resources.requests.memory | string | `"256Mi"` |  |
| collector.spanmetrics.aggregationCardinalityLimit | int | `2000` | max unique span-metric dimension combinations tracked per service, in each collector pod; extra combinations go to an otel.metric.overflow="true" series. 0 disables the limit. |
| collector.spanmetrics.seriesExpiration | string | `"1h"` | a dimension combination with no spans for this long is dropped, which frees its slot under aggregationCardinalityLimit and stops it being re-exported. Active combinations never expire. 0 keeps them until the pod restarts. Too short, and the limit no longer holds back an app with IDs in its span names. |
| collector.traceExport.queueMiB | int | `32` | in-memory queue cap in MiB of serialized spans (in-memory size is a few times larger); keep it well under memoryLimitMiB |
| collector.traceExport.retryMaxElapsedTime | string | `"10m"` | how long a failed trace batch is retried before it is dropped |
| instrumentation.images.apacheHttpd | string | `"ghcr.repo.gpkg.io/open-telemetry/opentelemetry-operator/autoinstrumentation-apache-httpd:1.0.4"` | Apache module image, tag only |
| instrumentation.images.dotnet | string | `"ghcr.repo.gpkg.io/open-telemetry/opentelemetry-operator/autoinstrumentation-dotnet:1.15.0"` | .NET agent image, tag only |
| instrumentation.images.java | string | `"ghcr.repo.gpkg.io/open-telemetry/opentelemetry-operator/autoinstrumentation-java:2.28.1"` | Java agent image, tag only |
| instrumentation.images.nginx | string | `"ghcr.repo.gpkg.io/open-telemetry/opentelemetry-operator/autoinstrumentation-apache-httpd:1.0.4"` | nginx module image, tag only (the Apache and nginx modules ship in the same image) |
| instrumentation.images.nodejs | string | `"ghcr.repo.gpkg.io/open-telemetry/opentelemetry-operator/autoinstrumentation-nodejs:0.76.0"` | Node.js agent image, tag only |
| instrumentation.images.python | string | `"ghcr.repo.gpkg.io/open-telemetry/opentelemetry-operator/autoinstrumentation-python:0.67b1"` | Python agent image, tag only |
