# Export: Audit, SBOM, Snapshot

[Prev: Remote-Runtime](Remote-Runtime) | [Up: Home](Home) | [Next: Security-Integration](Security-Integration)

## Audit exporter

Files: `core/export/audit_exporter*.cpp`

Input: planned graph plus `ValidationFinding` vector from `Validator::audit`.

Formats (from request flags / CLI):

- `table` (default stdout)
- `json`
- `cyclonedx-vex-json`
- `sarif`

Exit code policy for `rqp audit` is applied in orchestrator: failures return `1` only when exporting to stdout without `--output`.

## SBOM exporter

Files: `core/export/sbom_exporter*.cpp`

Formats: `table`, `json`, `cyclonedx-json`.

Config: `sbom.*` keys and CLI `--sbom-*` overrides. `skipMissingPackages` behavior is honored; `prettyPrint` config is accepted but not read by exporter yet (see ReqPack README).

## Snapshot exporter

Files: `core/export/snapshot_exporter*.cpp`

Writes `reqpack.lua` from history. No plugin execution.

## Shared behavior

- `--wide`, `--no-wrap`, `--force` travel in `Request.flags`.
- Exporters use registry and executor resolution helpers to fill package versions where possible.

Vulnerability semantics come from **reqpack-security-core**; formatting and file layout are Core responsibility.

[Prev: Remote-Runtime](Remote-Runtime) | [Up: Home](Home) | [Next: Security-Integration](Security-Integration)
