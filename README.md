# TheRock CI Config

Centralized CI configuration for ROCm builds - GPU runner mappings, build runner weights, and test infrastructure settings.

- **[Testing changes](TESTING.md)** - How to test config changes before merging

## Overview

This repository provides dynamic CI configuration that can be updated independently of TheRock, rocm-libraries, and rocm-systems. Changes here propagate instantly to all consuming workflows without requiring PRs in each repository.

## Usage

Workflows fetch this config at runtime:

```yaml
- uses: actions/checkout@v4
  with:
    repository: ROCm/therock-ci-config
    path: ci-config
```

Then load with the API:

```python
import sys
sys.path.insert(0, "ci-config")

from ci_config_api import load_config

config = load_config()
runners = config.build_runners
labels = config.get_gpu_runner_labels()
```

## CLI

For consumers that are not already Python scripts, `ci_config_cli.py` resolves a
label without importing the API:

```bash
python ci-config/ci_config_cli.py build-runner --platform=linux --pool=small
# az-linux-scale-rocm-small-prod

python ci-config/ci_config_cli.py gpu-runner --family=gfx94x --platform=linux
# linux-gfx942-1gpu-ccs-csp-ossci-rocm
```

GitHub evaluates `runs-on` before allocating a runner, so a job cannot resolve
its own label. Run this in a prior job and pass the result forward. A skipped
checkout leaves the script itself missing, so that fallback belongs in the
workflow rather than in `--fallback`:

```yaml
jobs:
  resolve:
    runs-on: ubuntu-26.04
    outputs:
      runner: ${{ steps.pick.outputs.label || steps.fallback.outputs.label }}
    steps:
      - uses: actions/checkout@v4
        id: checkout
        with:
          repository: ROCm/therock-ci-config
          path: ci-config
        continue-on-error: true
      - id: pick
        if: steps.checkout.outcome == 'success'
        run: |
          python ci-config/ci_config_cli.py build-runner \
            --platform=linux --pool=small --output=github
      - id: fallback
        if: steps.checkout.outcome != 'success'
        run: echo "label=ubuntu-26.04" >> "$GITHUB_OUTPUT"

  build:
    needs: resolve
    runs-on: ${{ needs.resolve.outputs.runner }}
```

### Options

| Flag | Description |
|------|-------------|
| `--platform` | `linux` or `windows` |
| `--pool` | `default`/`large`, `small`, `medium`, `native_package`, `bump`, `sanitizer`. Falls back to `default` if the platform lacks the pool |
| `--variant` | Build variant; anything containing `san` uses the sanitizer pool |
| `--trigger` | Repeatable; `submodule_bump` uses the bump pool |
| `--output` | `plain` (stdout), `github` (appends to `$GITHUB_OUTPUT`), `json` |
| `--name` | Output key for `github`/`json` (default `label`) |
| `--seed` | Reproducible weighted pick; otherwise random per invocation |
| `--fallback` | Label to emit when the config file is **absent**. A **malformed** config still fails |

Pool precedence matches TheRock's `select_build_runner` so the two cannot drift:

1. `san` variants take the sanitizer pool — but only from the large tier.
   `small`, `medium`, and `native_package` keep their own pools, since they do
   not need the memory headroom that justifies the scarce sanitizer capacity.
2. `submodule_bump` takes the bump pool, isolating bumps from the weighted split.
3. `native_package` takes `medium` for sanitizer builds (artifact extraction
   causes disk pressure) and `small` otherwise.

Exit codes: `0` resolved (or fallback used), `1` malformed config or unknown
platform/family/pool.

A deliberately disabled GPU family (`"test-runs-on": ""` in the config) resolves
to an empty label with exit `0`. Treat empty as "no runner, skip this job" —
only an unknown key is an error.

## API Reference

```python
from ci_config_api import load_config, Config, ConfigError

config: Config = load_config()
runners = config.build_runners
labels = config.get_gpu_runner_labels()
```

### Convenience Functions

For backwards compatibility with existing code patterns:

```python
from ci_config_api import (
    config_exists,
    load_runner_config,
    get_build_runners,
    get_gpu_runner_labels,
    log_config_version,
)

if config_exists(Path("ci-config")):
    config = load_runner_config(Path("ci-config"))
    log_config_version(config, Path("ci-config"))
    runners = get_build_runners(config)
```

## Configuration Files

### `runner-config-v2.json`

Contains GPU runner labels and build runner configurations:

- **`version`**: Schema version for API compatibility
- **`build_runners`**: Build runner labels with weighted distribution (Azure/AWS)
- **`gpu_runner_labels`**: Runner configuration organized by GPU family name

### Schema

**`build_runners`**:

| Field | Description |
|-------|-------------|
| `linux.default` | Weighted runner list for standard Linux builds |
| `linux.bump` | Weighted runner list for submodule bump PRs (used for PRs updating git submodules, typically created by automation) |
| `linux.sanitizer` | Weighted runner list for sanitizer builds (asan, tsan) |
| `windows.default` | Weighted runner list for Windows builds |

**`gpu_runner_labels`**:

| Field | Description |
|-------|-------------|
| `test-runs-on` | GitHub runner label for tests |
| `test-runs-on-labels` | Weighted runner list for load balancing |
| `test-runs-on-sandbox` | Sandbox runner label |
| `test-runs-on-multi-gpu` | Runner label for multi-GPU tests |
| `test-runs-on-wsl` | `linux` only: WSL-hosted GPU runner label. TheRock runs WSL-capable Linux tests there as non-blocking `<job> (WSL)` jobs with the `ci:run-wsl` label |
| `benchmark-runs-on` | Runner label for benchmarks |

## Testing

Run tests locally:

```bash
python -m pytest ci_config_api_test.py -v
```

## Making Changes

1. Create a PR with your runner config changes
2. Once merged, all consuming workflows pick up changes on next run
3. To rollback, revert the commit or pin workflows to a specific SHA

## Traceability

Every workflow run logs the config commit SHA at checkout time. To reproduce a CI run's configuration:

```bash
git checkout <sha-from-workflow-log>
cat runner-config-v2.json
```
