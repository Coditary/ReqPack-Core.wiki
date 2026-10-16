# Planning and Proxies

[Prev: Orchestrator-and-Execution-Flow](Orchestrator-and-Execution-Flow) | [Up: Home](Home) | [Next: Registry-and-Trust](Registry-and-Trust)

## Planner

`Planner` (`core/planning/planner.cpp`, `planner_core.cpp`, `planner_graph.cpp`, `planner_dependency_policy.cpp`) turns resolved requests into a directed graph of packages.

Responsibilities:

- Expand aliases and include plugin dependency packages when configured.
- Filter already-installed packages via plugin `getMissingPackages` where supported.
- Apply topological ordering when `execution.respectDependencyOrder` is set.
- Optional plugin auto-download from registry sources.

## Request resolution

`RequestResolutionService` (`request_resolution.cpp`) runs before planning when proxy expansion is enabled (`planner.enableProxyExpansion`, CLI `--no-proxy-expansion` disables).

Proxy plugins implement `resolveProxyRequest` on `IPlugin`.

| Rule | Limit |
| --- | --- |
| Max depth | 4 (`MAX_PROXY_RESOLUTION_DEPTH`) |
| Cycles | Rejected |
| Self target | Rejected |
| Both `packages` and `localPath` in resolution | Rejected |
| Unknown proxy target | Must appear in `proxy.<name>.targets` config |

CLI override: `-Dproxy.<name>.default=<target>`.

## Manifest planning

`ManifestLoader` reads `reqpack.lua` entries. CLI manifest mode groups packages per system before requests reach the orchestrator (parsing lives in **reqpack** `cli_parse_core.cpp`).

## Platform policy

`planner_platform_policy.cpp` encodes host-specific constraints for certain ecosystems (see tests under `tests/unit/core/planning/`).

[Prev: Orchestrator-and-Execution-Flow](Orchestrator-and-Execution-Flow) | [Up: Home](Home) | [Next: Registry-and-Trust](Registry-and-Trust)
