---
title: November and December 2026 Releases
slug: 2026-12-21-december-releases
authors: [jezdez]
tags:
  - announcement
  - conda
  - conda-build
  - constructor
  - conda-rattler-solver
  - rattler
  - conda-self
  - conda-spawn
  - conda-standalone
  - conda-pypi
  - conda-libmamba-solver
description: |
  conda and conda-build 26.11.0 are out. conda can now install, update, and remove its own plugins, and constructor, conda-self, py-rattler, and others shipped releases too.
image: img/blog/2026-12-21-december-releases/banner.png
---

conda and conda-build 26.11.0 are out. conda can now install, update, and remove its own plugins, and both releases support Python 3.15. Since our [October update](/blog/2026-11-10-october-releases), constructor, conda-self, conda-rattler-solver, py-rattler, and several other projects have shipped releases too.

<!-- truncate -->

:::info Special Announcement

**conda can now manage its plugins.** The new `conda plugins install`, `conda plugins update`, and `conda plugins remove` commands check that a package registers a conda plugin before installing it. Plugin updates leave conda itself alone unless a plugin's dependencies require a change. `conda plugin` works as an alias.

On Miniforge, for example, you can add the `conda-tree` plugin to `base` with:

```bash
conda plugins install --name base --override-channels --channel conda-forge conda-tree
```

To update every installed plugin, run `conda plugins update --name base --all`.

The plugin check doesn't vet a plugin's code, so only install plugins from sources you trust. If you use Anaconda Distribution or Miniconda, don't install conda-forge plugins into a `base` environment that uses `defaults`. The [plugin guide](https://docs.conda.io/projects/conda/en/stable/user-guide/concepts/conda-plugins.html#managing-plugin-packages) shows how to use a separate environment instead.

If `base` is [frozen](/learn/ceps/cep-0022), conda shows the freeze reason and asks whether to override it for this one installation. In scripts, pass `--override-frozen` to install to the frozen environment.

