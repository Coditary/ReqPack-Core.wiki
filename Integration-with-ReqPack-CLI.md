# Integration with ReqPack CLI

[Prev: Security-Integration](Security-Integration) | [Up: Home](Home) | [Next: Development](Development)

## Repository roles

| Repo | Responsibility |
| --- | --- |
| **reqpack** | `main.cpp`, CLI parse, `IDisplay`, help text, self-update, stdin serve loops |
| **ReqPack-Core** | Everything after `Request` objects exist |
| **reqpack-security-core** | Vulnerability engine |

Workspace layout:

```text
ReqPack/
  reqpack/
  ReqPack-Core/
  reqpack-security-core/
```

## CMake resolution

**reqpack** `CMakeLists.txt`:

- Local sibling `../ReqPack-Core`
- Local sibling `../reqpack-security-core`
- Or FetchContent from GitHub

**ReqPack-Core** standalone build requires `-DREQPACK_CLI_DIR=../reqpack` for output headers used in tests.

## Dispatch boundary

`reqpack/src/main/cpp/main_dispatch.cpp`:

- Parses serve/remote/test-plugin/version/host before `Orchestrator`
- Applies `apply_request_security_policy` for audit
- `Orchestrator orchestrator(requests, config); return orchestrator.run();`

## Display and JSON

Core calls `Logger` and `emit_run_result_json`. **reqpack** attaches `IDisplay` unless `--json`.

## Where to change behavior

| Goal | Repo |
| --- | --- |
| New CLI flag | reqpack `cli/`, `configuration_cli_overrides` in Core |
| Planning rule | Core `planning/` |
| Plugin API | Core `plugins/`, `iplugin.h` |
| Audit file format | Core `export/` |
| Terminal table layout | reqpack `output/` |

[Prev: Security-Integration](Security-Integration) | [Up: Home](Home) | [Next: Development](Development)
