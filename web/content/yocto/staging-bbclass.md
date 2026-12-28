+++
title = 'staging.bbclass'
weight = 102
+++

# staging.bbclass

Read from poky commit [`d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1`](https://github.com/yoctoproject/poky/tree/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1) (walnascar, 5.2.4), file [`meta/classes-global/staging.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/staging.bbclass).

[`staging.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/staging.bbclass) handles sysroots. It publishes the headers and libraries a recipe installs, and gives each recipe a private sysroot holding only what it depends on. Every recipe gets it through [base.bbclass]({{< relref "base-bbclass.md" >}}).

## The tasks

| Task | Runs | What it does |
|---|---|---|
| `do_populate_sysroot` | after `do_install` | Publishes files from `${D}` for other recipes. |
| `do_prepare_recipe_sysroot` | after `do_fetch`, before `do_configure` | Fills the recipe's own sysroots from its `DEPENDS`. |
| `do_populate_sysroot_setscene` | instead of `do_populate_sysroot` | Restores the published files from shared state. |

## Publishing: do_populate_sysroot

1. Copies the `SYSROOT_DIRS` directories from `${D}` to `SYSROOT_DESTDIR`, using hard links, and removes those in `SYSROOT_DIRS_IGNORE`.
2. Strips the binaries.
3. Runs `SYSROOT_PREPROCESS_FUNCS`.
4. Writes a file for each name in `PROVIDES` under `sysroot-providers`. If a recipe pulls in two providers of the same thing, these files collide and the build stops.

The result goes through shared state into `${COMPONENTS_DIR}/${PACKAGE_ARCH}/${PN}`, one directory per recipe.

Target programs are not published: `SYSROOT_DIRS` has no `bindir` for them, because they cannot run on the build machine. Native and cross recipes add it. A file that other recipes need but that should not be packaged goes in `${D}/sysroot-only`.

## Using: the recipe sysroot

Each recipe has two sysroots in its `WORKDIR`:

- `recipe-sysroot`: headers and libraries for the target
- `recipe-sysroot-native`: tools that run on the build machine

`extend_recipe_sysroot` fills them. It hard-links the files of each dependency from `COMPONENTS_DIR`, corrects the paths stored in them, runs their `postinst-*` scripts, and removes dependencies that are no longer needed. What is installed is recorded in `recipe-sysroot-native/installeddeps`.

It runs in more than one task. An event handler adds it before `do_configure` and before every task whose `depends` flag mentions `populate_sysroot`:

```python
deps = d.getVarFlag(task, "depends")
if task == "do_configure" or (deps and "populate_sysroot" in deps):
    d.prependVarFlag(task, "prefuncs", "extend_recipe_sysroot ")
```

So a tool needed by one task can be requested for that task alone:

```bitbake
do_deploy[depends] += "mtools-native:do_populate_sysroot"
```

The practical consequence is that a missing `DEPENDS` fails with a missing header or library, even if another recipe already built it.

## Variables

| Variable | Default | What changing it does |
|---|---|---|
| `SYSROOT_DIRS` | `includedir`, `libdir`, `base_libdir`, `nonarch_base_libdir`, `datadir`, `/sysroot-only` | Directories to publish. |
| `SYSROOT_DIRS_NATIVE` | `bindir`, `sbindir`, `base_bindir`, `base_sbindir`, `libexecdir`, `sysconfdir`, `localstatedir` | Added for native, cross and crosssdk recipes. |
| `SYSROOT_DIRS_IGNORE` | man pages, docs, locales, fonts, ptest and similar | Removed again after copying. |
| `SYSROOT_PREPROCESS_FUNCS` | empty | Functions that edit the staged files, for example to publish a `foo-config` script. |
| `SYSROOT_DESTDIR` | `${WORKDIR}/sysroot-destdir` | Where the files are staged. |
| `INHIBIT_SYSROOT_STRIP` | unset | `"1"` keeps staged binaries unstripped. |
| `POPULATESYSROOTDEPS` | cross binutils for target recipes | Provides `strip`. |
| `SSTATETASKS` | tasks added by each class | Adds `do_populate_sysroot`. |
| `SSTATECREATEFUNCS` | functions added by each class | Adds `target_add_sysroot_deps`, which makes the hash of the output depend on the target sysroots used. |

These come from elsewhere and are only read:

| Variable | Used for |
|---|---|
| `RECIPE_SYSROOT`, `RECIPE_SYSROOT_NATIVE` | The two sysroots. |
| `COMPONENTS_DIR`, `STAGING_DIR`, `SSTATE_MANIFESTS` | Where published files and their lists are. |
| `RECIPE_SYSROOT_MANIFEST_SUBDIR` | Keeps the lists apart when a recipe redefines `RECIPE_SYSROOT`. |
| `PROVIDES`, `BB_MULTI_PROVIDER_ALLOWED` | The provider files, and the names left out of them. |
| `STRIP`, `INSANE_SKIP`, `libdir`, `base_libdir` | Stripping. `already-stripped` in `INSANE_SKIP` silences the warning. |
| `PACKAGE_ARCH`, `MACHINE_ARCH`, `BUILD_ARCH`, `PACKAGE_EXTRA_ARCHS` | Choosing which published files apply. |
| `PSEUDO_SYSROOT`, `PSEUDO_LOCALSTATEDIR`, `HOSTTOOLS_DIR`, `PKGDATA_DIR`, `LOGFIFO` | Paths corrected inside installed files. |
| `BB_TASKDEPDATA`, `BB_RUNTASK`, `BB_CURRENTTASK`, `BB_LIMITEDDEPS` | Dependency data from BitBake. |
| `HASHEQUIV_EXTRA_SIGDATA` | Written, to pass the sysroot hashes to hash equivalence. |
| `mandir`, `docdir`, `infodir` | Part of `SYSROOT_DIRS_IGNORE`. |
| `D`, `PN`, `BPN`, `WORKDIR`, `base_prefix` | Paths and names. |

### Task flags

| Flag | Meaning |
|---|---|
| `do_populate_sysroot[dirs]`, `do_populate_sysroot[cleandirs]` | `SYSROOT_DESTDIR`, emptied first. |
| `do_populate_sysroot[depends]` | Set from `POPULATESYSROOTDEPS`. |
| `do_populate_sysroot[sstate-inputdirs]`, `do_populate_sysroot[sstate-outputdirs]`, `do_populate_sysroot[sstate-fixmedir]` | What is cached and where it is unpacked. |
| `do_populate_sysroot[vardeps]` | Reruns the task when a preprocess function changes. |
| `do_prepare_recipe_sysroot[deptask]` | Waits for `do_populate_sysroot` of everything in `DEPENDS`. |

## Newer releases

In openembedded-core master at [`d84f700`](https://github.com/openembedded/openembedded-core/tree/d84f700f340b10da635f06bc29265bccdbb0dec0), `${datadir}/X11/locale` is no longer ignored, and paths to the new per-recipe host tools directory are corrected too. The rest works the same.
