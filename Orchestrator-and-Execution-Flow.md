# Orchestrator and Execution Flow

[Prev: Architecture](Architecture) | [Up: Home](Home) | [Next: Planning-and-Proxies](Planning-and-Proxies)

Entry point: `Orchestrator::run()` in `core/execution/orchestrator.cpp`. Supporting logic is split across `orchestrator_*.cpp` files.

## Startup steps (all commands)

1. Optional main registry Git refresh before `update`.
2. `RegistryDatabase::ensureReady`.
3. Expand `update --all` style requests.
4. Discover plugins referenced by requests.
5. Rewrite security-gateway shaped installs (`orchestrator_request_prep.cpp`).
6. Rewrite registry package entries to target systems.
7. Fast paths: system-wide updates, plugin wrapper refresh, plugin install/remove-only flows.

## Preprocessing

`prepare_requests_for_run`:

- Download or extract local URLs and archives.
- Infer plugin system from file extension when needed.
- Track temp paths for cleanup after run.

## Routing table

| Action / condition | Handler |
| --- | --- |
| `LIST`, `SEARCH`, `OUTDATED`, `INFO` | `run_query_action` (executor queries, no full graph execute) |
| `SNAPSHOT` | `SnapshotExporter` (history based) |
| `PACK` | `run_pack_request` |
| `AUDIT` | Plan graph, `validator->audit`, `AuditExporter` |
| `SBOM` | Resolve packages, plan, `SbomExporter` |
| `INSTALL`, `REMOVE`, `UPDATE`, `ENSURE` | Plan, `validator->validate`, `executor->execute` |

## Mutating pipeline

```text
plan(requests) -> validate(graph) -> execute(graph)
```

- Empty graph after install/ensure with requested items: "already satisfied" session (JSON or display).
- Validation failure: diagnostics from `getLastFindings()`, exit `1`.
- Execute failure: executor sets run result; transaction DB may mark run `failed`.

## Executer highlights

Files: `executor_run.cpp`, `executor_task_graph.cpp`, `executor_dispatch.cpp`, `executor_transaction_state.cpp`.

- Builds task groups per system and action.
- Security gateway systems use `SecurityGatewayService::executeGatewayRequest` instead of normal plugin dispatch.
- Transaction DB: at most one active mutating run; recovery replays incomplete items (`executor_transaction_state.cpp`).
- History hooks record install/remove for snapshot when enabled.

## Plugin-only update paths

`shouldRefreshPluginWrappers` and `runPluginWrapperRefresh` handle `rqp update <system>` without package names and `update --all` for Git-backed plugin wrappers, separate from package graph execution.

[Prev: Architecture](Architecture) | [Up: Home](Home) | [Next: Planning-and-Proxies](Planning-and-Proxies)
