# GhostBSD Versioning Guide

## Overview

A GhostBSD version names the GhostBSD release, the train it comes from, and the FreeBSD release and patch level it is built on. The same string is used in `/etc/version`, in the version of the GhostBSD base packages, and in the ISO file names, so it must sort correctly in `pkg`.

## Version Format

The format is **`MAJOR.MINOR.PATCH.<train><FreeBSD major>.<FreeBSD minor>p<FreeBSD patch>`**.

Example: **`26.3.1.R15.1p6`**

| Part | Example | Meaning |
|------|---------|---------|
| `MAJOR` | `26` | GhostBSD major release |
| `MINOR` | `3` | GhostBSD minor release |
| `PATCH` | `1` | GhostBSD patch, shipped only as an update |
| Train letter | `R` | The train the build comes from (see below) |
| FreeBSD version | `15.1` | FreeBSD major and minor version the system is built on |
| FreeBSD patch level | `p6` | FreeBSD patch level (`p0`, `p1`, `p2`, ...), shipped only as an update |

A new major release starts at `MAJOR.0.0`, for example `27.0.0.R15.2p0`.

`PATCH` and the FreeBSD patch level are not releases. There is no new ISO for either: they reach users only through system updates.

### Train Letters

| Letter | Train | Status |
|--------|-------|--------|
| `R` | Release | In use today |
| `S` | Stable | Possible future train |
| `C` | Current | Possible future train |

### Pre-release Builds

