# Changelog

## v0.3.0 - 2027-01-01

### Added

- Apache-2.0 license, included in the release archives and named in the image labels.
- Offline `--validate` mode: check a spec without kubeconfig access, pods, or reports.
  Validation errors identify the file and YAML line, including destination indexes
  and fields inherited through YAML aliases or merges.
- `summary.md` alongside the existing JSON and JUnit evidence, with counts, cluster
  metadata, verdict explanations, probe stages, and run errors. Report text is
  escaped for Markdown tables and HTML.
- `--explain` prints verdict reasons and DNS/TCP/TLS stage details during a run,
  including why a successful TCP connection fails a blocked HTTPS expectation.
- Table-driven feature tests and fuzz tests for spec YAML, destinations, probe
  observations, and probe input JSON; `make fuzz` and `make vuln` local gates.
- Local release instructions with SHA256SUMS for Windows, Linux, and macOS.

### Changed

- A run fails with an error when admission changes the probe's node, DNS settings, host
  aliases, command, arguments, or environment. Before, this only applied to its labels,
  service account, host network, image, and number of containers.
- `make test` uses the race detector when CGO is enabled and works without it when
  CGO is disabled.
- Consolidated verification and tag-triggered release jobs into one workflow;
  publishing now depends on successful verification.
- Go 1.26.12 and `golang.org/x/net` 0.64.0, which fix the five known vulnerabilities
  `make vuln` reported.

### Fixed

- A spec with a list or mapping as a key next to a merge key (`<<`) crashed the program.
  It now fails with the file and line, like every other invalid spec.
- An interrupted check is always an error. A name that had already resolved could count
  as reachable before.

Existing spec syntax, normal run console output, JSON/JUnit schemas, and exit codes
are unchanged. No runtime dependencies were added.
