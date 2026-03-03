---
name: rez-build-test
description: Build, install, and test rez packages in an isolated temporary location instead of ~/packages. Use when developing or testing any rez-based package to avoid polluting the local package repository.
---

# Rez Build & Test (Isolated)

## Overview

This skill builds and installs a rez package to a temporary directory under `/tmp`, then runs `rez test` against that isolated install. This avoids polluting `~/packages` during development iterations.

## Workflow

### 1. Detect Package

Confirm a `package.py` (or `package.yaml`) exists in the current working directory:

```bash
ls package.py package.yaml 2>/dev/null
```

If neither exists, stop and inform the user this must be run from a rez package root.

Read `package.py` to extract:
- The package **name** (used for `rez test <name>`)
- Available **test targets** (the `tests` dict keys)

### 2. Create or Reuse Temp Directory

Use a stable temp path derived from the project directory so repeated runs reuse (and overwrite) the same location:

```bash
# Derive a stable temp install path from the project directory
PROJECT_DIR="$(pwd)"
HASH=$(echo "$PROJECT_DIR" | md5sum | cut -c1-8)
PKG_INSTALL_PATH="/tmp/rez-build-test-${HASH}"
mkdir -p "$PKG_INSTALL_PATH"
```

Report the path to the user so they can inspect installed packages if needed.

### 3. Build & Install

```bash
rez build -i --prefix "$PKG_INSTALL_PATH" --clean
```

- `--prefix` installs to the temp path instead of `~/packages`
- `--clean` ensures a fresh build
- `-i` triggers the install step

If the build fails, stop and show the error output. Do not proceed to testing.

### 4. Resolve Package Search Paths

The `--paths` flag on `rez test` **replaces** all default search paths. You must prepend the temp install path to the existing configured paths so that dependencies (pytest, etc.) are still found.

Get the default paths:

```bash
rez config packages_path
```

Then construct a colon-separated path string with the temp path first:

```bash
DEFAULT_PATHS=$(rez config packages_path | grep '^ *-' | sed 's/^ *- *//' | tr '\n' ':' | sed 's/:$//')
REZ_TEST_PATHS="${PKG_INSTALL_PATH}:${DEFAULT_PATHS}"
```

### 5. Run Tests

By default, run all non-explicit tests (those with `run_on: "default"` or no `run_on` set):

```bash
rez test <package_name> --paths "$REZ_TEST_PATHS" -v
```

If the user requests a specific test target (including explicit-only ones like `typecheck` or `docs_build`), pass it by name:

```bash
rez test <package_name> <test_target> --paths "$REZ_TEST_PATHS" -v
```

List available targets:

```bash
rez test <package_name> --paths "$REZ_TEST_PATHS" -l
```

**Note on `run_on`:** Rez test targets support a `run_on` field that controls when they run:
- `"default"` (the default if omitted) — runs with a bare `rez test <pkg>`
- `"explicit"` — only runs when named: `rez test <pkg> <target>`
- `"pre_install"` / `"pre_release"` — gate-keeping for install/release workflows

Packages should set slow or non-essential targets (docs, typecheck) to `"explicit"` so that a bare `rez test` only runs the fast, essential tests.

### 6. Report Results

After tests complete:
- Summarize pass/fail status for each test target
- On failure, show relevant error output
- Remind the user the install is at `$PKG_INSTALL_PATH` for inspection
- The temp directory persists until the next run (overwritten) or manual cleanup

### 7. Cleanup (Optional)

If the user asks to clean up:

```bash
rm -rf "$PKG_INSTALL_PATH"
```

## Quick Reference

| Action | Command |
|--------|---------|
| Build & install to temp | `rez build -i --prefix $PKG_INSTALL_PATH --clean` |
| Run default tests | `rez test <pkg> --paths "$REZ_TEST_PATHS" -v` |
| Run specific target | `rez test <pkg> <target> --paths "$REZ_TEST_PATHS" -v` |
| List test targets | `rez test <pkg> --paths "$REZ_TEST_PATHS" -l` |
| Clean up | `rm -rf $PKG_INSTALL_PATH` |

## Flags & Options

- If the user says **"clean"** or **"fresh"**, add `--clean` to the build (included by default).
- If the user names a specific test target (e.g., "run typecheck"), pass it as an argument to `rez test`.
- If no target is specified, run bare `rez test <pkg>` which executes all `run_on: "default"` targets.
- If the user says **"list tests"**, use `rez test <pkg> --paths ... -l` and stop.
- If the build or test fails, do **not** silently continue. Show the error and ask the user how to proceed.
