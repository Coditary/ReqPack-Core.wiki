# Security Integration

[Prev: Export-Audit-SBOM-Snapshot](Export-Audit-SBOM-Snapshot) | [Up: Home](Home) | [Next: Integration-with-ReqPack-CLI](Integration-with-ReqPack-CLI)

ReqPack Core does not implement OSV matching itself. It links **reqpack-security-core** and adapts the host environment.

## Bridge

`core/security/security_bridge.cpp`:

- `security_settings_from(ReqPackConfig)` maps config and downloader settings into `SecuritySettings`
- `wire_reqpack_security_runtime()` registers log, diagnostic, stdout, flush callbacks into the security library

Called from **reqpack** `main.cpp` at startup.

## Validator ownership

`Orchestrator` constructs `Validator` with `Registry` as `PluginMetadataProvider`.

| Call site | Method |
| --- | --- |
| Mutating commands | `validate(graph)` |
| `audit` action | `audit(graph)` |

## Gateway in Core

`SecurityGatewayService` is used from:

- `rewrite_security_gateway_package_requests` (request prep)
- `Executer` dispatch for gateway systems

See [ReqPack Security Core: Security Gateway](https://github.com/Coditary/reqpack-security-core/wiki/Security-Gateway).

## Headers in Core

`include/core/security/*.h` mostly re-export `rqp/security/*.h` for stable include paths inside the monorepo.

## Tests

`tests/unit/core/security/security_bridge_tests.cpp` covers config mapping. All other security logic tests live in **reqpack-security-core**.

## Trust vs vulnerability scan

| Concern | Layer |
| --- | --- |
| CVE/OSV findings, sync backends | reqpack-security-core |
| Registry script hash, thin-layer metadata | Registry in Core |
| SARIF/CycloneDX audit files | Core exporters |

[Prev: Export-Audit-SBOM-Snapshot](Export-Audit-SBOM-Snapshot) | [Up: Home](Home) | [Next: Integration-with-ReqPack-CLI](Integration-with-ReqPack-CLI)
