# Overview

[Prev: Home](Home) | [Up: Home](Home) | [Next: Architecture](Architecture)

ReqPack Core is the orchestration library extracted from ReqPack. CMake target: `reqpack_core` (linked by the `rqp` binary).

## Major domains

| Domain | Path (implementation) | Role |
| --- | --- | --- |
| Config | `core/config/` | `ReqPackConfig`, Lua load, CLI overrides |
| Registry | `core/registry/` | Plugin DB, aliases, trust, materialization |
| Planning | `core/planning/` | Graph build, proxies, dependency policy |
| Execution | `core/execution/` | `Orchestrator`, `Executer`, task graph |
| Plugins | `plugins/` | `IPlugin`, LuaBridge, native `rqp` |
| State | `core/state/` | Transaction LMDB, `rqp` install state |
| History | `core/history/` | Installed tracking, snapshot input |
| Security glue | `core/security/` | Bridge to reqpack-security-core |
| Export | `core/export/` | Audit, SBOM, snapshot writers |
| Remote | `core/remote/` | TCP serve, client, profiles |
| Host / manifest / archive | `core/host/`, `manifest/`, `archive/` | Host probe, `reqpack.lua`, extracts |
| Download | `core/download/` | HTTP fetches for registry and targets |

## Dependency stack

```text
reqpack (CLI + output)
    -> ReqPack-Core
        -> reqpack-security-core
        -> LMDB, curl, Boost, sol2, Lua, ...
```

## Test layout

| Suite | Path | CTest prefix |
| --- | --- | --- |
| Unit | `tests/unit/` | `core::unit::` |
| Integration | `tests/integration/` | `core::integration::` |

CLI-only tests remain in the **reqpack** repo (`cli::unit::`, system tests).

## API surface

Hosts typically construct `Orchestrator` with parsed `Request` vectors. Lower-level use: `Registry`, `Planner`, `Executer`, `Validator` directly. Plugin authors implement Lua or native `IPlugin` subclasses.

[Prev: Home](Home) | [Up: Home](Home) | [Next: Architecture](Architecture)
