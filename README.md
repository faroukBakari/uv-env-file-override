# uv-env-file-override

Patched [uv](https://github.com/astral-sh/uv) binary that adds `--env-file-override` support.

## Problem

`uv run --env-file` uses `dotenvy::from_path()` which skips env vars already set in the process environment. When a parent process loads env vars at startup, mid-session changes to `.env` files are invisible. See [astral-sh/uv#9465](https://github.com/astral-sh/uv/issues/9465).

## Solution

A single Rust patch adding `--env-file-override` flag (and `UV_ENV_FILE_OVERRIDE` env var) that reverses precedence — `.env` file values override process env.

## Install (Linux x86_64)

```bash
curl -fsSL https://github.com/faroukBakari/uv-env-file-override/releases/download/v0.11.16-override/uv-linux-x86_64 -o ~/.local/bin/uv
chmod +x ~/.local/bin/uv
uv run --help | grep -q env-file-override && echo "OK" || echo "FAIL"
```

## Usage

```bash
# .env values override process env vars
uv run --env-file .env --env-file-override my_script.py

# Or via env var
UV_ENV_FILE_OVERRIDE=true uv run --env-file .env my_script.py
```

## Building from source

Requires Rust toolchain.

```bash
git clone https://github.com/astral-sh/uv.git && cd uv
git checkout 0.11.16
git apply /path/to/0001-add-env-file-override.patch
cargo build --release
# Binary at target/release/uv
```

## Patch

The patch file (`0001-add-env-file-override.patch`) is included in this repo. It applies cleanly to uv 0.11.16.
