![Awesome O11y banner](src/awesome-o11y.png)

# Awesome O11y

A curated list of observability, monitoring, AIOps and AI observability tools, plus the news sites, newsletters, podcasts and channels worth following.

Each tool is listed once, under its main use case. Many cover several categories.

**Legend:** 🟢 open source, including open core · 🟡 source available, with usage restrictions · 🔵 commercial

## Contents

- [Observability Platforms](#observability-platforms)
  - [Full-Stack Platforms](#full-stack-platforms)
- [Core Telemetry](#core-telemetry)
  - [Metrics and Time Series](#metrics-and-time-series)
  - [Infrastructure and Server Monitoring](#infrastructure-and-server-monitoring)
  - [Log Management](#log-management)
  - [APM and Distributed Tracing](#apm-and-distributed-tracing)
  - [Continuous Profiling](#continuous-profiling)
  - [eBPF and Kubernetes Observability](#ebpf-and-kubernetes-observability)
  - [OpenTelemetry and Instrumentation](#opentelemetry-and-instrumentation)
  - [Telemetry Pipelines](#telemetry-pipelines)
  - [Dashboards and Visualization](#dashboards-and-visualization)
- [User Experience and Availability](#user-experience-and-availability)
  - [Frontend, Mobile and Session Replay](#frontend-mobile-and-session-replay)
  - [Error Tracking](#error-tracking)
  - [Synthetics and Uptime](#synthetics-and-uptime)
- [Specialized Observability](#specialized-observability)
  - [Network Monitoring](#network-monitoring)
  - [Database Monitoring](#database-monitoring)
  - [Data Observability](#data-observability)
  - [Serverless and Developer Workflow](#serverless-and-developer-workflow)
  - [AWS Monitoring](#aws-monitoring)
  - [Azure Monitoring](#azure-monitoring)
  - [Google Cloud Monitoring](#google-cloud-monitoring)
  - [Other Cloud Platforms](#other-cloud-platforms)
  - [Cost and FinOps Observability](#cost-and-finops-observability)
  - [Security Observability and SIEM](#security-observability-and-siem)
- [Incident Response and Reliability](#incident-response-and-reliability)
  - [Alerting, On-Call and Incident Management](#alerting-on-call-and-incident-management)
  - [Status Pages](#status-pages)
  - [SLOs and Reliability Testing](#slos-and-reliability-testing)
  - [AIOps and Event Correlation](#aiops-and-event-correlation)
- [AI Observability](#ai-observability)
  - [LLM and Agent Observability](#llm-and-agent-observability)
  - [LLM Evaluation and Testing](#llm-evaluation-and-testing)
  - [LLM Instrumentation](#llm-instrumentation)
  - [LLM Gateways with Observability](#llm-gateways-with-observability)
  - [ML Model Monitoring](#ml-model-monitoring)
  - [GPU and AI Infrastructure](#gpu-and-ai-infrastructure)
  - [AI SRE Agents](#ai-sre-agents)
- [Moved or Retired](#moved-or-retired)
- [Learn](#learn)
  - [News and Analysis](#news-and-analysis)
  - [Newsletters](#newsletters)
  - [Independent Blogs](#independent-blogs)
  - [Podcasts](#podcasts)
  - [YouTube Channels](#youtube-channels)
- [Contributing](#contributing)

## Observability Platforms

### Full-Stack Platforms

Logs, metrics, traces and more in one product.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Better Stack](https://betterstack.com) | Logs, metrics, traces, uptime, on-call and status pages in one product | 🔵 | [Blog](https://betterstack.com/blog/) |
| [ClickStack](https://clickhouse.com/use-cases/observability) | ClickHouse observability stack built on HyperDX and OpenTelemetry | 🟢 | [GitHub](https://github.com/ClickHouse/ClickStack) · [Blog](https://clickhouse.com/blog) |
| [Coralogix](https://coralogix.com) | Streaming-first observability that keeps data in your own object storage | 🔵 | [Blog](https://coralogix.com/blog/) |
| [Cortex XCOR](https://www.paloaltonetworks.com/cortex/xcor) | Observability with telemetry cost control and RUM from Palo Alto Networks, formerly Chronosphere and Embrace | 🔵 | [Blog](https://www.paloaltonetworks.com/blog/observability/) |
| [Dash0](https://www.dash0.com) | OpenTelemetry-native observability platform with AI agents | 🔵 | [Blog](https://www.dash0.com/blog) |
| [Datadog](https://www.datadoghq.com) | SaaS monitoring and security platform covering infrastructure, apps, logs and users | 🔵 | [Blog](https://www.datadoghq.com/blog/) |
| [DeepFlow](https://deepflow.io) | Zero-code observability for cloud native and AI apps using eBPF | 🟢 | [GitHub](https://github.com/deepflowio/deepflow) |
| [Dynatrace](https://www.dynatrace.com) | Enterprise observability with automatic discovery and causal AI | 🔵 | [Blog](https://www.dynatrace.com/news/blog/) |
| [Elastic Observability](https://www.elastic.co/observability) | Logs, metrics, APM and profiling on the Elastic Stack | 🟢 | [GitHub](https://github.com/elastic/elasticsearch) · [Blog](https://www.elastic.co/blog/) |
| [Gigapipe](https://gigapipe.com) | Polyglot logs, metrics, traces and profiles, formerly qryn | 🟢 | [GitHub](https://github.com/metrico/gigapipe) · [Blog](https://gigapipe.com/blog) |
| [Grafana Cloud](https://grafana.com/products/cloud/) | Managed Grafana, Loki, Tempo, Mimir and Pyroscope | 🔵 | [Blog](https://grafana.com/blog/) |
| [groundcover](https://www.groundcover.com) | eBPF-based observability that runs in your own cloud | 🔵 | [Blog](https://www.groundcover.com/blog) |
| [Honeycomb](https://www.honeycomb.io) | High-cardinality event and trace analysis for debugging production | 🔵 | [Blog](https://www.honeycomb.io/blog) |
| [HPE OpsRamp](https://www.hpe.com/us/en/products/software/opsramp-software.html) | Hybrid IT operations and observability platform from HPE | 🔵 | [Blog](https://blog.opsramp.com/) |
| [IBM Instana](https://www.ibm.com/products/instana) | Automated full-stack observability with high-resolution metrics | 🔵 |  |
| [ITRS](https://www.itrsgroup.com) | Monitoring and observability for financial services and regulated industries | 🔵 | [Blog](https://www.itrsgroup.com/blog) |
| [Kloudfuse](https://www.kloudfuse.com) | Unified observability deployed in your own cloud | 🔵 | [Blog](https://www.kloudfuse.com/blog) |
| [KloudMate](https://www.kloudmate.com) | OpenTelemetry-based observability and incident management | 🔵 | [Blog](https://blog.kloudmate.com/) |
| [Last9](https://last9.io) | Telemetry platform built for high-cardinality data | 🔵 | [Blog](https://last9.io/blog/) |
| [LogicMonitor](https://www.logicmonitor.com) | Hybrid infrastructure observability with AIOps | 🔵 | [Blog](https://www.logicmonitor.com/blog) |
| [Mackerel](https://mackerel.io) | Server, cloud and application monitoring from Hatena | 🔵 | [GitHub](https://github.com/mackerelio/mackerel-agent) · [Blog](https://mackerel.io/ja/blog/) |
| [ManageEngine Applications Manager](https://www.manageengine.com/products/applications_manager/) | Application and infrastructure monitoring for on-premises and cloud | 🔵 | [Blog](https://www.manageengine.com/blog/) |
| [ManageEngine OpManager Nexus](https://www.manageengine.com/it-operations-management/) | Full-stack observability, self-hosted or SaaS, including the former Site24x7 Observability | 🔵 | [Blog](https://www.manageengine.com/blog/) |
| [Middleware](https://middleware.io) | Full-stack cloud observability with an AI operations agent | 🔵 | [Blog](https://middleware.io/blog/) |
| [MyDecisive](https://www.mydecisive.ai) | Observability control and automation built on OpenTelemetry | 🔵 | [Blog](https://www.mydecisive.ai/blog) |
| [New Relic](https://newrelic.com) | Usage-priced observability platform with a large free tier | 🔵 | [Blog](https://newrelic.com/blog) |
| [Observe](https://www.snowflake.com/en/product/observe/) | Observability on a data lake, part of Snowflake | 🔵 | [Blog](https://www.snowflake.com/en/blog/product-and-technology/) |
| [Oodle](https://oodle.ai) | Serverless metrics, logs and traces on object storage | 🔵 | [Blog](https://oodle.ai/blog) |
| [OpenObserve](https://openobserve.ai) | Logs, metrics, traces and RUM in a single binary on object storage | 🟢 | [GitHub](https://github.com/openobserve/openobserve) · [Blog](https://openobserve.ai/blog) |
| [OpenSearch Observability](https://opensearch.org/platform/observability/) | Search and analytics suite with log, trace and metric analysis | 🟢 | [GitHub](https://github.com/opensearch-project/OpenSearch) · [Blog](https://opensearch.org/blog/) |
| [ScienceLogic](https://sciencelogic.com) | Hybrid IT monitoring and AIOps | 🔵 | [Blog](https://sciencelogic.com/blog) |
| [Sematext](https://sematext.com) | Logs, infrastructure, synthetics and user monitoring | 🔵 | [Blog](https://sematext.com/blog/) |
| [ServicePilot](https://www.servicepilot.com/en/) | Full-stack monitoring for hybrid IT, networks and mainframes | 🔵 | [Blog](https://www.servicepilot.com/en/blog/) |
| [SigNoz](https://signoz.io) | OpenTelemetry-native logs, metrics and traces on ClickHouse | 🟢 | [GitHub](https://github.com/SigNoz/signoz) · [Blog](https://signoz.io/blog/) |
| [SkyWalking](https://skywalking.apache.org) | Apache APM and observability platform for distributed systems | 🟢 | [GitHub](https://github.com/apache/skywalking) · [Blog](https://skywalking.apache.org/blog/) |
| [SolarWinds Observability](https://www.solarwinds.com/solarwinds-observability) | Hybrid observability for networks, infrastructure, apps and databases | 🔵 | [Blog](https://www.solarwinds.com/blog/category/monitoring-and-observability) |
| [Splunk Observability Cloud](https://www.splunk.com/en_us/products/observability-cloud.html) | Real-time full-stack observability from Splunk, a Cisco company | 🔵 | [Blog](https://www.splunk.com/en_us/blog) |
| [Sumo Logic](https://www.sumologic.com) | Cloud log analytics for observability and security | 🔵 | [Blog](https://www.sumologic.com/blog) |
| [TrueWatch](https://www.truewatch.com) | Unified SaaS observability, known as Guance Cloud in China | 🔵 | [Blog](https://www.truewatch.com/blog) |
| [Tsuga](https://www.tsuga.com) | Observability platform that runs in your own cloud account | 🔵 | [Blog](https://www.tsuga.com/resources/blog) |
| [Uptrace](https://uptrace.dev) | OpenTelemetry APM with traces, metrics and logs on ClickHouse | 🟢 | [GitHub](https://github.com/uptrace/uptrace) · [Blog](https://uptrace.dev/blog) |
| [VictoriaMetrics Observability Stack](https://victoriametrics.com) | Efficient open source databases for metrics, logs and traces | 🟢 | [GitHub](https://github.com/VictoriaMetrics/VictoriaMetrics) · [Blog](https://victoriametrics.com/blog/) |
| [WhaTap](https://www.whatap.io) | APM, server, database and Kubernetes monitoring | 🔵 | [Blog](https://insight.whatap.io/en/blog/) |

## Core Telemetry

### Metrics and Time Series

Collect, store and query numeric telemetry.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Apache Druid](https://druid.apache.org) | Real-time analytics database often used for metrics and events | 🟢 | [GitHub](https://github.com/apache/druid) |
| [Cortex](https://cortexmetrics.io) | Multi-tenant, horizontally scalable storage for Prometheus | 🟢 | [GitHub](https://github.com/cortexproject/cortex) · [Blog](https://cortexmetrics.io/blog/) |
| [CrateDB](https://cratedb.com) | Distributed SQL database for time series and machine data | 🟢 | [GitHub](https://github.com/crate/crate) · [Blog](https://cratedb.com/blog) |
| [Graphite](https://graphiteapp.org) | Classic time series storage and graphing system | 🟢 | [GitHub](https://github.com/graphite-project/graphite-web) |
| [GreptimeDB](https://greptime.com) | Unified database for metrics, logs and traces on object storage | 🟢 | [GitHub](https://github.com/GreptimeTeam/greptimedb) · [Blog](https://greptime.com/blogs) |
| [InfluxDB](https://www.influxdata.com) | Purpose-built time series database | 🟢 | [GitHub](https://github.com/influxdata/influxdb) · [Blog](https://www.influxdata.com/blog/) |
| [M3](https://m3db.io) | Distributed metrics platform created at Uber | 🟢 | [GitHub](https://github.com/m3db/m3) |
| [Mimir](https://grafana.com/oss/mimir/) | Scalable long-term storage for Prometheus from Grafana Labs | 🟢 | [GitHub](https://github.com/grafana/mimir) · [Blog](https://grafana.com/tags/mimir/) |
| [Prometheus](https://prometheus.io) | CNCF metrics and alerting toolkit, the cloud native default | 🟢 | [GitHub](https://github.com/prometheus/prometheus) · [Blog](https://prometheus.io/blog/) |
| [QuestDB](https://questdb.com) | High-performance time series database with SQL | 🟢 | [GitHub](https://github.com/questdb/questdb) · [Blog](https://questdb.com/blog/) |
| [StatsD](https://github.com/statsd/statsd) | Simple daemon for aggregating application metrics over UDP | 🟢 |  |
| [TDengine](https://tdengine.com) | Time series database for IoT and industrial data | 🟢 | [GitHub](https://github.com/taosdata/TDengine) · [Blog](https://tdengine.com/blog/) |
| [Thanos](https://thanos.io) | Highly available Prometheus with unlimited retention | 🟢 | [GitHub](https://github.com/thanos-io/thanos) · [Blog](https://thanos.io/blog/) |
| [TimescaleDB](https://www.tigerdata.com) | PostgreSQL extension for time series and analytics | 🟢 | [GitHub](https://github.com/timescale/timescaledb) · [Blog](https://www.tigerdata.com/blog) |
| [Trickster](https://trickstercache.org) | Caching proxy that speeds up time series dashboards | 🟢 | [GitHub](https://github.com/trickstercache/trickster) · [Blog](https://trickstercache.org/blog/) |

### Infrastructure and Server Monitoring

Hosts, services and hybrid IT estates.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Beszel](https://beszel.dev) | Lightweight server monitoring with Docker stats and alerts | 🟢 | [GitHub](https://github.com/henrygd/beszel) |
| [Centreon](https://www.centreon.com) | IT infrastructure monitoring for hybrid environments | 🟢 | [GitHub](https://github.com/centreon/centreon) · [Blog](https://www.centreon.com/blog/) |
| [Checkmk](https://checkmk.com) | Infrastructure and application monitoring with thousands of plugins | 🟢 | [GitHub](https://github.com/Checkmk/checkmk) · [Blog](https://checkmk.com/blog) |
| [Cockpit](https://cockpit-project.org) | Web console for managing and inspecting Linux servers | 🟢 | [GitHub](https://github.com/cockpit-project/cockpit) · [Blog](https://cockpit-project.org/blog/) |
| [collectd](https://www.collectd.org) | Long-standing system statistics collection daemon | 🟢 | [GitHub](https://github.com/collectd/collectd) |
| [Glances](https://nicolargo.github.io/glances/) | Cross-platform system monitor for terminal and web | 🟢 | [GitHub](https://github.com/nicolargo/glances) |
| [htop](https://htop.dev) | Interactive process viewer for the terminal | 🟢 | [GitHub](https://github.com/htop-dev/htop) |
| [Icinga](https://icinga.com) | Scalable infrastructure monitoring that grew out of Nagios | 🟢 | [GitHub](https://github.com/Icinga/icinga2) · [Blog](https://icinga.com/blog/) |
| [Monit](https://mmonit.com/monit/) | Small utility for managing and monitoring Unix processes | 🟢 |  |
| [Munin](https://munin-monitoring.org) | Networked resource monitoring with simple graphs | 🟢 | [GitHub](https://github.com/munin-monitoring/munin) |
| [Naemon](https://www.naemon.io) | Fast and stable monitoring core based on Nagios | 🟢 | [GitHub](https://github.com/naemon/naemon-core) · [Blog](https://www.naemon.io/news/) |
| [Nagios](https://www.nagios.org) | Veteran host and service monitoring engine | 🟢 | [GitHub](https://github.com/NagiosEnterprises/nagioscore) |
| [Netdata](https://www.netdata.cloud) | Per-second monitoring with near-zero configuration | 🟢 | [GitHub](https://github.com/netdata/netdata) · [Blog](https://www.netdata.cloud/blog/) |
| [Node Exporter](https://github.com/prometheus/node_exporter) | Prometheus exporter for host and OS metrics | 🟢 | [Blog](https://prometheus.io/blog/) |
| [OpenNMS](https://www.opennms.com) | Enterprise-grade network and service monitoring | 🟢 | [GitHub](https://github.com/OpenNMS/opennms) · [Blog](https://www.opennms.com/blog/) |
| [Percepio Tracealyzer](https://percepio.com) | Tracing and observability for embedded and RTOS software | 🔵 | [Blog](https://percepio.com/category/blog-rtos-debug-portal/) |
| [Performance Co-Pilot](https://pcp.io) | System performance monitoring and analysis toolkit | 🟢 | [GitHub](https://github.com/performancecopilot/pcp) |
| [Sensu](https://sensu.io) | Monitoring-as-code pipeline for multi-cloud infrastructure | 🟢 | [GitHub](https://github.com/sensu/sensu-go) |
| [Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) | Plugin-driven agent for collecting and sending metrics | 🟢 | [GitHub](https://github.com/influxdata/telegraf) · [Blog](https://www.influxdata.com/blog/) |
| [Virtana](https://www.virtana.com) | Hybrid infrastructure and AI factory observability | 🔵 | [Blog](https://www.virtana.com/blog/) |
| [Xymon](https://xymon.sourceforge.io) | Lightweight host and network monitor inspired by Big Brother | 🟢 |  |
| [Zabbix](https://www.zabbix.com) | Mature monitoring for networks, servers, cloud and applications | 🟢 | [GitHub](https://github.com/zabbix/zabbix) · [Blog](https://blog.zabbix.com) |

### Log Management

Collect, search and analyze logs.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Axiom](https://axiom.co) | Serverless event data platform for logs and traces | 🔵 | [Blog](https://axiom.co/blog) |
| [Berserk](https://www.bzrk.dev) | Log, metric and trace engine on object storage, queried with KQL | 🔵 | [Blog](https://www.bzrk.dev/blog) |
| [Bronto](https://www.bronto.io) | Log management built for long retention and fast search | 🔵 | [Blog](https://www.bronto.io/blog) |
| [ClickHouse](https://clickhouse.com) | Column-oriented database behind many observability backends | 🟢 | [GitHub](https://github.com/ClickHouse/ClickHouse) · [Blog](https://clickhouse.com/blog) |
| [CrowdStrike Falcon LogScale](https://www.crowdstrike.com/en-us/platform/next-gen-siem/falcon-logscale/) | Index-free log management, formerly Humio | 🔵 | [Blog](https://www.crowdstrike.com/en-us/blog/) |
| [Dozzle](https://dozzle.dev) | Real-time log viewer for Docker containers | 🟢 | [GitHub](https://github.com/amir20/dozzle) |
| [GoAccess](https://goaccess.io) | Real-time web log analyzer for terminal and browser | 🟢 | [GitHub](https://github.com/allinurl/goaccess) |
| [Gonzo](https://github.com/control-theory/gonzo) | Terminal UI for live log analysis | 🟢 | [Blog](https://www.controltheory.com/blog/) |
| [Graylog](https://graylog.org) | Centralized log management and SIEM | 🟡 | [GitHub](https://github.com/Graylog2/graylog2-server) · [Blog](https://graylog.org/blog/) |
| [Hydrolix](https://hydrolix.io) | Streaming data lake for high-volume log data | 🔵 | [Blog](https://hydrolix.io/blog/) |
| [Kibana](https://www.elastic.co/kibana) | Search and visualization interface for Elasticsearch | 🟢 | [GitHub](https://github.com/elastic/kibana) · [Blog](https://www.elastic.co/observability-labs/blog) |
| [lnav](https://lnav.org) | Terminal log file navigator | 🟢 | [GitHub](https://github.com/tstack/lnav) · [Blog](https://lnav.org/blog) |
| [Logdy](https://logdy.dev) | Web UI for tailing logs from any command-line process | 🟢 | [GitHub](https://github.com/logdyhq/logdy-core) · [Blog](https://logdy.dev/blog) |
| [Loggly](https://www.loggly.com) | Cloud log management from SolarWinds | 🔵 | [Blog](https://www.loggly.com/blog/) |
| [Logz.io](https://logz.io) | Managed observability based on open source tooling | 🔵 | [Blog](https://logz.io/blog/) |
| [Loki](https://grafana.com/oss/loki/) | Log aggregation indexed by labels, inspired by Prometheus | 🟢 | [GitHub](https://github.com/grafana/loki) · [Blog](https://grafana.com/tags/loki/) |
| [ManageEngine EventLog Analyzer](https://www.manageengine.com/products/eventlog/) | Log management and compliance reporting | 🔵 | [Blog](https://www.manageengine.com/blog/tag/eventlog-analyzer) |
| [Papertrail](https://www.papertrail.com) | Hosted log aggregation with live tail from SolarWinds | 🔵 | [Blog](https://www.papertrail.com/blog/) |
| [Parseable](https://www.parseable.com) | Observability data lake on object storage | 🟢 | [GitHub](https://github.com/parseablehq/parseable) · [Blog](https://www.parseable.com/blog) |
| [Quickwit](https://quickwit.io) | Search engine for logs and traces on object storage, part of Datadog | 🟢 | [GitHub](https://github.com/quickwit-oss/quickwit) · [Blog](https://quickwit.io/blog) |
| [Scanner](https://scanner.dev) | Fast search over security and application logs in S3 | 🔵 | [Blog](https://scanner.dev/blog) |
| [Seq](https://datalust.co) | Self-hosted search and analysis for structured logs | 🔵 | [Blog](https://datalust.co/blog) |
| [Splunk Enterprise](https://www.splunk.com/en_us/products/splunk-enterprise.html) | Search and analytics for machine data at enterprise scale | 🔵 | [Blog](https://www.splunk.com/en_us/blog/platform.html) |
| [VictoriaLogs](https://victoriametrics.com/products/victorialogs/) | Resource-efficient log database from VictoriaMetrics | 🟢 | [GitHub](https://github.com/VictoriaMetrics/VictoriaLogs) · [Blog](https://victoriametrics.com/blog/tags/victorialogs/) |

### APM and Distributed Tracing

Follow requests across services.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Apitally](https://apitally.io) | Lightweight API monitoring and analytics | 🔵 | [GitHub](https://github.com/apitally/apitally-py) · [Blog](https://apitally.io/blog) |
| [AppSignal](https://www.appsignal.com) | APM and error tracking for Ruby, Elixir, Node.js, Python and more | 🔵 | [Blog](https://blog.appsignal.com) |
| [Atatus](https://www.atatus.com) | APM, logs, RUM and infrastructure monitoring | 🔵 | [Blog](https://www.atatus.com/blog/) |
| [BMC Helix](https://www.helixops.ai/products/bmc-helix-operations-management.html) | Observability and AIOps for enterprise IT operations | 🔵 | [Blog](https://blogs.helixops.ai/) |
| [DX APM](https://www.broadcom.com/products/software/aiops-observability/application-performance-management) | Enterprise application performance management from Broadcom | 🔵 |  |
| [eG Innovations](https://www.eginnovations.com) | Application and digital workspace performance monitoring | 🔵 | [Blog](https://www.eginnovations.com/blog/) |
| [Elastic APM](https://www.elastic.co/observability/application-performance-monitoring) | Application performance monitoring on Elasticsearch | 🟢 | [GitHub](https://github.com/elastic/apm-server) · [Blog](https://www.elastic.co/observability-labs/blog) |
| [FusionReactor](https://fusion-reactor.com) | APM and code-level debugging for Java and ColdFusion | 🔵 | [Blog](https://fusion-reactor.com/blog/) |
| [Glowroot](https://glowroot.org) | Low-overhead open source Java APM | 🟢 | [GitHub](https://github.com/glowroot/glowroot) |
| [inspectIT Ocelot](https://github.com/inspectIT/inspectit-ocelot) | Zero-code Java agent for traces and metrics | 🟢 |  |
| [Jaeger](https://www.jaegertracing.io) | CNCF distributed tracing platform | 🟢 | [GitHub](https://github.com/jaegertracing/jaeger) · [Blog](https://medium.com/jaegertracing) |
| [Kieker](https://kieker-monitoring.net) | Observability framework for dynamic software analysis | 🟢 | [GitHub](https://github.com/kieker-monitoring/kieker) · [Blog](https://kieker-monitoring.net/category/blog/) |
| [Lightrun](https://lightrun.com) | Live debugging with logs and snapshots added to running code | 🔵 | [Blog](https://lightrun.com/blog/) |
| [Multiplayer](https://www.multiplayer.app) | Full-stack session recordings for debugging | 🔵 | [Blog](https://www.multiplayer.app/blog/) |
| [Pinpoint](https://pinpoint-apm.github.io/pinpoint/) | APM for large-scale distributed systems from Naver | 🟢 | [GitHub](https://github.com/pinpoint-apm/pinpoint) |
| [Riverbed Aternity](https://www.riverbed.com/products/end-user-experience-monitoring/) | Digital employee experience and application performance | 🔵 | [Blog](https://www.riverbed.com/blogs/) |
| [Scouter](https://github.com/scouter-project/scouter) | APM for Java applications and their hosts | 🟢 |  |
| [Scout Monitoring](https://www.scoutapm.com) | Developer-focused APM, errors and logs | 🔵 | [Blog](https://www.scoutapm.com/blog) |
| [Splunk AppDynamics](https://www.splunk.com/en_us/products/splunk-appdynamics.html) | APM for hybrid and on-premises applications, formerly AppDynamics | 🔵 | [Blog](https://www.splunk.com/en_us/blog/observability.html) |
| [Tempo](https://grafana.com/oss/tempo/) | High-scale tracing backend that only needs object storage | 🟢 | [GitHub](https://github.com/grafana/tempo) · [Blog](https://grafana.com/tags/tempo/) |
| [VictoriaTraces](https://victoriametrics.com/products/victoriatraces/) | Trace database from VictoriaMetrics | 🟢 | [GitHub](https://github.com/VictoriaMetrics/VictoriaTraces) · [Blog](https://victoriametrics.com/blog/tags/victoriatraces/) |
| [Zipkin](https://zipkin.io) | Pioneering distributed tracing system | 🟢 | [GitHub](https://github.com/openzipkin/zipkin) |

### Continuous Profiling

Find which code uses CPU, memory and time.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [async-profiler](https://github.com/async-profiler/async-profiler) | Low-overhead sampling profiler for Java | 🟢 |  |
| [Blackfire](https://www.blackfire.io) | Performance profiling and testing for PHP and Python | 🔵 | [Blog](https://blog.blackfire.io) |
| [Google Cloud Profiler](https://cloud.google.com/profiler/docs) | Continuous CPU and heap profiling for production services | 🔵 | [Blog](https://cloud.google.com/blog/products/management-tools) |
| [gProfiler](https://github.com/intel/gprofiler) | System-wide profiler combining several language profilers | 🟢 |  |
| [OpenTelemetry eBPF Profiler](https://github.com/open-telemetry/opentelemetry-ebpf-profiler) | Whole-system, multi-language profiling agent | 🟢 | [Blog](https://opentelemetry.io/blog/) |
| [Parca](https://www.parca.dev) | Continuous profiling with eBPF, created by Polar Signals | 🟢 | [GitHub](https://github.com/parca-dev/parca) · [Blog](https://www.polarsignals.com/blog) |
| [Polar Signals](https://www.polarsignals.com) | Managed profiling for CPU and GPU workloads, part of Dash0 | 🔵 | [Blog](https://www.polarsignals.com/blog) |
| [Pyroscope](https://grafana.com/oss/pyroscope/) | Continuous profiling database from Grafana Labs | 🟢 | [GitHub](https://github.com/grafana/pyroscope) · [Blog](https://grafana.com/tags/grafana-pyroscope/) |
| [py-spy](https://github.com/benfred/py-spy) | Sampling profiler for running Python programs | 🟢 |  |
| [Speedscope](https://www.speedscope.app) | Interactive flame graph viewer in the browser | 🟢 | [GitHub](https://github.com/jlfwong/speedscope) |

### eBPF and Kubernetes Observability

See inside clusters and the kernel.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Anteon](https://getanteon.com) | Kubernetes monitoring and load testing, formerly Ddosify | 🟢 | [GitHub](https://github.com/getanteon/anteon) |
| [Beyla](https://grafana.com/oss/beyla-ebpf/) | eBPF auto-instrumentation for HTTP and gRPC services | 🟢 | [GitHub](https://github.com/grafana/beyla) · [Blog](https://grafana.com/blog/) |
| [bpftrace](https://bpftrace.org) | High-level tracing language for Linux | 🟢 | [GitHub](https://github.com/bpftrace/bpftrace) · [Blog](https://bpftrace.org/blog) |
| [cAdvisor](https://github.com/google/cadvisor) | Resource usage and performance data for running containers | 🟢 |  |
| [Cilium Hubble](https://docs.cilium.io/en/stable/observability/hubble/) | Network, service and security observability for Kubernetes | 🟢 | [GitHub](https://github.com/cilium/hubble) · [Blog](https://cilium.io/blog/) |
| [Goldpinger](https://github.com/bloomberg/goldpinger) | Visualizes connectivity between Kubernetes nodes | 🟢 |  |
| [Headlamp](https://headlamp.dev) | Extensible Kubernetes web UI | 🟢 | [GitHub](https://github.com/kubernetes-sigs/headlamp) · [Blog](https://headlamp.dev/blog/) |
| [Inspektor Gadget](https://inspektor-gadget.io) | eBPF tools for debugging and inspecting Kubernetes | 🟢 | [GitHub](https://github.com/inspektor-gadget/inspektor-gadget) · [Blog](https://inspektor-gadget.io/blog) |
| [K9s](https://k9scli.io) | Terminal UI for observing and managing clusters | 🟢 | [GitHub](https://github.com/derailed/k9s) |
| [Kepler](https://sustainable-computing.io) | Energy consumption metrics for Kubernetes workloads | 🟢 | [GitHub](https://github.com/sustainable-computing-io/kepler) · [Blog](https://sustainable-computing.io/blog/) |
| [Kiali](https://kiali.io) | Observability console for the Istio service mesh | 🟢 | [GitHub](https://github.com/kiali/kiali) · [Blog](https://medium.com/kialiproject) |
| [Komodor](https://komodor.com) | Kubernetes troubleshooting and operations with AI agents | 🔵 | [Blog](https://komodor.com/blog/) |
| [kube-prometheus](https://github.com/prometheus-operator/kube-prometheus) | Ready-made Prometheus and Grafana monitoring for Kubernetes | 🟢 |  |
| [Kuberhealthy](https://kuberhealthy.github.io/kuberhealthy/) | Synthetic checks that run inside Kubernetes | 🟢 | [GitHub](https://github.com/kuberhealthy/kuberhealthy) |
| [Kubescape](https://kubescape.io) | Kubernetes security posture and runtime monitoring | 🟢 | [GitHub](https://github.com/kubescape/kubescape) · [Blog](https://kubescape.io/blog/) |
| [Kubeshark](https://kubeshark.com) | API traffic analyzer for Kubernetes | 🟢 | [GitHub](https://github.com/kubeshark/kubeshark) · [Blog](https://kubeshark.com/blog) |
| [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics) | Exposes metrics about Kubernetes object state | 🟢 | [Blog](https://kubernetes.io/blog/) |
| [KubeStellar Console](https://github.com/kubestellar/console) | Multi-cluster Kubernetes console with AI-assisted operations | 🟢 | [Blog](https://kubestellar.medium.com/) |
| [Lens](https://lenshq.io) | Desktop IDE for Kubernetes | 🔵 | [Blog](https://lenshq.io/blog/) |
| [Metoro](https://metoro.io) | eBPF-based Kubernetes observability with an AI SRE | 🔵 | [Blog](https://metoro.io/blog) |
| [NetObserv](https://netobserv.io) | Kubernetes network flow collection and visualization | 🟢 | [GitHub](https://github.com/netobserv/netobserv-operator) |
| [OpenTelemetry eBPF Instrumentation](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation) | Zero-code instrumentation for traces and metrics | 🟢 | [Blog](https://opentelemetry.io/blog/) |
| [Pixie](https://px.dev) | Kubernetes observability with automatic eBPF telemetry | 🟢 | [GitHub](https://github.com/pixie-io/pixie) · [Blog](https://blog.px.dev) |
| [Popeye](https://popeyecli.io) | Scans clusters and reports resource and configuration issues | 🟢 | [GitHub](https://github.com/derailed/popeye) |
| [Prometheus Operator](https://prometheus-operator.dev) | Manages Prometheus and Alertmanager on Kubernetes | 🟢 | [GitHub](https://github.com/prometheus-operator/prometheus-operator) |
| [Retina](https://retina.sh) | eBPF network observability for Kubernetes from Microsoft | 🟢 | [GitHub](https://github.com/microsoft/retina) · [Blog](https://retina.sh/blog/) |
| [Robusta](https://home.robusta.dev) | Enriches and automates Prometheus alerts for Kubernetes, joining Freshworks | 🟢 | [GitHub](https://github.com/robusta-dev/robusta) · [Blog](https://home.robusta.dev/blog) |
| [SUSE Observability](https://www.suse.com/products/observability/) | Topology-based observability for Rancher, formerly StackState | 🔵 | [Blog](https://www.suse.com/blog/) |
| [Tetragon](https://tetragon.io) | eBPF-based runtime security observability and enforcement | 🟢 | [GitHub](https://github.com/cilium/tetragon) · [Blog](https://isovalent.com/blog/) |

### OpenTelemetry and Instrumentation

Generate telemetry in a standard format.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Datadog Orchestrion](https://datadoghq.dev/orchestrion/) | Compile-time automatic instrumentation for Go | 🟢 | [GitHub](https://github.com/DataDog/orchestrion) · [Blog](https://www.datadoghq.com/blog/) |
| [Micrometer](https://micrometer.io) | Vendor-neutral metrics and tracing facade for the JVM | 🟢 | [GitHub](https://github.com/micrometer-metrics/micrometer) · [Blog](https://spring.io/blog/) |
| [Odigos](https://odigos.io) | Automatic distributed tracing with OpenTelemetry and eBPF | 🔵 | [Blog](https://odigos.io/blog) |
| [OllyGarden](https://ollygarden.com) | Finds and fixes bad OpenTelemetry data, from pull request to production | 🔵 | [GitHub](https://github.com/ollygarden) · [Blog](https://ollygarden.com/blog) |
| [OpAMP](https://opentelemetry.io/docs/specs/opamp/) | Protocol for managing large fleets of telemetry agents | 🟢 | [GitHub](https://github.com/open-telemetry/opamp-spec) · [Blog](https://opentelemetry.io/blog/) |
| [OpenLineage](https://openlineage.io) | Open standard for data lineage metadata | 🟢 | [GitHub](https://github.com/OpenLineage/OpenLineage) · [Blog](https://openlineage.io/blog) |
| [OpenMetrics](https://openmetrics.io) | Standard text format for exposing metrics | 🟢 | [GitHub](https://github.com/prometheus/OpenMetrics) · [Blog](https://prometheus.io/blog/) |
| [OpenTelemetry](https://opentelemetry.io) | CNCF standard APIs, SDKs and protocol for telemetry | 🟢 | [GitHub](https://github.com/open-telemetry/opentelemetry-specification) · [Blog](https://opentelemetry.io/blog/) |
| [OpenTelemetry Demo](https://opentelemetry.io/docs/demo/) | Sample microservices shop for trying observability tools | 🟢 | [GitHub](https://github.com/open-telemetry/opentelemetry-demo) · [Blog](https://opentelemetry.io/blog/) |
| [OpenTelemetry Operator](https://github.com/open-telemetry/opentelemetry-operator) | Manages collectors and auto-instrumentation on Kubernetes | 🟢 | [Blog](https://opentelemetry.io/blog/) |
| [otel-cli](https://github.com/equinix-labs/otel-cli) | Send OpenTelemetry traces from shell scripts | 🟢 |  |
| [OTel Desktop Viewer](https://github.com/CtrlSpice/otel-desktop-viewer) | View OpenTelemetry traces locally while developing | 🟢 |  |
| [otel-tui](https://github.com/ymtdzzz/otel-tui) | Terminal viewer for OpenTelemetry signals | 🟢 |  |
| [Weaver](https://github.com/open-telemetry/weaver) | Define, validate and evolve telemetry schemas | 🟢 | [Blog](https://opentelemetry.io/blog/) |

### Telemetry Pipelines

Collect, filter and route data before it is stored.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Alloy](https://grafana.com/oss/alloy-opentelemetry-collector/) | Grafana Labs distribution of the OpenTelemetry Collector | 🟢 | [GitHub](https://github.com/grafana/alloy) · [Blog](https://grafana.com/tags/grafana-alloy/) |
| [Apica](https://www.apica.io) | Telemetry pipeline and data fabric with synthetic monitoring | 🔵 | [Blog](https://www.apica.io/blog/) |
| [Axoflow](https://axoflow.com) | Security data pipeline from the creators of syslog-ng | 🔵 | [Blog](https://axoflow.com/blog) |
| [Beats](https://www.elastic.co/beats) | Lightweight data shippers for Elasticsearch | 🟢 | [GitHub](https://github.com/elastic/beats) · [Blog](https://www.elastic.co/observability-labs/blog) |
| [Bindplane](https://bindplane.com) | OpenTelemetry-native pipeline management, part of Dynatrace | 🔵 | [GitHub](https://github.com/observIQ/bindplane-otel-collector) · [Blog](https://bindplane.com/blog) |
| [Conduktor](https://www.conduktor.io) | Management and monitoring for Apache Kafka | 🔵 | [Blog](https://www.conduktor.io/blog) |
| [ControlTheory](https://www.controltheory.com) | Control layer that distills telemetry at the source | 🔵 | [Blog](https://www.controltheory.com/blog/) |
| [Cribl Stream](https://cribl.io/products/stream/) | Vendor-neutral pipeline for routing and shaping telemetry | 🔵 | [Blog](https://cribl.io/blog/) |
| [Databahn](https://www.databahn.ai) | AI-driven data pipeline for security and observability | 🔵 | [Blog](https://www.databahn.ai/blog) |
| [Datadog Observability Pipelines](https://www.datadoghq.com/product/observability-pipelines/) | Managed pipelines that run in your own infrastructure | 🔵 | [Blog](https://www.datadoghq.com/blog/) |
| [Data Prepper](https://opensearch.org/docs/latest/data-prepper/) | Server-side data collector for OpenSearch | 🟢 | [GitHub](https://github.com/opensearch-project/data-prepper) · [Blog](https://opensearch.org/blog/) |
| [Edge Delta](https://edgedelta.com) | Telemetry pipelines and AI teammates for operations | 🔵 | [Blog](https://edgedelta.com/company/blog) |
| [Fluent Bit](https://fluentbit.io) | Fast, lightweight processor for logs, metrics and traces | 🟢 | [GitHub](https://github.com/fluent/fluent-bit) · [Blog](https://fluentbit.io/blog/) |
| [Fluentd](https://www.fluentd.org) | Unified logging layer with a large plugin ecosystem | 🟢 | [GitHub](https://github.com/fluent/fluentd) · [Blog](https://www.fluentd.org/blog/) |
| [GlassFlow](https://www.glassflow.ai) | Streaming deduplication and joins for ClickHouse | 🟢 | [GitHub](https://github.com/glassflow/clickhouse-etl) · [Blog](https://www.glassflow.ai/blog) |
| [Logging Operator](https://kube-logging.dev) | Kubernetes log collection and routing | 🟢 | [GitHub](https://github.com/kube-logging/logging-operator) |
| [Logstash](https://www.elastic.co/logstash) | Server-side pipeline for ingesting and transforming data | 🟢 | [GitHub](https://github.com/elastic/logstash) · [Blog](https://www.elastic.co/observability-labs/blog) |
| [Mezmo](https://www.mezmo.com) | Telemetry pipeline and log analysis platform | 🔵 | [Blog](https://www.mezmo.com/blog) |
| [NXLog](https://nxlog.com) | Log collection for Windows, Linux and industrial systems | 🔵 | [Blog](https://nxlog.com/news-and-blog) |
| [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) | Vendor-neutral agent and gateway for all telemetry signals | 🟢 | [GitHub](https://github.com/open-telemetry/opentelemetry-collector) · [Blog](https://opentelemetry.io/blog/) |
| [OTel Arrow](https://github.com/open-telemetry/otel-arrow) | High-efficiency telemetry transport and pipelines | 🟢 | [Blog](https://opentelemetry.io/blog/) |
| [Redpanda Connect](https://www.redpanda.com/connect) | Stream processor with a large connector library, formerly Benthos | 🟢 | [GitHub](https://github.com/redpanda-data/connect) · [Blog](https://www.redpanda.com/blog) |
| [rsyslog](https://www.rsyslog.com) | High-performance log processing for Linux | 🟢 | [GitHub](https://github.com/rsyslog/rsyslog) · [Blog](https://www.rsyslog.com/category/news/) |
| [Sawmills](https://www.sawmills.ai) | AI-assisted telemetry management to cut noise and cost | 🔵 | [Blog](https://www.sawmills.ai/blog) |
| [syslog-ng](https://www.syslog-ng.com) | Flexible log collection, parsing and forwarding | 🟢 | [GitHub](https://github.com/syslog-ng/syslog-ng) |
| [Tenzir](https://tenzir.com) | Data pipeline engine for security teams | 🟢 | [GitHub](https://github.com/tenzir/tenzir) · [Blog](https://tenzir.com/blog) |
| [Vector](https://vector.dev) | High-performance observability pipeline written in Rust | 🟢 | [GitHub](https://github.com/vectordotdev/vector) · [Blog](https://vector.dev/blog/) |

### Dashboards and Visualization

Turn telemetry into something readable.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Apache ECharts](https://echarts.apache.org) | Interactive charting library for the browser | 🟢 | [GitHub](https://github.com/apache/echarts) |
| [Apache Superset](https://superset.apache.org) | Data exploration and dashboarding platform | 🟢 | [GitHub](https://github.com/apache/superset) · [Blog](https://preset.io/blog/) |
| [Geckoboard](https://www.geckoboard.com) | Live KPI dashboards for teams | 🔵 | [Blog](https://www.geckoboard.com/blog/) |
| [Grafana](https://grafana.com/oss/grafana/) | The most widely used dashboards for observability data | 🟢 | [GitHub](https://github.com/grafana/grafana) · [Blog](https://grafana.com/blog/) |
| [Metabase](https://www.metabase.com) | Business intelligence that is easy to self-host | 🟢 | [GitHub](https://github.com/metabase/metabase) · [Blog](https://www.metabase.com/blog) |
| [Perses](https://perses.dev) | CNCF dashboards-as-code project for observability | 🟢 | [GitHub](https://github.com/perses/perses) · [Blog](https://perses.dev/blog/) |
| [Redash](https://redash.io) | Query data sources and share visualizations | 🟢 | [GitHub](https://github.com/getredash/redash) |
| [SquaredUp](https://squaredup.com) | Operational dashboards across many tools | 🔵 | [Blog](https://squaredup.com/blog/) |

## User Experience and Availability

### Frontend, Mobile and Session Replay

What users see in the browser and app.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Akamai mPulse](https://www.akamai.com/products/mpulse-real-user-monitoring) | Real user monitoring tied to business outcomes | 🔵 | [Blog](https://www.akamai.com/blog) |
| [bitdrift](https://bitdrift.io) | Dynamic mobile observability controlled in real time | 🔵 | [Blog](https://blog.bitdrift.io) |
| [Boomerang](https://akamai.github.io/boomerang/) | JavaScript library that measures page performance | 🟢 | [GitHub](https://github.com/akamai/boomerang) |
| [DebugBear](https://www.debugbear.com) | Page speed and Core Web Vitals monitoring | 🔵 | [Blog](https://www.debugbear.com/blog) |
| [Faro](https://grafana.com/oss/faro/) | Web SDK for frontend observability from Grafana Labs | 🟢 | [GitHub](https://github.com/grafana/faro-web-sdk) · [Blog](https://grafana.com/tags/frontend-observability/) |
| [Firebase Crashlytics](https://firebase.google.com/products/crashlytics) | Crash reporting for mobile apps from Google | 🔵 | [Blog](https://firebase.blog/) |
| [FullStory](https://www.fullstory.com) | Session replay and behavioral data | 🔵 | [Blog](https://www.fullstory.com/blog/) |
| [LogRocket](https://logrocket.com) | Session replay, analytics and frontend monitoring | 🔵 | [Blog](https://blog.logrocket.com) |
| [Luciq](https://www.luciq.ai) | Mobile observability and bug reporting, formerly Instabug | 🔵 | [Blog](https://www.luciq.ai/blog) |
| [Measure](https://measure.sh) | Self-hosted mobile app monitoring | 🟢 | [GitHub](https://github.com/measure-sh/measure) · [Blog](https://measure.sh/blog) |
| [Microsoft Clarity](https://clarity.microsoft.com) | Free heatmaps and session recordings | 🔵 | [GitHub](https://github.com/microsoft/clarity) · [Blog](https://clarity.microsoft.com/blog/) |
| [OpenReplay](https://openreplay.com) | Self-hosted session replay and product analytics | 🟢 | [GitHub](https://github.com/openreplay/openreplay) · [Blog](https://blog.openreplay.com) |
| [PostHog](https://posthog.com) | Product analytics, replay, error tracking and LLM analytics | 🟢 | [GitHub](https://github.com/PostHog/posthog) · [Blog](https://posthog.com/blog) |
| [rrweb](https://rrweb.com) | Library to record and replay web sessions | 🟢 | [GitHub](https://github.com/rrweb-io/rrweb) · [Blog](https://rrweb.com/blog) |
| [RUMvision](https://www.rumvision.com) | Core Web Vitals monitoring based on real users | 🔵 | [Blog](https://www.rumvision.com/blog/) |
| [sitespeed.io](https://www.sitespeed.io) | Web performance testing and monitoring toolkit | 🟢 | [GitHub](https://github.com/sitespeedio/sitespeed.io) · [Blog](https://www.sitespeed.io/blog/) |
| [SpeedCurve](https://www.speedcurve.com) | Synthetic and real user web performance | 🔵 | [Blog](https://www.speedcurve.com/blog/) |
| [TelemetryDeck](https://telemetrydeck.com) | Privacy-focused analytics for apps | 🔵 | [Blog](https://telemetrydeck.com/blog/) |
| [WebPageTest](https://www.webpagetest.org) | In-depth web page performance testing | 🟡 | [GitHub](https://github.com/catchpoint/WebPageTest) |

### Error Tracking

Capture, group and fix exceptions.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Airbrake](https://www.airbrake.io) | Error and performance monitoring for developers | 🔵 |  |
| [Bugsink](https://www.bugsink.com) | Self-hosted error tracking compatible with Sentry SDKs | 🟡 | [GitHub](https://github.com/bugsink/bugsink) · [Blog](https://www.bugsink.com/blog/) |
| [BugSnag](https://www.bugsnag.com) | Error and stability monitoring from SmartBear | 🔵 | [Blog](https://smartbear.com/blog/) |
| [Errbit](https://errbit.com) | Self-hosted error catcher compatible with Airbrake | 🟢 | [GitHub](https://github.com/errbit/errbit) · [Blog](https://errbit.com/blog/) |
| [Exceptionless](https://exceptionless.com) | Real-time error reporting for .NET and JavaScript | 🟢 | [GitHub](https://github.com/exceptionless/Exceptionless) · [Blog](https://exceptionless.com/news/) |
| [GlitchTip](https://glitchtip.com) | Open source error tracking compatible with Sentry SDKs | 🟢 | [Blog](https://glitchtip.com/blog) |
| [Honeybadger](https://www.honeybadger.io) | Errors, uptime and logs for web developers | 🔵 | [Blog](https://www.honeybadger.io/blog/) |
| [Muscula](https://www.muscula.com) | Error logging and uptime monitoring for web apps | 🔵 |  |
| [Raygun](https://raygun.com) | Crash reporting, APM and real user monitoring | 🔵 | [Blog](https://raygun.com/blog/) |
| [Rollbar](https://rollbar.com) | Real-time error monitoring and debugging | 🔵 | [Blog](https://rollbar.com/blog/) |
| [Sentry](https://sentry.io) | Error tracking and performance monitoring for developers | 🟡 | [GitHub](https://github.com/getsentry/sentry) · [Blog](https://blog.sentry.io) |
| [Telebugs](https://telebugs.com) | Self-hosted error tracker with a one-time price | 🔵 | [Blog](https://telebugs.com/blog) |
| [TrackJS](https://trackjs.com) | JavaScript error monitoring | 🔵 | [Blog](https://trackjs.com/blog/) |

### Synthetics and Uptime

Test availability before users notice.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [AlertBot](https://www.alertbot.com) | Website and web application monitoring | 🔵 | [Blog](https://www.alertbot.com/blog/) |
| [Blackbox Exporter](https://github.com/prometheus/blackbox_exporter) | Prometheus probes for HTTP, DNS, TCP and ICMP | 🟢 | [Blog](https://prometheus.io/blog/) |
| [Catchpoint](https://www.catchpoint.com) | Internet performance monitoring, now LogicMonitor | 🔵 | [Blog](https://www.logicmonitor.com/blog) |
| [Checkly](https://www.checklyhq.com) | Monitoring as code using Playwright | 🔵 | [GitHub](https://github.com/checkly/checkly-cli) · [Blog](https://www.checklyhq.com/blog/) |
| [Checkmate](https://checkmate.so) | Self-hosted uptime, hardware and incident monitoring | 🟢 | [GitHub](https://github.com/bluewave-labs/Checkmate) · [Blog](https://checkmate.so/blog) |
| [Cloudprober](https://cloudprober.org) | Active monitoring to detect failures before customers do | 🟢 | [GitHub](https://github.com/cloudprober/cloudprober) |
| [Dead Man's Snitch](https://deadmanssnitch.com) | Alerts when scheduled jobs do not run | 🔵 |  |
| [Dotcom-Monitor](https://www.dotcom-monitor.com) | Website, API and application monitoring | 🔵 | [Blog](https://www.dotcom-monitor.com/blog/) |
| [Gatus](https://gatus.io) | Developer-oriented health checks and status page | 🟢 | [GitHub](https://github.com/TwiN/gatus) |
| [Healthchecks](https://healthchecks.io) | Cron job and background task monitoring | 🟢 | [GitHub](https://github.com/healthchecks/healthchecks) · [Blog](https://blog.healthchecks.io) |
| [Hyperping](https://hyperping.com) | Uptime monitoring, on-call and status pages | 🔵 | [Blog](https://hyperping.com/blog) |
| [k6](https://k6.io) | Load testing and synthetic checks scripted in JavaScript | 🟢 | [GitHub](https://github.com/grafana/k6) · [Blog](https://grafana.com/tags/k6/) |
| [Kuvasz](https://kuvasz-uptime.dev) | Self-hosted uptime and SSL monitoring | 🟢 | [GitHub](https://github.com/kuvasz-uptime/kuvasz) |
| [Monitor.io](https://monitor.io) | Cron job, uptime and heartbeat monitoring, formerly Cronitor | 🔵 | [Blog](https://monitor.io/guides) |
| [Oh Dear](https://ohdear.app) | Uptime, broken links, certificates and performance | 🔵 | [Blog](https://ohdear.app/news-and-updates) |
| [Peekaping](https://peekaping.com) | Self-hosted uptime monitoring with an API-first design | 🟢 | [GitHub](https://github.com/0xfurai/peekaping) |
| [Phare](https://phare.io) | Uptime monitoring, incidents and status pages | 🔵 | [Blog](https://phare.io/blog/) |
| [Pingdom](https://www.pingdom.com) | Website uptime and page speed monitoring from SolarWinds | 🔵 | [Blog](https://www.pingdom.com/blog/) |
| [Site24x7](https://www.site24x7.com) | Website and digital experience monitoring from ManageEngine | 🔵 | [Blog](https://www.site24x7.com/blog/) |
| [StatusCake](https://www.statuscake.com) | Uptime, page speed, domain and server monitoring | 🔵 | [Blog](https://www.statuscake.com/blog/) |
| [updown.io](https://updown.io) | Simple and inexpensive website monitoring | 🔵 | [Blog](https://updown.io/blog) |
| [Upptime](https://upptime.js.org) | Uptime monitor and status page powered by GitHub Actions | 🟢 | [GitHub](https://github.com/upptime/upptime) |
| [Uptime.com](https://uptime.com) | Web and synthetic monitoring for enterprises | 🔵 | [Blog](https://uptime.com/blog) |
| [Uptime Kuma](https://uptime.kuma.pet) | Popular self-hosted uptime monitor | 🟢 | [GitHub](https://github.com/louislam/uptime-kuma) |
| [UptimeRobot](https://uptimerobot.com) | Uptime monitoring with a generous free plan | 🔵 | [Blog](https://uptimerobot.com/blog/) |
| [Uptrends](https://www.uptrends.com) | Website, API and transaction monitoring from ITRS | 🔵 | [Blog](https://www.uptrends.com/blog) |
| [Vigil](https://github.com/valeriansaliou/vigil) | Microservices status page with probes and alerts | 🟢 |  |

## Specialized Observability

### Network Monitoring

Flows, devices and internet paths.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Akvorado](https://demo.akvorado.net) | Flow collector, enricher and visualizer | 🟢 | [GitHub](https://github.com/akvorado/akvorado) |
| [Arkime](https://arkime.com) | Large-scale packet capture and search | 🟢 | [GitHub](https://github.com/arkime/arkime) |
| [Auvik](https://www.auvik.com) | Cloud-based network management | 🔵 | [Blog](https://www.auvik.com/franklyit/) |
| [Cacti](https://www.cacti.net) | Network graphing built on RRDtool | 🟢 | [GitHub](https://github.com/Cacti/cacti) |
| [Cisco ThousandEyes](https://www.thousandeyes.com) | Internet, cloud and WAN visibility | 🔵 | [Blog](https://www.thousandeyes.com/blog/) |
| [Datadog Network Monitoring](https://www.datadoghq.com/product/network-monitoring/) | Cloud network flows and device monitoring | 🔵 | [Blog](https://www.datadoghq.com/blog/) |
| [Domotz](https://www.domotz.com) | Network monitoring for MSPs and IT teams | 🔵 | [Blog](https://blog.domotz.com) |
| [ElastiFlow](https://www.elastiflow.com) | Network flow and SNMP analytics | 🔵 | [Blog](https://www.elastiflow.com/blog) |
| [Forward Networks](https://www.forwardnetworks.com) | Network digital twin for verification and visibility | 🔵 | [Blog](https://www.forwardnetworks.com/blog/) |
| [Kentik](https://www.kentik.com) | Network intelligence from flow, cloud and synthetic data | 🔵 | [Blog](https://www.kentik.com/blog/) |
| [LibreNMS](https://www.librenms.org) | Auto-discovering network monitoring | 🟢 | [GitHub](https://github.com/librenms/librenms) |
| [NetBox](https://netboxlabs.com) | Network source of truth with discovery and assurance | 🟢 | [GitHub](https://github.com/netbox-community/netbox) · [Blog](https://netboxlabs.com/blog/) |
| [Netflow Analyzer](https://www.manageengine.com/products/netflow/) | Bandwidth and traffic analysis from ManageEngine | 🔵 | [Blog](https://www.manageengine.com/blog/tag/netflow-analyzer) |
| [NETSCOUT nGeniusONE](https://www.netscout.com/product/ngeniusone-platform) | Packet-based service assurance | 🔵 | [Blog](https://www.netscout.com/blog) |
| [ntopng](https://www.ntop.org) | Web-based network traffic analysis | 🟢 | [GitHub](https://github.com/ntop/ntopng) · [Blog](https://www.ntop.org/blog/) |
| [Observium](https://www.observium.org) | Network monitoring with auto-discovery | 🔵 |  |
| [Paessler PRTG](https://www.paessler.com/prtg) | Sensor-based network and infrastructure monitoring | 🔵 | [Blog](https://blog.paessler.com) |
| [Plixer Scrutinizer](https://www.plixer.com) | Network flow analysis and security | 🔵 | [Blog](https://www.plixer.com/blog/) |
| [Selector](https://www.selector.ai) | AI-driven network operations and event correlation | 🔵 | [Blog](https://www.selector.ai/blog/) |
| [SmokePing](https://oss.oetiker.ch/smokeping/) | Latency measurement and visualization | 🟢 | [GitHub](https://github.com/oetiker/SmokePing) |
| [Wireshark](https://www.wireshark.org) | Standard packet capture and protocol analyzer | 🟢 | [Blog](https://blog.wireshark.org) |
| [Zeek](https://zeek.org) | Network security monitoring framework | 🟢 | [GitHub](https://github.com/zeek/zeek) · [Blog](https://zeek.org/blog/) |

### Database Monitoring

Query performance and database health.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [BetterDB](https://www.betterdb.com) | Monitoring for Valkey and Redis | 🟢 | [GitHub](https://github.com/BetterDB-inc/monitor) · [Blog](https://www.betterdb.com/blog) |
| [Datadog Database Monitoring](https://www.datadoghq.com/product/database-monitoring/) | Query metrics and explain plans across databases | 🔵 | [Blog](https://www.datadoghq.com/blog/) |
| [Idera SQL Diagnostic Manager](https://www.idera.com/products/sql-diagnostic-manager/) | SQL Server monitoring and diagnostics | 🔵 | [Blog](https://www.idera.com/blogs/) |
| [Percona PMM](https://www.percona.com/software/database-tools/percona-monitoring-and-management) | Monitoring for MySQL, PostgreSQL and MongoDB | 🟢 | [GitHub](https://github.com/percona/pmm) · [Blog](https://www.percona.com/blog/) |
| [pganalyze](https://pganalyze.com) | PostgreSQL query analysis and tuning advice | 🔵 | [Blog](https://pganalyze.com/blog) |
| [pgBadger](https://pgbadger.darold.net) | Fast PostgreSQL log analyzer | 🟢 | [GitHub](https://github.com/darold/pgbadger) |
| [pgDash](https://pgdash.io) | In-depth PostgreSQL monitoring | 🔵 | [Blog](https://pgdash.io/blog/) |
| [pgMonitor](https://github.com/CrunchyData/pgmonitor) | PostgreSQL monitoring stack from Crunchy Data | 🟢 | [Blog](https://www.crunchydata.com/blog) |
| [pgwatch](https://pgwat.ch) | PostgreSQL metrics monitoring with Grafana dashboards | 🟢 | [GitHub](https://github.com/cybertec-postgresql/pgwatch) · [Blog](https://www.cybertec-postgresql.com/en/postgresql-blog/) |
| [Redgate Monitor](https://www.red-gate.com/products/redgate-monitor/) | SQL Server and PostgreSQL estate monitoring | 🔵 | [Blog](https://www.red-gate.com/blog) |
| [SolarWinds DPA](https://www.solarwinds.com/database-performance-analyzer) | Wait-based database performance analysis | 🔵 | [Blog](https://www.solarwinds.com/blog/category/database) |
| [SQL Sentry](https://www.solarwinds.com/sql-sentry) | SQL Server performance monitoring and tuning | 🔵 | [Blog](https://www.solarwinds.com/blog/category/database) |

### Data Observability

Freshness, quality and lineage of data pipelines.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Acceldata](https://www.acceldata.io) | Data observability and agentic data management | 🔵 | [Blog](https://www.acceldata.io/blog) |
| [Anomalo](https://www.anomalo.com) | Machine learning based data quality monitoring | 🔵 | [Blog](https://www.anomalo.com/blog/) |
| [Bigeye](https://www.bigeye.com) | Data observability with lineage | 🔵 | [Blog](https://www.bigeye.com/blog) |
| [Coalesce Quality](https://coalesce.io/product/quality/) | Data quality and observability, formerly SYNQ | 🔵 | [Blog](https://coalesce.io/resources/) |
| [Datafold](https://www.datafold.com) | Data diffing and pipeline testing | 🔵 | [Blog](https://www.datafold.com/blog) |
| [DataHub](https://datahub.com) | Metadata platform for discovery, governance and observability | 🟢 | [GitHub](https://github.com/datahub-project/datahub) · [Blog](https://datahub.com/blog/) |
| [DataKitchen](https://datakitchen.io) | DataOps observability and automated data tests | 🟢 | [GitHub](https://github.com/DataKitchen/dataops-observability) · [Blog](https://datakitchen.io/blog/) |
| [Decube](https://www.decube.io) | Data observability, catalog and governance | 🔵 | [Blog](https://www.decube.io/blog) |
| [Elementary](https://www.elementary-data.com) | dbt-native data observability, joining Boomi | 🟢 | [GitHub](https://github.com/elementary-data/elementary) · [Blog](https://www.elementary-data.com/blog) |
| [Great Expectations](https://greatexpectations.io) | Data validation framework | 🟢 | [GitHub](https://github.com/fivetran/great_expectations) · [Blog](https://greatexpectations.io/blog) |
| [IBM Databand](https://www.ibm.com/products/databand) | Data pipeline observability | 🔵 |  |
| [Marquez](https://marquezproject.ai) | Collect and visualize data lineage metadata | 🟢 | [GitHub](https://github.com/MarquezProject/marquez) |
| [Metaplane](https://www.metaplane.dev) | Data observability for modern data stacks, part of Datadog | 🔵 | [Blog](https://www.metaplane.dev/blog) |
| [Monte Carlo](https://montecarlo.ai) | Data and AI observability platform | 🔵 | [Blog](https://montecarlo.ai/blog) |
| [OpenMetadata](https://open-metadata.org) | Metadata platform with data quality and lineage | 🟢 | [GitHub](https://github.com/open-metadata/OpenMetadata) · [Blog](https://blog.open-metadata.org) |
| [Pantomath](https://www.pantomath.com) | Automated operations for data pipelines | 🔵 | [Blog](https://www.pantomath.com/blog) |
| [Recce](https://reccehq.com) | Data validation toolkit for dbt pull requests | 🟢 | [GitHub](https://github.com/DataRecce/recce) · [Blog](https://blog.reccehq.com) |
| [Sifflet](https://www.siffletdata.com) | Data observability with business context | 🔵 | [Blog](https://www.siffletdata.com/blog) |
| [Soda](https://soda.io) | Data quality testing and data contracts | 🟡 | [GitHub](https://github.com/sodadata/soda-core) · [Blog](https://soda.io/blog) |
| [Telmai](https://www.telm.ai) | Data quality monitoring for data lakes | 🔵 | [Blog](https://www.telm.ai/blog/) |
| [Unravel Data](https://www.unraveldata.com) | Performance and cost observability for data platforms | 🔵 | [Blog](https://www.unraveldata.com/resources/) |
| [Validio](https://validio.io) | Automated data quality and lineage | 🔵 | [Blog](https://validio.io/blog) |

### Serverless and Developer Workflow

Functions, workflows, CI/CD and jobs.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Buildkite Test Engine](https://buildkite.com/platform/test-engine/) | Finds slow and flaky tests in CI | 🔵 | [Blog](https://buildkite.com/resources/blog/) |
| [CICube](https://cicube.io) | GitHub Actions monitoring and optimization | 🔵 | [Blog](https://cicube.io/blog/) |
| [Depot CI](https://depot.dev) | Fast builds and CI with detailed insights | 🔵 | [Blog](https://depot.dev/blog) |
| [Powertools for AWS Lambda](https://aws.amazon.com/powertools-for-aws-lambda/) | Tracing, logging and metrics utilities for Lambda | 🟢 | [GitHub](https://github.com/aws-powertools/powertools-lambda-python) · [Blog](https://aws.amazon.com/blogs/compute/) |
| [Sleuth](https://www.sleuth.io) | DORA metrics and engineering efficiency | 🔵 | [Blog](https://www.sleuth.io/post) |
| [Trunk](https://trunk.io) | Flaky test detection and CI reliability | 🔵 | [Blog](https://trunk.io/blog) |
| [Zipline](https://zipline.fast) | GitHub Actions runners with live logs and the cost of each run, job and workflow | 🔵 | [Blog](https://zipline.fast/blog) |

### AWS Monitoring

Native services and exporters for Amazon Web Services.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/) | Metrics, logs, alarms and application signals for AWS | 🔵 | [Blog](https://aws.amazon.com/blogs/mt/) |
| [Amazon Managed Grafana](https://aws.amazon.com/grafana/) | Managed Grafana workspaces on AWS | 🔵 | [Blog](https://aws.amazon.com/blogs/mt/) |
| [Amazon Managed Service for Prometheus](https://aws.amazon.com/prometheus/) | Managed Prometheus-compatible monitoring | 🔵 | [Blog](https://aws.amazon.com/blogs/mt/category/management-tools/amazon-managed-service-for-prometheus/) |
| [Amazon OpenSearch Service](https://aws.amazon.com/opensearch-service/) | Managed OpenSearch for log analytics and search | 🔵 | [Blog](https://aws.amazon.com/blogs/big-data/) |
| [AWS CloudTrail](https://aws.amazon.com/cloudtrail/) | Audit log of API and user activity across AWS accounts | 🔵 | [Blog](https://aws.amazon.com/blogs/mt/category/management-tools/aws-cloudtrail/) |
| [AWS Distro for OpenTelemetry](https://aws-otel.github.io) | AWS-supported OpenTelemetry distribution | 🟢 | [GitHub](https://github.com/aws-observability/aws-otel-collector) · [Blog](https://aws-otel.github.io/blog) |
| [AWS X-Ray](https://aws.amazon.com/xray/) | Distributed tracing for AWS applications | 🔵 | [Blog](https://aws.amazon.com/blogs/mt/category/developer-tools/aws-x-ray/) |
| [Yet Another CloudWatch Exporter](https://github.com/prometheus-community/yet-another-cloudwatch-exporter) | Exports CloudWatch metrics to Prometheus | 🟢 |  |

### Azure Monitoring

Native services and exporters for Microsoft Azure.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Azure Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview) | OpenTelemetry-based APM within Azure Monitor | 🔵 | [Blog](https://techcommunity.microsoft.com/category/azure/blog/azureobservabilityblog) |
| [Azure Data Explorer](https://learn.microsoft.com/en-us/azure/data-explorer/) | Analytics service for logs and telemetry, queried with KQL | 🔵 | [Blog](https://techcommunity.microsoft.com/category/azuredatabases/blog/azuredataexplorer) |
| [Azure Managed Grafana](https://azure.microsoft.com/en-us/products/managed-grafana) | Managed Grafana on Azure | 🔵 | [Blog](https://techcommunity.microsoft.com/category/azure/blog/azureobservabilityblog) |
| [Azure Managed Prometheus](https://learn.microsoft.com/en-us/azure/azure-monitor/metrics/prometheus-metrics-overview) | Prometheus-compatible metrics in Azure Monitor | 🔵 | [Blog](https://techcommunity.microsoft.com/category/azure/blog/azureobservabilityblog) |
| [Azure Metrics Exporter](https://github.com/webdevops/azure-metrics-exporter) | Exports Azure Monitor metrics to Prometheus | 🟢 |  |
| [Azure Monitor](https://azure.microsoft.com/en-us/products/monitor) | Metrics, logs and Application Insights for Azure | 🔵 | [Blog](https://techcommunity.microsoft.com/category/azure/blog/azureobservabilityblog) |
| [Azure Network Watcher](https://azure.microsoft.com/en-us/products/network-watcher) | Network monitoring and diagnostics for Azure | 🔵 | [Blog](https://techcommunity.microsoft.com/category/azure/blog/azurenetworkingblog) |

### Google Cloud Monitoring

Native services and exporters for Google Cloud.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Google Cloud Error Reporting](https://docs.cloud.google.com/error-reporting/docs) | Groups and tracks errors from running cloud services | 🔵 | [Blog](https://cloud.google.com/blog/products/management-tools) |
| [Google Cloud Managed Service for Prometheus](https://docs.cloud.google.com/stackdriver/docs/managed-prometheus) | Managed, globally scalable Prometheus | 🔵 | [Blog](https://cloud.google.com/blog/products/management-tools) |
| [Google Cloud Network Intelligence Center](https://cloud.google.com/network-intelligence-center) | Network topology, connectivity tests and performance | 🔵 | [Blog](https://cloud.google.com/blog/products/networking) |
| [Google Cloud Observability](https://cloud.google.com/products/observability) | Logging, monitoring, trace and profiler for Google Cloud | 🔵 | [Blog](https://cloud.google.com/blog/products/management-tools) |
| [Stackdriver Exporter](https://github.com/prometheus-community/stackdriver_exporter) | Exports Google Cloud Monitoring metrics to Prometheus | 🟢 |  |

### Other Cloud Platforms

Monitoring built into other public, private and developer clouds.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Alibaba ARMS](https://www.alibabacloud.com/en/product/arms) | Alibaba Cloud application performance and real-time monitoring service | 🔵 | [Blog](https://www.alibabacloud.com/blog/) |
| [Alibaba CloudMonitor](https://www.alibabacloud.com/en/product/cloud-monitor) | Resource and application monitoring for Alibaba Cloud | 🔵 | [Blog](https://www.alibabacloud.com/blog/) |
| [Alibaba Cloud Simple Log Service](https://www.alibabacloud.com/en/product/log-service) | Log collection, search and analysis for Alibaba Cloud | 🔵 | [Blog](https://www.alibabacloud.com/blog/) |
| [Cloudflare Observability](https://developers.cloudflare.com/workers/observability/) | Logs, traces and metrics for Cloudflare Workers | 🔵 | [Blog](https://blog.cloudflare.com) |
| [DigitalOcean Insights](https://www.digitalocean.com/products/insights) | Metrics and alerts for DigitalOcean resources | 🔵 | [Blog](https://www.digitalocean.com/blog) |
| [Huawei Cloud AOM](https://www.huaweicloud.com/intl/en-us/product/aom.html) | Application operations management for Huawei Cloud | 🔵 |  |
| [Huawei Cloud Eye](https://www.huaweicloud.com/intl/en-us/product/ces.html) | Resource monitoring for Huawei Cloud | 🔵 |  |
| [IBM Cloud Logs](https://www.ibm.com/products/cloud-logs) | Log management for IBM Cloud | 🔵 |  |
| [IBM Cloud Monitoring](https://www.ibm.com/products/cloud-monitoring) | Metrics and monitoring for IBM Cloud | 🔵 |  |
| [Nutanix Cloud Manager](https://www.nutanix.com/products/cloud-manager) | Monitoring, operations and cost for Nutanix hybrid clouds | 🔵 | [Blog](https://www.nutanix.com/blog) |
| [Oracle Cloud Observability](https://www.oracle.com/manageability/) | Observability and management for Oracle Cloud and databases | 🔵 | [Blog](https://blogs.oracle.com/observability/) |
| [OVHcloud Logs Data Platform](https://www.ovhcloud.com/en/identity-security-operations/logs-data-platform/) | Managed log collection and analysis from OVHcloud | 🔵 | [Blog](https://blog.ovhcloud.com/en/) |
| [Red Hat OpenShift Observability](https://www.redhat.com/en/technologies/cloud-computing/openshift/observability) | Metrics, logs and traces for OpenShift clusters | 🔵 | [Blog](https://www.redhat.com/en/blog/channel/red-hat-openshift) |
| [Scaleway Cockpit](https://www.scaleway.com/en/cockpit/) | Managed metrics, logs and traces for Scaleway | 🔵 | [Blog](https://www.scaleway.com/en/blog/) |
| [STACKIT Observability](https://stackit.com/en/products/logging-monitoring/stackit-observability) | Managed metrics, logs and traces from STACKIT | 🔵 |  |
| [Tencent Cloud Observability](https://www.tencentcloud.com/products/tcop) | Monitoring and APM for Tencent Cloud | 🔵 |  |
| [Vercel Observability](https://vercel.com/products/observability) | Insights into functions, builds and traffic on Vercel | 🔵 | [Blog](https://vercel.com/blog) |
| [VMware Cloud Foundation Operations](https://www.vmware.com/products/cloud-infrastructure/vcf-operations) | Private cloud monitoring and capacity management, formerly Aria Operations | 🔵 | [Blog](https://blogs.vmware.com/cloud-foundation/) |

### Cost and FinOps Observability

Understand and reduce cloud spend.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Amnic](https://amnic.com) | Cloud cost observability with AI agents | 🔵 | [Blog](https://amnic.com/blogs) |
| [Cast AI](https://cast.ai) | Kubernetes cost monitoring and automated optimization | 🔵 | [Blog](https://cast.ai/blog/) |
| [CloudHealth](https://www.broadcom.com/products/software/finops/cloudhealth) | Multi-cloud cost management from Broadcom | 🔵 |  |
| [CloudZero](https://www.cloudzero.com) | Cloud unit economics and cost intelligence | 🔵 | [Blog](https://www.cloudzero.com/blog/) |
| [Finout](https://www.finout.io) | Enterprise FinOps across cloud and SaaS | 🔵 | [Blog](https://www.finout.io/blog) |
| [IBM Cloudability](https://www.ibm.com/products/cloudability) | Cloud financial management | 🔵 |  |
| [IBM Turbonomic](https://www.ibm.com/products/turbonomic) | Automated resource and cost optimization for hybrid cloud | 🔵 |  |
| [Infracost](https://www.infracost.io) | Cost estimates for infrastructure as code | 🟢 | [GitHub](https://github.com/infracost/infracost) · [Blog](https://www.infracost.io/blog/) |
| [Kubecost](https://www.ibm.com/products/kubecost) | Kubernetes cost visibility, part of IBM | 🔵 |  |
| [nOps](https://www.nops.io) | AWS cost visibility and commitment management | 🔵 | [Blog](https://www.nops.io/blog/) |
| [OpenCost](https://opencost.io) | CNCF standard for Kubernetes cost monitoring | 🟢 | [GitHub](https://github.com/opencost/opencost) · [Blog](https://opencost.io/blog/) |
| [Robusta KRR](https://github.com/robusta-dev/krr) | Kubernetes resource recommendations from Prometheus data | 🟢 | [Blog](https://home.robusta.dev/blog) |
| [Ternary](https://ternary.app) | Multi-cloud FinOps platform | 🔵 |  |
| [Turbo360](https://turbo360.com) | Azure cost management and monitoring | 🔵 | [Blog](https://turbo360.com/blog) |
| [Vantage](https://www.vantage.sh) | Cloud cost reporting across many providers | 🔵 | [Blog](https://www.vantage.sh/blog) |

### Security Observability and SIEM

Detect and investigate threats.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [CrowdSec](https://www.crowdsec.net) | Collaborative intrusion detection and prevention | 🟢 | [GitHub](https://github.com/crowdsecurity/crowdsec) · [Blog](https://www.crowdsec.net/blog) |
| [Elastic Security](https://www.elastic.co/security) | SIEM and endpoint security on the Elastic Stack | 🔵 | [Blog](https://www.elastic.co/security-labs) |
| [Exabeam](https://www.exabeam.com) | SIEM and behavior analytics, merged with LogRhythm | 🔵 | [Blog](https://www.exabeam.com/blog/) |
| [Falco](https://falco.org) | CNCF runtime threat detection for containers and hosts | 🟢 | [GitHub](https://github.com/falcosecurity/falco) · [Blog](https://falco.org/blog/) |
| [Google Security Operations](https://cloud.google.com/security/products/security-operations) | Cloud-scale SIEM and SOAR, formerly Chronicle | 🔵 | [Blog](https://cloud.google.com/blog/products/identity-security) |
| [IBM QRadar SIEM](https://www.ibm.com/products/qradar-siem) | Enterprise threat detection | 🔵 |  |
| [Microsoft Sentinel](https://www.microsoft.com/en-us/security/business/siem-and-xdr/microsoft-sentinel) | Cloud native SIEM on Azure | 🔵 | [Blog](https://techcommunity.microsoft.com/category/microsoft-security/blog/microsoftsentinelblog) |
| [osquery](https://osquery.io) | Query operating systems with SQL | 🟢 | [GitHub](https://github.com/osquery/osquery) |
| [Panther](https://panther.com) | Detection-as-code cloud SIEM, part of Databricks | 🔵 | [Blog](https://panther.com/blog) |
| [Rapid7 InsightIDR](https://www.rapid7.com/products/insightidr/) | SIEM with built-in detection and response | 🔵 | [Blog](https://www.rapid7.com/blog/) |
| [RunReveal](https://runreveal.com) | Security data platform with detections as code, joining ClickHouse | 🔵 | [Blog](https://blog.runreveal.com) |
| [Security Onion](https://securityonionsolutions.com) | Threat hunting and security monitoring platform | 🟡 | [GitHub](https://github.com/Security-Onion-Solutions/securityonion) · [Blog](https://blog.securityonion.net) |
| [Securonix](https://www.securonix.com) | SIEM with user and entity behavior analytics | 🔵 | [Blog](https://www.securonix.com/blog/) |
| [SigmaHQ](https://sigmahq.io) | Generic, shareable detection rule format | 🟢 | [GitHub](https://github.com/SigmaHQ/sigma) · [Blog](https://blog.sigmahq.io) |
| [Splunk Enterprise Security](https://www.splunk.com/en_us/products/enterprise-security.html) | Analytics-driven SIEM | 🔵 | [Blog](https://www.splunk.com/en_us/blog/security.html) |
| [Sysdig](https://www.sysdig.com) | Cloud security and container runtime visibility | 🔵 | [Blog](https://www.sysdig.com/blog) |
| [Tracee](https://aquasecurity.github.io/tracee/) | eBPF runtime security and forensics | 🟢 | [GitHub](https://github.com/aquasecurity/tracee) · [Blog](https://www.aquasec.com/blog/) |
| [UTMStack](https://utmstack.com) | SIEM and compliance platform | 🟢 | [GitHub](https://github.com/utmstack/UTMStack) · [Blog](https://utmstack.com/blog/) |
| [Wazuh](https://wazuh.com) | Open source XDR and SIEM | 🟢 | [GitHub](https://github.com/wazuh/wazuh) · [Blog](https://wazuh.com/blog/) |

## Incident Response and Reliability

### Alerting, On-Call and Incident Management

Reach the right person and run the response.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Alerta](https://alerta.io) | Consolidates and deduplicates alerts from many sources | 🟢 | [GitHub](https://github.com/alerta/alerta) |
| [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) | Deduplicates, groups and routes Prometheus alerts | 🟢 | [GitHub](https://github.com/prometheus/alertmanager) · [Blog](https://prometheus.io/blog/) |
| [AlertOps](https://alertops.com) | Alerting and major incident management | 🔵 | [Blog](https://alertops.com/blog/) |
| [All Quiet](https://allquiet.app) | On-call and incident management for small teams | 🔵 | [Blog](https://allquiet.app/blog) |
| [ElastAlert 2](https://elastalert2.readthedocs.io) | Alerting on data in Elasticsearch and OpenSearch | 🟢 | [GitHub](https://github.com/jertel/elastalert2) |
| [Everbridge xMatters](https://www.xmatters.com) | Service reliability and incident workflows | 🔵 | [Blog](https://www.xmatters.com/blog) |
| [FireHydrant](https://firehydrant.com) | Incident management and on-call, part of Freshworks | 🔵 | [Blog](https://firehydrant.com/blog/) |
| [Flashduty](https://www.flashduty.com) | On-call and alert noise reduction | 🔵 | [Blog](https://www.flashduty.com/en/now/blog) |
| [GoAlert](https://goalert.me) | On-call scheduling and escalations from Target | 🟢 | [GitHub](https://github.com/target/goalert) |
| [Grafana Cloud IRM](https://grafana.com/products/cloud/irm/) | On-call and incident response in Grafana Cloud | 🔵 | [Blog](https://grafana.com/blog/) |
| [ilert](https://www.ilert.com) | Alerting, on-call and status pages, hosted in Europe | 🔵 | [Blog](https://www.ilert.com/blog) |
| [incident.io](https://incident.io) | Slack and Teams native incident management and on-call | 🔵 | [Blog](https://incident.io/blog) |
| [Jira Service Management](https://www.atlassian.com/software/jira/service-management) | ITSM with alerting and on-call, successor to Opsgenie | 🔵 | [Blog](https://www.atlassian.com/blog) |
| [Keep](https://www.keephq.dev) | Open source alert management and AIOps, part of Elastic | 🟢 | [GitHub](https://github.com/keephq/keep) · [Blog](https://www.keephq.dev/blog) |
| [Nightingale](https://n9e.io) | Alerting-focused monitoring for Prometheus-style data | 🟢 | [GitHub](https://github.com/ccfos/nightingale) · [Blog](https://n9e.io/blog) |
| [ntfy](https://ntfy.sh) | Push notifications to phones and desktops over HTTP | 🟢 | [GitHub](https://github.com/binwiederhier/ntfy) · [Blog](https://blog.ntfy.sh) |
| [OneUptime](https://oneuptime.com) | Open source monitoring, on-call and status pages | 🟢 | [GitHub](https://github.com/OneUptime/oneuptime) · [Blog](https://oneuptime.com/blog) |
| [OnPage](https://www.onpage.com) | Critical alerting and secure messaging | 🔵 | [Blog](https://www.onpage.com/blog/) |
| [PagerDuty](https://www.pagerduty.com) | Operations platform for on-call and incident response | 🔵 | [Blog](https://www.pagerduty.com/blog/) |
| [PagerTree](https://pagertree.com) | Simple on-call scheduling and alerting | 🔵 | [Blog](https://pagertree.com/blog) |
| [Parny](https://parny.io) | On-call management with AI incident analysis | 🔵 | [Blog](https://parny.io/blog) |
| [Pushover](https://pushover.net) | Simple push notifications for alerts | 🔵 | [Blog](https://blog.pushover.net) |
| [Rootly](https://rootly.com) | Incident management and on-call with AI assistance | 🔵 | [Blog](https://rootly.com/blog) |
| [SIGNL4](https://www.signl4.com) | Mobile alerting for operations teams | 🔵 | [Blog](https://www.signl4.com/blog/) |
| [Spike](https://spike.sh) | Incident alerting and on-call schedules | 🔵 | [Blog](https://blog.spike.sh) |
| [Splunk On-Call](https://www.splunk.com/en_us/products/on-call.html) | On-call and escalation, formerly VictorOps | 🔵 | [Blog](https://www.splunk.com/en_us/blog/observability.html) |
| [Squadcast](https://www.solarwinds.com/it-incident-response-software) | On-call and incident response, part of SolarWinds | 🔵 | [Blog](https://www.solarwinds.com/blog/category/incident-response) |
| [TaskCall](https://taskcallapp.com) | Incident response and on-call management | 🔵 | [Blog](https://taskcallapp.com/blog) |
| [Versus Incident](https://github.com/VersusControl/versus-incident) | Routes alerts to chat and on-call tools | 🟢 |  |
| [Xurrent IMR](https://zenduty.com) | On-call, incident response and status pages, formerly Zenduty and StatusCast | 🔵 | [Blog](https://www.xurrent.com/blog) |

### Status Pages

Tell users what is happening.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Atlassian Statuspage](https://www.atlassian.com/software/statuspage) | Hosted status and incident communication | 🔵 | [Blog](https://www.atlassian.com/blog) |
| [Cachet](https://cachethq.io) | Self-hosted status page system | 🟡 | [GitHub](https://github.com/cachethq/cachet) · [Blog](https://blog.cachethq.io/) |
| [cState](https://cstate.app) | Static status page built with Hugo | 🟢 | [GitHub](https://github.com/cstate/cstate) · [Blog](https://cstate.app/blog/) |
| [Instatus](https://instatus.com) | Fast, attractive status pages | 🔵 | [Blog](https://instatus.com/blog) |
| [Kener](https://kener.ing) | Self-hosted status page with monitoring | 🟢 | [GitHub](https://github.com/rajnandan1/kener) |
| [OpenStatus](https://www.openstatus.dev) | Open source status page and uptime monitoring | 🟢 | [GitHub](https://github.com/openstatusHQ/openstatus) · [Blog](https://www.openstatus.dev/blog) |
| [Sorry](https://www.sorryapp.com) | Status pages for customer communication | 🔵 | [Blog](https://www.sorryapp.com/blog) |
| [StatusGator](https://statusgator.com) | Aggregates third-party service status | 🔵 | [Blog](https://statusgator.com/blog) |
| [Statuspal](https://www.statuspal.io) | Status pages and monitoring | 🔵 | [Blog](https://www.statuspal.io/blog) |

### SLOs and Reliability Testing

Define targets, then prove resilience.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Chaos Mesh](https://chaos-mesh.org) | CNCF chaos engineering for Kubernetes | 🟢 | [GitHub](https://github.com/chaos-mesh/chaos-mesh) · [Blog](https://chaos-mesh.org/blog) |
| [Gremlin](https://www.gremlin.com) | Enterprise chaos engineering and reliability testing | 🔵 | [Blog](https://www.gremlin.com/blog) |
| [LitmusChaos](https://litmuschaos.io) | CNCF chaos engineering framework | 🟢 | [GitHub](https://github.com/litmuschaos/litmus) · [Blog](https://litmuschaos.io/blog) |
| [Nobl9](https://www.nobl9.com) | SLO management across data sources | 🔵 | [Blog](https://www.nobl9.com/resources) |
| [OpenSLO](https://openslo.com) | Vendor-neutral SLO specification | 🟢 | [GitHub](https://github.com/OpenSLO/OpenSLO) |
| [Pyrra](https://github.com/prometheus-community/pyrra) | Prometheus SLOs with a web interface | 🟢 |  |
| [Sloth](https://sloth.dev) | Generates Prometheus SLO rules from simple specs | 🟢 | [GitHub](https://github.com/slok/sloth) |
| [Steadybit](https://steadybit.com) | Chaos engineering platform | 🔵 | [Blog](https://steadybit.com/blog/) |

### AIOps and Event Correlation

Reduce alert noise across many sources.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [BigPanda](https://www.bigpanda.io) | Event correlation and automation for IT operations | 🔵 | [Blog](https://www.bigpanda.io/blog/) |
| [Digitate ignio](https://digitate.com) | Autonomous enterprise operations | 🔵 | [Blog](https://digitate.com/blog/) |
| [IBM Concert Operate](https://www.ibm.com/products/concert/operate) | Event management and automated resolution, formerly Cloud Pak for AIOps | 🔵 |  |
| [Interlink Software](https://www.interlinksoftware.com) | Service-centric AIOps and observability | 🔵 | [Blog](https://www.interlinksoftware.com/blog) |
| [OpenText Operations Bridge](https://www.opentext.com/products/ai-operations-management) | AI-driven event and performance management | 🔵 | [Blog](https://blogs.opentext.com/) |
| [PagerDuty AIOps](https://www.pagerduty.com/platform/aiops/) | Noise reduction and event automation | 🔵 | [Blog](https://www.pagerduty.com/blog/) |
| [ServiceNow AIOps](https://www.servicenow.com/products/it-operations-management.html) | IT operations management with event intelligence | 🔵 |  |
| [Splunk ITSI](https://www.splunk.com/en_us/products/it-service-intelligence.html) | Service monitoring and predictive alerting | 🔵 | [Blog](https://www.splunk.com/en_us/blog/observability.html) |

## AI Observability

### LLM and Agent Observability

Trace prompts, tool calls, tokens, cost and quality.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [AgentOps](https://www.agentops.ai) | Session replay, cost and tracing for AI agents | 🟢 | [GitHub](https://github.com/AgentOps-AI/agentops) |
| [AgentSight](https://github.com/eunomia-bpf/agentsight) | eBPF-based tracing of AI agents without code changes | 🟢 | [Blog](https://eunomia.dev/blog/) |
| [Amazon Bedrock AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html) | Tracing and audit logs for agents on Amazon Bedrock | 🔵 | [Blog](https://aws.amazon.com/blogs/machine-learning/category/artificial-intelligence/amazon-machine-learning/amazon-bedrock/amazon-bedrock-agentcore/) |
| [Arize AX](https://arize.com) | AI engineering and observability platform, part of Dynatrace | 🔵 | [Blog](https://arize.com/blog/) |
| [Braintrust](https://www.braintrust.dev) | Evaluation, tracing and monitoring for AI products | 🔵 | [Blog](https://www.braintrust.dev/blog) |
| [Coze Loop](https://github.com/coze-dev/coze-loop) | Agent development, evaluation and monitoring from ByteDance | 🟢 |  |
| [Datadog LLM Observability](https://www.datadoghq.com/product/ai/llm-observability/) | LLM and agent tracing next to the rest of your telemetry | 🔵 | [Blog](https://www.datadoghq.com/blog/ai/) |
| [Dynatrace AI Observability](https://www.dynatrace.com/solutions/ai-observability/) | End-to-end monitoring of generative AI workloads | 🔵 | [Blog](https://www.dynatrace.com/news/blog/) |
| [Fiddler AI](https://www.fiddler.ai) | AI observability, guardrails and governance | 🔵 | [Blog](https://www.fiddler.ai/blog) |
| [HoneyHive](https://www.honeyhive.ai) | Agent observability and evaluation, joining Elastic | 🔵 | [Blog](https://www.honeyhive.ai/blog) |
| [Laminar](https://laminar.sh) | Open source observability for AI agents | 🟢 | [GitHub](https://github.com/lmnr-ai/lmnr) · [Blog](https://laminar.sh/blog) |
| [Langfuse](https://langfuse.com) | Tracing, evals and prompt management, part of ClickHouse | 🟢 | [GitHub](https://github.com/langfuse/langfuse) · [Blog](https://langfuse.com/blog) |
| [LangSmith](https://www.langchain.com/langsmith) | Agent tracing, evaluation and deployment from LangChain | 🔵 | [Blog](https://www.langchain.com/blog) |
| [LangWatch](https://langwatch.ai) | LLM monitoring, evaluation and agent simulation | 🟢 | [GitHub](https://github.com/langwatch/langwatch) · [Blog](https://langwatch.ai/blog) |
| [Latitude](https://latitude.so) | LLM monitoring and prompt engineering platform | 🟢 | [GitHub](https://github.com/latitude-dev/latitude-llm) · [Blog](https://latitude.so/blog) |
| [Logfire](https://pydantic.dev/logfire) | Observability for Python and AI apps from the Pydantic team | 🔵 | [GitHub](https://github.com/pydantic/logfire) · [Blog](https://pydantic.dev/articles) |
| [Lunary](https://lunary.ai) | Analytics and monitoring for chatbots and LLM apps | 🔵 | [Blog](https://lunary.ai/blog) |
| [Maxim](https://www.getmaxim.ai) | Agent simulation, evaluation and observability | 🔵 | [Blog](https://www.getmaxim.ai/blog) |
| [Microsoft Agent 365](https://www.microsoft.com/en-us/microsoft-agent-365) | Control plane to observe, govern and secure AI agents across an organization | 🔵 | [Blog](https://techcommunity.microsoft.com/category/microsoft365/blog/agent-365-blog) |
| [Microsoft Foundry](https://azure.microsoft.com/en-us/products/ai-foundry/observability) | AI app and agent platform with built-in tracing, evaluation and monitoring | 🔵 | [Blog](https://devblogs.microsoft.com/foundry/) |
| [New Relic AI Monitoring](https://newrelic.com/platform/ai-monitoring) | LLM performance, cost and quality inside New Relic | 🔵 | [Blog](https://newrelic.com/blog/ai) |
| [OpenLIT](https://openlit.io) | OpenTelemetry-native observability for LLMs and GPUs | 🟢 | [GitHub](https://github.com/openlit/openlit) · [Blog](https://openlit.io/blog) |
| [Opik](https://www.comet.com/site/products/opik/) | LLM tracing, evaluation and optimization from Comet | 🟢 | [GitHub](https://github.com/comet-ml/opik) · [Blog](https://www.comet.com/site/blog/) |
| [Phoenix](https://phoenix.arize.com) | AI tracing and evaluation from Arize | 🟡 | [GitHub](https://github.com/Arize-ai/phoenix) · [Blog](https://arize.com/blog/) |
| [PromptLayer](https://www.promptlayer.com) | Prompt management, evaluation and request logging | 🔵 | [Blog](https://blog.promptlayer.com) |
| [Respan](https://www.respan.ai/ai-gateway) | LLM observability, evals, prompt management and gateway | 🔵 | [GitHub](https://github.com/respanai/respan-gateway) · [Blog](https://www.respan.ai/blog) |
| [Splunk Agent Observability](https://www.splunk.com/en_us/products/agent-observability.html) | Agent evaluation and guardrails, formerly Galileo | 🔵 | [Blog](https://www.splunk.com/en_us/blog/observability.html) |
| [TraceRoot](https://traceroot.ai) | Agent tracing with AI root cause analysis | 🟢 | [GitHub](https://github.com/traceroot-ai/traceroot) · [Blog](https://traceroot.ai/blog) |
| [W&B Weave](https://wandb.ai/site/weave/) | LLM tracing and evaluation from Weights & Biases | 🔵 | [GitHub](https://github.com/wandb/weave) |

### LLM Evaluation and Testing

Measure output quality and safety.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Agenta](https://agenta.ai) | Prompt playground, evaluation and observability | 🟢 | [GitHub](https://github.com/Agenta-AI/agenta) · [Blog](https://agenta.ai/blog) |
| [AutoEvals](https://github.com/braintrustdata/autoevals) | Ready-made scorers for LLM output | 🟢 |  |
| [Confident AI](https://www.confident-ai.com) | Evaluation and observability platform behind DeepEval | 🔵 | [Blog](https://www.confident-ai.com/blog) |
| [Deepchecks](https://www.deepchecks.com) | Validation and evaluation for LLM and ML systems | 🟢 | [GitHub](https://github.com/deepchecks/deepchecks) · [Blog](https://www.deepchecks.com/blog/) |
| [DeepEval](https://deepeval.com) | Unit-test style evaluation framework for LLMs | 🟢 | [GitHub](https://github.com/confident-ai/deepeval) · [Blog](https://deepeval.com/blog) |
| [Future AGI](https://futureagi.com) | Tracing, evaluation and guardrails for agents | 🟢 | [GitHub](https://github.com/future-agi/future-agi) · [Blog](https://futureagi.com/blog) |
| [garak](https://garak.ai) | LLM vulnerability scanner from NVIDIA | 🟢 | [GitHub](https://github.com/NVIDIA/garak) |
| [Giskard](https://www.giskard.ai) | Testing and red teaming for AI agents | 🟢 | [GitHub](https://github.com/Giskard-AI/giskard-oss) · [Blog](https://www.giskard.ai/knowledge-categories/blog) |
| [Inspect](https://inspect.aisi.org.uk) | LLM evaluation framework from the UK AI Security Institute | 🟢 | [GitHub](https://github.com/UKGovernmentBEIS/inspect_ai) · [Blog](https://www.aisi.gov.uk/blog) |
| [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) | Standard benchmark harness for language models | 🟢 | [Blog](https://blog.eleuther.ai/) |
| [OpenAI Evals](https://github.com/openai/evals) | Framework and registry of LLM benchmarks | 🟢 |  |
| [Openlayer](https://www.openlayer.com) | Testing, evaluation and monitoring for AI | 🔵 | [Blog](https://www.openlayer.com/blog) |
| [Patronus AI](https://www.patronus.ai) | Automated evaluation and agent debugging | 🔵 | [Blog](https://www.patronus.ai/blog) |
| [Promptfoo](https://www.promptfoo.dev) | Prompt testing and red teaming, part of OpenAI | 🟢 | [GitHub](https://github.com/promptfoo/promptfoo) · [Blog](https://www.promptfoo.dev/blog/) |
| [PyRIT](https://github.com/microsoft/PyRIT) | Risk identification and red teaming toolkit from Microsoft | 🟢 |  |
| [Ragas](https://www.ragas.io) | Evaluation toolkit for RAG and LLM applications | 🟢 | [GitHub](https://github.com/vibrantlabsai/ragas) · [Blog](https://blog.ragas.io/) |
| [TruLens](https://www.trulens.org) | Evaluation and tracing for LLM apps, backed by Snowflake | 🟢 | [GitHub](https://github.com/truera/trulens) · [Blog](https://www.trulens.org/blog/) |

### LLM Instrumentation

Emit AI telemetry in open formats.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [OpenInference](https://github.com/Arize-ai/openinference) | OpenTelemetry conventions and plugins for AI frameworks | 🟢 | [Blog](https://arize.com/blog/) |
| [OpenLLMetry](https://www.traceloop.com/openllmetry) | OpenTelemetry extensions for LLMs, part of ServiceNow | 🟢 | [GitHub](https://github.com/traceloop/openllmetry) · [Blog](https://www.traceloop.com/blog) |
| [OpenTelemetry GenAI Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) | Standard attributes for LLM, agent and MCP telemetry | 🟢 | [GitHub](https://github.com/open-telemetry/semantic-conventions-genai) · [Blog](https://opentelemetry.io/blog/) |
| [traceAI](https://github.com/future-agi/traceAI) | OpenTelemetry instrumentation for AI frameworks | 🟢 | [Blog](https://futureagi.com/blog/) |

### LLM Gateways with Observability

Route model traffic and log usage and cost.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [agentgateway](https://agentgateway.dev) | Proxy for LLM, MCP and agent-to-agent traffic | 🟢 | [GitHub](https://github.com/agentgateway/agentgateway) · [Blog](https://agentgateway.dev/blog/) |
| [Bifrost](https://www.getmaxim.ai/bifrost) | High-performance LLM gateway from Maxim | 🟢 | [GitHub](https://github.com/maximhq/bifrost) · [Blog](https://www.getmaxim.ai/bifrost/blog) |
| [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/) | Caching, rate limiting and analytics for AI calls | 🔵 | [Blog](https://blog.cloudflare.com/tag/ai-gateway/) |
| [Kong AI Gateway](https://konghq.com/products/kong-ai-gateway) | AI traffic governance on the Kong API gateway | 🟢 | [GitHub](https://github.com/Kong/kong) · [Blog](https://konghq.com/blog) |
| [LiteLLM](https://www.litellm.ai) | SDK and proxy for 100+ models with cost tracking | 🟢 | [GitHub](https://github.com/BerriAI/litellm) · [Blog](https://docs.litellm.ai/blog) |
| [OpenRouter](https://openrouter.ai) | Unified API for many models with usage analytics | 🔵 | [Blog](https://openrouter.ai/blog) |
| [Portkey](https://portkey.ai) | AI gateway with guardrails and logs, now Prisma AIRS AI Gateway from Palo Alto Networks | 🟢 | [GitHub](https://github.com/Portkey-AI/gateway) |

### ML Model Monitoring

Drift, performance and experiments for ML models.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [Aim](https://aimstack.io) | Self-hosted experiment tracker | 🟢 | [GitHub](https://github.com/aimhubio/aim) |
| [Alibi Detect](https://github.com/SeldonIO/alibi-detect) | Outlier, adversarial and drift detection | 🟡 |  |
| [Arthur](https://www.arthur.ai) | Monitoring and guardrails for AI and ML | 🟢 | [GitHub](https://github.com/arthur-ai/arthur-engine) · [Blog](https://www.arthur.ai/blog) |
| [ClearML](https://clear.ml) | MLOps suite with experiment tracking and monitoring | 🟢 | [GitHub](https://github.com/clearml/clearml) · [Blog](https://clear.ml/blog) |
| [Comet](https://www.comet.com) | Experiment tracking and production model monitoring | 🔵 | [Blog](https://www.comet.com/site/blog/) |
| [MLflow](https://mlflow.org) | Experiment tracking, model registry and LLM tracing | 🟢 | [GitHub](https://github.com/mlflow/mlflow) · [Blog](https://mlflow.org/blog) |
| [NannyML](https://www.nannyml.com) | Estimates model performance without ground truth, part of Soda | 🟢 | [GitHub](https://github.com/NannyML/nannyml) · [Blog](https://www.nannyml.com/blog) |
| [Superwise](https://superwise.ai) | Model and agent monitoring with guardrails | 🔵 | [Blog](https://superwise.ai/blog/) |
| [TensorBoard](https://www.tensorflow.org/tensorboard) | Visualization toolkit for ML training | 🟢 | [GitHub](https://github.com/tensorflow/tensorboard) · [Blog](https://blog.tensorflow.org/) |
| [Weights & Biases](https://forge.coreweave.com/wandb) | Experiment tracking and model management, part of CoreWeave | 🔵 | [GitHub](https://github.com/wandb/wandb) · [Blog](https://forge.coreweave.com/forge-reports) |

### GPU and AI Infrastructure

Watch the hardware behind models.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [all-smi](https://github.com/lablup/all-smi) | Command-line monitoring for GPUs and NPUs across vendors | 🟢 |  |
| [AMD Device Metrics Exporter](https://github.com/ROCm/device-metrics-exporter) | Prometheus exporter for AMD GPUs | 🟢 | [Blog](https://rocm.blogs.amd.com/) |
| [DCGM Exporter](https://github.com/NVIDIA/dcgm-exporter) | Prometheus exporter for NVIDIA GPU metrics | 🟢 | [Blog](https://developer.nvidia.com/blog/) |
| [GPUd](https://github.com/leptonai/gpud) | GPU health monitoring daemon | 🟢 |  |
| [gpustat](https://github.com/wookayin/gpustat) | Compact command-line view of NVIDIA GPUs | 🟢 |  |
| [NVIDIA GPU Exporter](https://github.com/utkuozdemir/nvidia_gpu_exporter) | Prometheus exporter for GPU metrics via nvidia-smi | 🟢 |  |
| [nvitop](https://nvitop.readthedocs.io) | Interactive NVIDIA GPU process viewer | 🟢 | [GitHub](https://github.com/XuehaiPan/nvitop) |
| [nvtop](https://github.com/Syllo/nvtop) | Terminal GPU monitor for many vendors | 🟢 |  |
| [Zymtrace](https://zymtrace.com) | Continuous profiling for GPU and CPU workloads | 🔵 | [Blog](https://zymtrace.com/blog/) |

### AI SRE Agents

Investigate incidents and suggest fixes.

| Tool | Description | Type | Links |
|---|---|:---:|---|
| [AWS Ops Agent](https://aws.amazon.com/ops-agent/) | Investigates incidents across AWS and connected tools, formerly DevOps Agent | 🔵 | [Blog](https://aws.amazon.com/blogs/mt/) |
| [Azure SRE Agent](https://azure.microsoft.com/en-us/products/sre-agent) | Automated diagnosis and mitigation for Azure | 🔵 | [Blog](https://techcommunity.microsoft.com/category/azure/blog/appsonazureblog) |
| [Bacca.ai](https://www.bacca.ai) | AI SRE for incident investigation | 🔵 | [Blog](https://www.bacca.ai/blog) |
| [Causely](https://www.causely.ai) | Causal reasoning for root cause analysis | 🔵 | [Blog](https://www.causely.ai/blog) |
| [Ciroos](https://ciroos.ai) | AI SRE teammate for investigations | 🔵 | [Blog](https://ciroos.ai/category/blog/) |
| [Cleric](https://cleric.ai) | AI SRE that investigates alerts and verifies changes | 🔵 | [Blog](https://cleric.ai/blog) |
| [Datadog Bits AI SRE](https://www.datadoghq.com/product/ai/bits-ai-sre/) | Autonomous alert investigation inside Datadog | 🔵 | [Blog](https://www.datadoghq.com/blog/ai/) |
| [HolmesGPT](https://holmesgpt.dev) | CNCF agent for investigating cloud native incidents | 🟢 | [GitHub](https://github.com/HolmesGPT/holmesgpt) · [Blog](https://home.robusta.dev/blog) |
| [K8sGPT](https://k8sgpt.ai) | Explains Kubernetes problems in plain language | 🟢 | [GitHub](https://github.com/k8sgpt-ai/k8sgpt) |
| [kagent](https://kagent.dev) | Framework for running AI agents in Kubernetes | 🟢 | [GitHub](https://github.com/kagent-dev/kagent) · [Blog](https://kagent.dev/blog) |
| [NeuBird](https://neubird.ai) | AI SRE for enterprise operations | 🔵 | [Blog](https://neubird.ai/blog/) |
| [OpenSRE](https://github.com/Tracer-Cloud/opensre) | Open source toolkit for building AI SRE agents | 🟢 | [Blog](https://www.opensre.com/resources) |
| [Resolve AI](https://resolve.ai) | AI agents for on-call and incident response | 🔵 | [Blog](https://resolve.ai/blog) |
| [RunWhen](https://www.runwhen.com) | AI assistants for troubleshooting cloud environments | 🔵 | [Blog](https://www.runwhen.com/blog) |
| [Sherlocks.ai](https://www.sherlocks.ai) | AI SRE with per-investigation pricing | 🔵 | [Blog](https://www.sherlocks.ai/blog) |
| [Traversal](https://www.traversal.com) | AI SRE for large and complex enterprise systems | 🔵 | [Blog](https://www.traversal.com/blog) |

## Moved or Retired

Names you may still come across, and what happened to them.

| Tool | Status |
|---|---|
| Amazon DevOps Guru | Closed to new customers since October 2026, support ends September 30, 2027 |
| Aporia | Acquired by Coralogix |
| AppDynamics | Now Splunk AppDynamics |
| Baselime | Acquired by Cloudflare, now part of Cloudflare Observability |
| Blameless | Acquired by FireHydrant |
| Chronosphere | Acquired by Palo Alto Networks, now Cortex XCOR |
| Circonus | Acquired by Apica in February 2024 |
| Cronitor | Renamed Monitor.io |
| Embrace | Acquired by Palo Alto Networks, now Cortex XCOR |
| Galileo | Acquired by Cisco, now Splunk Agent Observability |
| Grafana Agent | End of life since November 2025, replaced by Alloy |
| Grafana OnCall OSS | Archived in March 2026, replaced by Grafana Cloud IRM |
| Grok Stream | Site now redirects to [Droma](https://www.droma.ai/) |
| Helicone | Maintenance mode since March 2026, taken over by Experiential Labs in December 2026 |
| Highlight.io | Now part of LaunchDarkly |
| Humanloop | Shut down in September 2025, team joined Anthropic |
| Humio | Now CrowdStrike Falcon LogScale |
| IBM Tivoli Monitoring | Withdrawn from sale in February 2025, existing customers still get fixes |
| IBM Tivoli Netcool/OMNIbus | Version 8.1 withdrawn from sale in April 2020, fixes still shipped in 2026 |
| Instabug | Renamed Luciq |
| Keywords AI | Renamed to Respan |
| Lightstep / ServiceNow Cloud Observability | End of life since March 2026 |
| LogDNA | Renamed Mezmo |
| LogRhythm | Merged with Exabeam |
| Lumigo | Acquired by Dash0, platform shuts down December 31, 2026 |
| Netflix Dispatch | Archived in September 2025 |
| OpenCensus | Merged into OpenTelemetry |
| OpenTracing | Merged into OpenTelemetry |
| Opsgenie | Support ends April 5, 2027, replaced by Jira Service Management |
| Promtail | End of life since March 2026, replaced by Alloy |
| Rookout | Acquired by Dynatrace |
| Scalyr | Acquired by SentinelOne in 2021, now SentinelOne DataSet |
| SigLens | Archived |
| SignalFx | Now Splunk Observability Cloud |
| Stackify Retrace | End of life on March 31, 2027 |
| StackState | Now SUSE Observability |
| StatusCast | Now Xurrent IMR |
| SYNQ | Now Coalesce Quality |
| TensorZero | Wound down and archived in June 2026 |
| Tracetest | Cloud and Enterprise discontinued, open source version inactive since June 2025 |
| TruEra | Joined Snowflake, TruLens remains open source |
| VictorOps | Now Splunk On-Call |
| WhyLabs | Company closed, platform open sourced as [whylogs and related projects](https://github.com/whylabs) |
| Zenduty | Now Xurrent IMR |

## Learn

Vendor and project blogs are linked in the tool tables above.

### News and Analysis

- [APMdigest](https://www.apmdigest.com) - News and expert views on APM, observability and AIOps
- [Cloud Native Now](https://cloudnativenow.com) - Kubernetes and cloud native news
- [CNCF Blog](https://www.cncf.io/blog/) - Updates from Prometheus, OpenTelemetry and other CNCF projects
- [DevOps.com](https://devops.com/) - DevOps practices, tools and methodologies
- [DZone Performance](https://dzone.com/performance) - Community articles on performance and monitoring
- [Futurum](https://futurumgroup.com) - Analyst coverage of enterprise technology
- [InfoQ Observability](https://www.infoq.com/observability/) - Observability news, articles and talks for software teams
- [InfoWorld](https://www.infoworld.com/news/) - IT news, reviews and analysis
- [ITOps Times](https://www.itopstimes.com/) - IT operations news
- [Observability Market Reports](https://mbojko.com/reports/) - Bi-weekly independent analysis of observability vendors
- [RedMonk](https://redmonk.com) - Developer-focused industry analysis
- [SiliconANGLE](https://siliconangle.com) - Enterprise tech news, funding and acquisitions
- [TechTarget IT Operations](https://www.techtarget.com/searchitoperations/resources/IT-Systems-Management-and-Monitoring) - Systems management and monitoring resources
- [The New Stack](https://thenewstack.io/) - Technology news and analysis for developers
- [The Register](https://www.theregister.com) - Independent enterprise IT news

### Newsletters

- [Code RED](https://www.dash0.com/newsletter) - Observability newsletter from Dash0
- [Last Week in AWS](https://www.lastweekinaws.com) - AWS news with commentary
- [Last Week in Kubernetes Development](https://lwkd.info) - Weekly summary of Kubernetes development
- [Latent Space](https://www.latent.space) - AI engineering newsletter and podcast
- [o11y news](https://o11y.news) - Curated observability links
- [Observability 360](https://observability-360.beehiiv.com) - Observability news, technology and practices
- [Observability Real Talk](https://newsletter.signoz.io) - Observability newsletter from SigNoz
- [SRE Weekly](https://sreweekly.com) - Scalability, availability and incident response
- [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com) - Software engineering at scale

### Independent Blogs

- [Brendan Gregg](https://www.brendangregg.com/blog/) - Systems performance, eBPF and flame graphs
- [Charity Majors](https://charity.wtf) - Observability and engineering leadership
- [eBPF Blog](https://ebpf.io/blog/) - eBPF community news and techniques
- [Jeremy Morrell](https://jeremymorrell.dev) - Practical tracing and wide events
- [Surfing Complexity](https://surfingcomplexity.blog) - Incidents and resilience, by Lorin Hochstein

### Podcasts

- [Google SRE Prodcast](https://sre.google/prodcast/) - Site reliability engineering at Google
- [Grafana's Big Tent](https://podcasts.apple.com/us/podcast/grafanas-big-tent/id1616725129) - Observability community conversations from Grafana Labs
- [O11ycast](https://www.heavybit.com/library/podcasts/o11ycast) - Observability practices and culture
- [OpenObservability Talks](https://podcasts.apple.com/us/podcast/openobservability-talks/id1521240652) - Open source observability
- [Reliability Enablers](https://podcasts.apple.com/us/podcast/reliability-enablers/id1683437925) - Practical SRE topics
- [Slight Reliability](https://podcasts.apple.com/us/podcast/slight-reliability/id1553867018) - SRE and observability for practitioners

### YouTube Channels

- **Community and education:** [Anton Putra](https://www.youtube.com/@AntonPutra) · [CNCF](https://www.youtube.com/@cncf) · [DevOps & AI Toolkit](https://www.youtube.com/@DevOpsToolkit) · [eBPF & Cilium Community](https://www.youtube.com/@eBPFCilium) · [InfoQ](https://www.youtube.com/@InfoQ) · [Is It Observable](https://www.youtube.com/@isitobservable) · [OpenTelemetry](https://www.youtube.com/@otel-official) · [Prometheus](https://www.youtube.com/@PrometheusIo) · [TechWorld with Nana](https://www.youtube.com/@TechWorldwithNana) · [The New Stack](https://www.youtube.com/@TheNewStack)
- **Vendors and projects:** [Better Stack](https://www.youtube.com/@betterstack) · [Checkmk](https://www.youtube.com/@checkmk-channel) · [Cisco ThousandEyes](https://www.youtube.com/@thousandeyes) · [ClickHouse](https://www.youtube.com/@clickhouseDB) · [Coralogix](https://www.youtube.com/@Coralogix) · [Cribl](https://www.youtube.com/@cribl) · [Dash0](https://www.youtube.com/@Dash0HQ) · [Datadog](https://www.youtube.com/@DatadogHQ) · [Dynatrace](https://www.youtube.com/@dynatrace) · [Elastic Community](https://www.youtube.com/@OfficialElasticCommunity) · [Grafana](https://www.youtube.com/@Grafana) · [Gremlin](https://www.youtube.com/@gremlin) · [Honeycomb](https://www.youtube.com/@honeycombio) · [Icinga](https://www.youtube.com/@Icinga) · [incident.io](https://www.youtube.com/@incident-io) · [Last9](https://www.youtube.com/@Last9) · [LogicMonitor](https://www.youtube.com/@LogicMonitor) · [Netdata](https://www.youtube.com/@netdata) · [New Relic](https://www.youtube.com/@NewRelicInc) · [Observe](https://www.youtube.com/@ObserveInc) · [OpenObserve](https://www.youtube.com/@openobserve) · [PagerDuty](https://www.youtube.com/@PagerDuty) · [Rootly](https://www.youtube.com/@RootlyHQ) · [Sentry](https://www.youtube.com/@sentry-monitoring) · [SigNoz](https://www.youtube.com/@SigNoz) · [Splunk](https://www.youtube.com/@Splunkofficial) · [Sumo Logic](https://www.youtube.com/@sumologic) · [VictoriaMetrics](https://www.youtube.com/@VictoriaMetrics) · [Zabbix](https://www.youtube.com/@zabbix)
- **AI observability:** [Arize AI](https://www.youtube.com/@arizeai) · [Braintrust](https://www.youtube.com/@braintrustdata) · [LangChain](https://www.youtube.com/@LangChain) · [Langfuse](https://www.youtube.com/@langfuse)

## Contributing

Suggestions and corrections are welcome. Please read the [contributing guide](CONTRIBUTING.md) first.
