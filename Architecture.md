# Architecture

[Prev: Overview](Overview) | [Up: Home](Home) | [Next: Orchestrator-and-Execution-Flow](Orchestrator-and-Execution-Flow)

## Layered runtime

```mermaid
flowchart TB
    subgraph core [ReqPack-Core]
        CFG[Configuration]
        REG[Registry + RegistryDatabase]
        PLAN[Planner + RequestResolution]
        ORC[Orchestrator]
        VAL[Validator via security bridge]
        EXE[Executer]
        EXP[Audit / SBOM / Snapshot exporters]
        REM[Remote serve / client]
    end

    subgraph plugins [Plugin runtime]
        LUA[LuaBridge]
        RQP[native rqp plugin]
    end

    subgraph sec [reqpack-security-core]
        VLIB[Validator implementation]
    end

    ORC --> REG
    ORC --> PLAN
    ORC --> VAL
    ORC --> EXE
    ORC --> EXP
    PLAN --> REG
    EXE --> LUA
    EXE --> RQP
    VAL --> VLIB
    REG --> LUA
```

## Header layout

```text
src/main/include/core/<domain>/*.h   Public and internal core APIs
src/main/include/plugins/*.h         Plugin interfaces and LuaBridge
src/main/cpp/core/<domain>/*.cpp     Implementations
src/main/cpp/plugins/*.cpp           Plugin runtime
```

## Graph and requests

- CLI (in **reqpack**) produces `std::vector<Request>`.
- `Planner::plan` returns Boost `Graph` of `Package` vertices.
- `Executer::execute` groups tasks by system and calls `IPlugin` methods.
- `PluginCallContext` carries flags, proxy config, repositories, host snapshot, display item id.

## Output coupling

Core emits structured events through `output/logger.h` and diagnostics (`output/diagnostic.h`). Those headers live in the **reqpack** tree but are compiled when building Core tests with `REQPACK_CLI_DIR=../reqpack`.

Display rendering (`IDisplay`) is not part of Core logic; Logger routes plugin events to the host display implementation.

## Built-in plugin

Native `rqp` (`plugins/rqp_plugin*.cpp`) is registered inside `Registry::registerBuiltInPlugins`. It does not come from the plugin scan directory.

[Prev: Overview](Overview) | [Up: Home](Home) | [Next: Orchestrator-and-Execution-Flow](Orchestrator-and-Execution-Flow)