Before a FreeBSD release is final, the patch level is replaced by the pre-release stage, as on `releng/15.2` today (`27.1.R15.2a1`). Update Station accepts `a`, `b`, `rc` and `p` in that position. See [How pkg Orders Versions](#how-pkg-orders-versions) before using `rc`.

### Use a Dot Before the Train Letter

Always put a dot, not a dash, between `PATCH` and the train letter. `pkg` treats everything up to the last `-` as the package name and compares only what follows it, so with a dash the GhostBSD numbers are ignored:

```shell
% pkg version -t 26.1-R15.1p8 26.3-R15.1p8
=
```

Older versions such as `26.1-R15.0p13` used a dash. Current versions use a dot.

---

## Moving From Two Numbers to Three

Versions released so far have only `MAJOR.MINOR`, for example `26.3.R15.1p6`. The latest work on `releng/15.1` is `26.3.R15.1p8`. Adding `PATCH` keeps the upgrade path working, because `pkg` sorts a missing `PATCH` below any number:

```
26.3.R15.1p8 < 26.3.0.R15.1p8 < 26.3.1.R15.1p8
```

So a system on `26.3.R15.1p8` sees `26.3.1.R15.1p8` as an upgrade.

### Tools That Read the Version

Check these when the format changes:

- **`ghostbsd-version`** (`bin/ghostbsd-version` in ghostbsd-src): prints `/etc/version` as is, so it needs no change.
- **`os-release`** (`libexec/rc/rc.d/os-release`): builds `VERSION_ID` from the leading digits and dots of the version.
- **Update Station** (`update_station/backend.py`, `parse_version()`): its pattern expects exactly two numbers before the train letter and only the `R` train. A version like `26.3.1.R15.1p6` does not match, so upgrade classification falls back to `none`. This must be updated before the first three-number release.

---

## How pkg Orders Versions

`pkg version -t A B` prints `<`, `=` or `>`. The rules below come from `libpkg/pkg_version.c` in [freebsd/pkg](https://github.com/freebsd/pkg/blob/main/libpkg/pkg_version.c).

- The version is split into components at each dot, and components are compared left to right. The first difference decides.
- Numbers compare as numbers, not as text, so `26.3.2` < `26.3.12` and `26.3.9` < `26.3.10`.
- A component that starts with a letter (like `R15`) has the number `-1`, so it sorts below any number. This is why `26.3.R15.1p6` < `26.3.0.R15.1p6`.
- A missing component counts as `0`.
- Letters compare case-insensitively, by the first letter only. With equal numbers, `C` < `R` < `S`.
- In `R15`, the train letter is compared before the FreeBSD major version, so the train decides before the FreeBSD version does: `27.0.0.C16.0p0` < `27.0.0.R15.1p6`.

### Examples

```shell
% pkg version -t 26.2.R15.1p6 26.3.1.R15.1p6
<
% pkg version -t 26.3.1.R15.1p6 26.3.1.R15.1p6
=
% pkg version -t 26.3.1.R15.1p6 26.3.R15.1p6
>
% pkg version -t 26.3.2.R15.1p6 26.3.12.R15.1p6
<
% pkg version -t 26.3.2.R15.1p6 26.12.12.R15.1p6
<
% pkg version -t 26.3.1.R15.1p8 26.3.1.R15.1p9
<
% pkg version -t 27.0.0.R15.1p6 27.0.0.R15.2p0
<
% pkg version -t 27.0.0.R15.1p6 27.0.0.S15.1p6
<
```

### Pre-release Suffixes

`a` (alpha) < `b` (beta) < `p` (patch), so `27.0.0.R15.2a1` < `27.0.0.R15.2b1` < `27.0.0.R15.2p0`.

```{warning}
`rc` does not sort between `b` and `p`. `pkg` splits `2rc1` into `2` and `rc1`, so `27.0.0.R15.2rc1` sorts below `27.0.0.R15.2a1` and `27.0.0.R15.2b1`. Writing it as `15.2.rc1` sorts below `a1` too. A system on a beta build would not see the release candidate as an upgrade.
```

---

## Checking the GhostBSD Version

```shell
# GhostBSD version (same as ghostbsd-version -v)
ghostbsd-version

# FreeBSD version, installed kernel version, GhostBSD-runtime package version
ghostbsd-version -f
ghostbsd-version -k
ghostbsd-version -o

# Read the file directly
cat /etc/version
```

---

## Where the Version Lives

1. **`sys/conf/package-version`** in ghostbsd-src holds the version string for the branch.
2. `etc/Makefile` installs that file as **`/etc/version`**.
3. **`ghostbsd-version`** reads `/etc/version`.
4. The GhostBSD base packages carry the version too. `ghostbsd-version -o` and Update Station read it from the `GhostBSD-runtime` package.
5. **ghostbsd-build** puts the contents of `/etc/version` in the ISO file name.

### Branches

Versions in `sys/conf/package-version` as of December 2026:

| ghostbsd-src branch | Version |
|---------------------|---------|
| `releng/15.1` | `26.3.R15.1p8` |
| `releng/15.2` | `27.1.R15.2a1` |

---

## Developer Guidelines

When preparing a release or an update:

1. Set the new version in `sys/conf/package-version`, with a dot before the train letter.
2. Check the order against the current version with `pkg version -t <old> <new>`. It must print `<`.
3. Build, then check that `ghostbsd-version` prints the new version.
4. Note the change in the pull request.

---

## Open Points

```{note}
These are not decided yet. They will be filled in once the project settles them.
```

- **When each number goes up**: which changes raise `MAJOR` and `MINOR`, and whether `PATCH` goes back to `0` when `MINOR` goes up.
- **FreeBSD patch updates**: whether a FreeBSD patch level change alone (for example `p8` to `p9`) also raises `PATCH`.
- **`releng/15.2`**: it carries `27.1.R15.2a1`, while a new major release under this scheme starts at `27.0.0`. `pkg` compares `MINOR` first, so a system on `27.1.R15.2a1` would see `27.0.0.R15.2p0` as older and not upgrade to it.
- **Stable and Current trains**: which branches will use `S` and `C`. `stable/15` and `main` still carry `26.2-R15.1a1`, in the older dash form.
- **Release candidates**: how to spell pre-release stages so that `pkg` orders them as intended (see the warning above).
