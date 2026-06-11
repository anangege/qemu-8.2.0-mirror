# AGENTS.md - QEMU Repository Guide

## Project Overview

QEMU 8.2.0 (openEuler fork). Generic machine & userspace emulator/virtualizer.

**Remotes**:
- `origin`: https://atomgit.com/openeuler/qemu.git
- `github`: git@github.com:anangege/qemu-8.2.0-mirror.git (mirror)

## Build System

Meson + Ninja. Build artifacts must be outside source tree.

```bash
mkdir build && cd build
../configure                # Basic config
../configure --target-list=x86_64-softmmu,aarch64-softmmu  # Specific targets
make                        # Build (uses ninja under hood)
make V=1                    # Verbose build
```

**Clean targets**:
- `make clean` - Remove generated files, keep config
- `make distclean` - Remove all generated files

## Testing

```bash
make check                  # All tests (block, qapi-schema, unit, qtest, decodetree)
make check-unit             # Unit tests only
make check-qtest            # Qtest tests
make check-qtest-TARGET     # Qtest for specific target (e.g., check-qtest-x86_64)
make check-tcg              # TCG tests (requires configured targets)
make check-avocado          # Integration tests
make bench                  # Benchmarks
```

**Test speed**: `SPEED=quick` (default), `SPEED=slow`, `SPEED=thorough`

## Coding Style

- **Indent**: 4 spaces (never tabs, except Makefiles)
- **Line width**: 80 chars (warn at 100)
- **Naming**: `lower_case_with_underscores` for variables, `CamelCase` for types
- **Type suffix**: scalar types end with `_t` (e.g., `uint64_t`)

**Validation**:
```bash
scripts/checkpatch.pl <patch-file>    # Check patch style
scripts/checkpatch.pl --file <file>   # Check file style
```

## Patch Submission

**Mailing list**: qemu-devel@nongnu.org

**Required**: `Signed-off-by: Name <email>` line in every commit

**Process**:
```bash
git format-patch -o outgoing/ origin/master..HEAD
git send-email outgoing/*.patch
```

**Find maintainers**:
```bash
scripts/get_maintainer.pl <patch-file>
```

**Recommended**: Use `git-publish` tool for series management
- https://github.com/stefanha/git-publish

## Key Directory Structure

| Directory | Purpose |
|-----------|---------|
| `target/` | CPU emulators (aarch64, i386, riscv, etc.) |
| `hw/` | Hardware device models (arm, block, char, display, etc.) |
| `accel/` | Accelerators (tcg, kvm, hvf, xen) |
| `block/` | Block device subsystem |
| `softmmu/` | System emulation core |
| `linux-user/` | Linux userspace emulation |
| `bsd-user/` | BSD userspace emulation |
| `qapi/` | QAPI schema and generated code |
| `migration/` | Live migration |
| `python/` | Python utilities (qemu.qmp, etc.) |
| `tests/` | Test suites (tcg, qtest, avocado, qemu-iotests) |
| `docs/` | Documentation (devel/ for developer guides) |
| `roms/` | Firmware binaries (seabios, edk2, u-boot, etc.) |
| `scripts/` | Build/dev scripts |

## Common Patterns

**CPU pointers**:
- `CPUState *cs` - Architecture-independent CPU state
- `CPUArchState *env` - Architecture-specific CPU state

**Device pointers**:
- `DeviceState *dev` - Common device state

**Wrapped functions**: `qemu_` prefix (e.g., `qemu_strtol`, `qemu_mutex_lock`)

## Useful Scripts

```bash
scripts/analyse-locks-simpletrace.py   # Lock analysis
scripts/clean-header-guards.pl         # Fix header guards
scripts/fix-multiline-comments.sh      # Fix comment style
scripts/decodetree.py                  # Instruction decode generator
scripts/device-crash-test              # Device crash testing
```

## Documentation

- **Online**: https://www.qemu.org/docs/master/
- **Devel docs**: `docs/devel/` (build-system.rst, style.rst, maintainers.rst)
- **Style guide**: https://www.qemu.org/docs/master/devel/style.html

## MAINTAINERS File

Tracks subsystem ownership. Entries:
- `M:` Maintainer (must CC)
- `R:` Reviewer (should CC)
- `S:` Status (Supported, Maintained, Odd Fixes, Orphan, Obsolete)
- `F:` Files/directories

Use `scripts/get_maintainer.pl` to find relevant maintainers for patches.

## Submodules

Firmware repos in `roms/`: seabios, edk2, u-boot, opensbi, SLOF, ipxe, etc.

Initialize: `git submodule update --init --recursive`

## Editor Config

`.editorconfig` present. Key settings:
- C/H files: 4-space indent
- Makefiles: tab indent
- Shell: 4-space indent
- LF line endings, UTF-8, final newline

## Git Blame

Use `--ignore-revs-file .git-blame-ignore-revs` to skip formatting-only commits:
```bash
git blame --ignore-revs-file .git-blame-ignore-revs <file>
git config blame.ignoreRevsFile .git-blame-ignore-revs  # Permanent
```

## Platform Notes

**macOS (darwin)**:
- Hypervisor.framework (HVF) accelerator available for x86_64/aarch64
- Cocoa UI available
- Uses clang/clang++