# ReqPack Core Wiki

[Next: Overview](Overview)

C++ library behind the `rqp` CLI: configuration, registry, planning, execution, plugins, persistent state, remote serving, and export pipelines. The **reqpack** repository adds CLI parsing, terminal display, and `main.cpp`.

## What this wiki covers

- Internal modules under `src/main/cpp/core/` and `src/main/cpp/plugins/`.
- How `Orchestrator` routes commands to planner, validator, and executor.
- Registry trust, LuaBridge, native `rqp` plugin, transactions, and history.
- How Core links **reqpack-security-core** through the security bridge.

## What lives elsewhere

| Topic | Location |
| --- | --- |
| CLI commands, flags, user workflows | [ReqPack wiki](https://github.com/Coditary/ReqPack/wiki) |
| OSV sync, validator policy, finding kinds | [ReqPack Security Core wiki](https://github.com/Coditary/reqpack-security-core/wiki) |
| Terminal rendering, `IDisplay`, diagnostics text | **reqpack** `src/main/cpp/output/` (compiled with Core tests via `REQPACK_CLI_DIR`) |

## Recommended reading order

1. [Overview](Overview)
2. [Architecture](Architecture)
3. [Orchestrator and Execution Flow](Orchestrator-and-Execution-Flow)
4. [Registry and Trust](Registry-and-Trust)
5. [Plugins and LuaBridge](Plugins-and-LuaBridge)
6. [Integration with ReqPack CLI](Integration-with-ReqPack-CLI)

Maintainer notes in German: [Source-DE](Source-DE).

[Next: Overview](Overview)
