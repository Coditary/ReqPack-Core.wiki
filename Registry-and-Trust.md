# Registry and Trust

[Prev: Planning-and-Proxies](Planning-and-Proxies) | [Up: Home](Home) | [Next: Plugins-and-LuaBridge](Plugins-and-LuaBridge)

## Registry components

| Piece | Role |
| --- | --- |
| `RegistryDatabase` | LMDB or file-backed records, Git refresh of remote registry |
| `registry_json_parser.cpp` | Parse registry entries |
| `Registry` | Load plugins, aliases, trust checks, implements `PluginMetadataProvider` |

## Discovery

- Configured `registry.pluginDirectory`.
- Workspace `plugins/` when running from repo root (CLI sets path in **reqpack** `main.cpp`).
- `scanDirectory` loads Lua bundles and metadata.

## Alias resolution

Order: registry alias map, planner `systemAliases`, lowercase normalization (`resolvePluginName`).

## Trust and thin layer

When `security.requireThinLayer = true`, registry records are checked against runtime plugin metadata:

- `role`, `capabilities`, `ecosystemScopes`, `writeScopes`, `networkScopes`, `privilegeLevel`
- `scriptSha256`, `bootstrapSha256`

`passesThinLayerTrust` and `runtimeMetadataMatchesTrustRecord` prevent registry metadata from drifting away from loaded plugin behavior.

**Exec-time write denial** requires both `requireThinLayer` and `execution.checkVirtualFileSystemWrite = true` (see ReqPack architecture wiki).

## Materialization

Git or archive sources copy plugin bundles into `pluginDirectory/<id>/` with `metadata.json`, `run.lua`, scripts before `LuaBridge` load.

## Plugin states

`PluginState`: `NOT_FOUND`, `REGISTERED`, `ACTIVE`, `FAILED`, `SHUTDOWN`.

## Registry package entries

`rewrite_registry_package_requests` maps registry-defined packages to concrete target systems and internal repository flags for native `rqp` installs.

[Prev: Planning-and-Proxies](Planning-and-Proxies) | [Up: Home](Home) | [Next: Plugins-and-LuaBridge](Plugins-and-LuaBridge)
