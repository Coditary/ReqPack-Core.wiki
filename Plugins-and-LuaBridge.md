# Plugins and LuaBridge

[Prev: Registry-and-Trust](Registry-and-Trust) | [Up: Home](Home) | [Next: State-History-and-Transactions](State-History-and-Transactions)

## IPlugin contract

Defined in `plugins/iplugin.h`. `REQPACK_API_VERSION` is **5**.

Plugins implement action methods (`install`, `remove`, `update`, `search`, `list`, `info`, `outdated`, `ensure`, `pack`, etc.) and optional `resolveProxyRequest`, `getMissingPackages`, `getRequirements`.

## PluginCallContext

Passed into each call:

- Plugin paths, request flags, proxy config
- `repositories` slice from `config.repositories`
- `HostInfoSnapshot` from `HostInfoService`
- `currentItemId` for display correlation
- `IPluginRuntimeHost` for exec, logs, progress, events

## LuaBridge

`lua_bridge.cpp` and related files load `run.lua`, map Lua tables to C++ types (`lua_bridge_value_mapper.cpp`), and enforce execution policy (`lua_bridge_execution_policy.cpp`).

Host runtime (`lua_bridge_host_runtime*.cpp`) wires:

- `context.exec`, downloads, temp dirs
- Progress and semantic events (`installed`, `success`, …)
- Exec rules DSL (`exec_rules.cpp`) for PTY and regex-driven installers

## FFI

Lua environments expose `ffi` (LuaJIT or vendored cffi-lua). See ReqPack user docs for manifest and plugin scripts.

## Native rqp plugin

`rqp_plugin*.cpp` implements ReqPack-native packages:

- Install state under `rqp.statePath`
- `manifest.json`, `source.json`, copied scripts for deterministic remove
- Repository helpers in `rqp_plugin_repository.cpp`

## Hermetic testing

`core/plugins/plugin_test_runner*.cpp` runs Lua case files with fake exec. CLI command `test-plugin` is dispatched from **reqpack** `main_dispatch.cpp` but implementation lives here.

[Prev: Registry-and-Trust](Registry-and-Trust) | [Up: Home](Home) | [Next: State-History-and-Transactions](State-History-and-Transactions)