With [conda-self 0.4.0](#changes-in-conda-self-040), `conda self install` is pending deprecation in favor of `conda plugins install --name base PACKAGE`, and `conda self update` now updates conda together with all installed plugins.

:::

:::warning Security fixes

- conda 26.11.0 no longer writes credentials from channel URLs to `repodata_record.json`, `urls.txt`, or the repodata cache state files ([GHSA-q487-9v5c-6q9g](https://github.com/conda/conda/security/advisories/GHSA-q487-9v5c-6q9g)). conda 26.11.1 also masks anaconda.org-style `/t/` tokens that contain `_` or `.` in full, which 26.11.0 masked only up to the first such character. Files written by earlier versions keep them, so if your channel URLs contain credentials, rotate them.
- constructor 3.18.0 keeps credentials embedded in channel URLs out of installers ([GHSA-g2fm-6fg4-cjwx](https://github.com/conda/constructor/security/advisories/GHSA-g2fm-6fg4-cjwx)). If you built installers against a channel with credentials in its URL, rebuild them and rotate those credentials.
- py-rattler 0.30.0 no longer writes credentials from spec URLs to `conda-meta` when installing ([GHSA-xg9g-67xh-j4g9](https://github.com/conda/rattler/security/advisories/GHSA-xg9g-67xh-j4g9)). Environments created with earlier versions keep them, so rotate any token that may be in an environment or image.

:::

## Changes in conda [26.11.0](https://github.com/conda/conda/releases/tag/26.11.0) / [26.11.1](https://github.com/conda/conda/releases/tag/26.11.1)

If you already have [conda-self](https://github.com/conda/conda-self) installed, update conda with:

```bash
conda self update
```

Otherwise, install this release with:

```bash
conda install --name base conda=26.11
```

- On macOS, copy-mode installs use APFS `clonefile` when the file system supports it. Transaction planning against very large environments is faster too.
- `conda search` lists results in version order, with build numbers compared as numbers.
- Activating another environment without `--stack` restores or unsets the environment variables that the previous environment set. When deactivating, conda skips variables removed with `conda env config vars unset` instead of exporting the `***unset***` placeholder or clearing your own value.
- `nodefaults` in environment files works again. conda no longer appends your configured channels or asks for a channel named `nodefaults`.
- `conda create` and `conda install` honor `--download-only` for package archives and `@EXPLICIT` files.
- conda handles read timeouts and incomplete responses during shard and package downloads, and reports failed shard downloads as conda errors.
- On Windows, package extraction retries when another process briefly holds a file open. Python 3.15 and later use `lib/python/site-packages`.
- The [cheatsheet](https://docs.conda.io/projects/conda/en/stable/user-guide/cheatsheet.html) PDF is now generated from the same data as the cheatsheet page instead of being maintained by hand.

Two behaviors are pending deprecation for removal in 27.9. Plugin pre-command and post-command hooks will stop running for `conda run` and the shell activation commands (`activate`, `deactivate`, `reactivate`, and `hook`). Hooks for other commands keep working. On POSIX, `conda run --prefix <prefix> conda ...` will resolve `conda` from the target environment's `PATH` instead of from the installation you ran it with. To choose explicitly, use `${CONDA_EXE:-$(command -v conda)}` for the invoking installation or `python -m conda` for the target environment's `conda`.

conda 26.11.1 fixes offline installs of `@EXPLICIT` files from private channels, which broke in 26.11.0. conda now ignores credentials when it matches those URLs against the package cache. `conda plugins install`, `update`, and `remove` manage `base` when you don't pass `--name` or `--prefix`, and `update` and `remove` offer the same one-time override for a frozen `base` as `install`. conda also treats the empty checksums that conda-libmamba-solver 24.11 and later recorded for some packages as missing, so conda-rattler-solver no longer rejects those records.

Full changelogs: [26.11.0](https://github.com/conda/conda/releases/tag/26.11.0), [26.11.1](https://github.com/conda/conda/releases/tag/26.11.1)

## Changes in conda-build [26.11.0](https://github.com/conda/conda-build/releases/tag/26.11.0)

```bash
conda install --name base conda-build=26.11.0
```

- `--zstd-compression-threads` and the `conda_build.zstd_compression_threads` setting compress `.conda` packages with several threads. The default stays at 1, and the option needs `conda-package-handling` 2.6.0 or newer.
- Recipes with large variant matrices or many dependencies render faster. conda-build parses `conda_build_config.yaml` with libyaml when PyYAML was built with it.
- While a build runs, conda's HTTP requests include `conda-build/<version>` in the User-Agent.
- [v1 recipes](/blog/2026-11-09-conda-build-v1) may now contain nested v0 example recipes and accept `pkg_format` from `.condarc`. The package also excludes `py-rattler-build` 0.77.0 through 0.80.2, which could hang v1 builds.
- Python 3.15 is supported, including the new standard library and site-packages paths on Windows.
- `conda inspect channels` no longer breaks later builds in the same process with an `InvalidTypeError`.

conda-build now requires Python 3.11 or newer. The optional checks from the unsupported `conda-verify` package are gone. `--verify`, `--no-verify`, and `--strict-verify` do nothing now and will be removed in 27.5, and the `verify`, `ignore_verify_codes`, and `exit_on_verify_error` settings no longer affect builds. conda-build's built-in package checks still run.

Full changelog: [26.11.0](https://github.com/conda/conda-build/releases/tag/26.11.0)

## Changes in constructor [3.18.0](https://github.com/conda/constructor/releases/tag/3.18.0)

- constructor can build `linux-riscv64` installers and supports the `riscv64` selector. The `arm64` selector now also matches `win-arm64`, as it does in conda-build.
- Shell installers check SHA-256 instead of MD5, and a checksum mismatch now stops the installation instead of printing a warning.
- MSI installers can show completion text and links through `conclusion_text`, `conclusion_links`, and `uninstall_conclusion_text`. MSI builds require Briefcase 0.4.6 or newer.
- The macOS and GLIBC version checks in shell installers no longer abort under busybox `ash`, the default `sh` on many NAS and embedded Linux systems. MSI installers show the right version for alpha and beta builds, and MSI builds no longer fail when `SSL_CERT_FILE` points to a missing file.

Full changelog: [3.18.0](https://github.com/conda/constructor/releases/tag/3.18.0)

## Changes in conda-rattler-solver [26.11.0](https://github.com/conda/conda-rattler-solver/releases/tag/26.11.0) / [26.12.0](https://github.com/conda/conda-rattler-solver/releases/tag/26.12.0)

Solves on large environments are faster, because spec collection, retries, pin-conflict checks, and error reporting no longer repeat work. Solves from an offline package cache skip empty cache repositories, and keep `noarch` packages available when the cache also holds native packages for the same platform. The documentation now describes the solver as stable and as conda's default since 26.10.

conda-rattler-solver 26.12.0 moves to [py-rattler 0.29 and 0.30](#changes-in-py-rattler-0290--0300--0302) and requires Python 3.11 or newer.

- Solves no longer downgrade or remove the conda you are running. Update-all solves keep it at its installed version or newer, and `conda remove` fails with an error instead of removing conda or downgrading it along with one of its dependencies. A pin that asks for an older conda still applies.
- `conda upgrade` behaves like `conda update` and no longer downgrades installed packages.
- `channel_priority: disabled` maps to rattler's `VersionFirst` mode. The highest version still wins, and a tie between candidates with the same version now goes to the higher-priority channel, as in the classic and libmamba solvers.
- Creating an empty environment offline works when no repodata is cached.

Full changelogs: [26.11.0](https://github.com/conda/conda-rattler-solver/releases/tag/26.11.0), [26.12.0](https://github.com/conda/conda-rattler-solver/releases/tag/26.12.0)

## Changes in py-rattler [0.29.0](https://github.com/conda/rattler/releases/tag/py-rattler-v0.29.0) / [0.30.0](https://github.com/conda/rattler/releases/tag/py-rattler-v0.30.0) / [0.30.2](https://github.com/conda/rattler/releases/tag/py-rattler-v0.30.2)

py-rattler 0.29 updates the bundled resolvo solver. On 2,000 sampled conda-forge solves, total time dropped by 47%, and the median solve went from 145 ms to 71 ms. Indexing got faster too: a 411 MB package now takes 3.8 s instead of 8.4 s.

- `install()` can install `.whl` records from conda channels by converting them into conda packages in the package cache.
- `ChannelPriority.VersionFirst` matches conda's `channel_priority: disabled`.
- `solve()` accepts `additional_packages`, such as the records already installed in a prefix.
- Shards are checked against the hash in the shard index before they are parsed or cached. The package cache records the hash of the archive it actually downloaded, so entries written by older versions are downloaded once more ([GHSA-xj39-m46x-hwpv](https://github.com/conda/rattler/security/advisories/GHSA-xj39-m46x-hwpv)).

This release has a breaking change: `Gateway.query()`, `Gateway.names()`, and `solve()` apply `PackageFormatSelection.PREFER_CONDA` to every source, so sharded channels return fewer duplicate `.tar.bz2` records and no `.whl` records unless you ask for them. Pass `package_format_selection` to choose explicitly.

py-rattler 0.30 speeds up solves again: with resolvo 0.13.2, `solve()` is 12% to 65% faster on the conda-forge benchmarks and allocates about half as much memory. Wheels are also about a third smaller.

- When a solve fails, `SolverError` names the conflicting package and lists the requested specs that caused the conflict.
- Dependencies written as `channel::name`, such as `conda-forge::zlib`, now resolve and only accept builds from that channel.
- `install()` rejects a `python_site_packages_path` that points outside the prefix ([GHSA-52mw-6f77-725j](https://github.com/conda/rattler/security/advisories/GHSA-52mw-6f77-725j)), and `.conda` archives with extra, mismatched, or duplicate members ([GHSA-pfr5-c4rw-gq5h](https://github.com/conda/rattler/security/advisories/GHSA-pfr5-c4rw-gq5h)).

py-rattler 0.30 has a breaking change too: `Version()` raises `InvalidVersionError` for a version that contains `-`, so write `_` instead. `VersionSpec` and `MatchSpec` still read `-` as `_`.

Full changelogs: [0.29.0](https://github.com/conda/rattler/releases/tag/py-rattler-v0.29.0), [0.30.0](https://github.com/conda/rattler/blob/py-rattler-v0.30.0/py-rattler/CHANGELOG.md), [0.30.2](https://github.com/conda/rattler/releases/tag/py-rattler-v0.30.2)

## Changes in conda-self [0.4.0](https://github.com/conda/conda-self/releases/tag/0.4.0)

- `conda self update` now updates conda and all installed conda plugins, so plugin dependencies can update too. `--all` runs the same targeted update instead of updating every package in `base`. `--conda-only` keeps the previous behavior, and `--plugin` still updates a single plugin.
- `conda self update` asks before moving `base` packages between channels, for example from `main` to `conda-forge`, and defaults to No. Non-interactive runs, including `--yes` and `--json`, need `--allow-channel-changes`.
- [Protecting `base`](https://conda.github.io/conda-self/guides/protecting-base/) shows version, build, and channel changes before asking for confirmation, and saves a recovery snapshot first. It stops before changing anything if `base` contains external Python packages, external editable installs, or untracked Python code.
- `conda self update` no longer downgrades conda or a plugin selected for update.

`conda self install` is pending deprecation. Use `conda plugins install --name base PACKAGE` instead. conda-self 0.4.0 requires Python 3.11 or newer and conda 26.11.0 or newer.

Full changelog: [0.4.0](https://github.com/conda/conda-self/releases/tag/0.4.0)

## Other releases

- [conda-standalone 26.10.0](https://github.com/conda/conda-standalone/releases/tag/26.10.0) bundles conda 26.10.0, conda-libmamba-solver 26.10.1, libmambapy 2.10.0, and Python 3.14.10. It prefers the build prefix over system libraries in `LD_LIBRARY_PATH` and bundles CA certificates in conda-forge builds.
- [conda-libmamba-solver 26.12.0](https://github.com/conda/conda-libmamba-solver/releases/tag/26.12.0) falls back to `repodata.json` when a channel doesn't provide the requested repodata file, keeps `build_number=0` in specs passed to libmamba, and allows Python updates that requested packages need while keeping Python installed. It also supports Python 3.14 and 3.15.
- [conda-spawn 0.3.0](https://github.com/conda/conda-spawn/releases/tag/0.3.0) keeps conda commands working in spawned POSIX and PowerShell sessions after `conda init`, and fixes activation in `cmd.exe` with newer conda versions.
- [conda-pypi 0.13.1](https://github.com/conda/conda-pypi/releases/tag/0.13.1) converts PEP 440 `~=` specifiers to explicit conda ranges, stops `<` bounds from matching pre-releases, and requires the CA bundle updated after the [eMudhra certificate compromise](/blog/2026-10-21-emudhra-security-updates). [conda-pypi 26.12.0](https://github.com/conda/conda-pypi/releases/tag/26.12.0) switches to calendar versioning and installs editable packages offline in a separate conda process, so background repodata downloads can't race the cache cleanup.
- conda [26.9.1](https://github.com/conda/conda/releases/tag/26.9.1) through [26.9.4](https://github.com/conda/conda/releases/tag/26.9.4) and conda-build [26.9.1](https://github.com/conda/conda-build/releases/tag/26.9.1) fixed the 26.9 line in October. The fixes cover the archive-cache problem we noted in the [September post](/blog/2026-10-02-september-releases), `conda run` picking the wrong environment when conda-build is installed, solving from channels that use `extra_depends`, Windows launcher lookups, and the updated CA bundles.

## See you at FOSDEM

The [Package Management track](https://fosdem.org/2027/schedule/track/package-management/) at FOSDEM 2027 in Brussels runs on Sunday, 31 January, from 13:15 to 16:55 in room H.1301 (Cornil). At 16:10, conda maintainer [Agriya Khetarpal](https://fosdem.org/2027/schedule/speaker/tg9bcn/) presents [The case for dependency solver conformance: is conda's new solver the same as your old one?](https://fosdem.org/2027/schedule/event/fosdem-2027-13022-the-case-for-dependency-solver-conformance-is-conda-s-new-solver-the-same-as-your-old-one/)

## We ❤️ our community

Thank you to everyone who contributed to these releases. Welcome to the first-time contributors to these projects:

- [@artemyk](https://github.com/artemyk) in [conda#17097](https://github.com/conda/conda/pull/17097)
- [@aryansinha1908](https://github.com/aryansinha1908) in [conda#16988](https://github.com/conda/conda/pull/16988)
- [@ayushmishra-18](https://github.com/ayushmishra-18) in [conda-pypi#586](https://github.com/conda/conda-pypi/pull/586)
- [@Damox101za](https://github.com/Damox101za) in [conda#16966](https://github.com/conda/conda/pull/16966)
- [@danyeaw](https://github.com/danyeaw) in [constructor#1423](https://github.com/conda/constructor/pull/1423)
- [@fefezey](https://github.com/fefezey) in [conda#16978](https://github.com/conda/conda/pull/16978)
- [@lkkllk404](https://github.com/lkkllk404) in [conda#16955](https://github.com/conda/conda/pull/16955)
- [@paoValle](https://github.com/paoValle) in [constructor#1377](https://github.com/conda/constructor/pull/1377)
- [@psteyer](https://github.com/psteyer) in [conda-standalone#349](https://github.com/conda/conda-standalone/pull/349) and [constructor#1424](https://github.com/conda/constructor/pull/1424)
- [@Shoryamishra61](https://github.com/Shoryamishra61) in [conda#16849](https://github.com/conda/conda/pull/16849)
- [@tarunkauxhik](https://github.com/tarunkauxhik) in [conda#16961](https://github.com/conda/conda/pull/16961)
- [@velonica0](https://github.com/velonica0) in [conda-build#6266](https://github.com/conda/conda-build/pull/6266)
