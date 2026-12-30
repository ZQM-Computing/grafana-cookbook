# Grafana Cookbook — design datasource, dashboard, and alerting patterns

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Purpose and scope

A **Grafana cookbook** for dashboards, datasources, and alerts for geospatial stacks. Patterns are drawn from the ZQM fleet's Grafana 13.2.4 installs on Node-1 and Node-3 (as of Oct 2026; verify against the current fleet), including the v13 datasource-API quirk: the UID proxy path works, the numeric-id path 404s. Change the default admin credentials before exposing anything — that is a standing fleet follow-up, not a pattern. It is intended for Platform engineers who visualize fleet and service health. Validate each pattern against your own data, software versions, and operating environment before adopting it.

## Status

**Status:** Active, public — four design-stage patterns; none has been runtime-validated. This repository has no GitHub Actions workflow; its local layout test checks documented paths and repository files only, not Grafana API behavior.

**What this repository is:** Grafana patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Who this is for

Platform engineers who visualize fleet and service health.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Grafana 13.2.4
- Prometheus as a datasource (see prometheus-cookbook)
- Bash or PowerShell for the API passes

## Quickstart

<badge color="warning">No safe runtime-validated quickstart</badge>

All four patterns are design-only and the repository has no GitHub Actions workflow. Pattern 01's API script is explicitly unsafe for real credentials as currently written: it stores session cookies and API responses in fixed `/tmp` files, does not clean them up, does not enforce HTTPS, and does not reliably fail on HTTP errors. Do not run it with fleet credentials or against a shared instance. Review [pattern 01](examples/01-datasource-api/README.md) and the existing execution-safety gate; use only a disposable local Grafana instance with throwaway credentials if conducting a separately controlled manual review. No safe quickstart is certified.

## Examples / Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-datasource-api](examples/01-datasource-api/README.md) | Written (design-only) | Provisioning a Prometheus datasource via the API (UID path) |
| 02 | [02-dashboard](examples/02-dashboard/README.md) | Written (design-only) | Building a dashboard from panels and variables |
| 03 | [03-alerts](examples/03-alerts/README.md) | Written (design-only) | Alert rules and notification channels |
| 04 | [04-prometheus-pairing](examples/04-prometheus-pairing/README.md) | Written (design-only) | Pairing with Prometheus scrape jobs for a full stack view |

## Repository layout

```text
grafana-cookbook/
├── examples/01-datasource-api/      # API provisioning, UID path
├── examples/02-dashboard/           # panels + variables
├── examples/03-alerts/              # rules + contact points
├── examples/04-prometheus-pairing/  # scrape jobs + health checks
├── README.md
└── LICENSE
```

## Roadmap

- First pattern pass: complete (all 4 patterns, design-only).
- Next: gate-3 runtime validation against the fleet's Grafana installs.

## Execution safety gate

Pattern 01 is illustrative and is not safe to run with real credentials as currently written: it stores the session cookie and login/API responses in fixed `/tmp` files, does not clean them up, does not enforce HTTPS, and does not fail reliably on HTTP error responses. Keep it limited to a disposable local development instance with throwaway credentials. Before broader use, harden it with a private temporary directory and cleanup trap, strict HTTP-status handling, and verified TLS configuration. The other patterns are also design-only and require target-version validation.

## Validation

The repository has no GitHub Actions workflow. The local layout test checks README/LICENSE presence, full MIT license text, and documented example paths only. It does not call the Grafana API, create a datasource, validate the UID proxy route, execute Prometheus queries, or test dashboards/alerts. Pattern 01 remains design-only and carries an explicit unsafe-execution warning. The historical fleet UID-path observation is not a repository-level runtime test.

## Coordinate reference systems and spatial semantics

The documented patterns concern dashboards, datasource configuration, and service metrics; no spatial data model or CRS is established. If a future dashboard displays geospatial layers or coordinates, document source CRS, coordinate order, units, and map projection separately from Grafana's datasource configuration. A successful metrics query does not validate spatial data semantics.

## Data provenance and licensing

The datasource example queries the Prometheus `up` metric and does not bundle geographic datasets. Future dashboards should identify the metric source, scrape interval, labels, retention window, and any sensitive host/service identifiers. Repository code is MIT-licensed; Grafana, Prometheus, plugins, and any external data retain their own terms.

## Performance and operational limits

No dashboard rendering, datasource query, alert-evaluation, or concurrent-user benchmark is established. The repository's patterns are design-only; historical fleet installation facts do not demonstrate current API behavior or performance. Validate query cardinality, retention, scrape load, dashboard refresh rates, and alert noise using representative service metrics before deployment.

## Security

**Existing execution-safety warning remains in force:** pattern 01 writes session cookies and login/API responses to fixed `/tmp` paths, lacks cleanup, does not enforce HTTPS, and does not reliably fail on HTTP errors. Do not use real or fleet credentials. Any future hardened implementation should use a private temporary directory with cleanup, strict HTTP-status handling, verified TLS, least-privilege service accounts, and secret-manager injection. Keep Grafana behind trusted network boundaries and change default admin credentials before exposure, as the existing README requires. Review dashboard labels and annotations for sensitive host/service data.

## Relationships

- **Metrics source:** [Prometheus cookbook](https://github.com/ZQM-Computing/prometheus-cookbook) documents scrape jobs, PromQL, and alert rules; the datasource pairing remains unvalidated here.
- **Message/automation systems:** [Mosquitto cookbook](https://github.com/ZQM-Computing/mosquitto-cookbook) and [Node-RED cookbook](https://github.com/ZQM-Computing/nodered-cookbook) cover adjacent event/flow patterns, not runtime dependencies.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

#

### More from this series

- [prometheus-cookbook](https://github.com/ZQM-Computing/prometheus-cookbook) — Metrics, scrape jobs, PromQL, and alert rules
- [mosquitto-cookbook](https://github.com/ZQM-Computing/mosquitto-cookbook) — MQTT broker setup, listeners, and pub/sub patterns
- [geoserver-cookbook](https://github.com/ZQM-Computing/geoserver-cookbook) — Publishing, styling, federation, and securing OGC services

## Maintenance

Maintained independently by ZQM Computing. The documented fleet snapshot records Grafana 13.2.4 and Prometheus 3.15.1; recheck installed versions and the UID proxy route before changing examples. There is no Actions workflow. Preserve the default-credential and pattern-01 execution-safety warnings until the script is hardened and validated.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). Grafana, Prometheus, plugins, and datasets retain their own terms.
