# Changelog

## [1.8.0](https://github.com/GlueOps/otel-resources-helm/compare/v1.7.1...v1.8.0) (2027-01-02)


### Features

* allow a CPU limit for the collector ([#67](https://github.com/GlueOps/otel-resources-helm/issues/67)) ([db2163a](https://github.com/GlueOps/otel-resources-helm/commit/db2163ac755e2b37212f5ad260eb52b2d3978122))

## [1.7.1](https://github.com/GlueOps/otel-resources-helm/compare/v1.7.0...v1.7.1) (2026-12-31)


### Bug Fixes

* keep the logs of traced Python apps and trace .NET apps ([#47](https://github.com/GlueOps/otel-resources-helm/issues/47)) ([51d2ca2](https://github.com/GlueOps/otel-resources-helm/commit/51d2ca2ff575ad0d27dc6921add7b1f8082d2e69))

## [1.7.0](https://github.com/GlueOps/otel-resources-helm/compare/v1.6.0...v1.7.0) (2026-12-30)


### Features

* **collector:** take the app name of logs from Kubernetes ([#45](https://github.com/GlueOps/otel-resources-helm/issues/45)) ([72d51fd](https://github.com/GlueOps/otel-resources-helm/commit/72d51fd306a4093e43ec07212b0f29d14d2164c4))

## [1.6.0](https://github.com/GlueOps/otel-resources-helm/compare/v1.5.1...v1.6.0) (2026-12-28)


### Features

* **collector:** hide URL parameters in traces and count only real requests ([#43](https://github.com/GlueOps/otel-resources-helm/issues/43)) ([fb72c52](https://github.com/GlueOps/otel-resources-helm/commit/fb72c522076c50ae4a9d1ba9ed4294b1c4a55459))

## [1.5.1](https://github.com/GlueOps/otel-resources-helm/compare/v1.5.0...v1.5.1) (2026-12-28)


### Bug Fixes

* **collector:** reconnect to Tempo when the connection is dead ([#40](https://github.com/GlueOps/otel-resources-helm/issues/40)) ([35ecfd9](https://github.com/GlueOps/otel-resources-helm/commit/35ecfd9be6feb3280c49c508e885e98db1189897))

## [1.5.0](https://github.com/GlueOps/otel-resources-helm/compare/v1.4.0...v1.5.0) (2026-12-28)


### Features

* **collector:** use the current HTTP attribute names, keep start-up arguments out of traces and fix app names in logs ([#38](https://github.com/GlueOps/otel-resources-helm/issues/38)) ([9ee2df5](https://github.com/GlueOps/otel-resources-helm/commit/9ee2df52e6576955ac0ca01531a42d402d32eeb1))

## [1.4.0](https://github.com/GlueOps/otel-resources-helm/compare/v1.3.1...v1.4.0) (2026-12-28)


### Features

* **ip-agg:** count the visitors of Python, .NET and nginx apps ([#36](https://github.com/GlueOps/otel-resources-helm/issues/36)) ([9e39007](https://github.com/GlueOps/otel-resources-helm/commit/9e390075b40e9fe5b8504f314d8011e53de868d5))

## [1.3.1](https://github.com/GlueOps/otel-resources-helm/compare/v1.3.0...v1.3.1) (2026-12-28)


### Bug Fixes

* **ip-agg:** count only outside clients, each under one address ([#34](https://github.com/GlueOps/otel-resources-helm/issues/34)) ([556289e](https://github.com/GlueOps/otel-resources-helm/commit/556289eeeb9f5765b1bf4424363a6cc826f2d789))

## [1.3.0](https://github.com/GlueOps/otel-resources-helm/compare/v1.2.2...v1.3.0) (2026-12-28)


### Features

* **instrumentation:** send the current HTTP names from Python and Node.js ([#31](https://github.com/GlueOps/otel-resources-helm/issues/31)) ([9c52c91](https://github.com/GlueOps/otel-resources-helm/commit/9c52c912b6d4ed4b76614a38334b5f45f457097d))


### Bug Fixes

* **instrumentation:** update the Python agent to 0.67b1 ([#33](https://github.com/GlueOps/otel-resources-helm/issues/33)) ([d221b0a](https://github.com/GlueOps/otel-resources-helm/commit/d221b0ab33fc62558bcf8eef587cf49e39b1aafb))

## [1.2.2](https://github.com/GlueOps/otel-resources-helm/compare/v1.2.1...v1.2.2) (2026-12-28)


### Bug Fixes

* **collector:** stop storing duplicate and reader details with every log line ([#29](https://github.com/GlueOps/otel-resources-helm/issues/29)) ([765ab00](https://github.com/GlueOps/otel-resources-helm/commit/765ab00147ed796919d1c27d9aaf2505a5a7a9c7))

## [1.2.1](https://github.com/GlueOps/otel-resources-helm/compare/v1.2.0...v1.2.1) (2026-12-28)


### Bug Fixes

* **collector:** survive backend outages and fix span metric labels ([#27](https://github.com/GlueOps/otel-resources-helm/issues/27)) ([c9fe31f](https://github.com/GlueOps/otel-resources-helm/commit/c9fe31f28d365362e8a4768d2d3b565a8e36e407))

## [1.2.0](https://github.com/GlueOps/otel-resources-helm/compare/v1.1.0...v1.2.0) (2026-12-27)


### Features

* **collector:** send logs through loki-gateway ([#25](https://github.com/GlueOps/otel-resources-helm/issues/25)) ([5018dcd](https://github.com/GlueOps/otel-resources-helm/commit/5018dcd902dd88ac7fe498feae68c0f5995ecf4c))

## [1.1.0](https://github.com/GlueOps/otel-resources-helm/compare/v1.0.2...v1.1.0) (2026-12-27)


### Features

* **collector:** run on every node and keep its place in the logs across restarts ([#23](https://github.com/GlueOps/otel-resources-helm/issues/23)) ([6dfdacd](https://github.com/GlueOps/otel-resources-helm/commit/6dfdacd51ac9a94c661d708d5a3ca1dca68ae830))

## [1.0.2](https://github.com/GlueOps/otel-resources-helm/compare/v1.0.1...v1.0.2) (2026-12-27)


### Bug Fixes

* **collector:** strip the container runtime prefix from log lines ([#21](https://github.com/GlueOps/otel-resources-helm/issues/21)) ([cfef1e4](https://github.com/GlueOps/otel-resources-helm/commit/cfef1e4cf086960ff7620e50fe0a7b20802139b4))

## [1.0.1](https://github.com/GlueOps/otel-resources-helm/compare/v1.0.0...v1.0.1) (2026-12-27)


### Continuous Integration

* publish a test chart for every branch push, never replace a release ([#19](https://github.com/GlueOps/otel-resources-helm/issues/19)) ([6cc625e](https://github.com/GlueOps/otel-resources-helm/commit/6cc625e78fbdad4eb6bfd1205553408f882b3a24))

## [1.0.0](https://github.com/GlueOps/otel-resources-helm/compare/v0.1.2...v1.0.0) (2026-12-27)


### ⚠ BREAKING CHANGES

* **instrumentation:** rename the platform Instrumentation to default-unpinned ([#13](https://github.com/GlueOps/otel-resources-helm/issues/13))

### Features

* **collector:** rename the collector to otel-collector and export over OTLP/HTTP ([#11](https://github.com/GlueOps/otel-resources-helm/issues/11)) ([9b39c15](https://github.com/GlueOps/otel-resources-helm/commit/9b39c15bb0fd3ba27ee03a85c182ece3feff2449))
* **collector:** retry and byte-sized queue on the Tempo trace exporter ([#14](https://github.com/GlueOps/otel-resources-helm/issues/14)) ([b0aa9c1](https://github.com/GlueOps/otel-resources-helm/commit/b0aa9c16814884b37336ee0fd32365245124e38e))
* drop client IP span-metric dimensions, add the ipAggKafka span copy for ip-agg-streams ([#17](https://github.com/GlueOps/otel-resources-helm/issues/17)) ([513ccf3](https://github.com/GlueOps/otel-resources-helm/commit/513ccf354477eb01d06c53d9478e1bc56eac22b2))
* **instrumentation:** rename the platform Instrumentation to default-unpinned ([#13](https://github.com/GlueOps/otel-resources-helm/issues/13)) ([0946589](https://github.com/GlueOps/otel-resources-helm/commit/09465892ede5e04239162595388b7b787cdfafd9))

## [0.1.2](https://github.com/GlueOps/otel-resources-helm/compare/v0.1.1...v0.1.2) (2026-10-28)


### Bug Fixes

* cap span-metrics cardinality and use the new component names ([#3](https://github.com/GlueOps/otel-resources-helm/issues/3)) ([fa0d24b](https://github.com/GlueOps/otel-resources-helm/commit/fa0d24bfd917c979d146b32ef9b7512f86802bbd))


### Continuous Integration

* add release-please, helm-docs and oci publishing ([#4](https://github.com/GlueOps/otel-resources-helm/issues/4)) ([b21a6a1](https://github.com/GlueOps/otel-resources-helm/commit/b21a6a13b136553107aca0200b64a3ef7f5fe14b))
