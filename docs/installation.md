# Installation and runtime prerequisites

## Current scope and security warning

All four patterns are design-only and none is runtime-validated. The README describes Grafana 13.2.4. Pattern 01's API script currently writes session cookies and API responses to fixed `/tmp` files, does not reliably enforce HTTPS or fail on HTTP errors, and does not clean up. **Do not run that script with real credentials or against a shared/fleet Grafana instance.**

## Install a disposable Grafana instance

Use the official [Grafana installation documentation](https://grafana.com/docs/grafana/latest/setup-grafana/installation/) for the selected OS or container runtime. If testing compatibility with this cookbook, use Grafana 13.2.4 only after verifying the release and package/image provenance. Keep it bound to loopback/private isolated networking, use throwaway credentials, and change default admin credentials before any non-local access.

Verify the version and health using the exact release's documented method. Do not expose the service or configure a production datasource as part of cookbook installation.

## Optional Prometheus datasource

Prometheus is a separate service; see the Prometheus cookbook. Use a disposable local Prometheus endpoint and synthetic metrics only. No datasource API provisioning example is currently certified.

**Status: vendor installation path documented; no safe cookbook quickstart. Pattern 01 requires script safety remediation before execution.**
