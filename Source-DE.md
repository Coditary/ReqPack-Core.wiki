# Quellmaterial (Deutsch, Maintainer)

Nicht in der Sidebar. Vollständige englische Seiten sind unter [Home](Home) verlinkt.

## Workspace

| Ordner | Rolle |
| --- | --- |
| `ReqPack-Core/` | Diese Library |
| `reqpack/` | CLI, Output, main |
| `reqpack-security-core/` | OSV/Validator |
| `ReqPack-Core.wiki/` | Dieses Wiki |

## Orchestrator-Reihenfolge (kurz)

Registry refresh (update) → ensure DB → update-all expand → plugin discover → gateway rewrite → registry package rewrite → Sonderpfade (sys update, wrapper refresh, plugin install/remove) → local preprocess → query/snapshot/pack/audit/sbom → plan → validate → execute.

Quelle: `orchestrator.cpp` + `orchestrator_*.cpp`.

## Wichtige Module

- **Registry**: Trust, Aliase, Lua load, builtin `rqp`
- **Planner + request_resolution**: Graph, Proxy-Tiefe 4
- **Executer**: Task graph, Transactions, Gateway dispatch
- **Export**: audit/sbom/snapshot
- **Remote**: serve_remote*, remote_client
- **security_bridge**: nur Mapping + Log callbacks

## State

- Transactions: LMDB, Recovery in Executor
- History: Snapshot-Quelle
- rqp_state_store: natives rqp-Paket

## Tests

- `core::unit::`, `core::integration::` hier
- `cli::unit::` und Systemtests in reqpack
- Security-Logik in reqpack-security-core

## Wiki-Stil (englisch)

Keine Em-Dashes. Footer: `[Prev] | [Up: Home] | [Next]`.

## Seitenliste

Home, Overview, Architecture, Orchestrator-and-Execution-Flow, Planning-and-Proxies, Registry-and-Trust, Plugins-and-LuaBridge, State-History-and-Transactions, Remote-Runtime, Export-Audit-SBOM-Snapshot, Security-Integration, Integration-with-ReqPack-CLI, Development.

Bei Architekturänderungen zuerst `orchestrator.cpp` und betroffene Domain-Tests anpassen, dann Wiki-Seite.
