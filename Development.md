# Build, Test, and Quality

[Prev: Integration-with-ReqPack-CLI](Integration-with-ReqPack-CLI) | [Up: Home](Home)

## Standalone build

```bash
cd ReqPack-Core
cmake -S . -B build \
  -DREQPACK_CORE_BUILD_TESTS=ON \
  -DREQPACK_CLI_DIR=../reqpack \
  -DSOL2_INCLUDE_DIR_OVERRIDE=/path/to/sol2/include
cmake --build build
ctest --test-dir build --output-on-failure
```

Or `make build`, `make test-unit`, `make test-integration`, `make qa`.

## Makefile targets

| Target | Description |
| --- | --- |
| `make format-check` | clang-format dry run |
| `make format` | apply clang-format |
| `make lint` | clang-tidy |
| `make fuzz` | libFuzzer smoke (Clang) |
| `make test-coverage` | gcovr summary |
| `make qa` | format + lint + unit + fuzz |

## Coverage exclusions

See `tests/coverage_summary.py`: remote TCP glue, some subprocess helpers, full orchestrator E2E, platform host probes, parts of plugin dispatch backends.

## Fixtures

`tests/fixtures/` shared plugin and config trees for integration tests.

## Contributing workflow

1. Change Core under `src/main/`.
2. Add `tests/unit` or `tests/integration` with `core::` prefix.
3. Run `make qa` in ReqPack-Core.
4. Run **reqpack** system or CLI tests if behavior visible to users.

[Prev: Integration-with-ReqPack-CLI](Integration-with-ReqPack-CLI) | [Up: Home](Home)
