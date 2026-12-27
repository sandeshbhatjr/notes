+++
title = 'base.bbclass'
weight = 100
+++

# base.bbclass

Read from poky commit [`682da15addebe9292c26e9d0f3877fd2712fa7b5`](https://github.com/yoctoproject/poky/tree/682da15addebe9292c26e9d0f3877fd2712fa7b5) (scarthgap), file [`meta/classes-global/base.bbclass`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/base.bbclass).

[`base.bbclass`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/base.bbclass) turns a recipe, which is mostly a list of variables, into something that can be built. It defines the main tasks and their order, adds the default toolchain dependencies, and runs a set of checks on every recipe as it is parsed.

## How every recipe inherits it

No recipe says `inherit base`. BitBake puts it in front of the global `INHERIT` list, in [`bitbake/lib/bb/cookerdata.py`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/bitbake/lib/bb/cookerdata.py#L478-L480):

```python
bbclasses  = ["base"] + (data.getVar('INHERIT') or "").split()
for bbclass in bbclasses:
    data = _inherit(bbclass, data)
```

This happens once, after the configuration files (`local.conf`, the distro and machine files, [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/conf/bitbake.conf)) are parsed. Each recipe is then parsed on top of a copy of the result.

The order decides who wins:

- **Recipe against base:** the recipe is parsed later, so a plain `=` in a recipe or bbappend replaces a value from base.
- **`local.conf` against base:** base is parsed later, so its plain `=` replaces a plain `=` from `local.conf`. An override still works, because overrides are resolved at the end: `CLEANBROKEN:pn-foo = "1"`.
- **`?=` and `??=` in base:** defaults that `local.conf` can set normally.

Base itself inherits [`patch`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/patch.bbclass), [`staging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/staging.bbclass), [`mirrors`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/mirrors.bbclass), [`utils`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/utils.bbclass), [`utility-tasks`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/utility-tasks.bbclass), [`logging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/logging.bbclass) and [`metadata_scm`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes/metadata_scm.bbclass), so every recipe gets those too. [`patch`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/patch.bbclass) in turn inherits [`terminal`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes/terminal.bbclass).

### Extending or replacing a task

To add a step before or after a task, use `:prepend` or `:append`. This keeps whichever version of the task is in effect, including one from a class such as [`cmake`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-recipe/cmake.bbclass):

```bitbake
do_compile:prepend() {
    ${S}/generate-headers.sh
}
```

The script is called through `${S}` because the task runs in `${B}`, which can be a separate directory.

Replacing a task works because of this line in base:

```bitbake
EXPORT_FUNCTIONS do_fetch do_unpack do_configure do_compile do_install
```

The real code is in `base_do_compile` and so on. This line makes `do_compile` a small wrapper that calls it. The version that runs is decided like this:

- A class inherited later, such as [`autotools`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-recipe/autotools.bbclass), exports its own version and the wrapper now calls that one.
- A `do_compile` written in the recipe replaces the wrapper, whichever classes are inherited.

Write your own `do_compile` only to replace the step or to wrap it, for example in a loop. It can still call base's version by name, but that skips any version from a class:

```bitbake
do_compile() {
    for dir in lib tools; do
        cd ${S}/$dir
        base_do_compile
    done
}
```

## The tasks

The normal order is:

```text
do_fetch -> do_unpack -> do_patch -> do_configure -> do_compile -> do_install -> do_populate_sysroot -> do_build
```

`do_prepare_recipe_sysroot` runs between `do_fetch` and `do_configure`, and `do_deploy_source_date_epoch` between `do_patch` and `do_configure`.

### Defined in base

| Task | What it does by default |
|---|---|
| `do_fetch` | Downloads everything in `SRC_URI` to `DL_DIR`. Has network access, which build tasks do not get by default. |
| `do_unpack` | Unpacks the sources into `WORKDIR`, then records the source date used for reproducible builds. |
| `do_configure` | Configures nothing. If the task hash changed since the last run, it runs `make clean` and deletes old `.la` files. |
| `do_compile` | Runs `oe_runmake` if `${B}` has a makefile, otherwise only logs "nothing to compile". |
| `do_install` | Empty. `${D}` is wiped and recreated first. |
| `do_build` | Runs no code (`noexec`). It is the default target, there to pull in the other tasks. |
| `do_deploy_source_date_epoch` | Saves the source date in the shared state cache, so it survives when `do_unpack` is skipped. |
| `do_cleansstate` | `do_clean`, plus removal of the recipe's shared state files. |
| `do_cleanall` | `do_cleansstate`, plus removal of its downloads. |

The compile step shows how little is assumed:

```bitbake
base_do_compile() {
	if [ -e Makefile -o -e makefile -o -e GNUmakefile ]; then
		oe_runmake || die "make failed"
	else
		bbnote "nothing to compile"
	fi
}
```

### From the classes base inherits

| Task | Class | What it does |
|---|---|---|
| `do_patch` | [`patch`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/patch.bbclass) | Applies the patches in `SRC_URI`. |
| `do_prepare_recipe_sysroot` | [`staging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/staging.bbclass) | Fills the recipe's private sysroots from its `DEPENDS`. |
| `do_populate_sysroot` | [`staging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/staging.bbclass) | Stages files from `${D}` for other recipes to build against. |
| `do_clean` | [`utility-tasks`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/utility-tasks.bbclass) | Deletes the work directory and stamps. |
| `do_checkuri` | [`utility-tasks`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/utility-tasks.bbclass) | Checks that the `SRC_URI` entries are reachable. |
| `do_listtasks` | [`utility-tasks`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/utility-tasks.bbclass) | Lists the recipe's tasks. |

### Not from base

Every recipe normally has these as well, but through the global `INHERIT` list:

- `do_package`, `do_packagedata`, `do_package_qa`, `do_recipe_qa` and `do_package_write_rpm`: from `PACKAGE_CLASSES`, which is [`package_rpm`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/package_rpm.bbclass) in poky
- `do_populate_lic`, `do_devshell` and `do_pydevshell`: from `INHERIT_DISTRO`, through [`license`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/license.bbclass) and [`devshell`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/devshell.bbclass)

## Work done while parsing

An anonymous Python function in base runs for every recipe. In order, it:

1. Adds backfilled distro and machine features.
2. Warns if `S` or `B` ends in a slash.
3. Skips the recipe if `SKIP_RECIPE` names it.
4. Turns `PACKAGECONFIG` into dependencies and configure arguments.
5. Stops with an error if `LICENSE` is missing, and skips the recipe if its `LICENSE_FLAGS` are not accepted.
6. Runs `do_install` and packaging under pseudo (fakeroot), except for native and cross recipes.
7. Skips the recipe if the machine, host or licence is incompatible.
8. Adds the native tools needed to fetch and unpack `SRC_URI`.
9. Makes the recipe machine-specific if it uses machine-specific files.

A skipped recipe is not an error until something needs it. An event handler in base also creates the `hosttools` directory, prints the build banner, and skips providers of a `virtual/` target that are not the preferred one.

## Variables

This list covers every variable that [`base.bbclass`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/base.bbclass) sets or reads, including those read by the helper functions it calls. "Unset" means neither base nor [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/conf/bitbake.conf) gives a default.

### Dependencies

| Variable | Default | What changing it does |
|---|---|---|
| `INHIBIT_DEFAULT_DEPS` | unset | Drops the default toolchain and libc dependencies. Any non-empty value counts, even `"0"`. |
| `BASE_DEFAULT_DEPS` | cross gcc, `compilerlibs`, `virtual/libc` | The default dependencies themselves. |
| `BASEDEPENDS` | `BASE_DEFAULT_DEPS` for target and nativesdk, otherwise empty | What actually gets prepended to `DEPENDS`. Normally left alone. |
| `DEPENDS` | empty | Build dependencies. Base adds to it with `:prepend`, so `DEPENDS = "..."` in a recipe does not lose the defaults. |
| `PROVIDES` | set by [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/conf/bitbake.conf) | Checked for `virtual/` names against the preferred provider. |
| `PREFERRED_PROVIDER_virtual/x` | set by distro or machine | Other recipes that provide `virtual/x` are skipped. |
| `BB_MULTI_PROVIDER_ALLOWED` | a few names such as `virtual/libintl` | `virtual/` names exempt from that rule. |

### PACKAGECONFIG

```bitbake
PACKAGECONFIG ??= "ssl"
PACKAGECONFIG[ssl] = "--with-ssl,--without-ssl,openssl,ca-certificates,,gnutls"
```

| Variable | Default | What changing it does |
|---|---|---|
| `PACKAGECONFIG` | unset | The list of enabled options. |
| `PACKAGECONFIG[x]` | unset | Up to six fields: argument if on, argument if off, `DEPENDS`, `RDEPENDS`, `RRECOMMENDS`, conflicting options. |
| `PACKAGECONFIG_CONFARGS` | empty | The collected arguments. [`autotools`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-recipe/autotools.bbclass), [`cmake`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-recipe/cmake.bbclass), [`meson`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-recipe/meson.bbclass) and others pass them on; a recipe with its own `do_configure` has to do so itself. |
| `RDEPENDS:${PN}`, `RRECOMMENDS:${PN}` | set by recipe | Extended by fields four and five. |
| `MLPREFIX` | empty | Multilib prefix, such as `lib32-`, added to those dependencies. |

### Sources and file search

| Variable | Default | What changing it does |
|---|---|---|
| `SRC_URI` | empty | What to fetch. Its schemes and file extensions also add tools: `git://` adds `git-native`, `.zip` adds `unzip-native`. |
| `DL_DIR` | `${TOPDIR}/downloads` | Where downloads are kept. Can be shared between builds. |
| `FILESPATH` | `${BP}`, `${BPN}` and `files` next to the recipe | Where `file://` entries are searched. Use `FILESEXTRAPATHS` instead of setting it. |
| `FILESEXTRAPATHS` | empty in effect | Extra directories searched first. The usual first line of a bbappend. |
| `FILESOVERRIDES` | architecture, machine and distro overrides | Subdirectories tried in each directory, most specific first. |
| `THISDIR` | directory of the file being parsed | Only correct with `:=`, because the file being parsed changes. |
| `FILE`, `FILE_DIRNAME` | set by BitBake | The recipe file and its directory. Read-only in practice. |
| `BP`, `BPN` | from the recipe name | Used to build `FILESPATH`. |
| `LIC_FILES_CHKSUM` | set by recipe | Licence files outside the source tree become inputs of `do_fetch`. |
| `EXTRANATIVEPATH` | unset | Subdirectories of the native `bin` to add to `PATH`, for example `python3-native`. |
| `PATH` | set by [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/conf/bitbake.conf) | Base prepends the `EXTRANATIVEPATH` directories. |
| `STAGING_BINDIR_NATIVE` | in the native sysroot | Where those subdirectories are looked up. |

### Directories

| Variable | Default | What changing it does |
|---|---|---|
| `WORKDIR` | per recipe, under `TMPDIR` | Where `do_unpack` puts the sources. |
| `S` | `${WORKDIR}/${BP}` | The source tree. Set it when the archive unpacks elsewhere, for example `${WORKDIR}/git`. It is wiped before `do_unpack`. |
| `B` | `${S}` | Where configure, compile and install run. A separate directory gives an out-of-tree build. |
| `D` | `${WORKDIR}/image` | Where `do_install` installs to. Used, not changed. |
| `TMPDIR` | set by [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/conf/bitbake.conf) | Used to tell build files from external licence files. |

### Configure, compile and install

| Variable | Default | What changing it does |
|---|---|---|
| `CLEANBROKEN` | `"0"` | `"1"` skips `make clean` on reconfigure, for makefiles whose clean target is missing or broken. |
| `CONFIGURESTAMPFILE` | `${WORKDIR}/configure.sstate` | Stores the last configure hash. Empty turns the clean-up off. |
| `BB_TASKHASH` | set by BitBake | The hash that is compared. Read-only. |
| `MAKE` | `make` | The command `oe_runmake` runs. |
| `EXTRA_OEMAKE` | empty | Arguments for every `oe_runmake` call. |
| `PARALLEL_MAKE` | `-j` and the CPU count | Added to `EXTRA_OEMAKE` in `do_compile`, by [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/conf/bitbake.conf). Empty it for makefiles that break in parallel. |
| `PARALLEL_MAKEINST` | `${PARALLEL_MAKE}` | The same for `do_install`. |

### Skipping recipes

| Variable | Default | What changing it does |
|---|---|---|
| `SKIP_RECIPE[pn]` | unset | Skips recipe `pn`; the value is the reason shown. |
| `COMPATIBLE_MACHINE` | unset | Regular expression that one of `MACHINEOVERRIDES` must match. |
| `COMPATIBLE_HOST` | unset | Regular expression that `HOST_SYS` must match. |
| `LICENSE` | `INVALID` | Must be set, or parsing fails. |
| `LICENSE_FLAGS` | unset | Marks a recipe as needing explicit acceptance, for example `commercial`. |
| `LICENSE_FLAGS_ACCEPTED` | unset | The flags you accept. |
| `LICENSE_FLAGS_DETAILS[flag]` | unset | Extra text for the skip message. |
| `INCOMPATIBLE_LICENSE` | unset | Licences to refuse. The recipe is skipped only if all its packages are affected. |
| `INCOMPATIBLE_LICENSE_EXCEPTIONS` | unset | `package:licence` pairs to allow anyway. |
| `PARSE_ALL_RECIPES` | unset | Turns off the machine, host and licence checks. |
| `SOURCE_MIRROR_FETCH` | unset | Turns off the host, licence and preferred provider checks, for filling a source mirror. |
| `MACHINE`, `MACHINEOVERRIDES`, `HOST_SYS` | from the configuration | What the checks compare against. |

### Architecture and packages

| Variable | Default | What changing it does |
|---|---|---|
| `PACKAGE_ARCH` | `${TUNE_PKGARCH}` | Switched to `MACHINE_ARCH` when a `file://` source comes from a directory named after the machine. |
| `SRC_URI_OVERRIDES_PACKAGE_ARCH` | unset | `"0"` turns that switch off. |
| `PACKAGE_ARCH_<package>` | unset | If one package is machine-specific, the whole recipe becomes so, with a warning. |
| `MACHINE_ARCH` | from `MACHINE` | The machine-specific architecture name. |
| `PACKAGES` | the standard split | The packages checked for licences and architecture. |
| `PACKAGE_ARCHS`, `TARGET_OS`, `TARGET_VENDOR` | from the configuration | Combined into the two triplet variables below. |
| `MULTILIB_VARIANTS` | empty | Adds the multilib variants to `PKGMLTRIPLETS`. |
| `PKGTRIPLETS`, `PKGMLTRIPLETS` | computed | Search order for package data, without and with multilibs. |
| `CLASSOVERRIDE` | `class-target` | Makes `:class-target` work. The native, cross and SDK classes change it. |
| `OVERRIDES` | set by [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/conf/bitbake.conf) | Read when computing the multilib triplets. |
| `HOST_PREFIX`, `TARGET_PREFIX`, `SDK_PREFIX` | from the configuration | Tool name prefixes. When the target and SDK ones match, duplicate preferred providers are dropped. |

### Reproducible builds and shared state

| Variable | Default | What changing it does |
|---|---|---|
| `SOURCE_DATE_EPOCH` | read from `SDE_FILE` | The timestamp build tools use instead of the current time. |
| `SOURCE_DATE_EPOCH_FALLBACK` | set by [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/conf/bitbake.conf) | Used when no date can be found in the sources. |
| `SDE_DIR`, `SDE_FILE`, `SDE_DEPLOYDIR` | under `WORKDIR` | Where the date is stored. |
| `SSTATETASKS` | tasks added by each class | Tasks cached in shared state. Base adds `do_deploy_source_date_epoch`. |
| `PSEUDO_IGNORE_PATHS` | system and build paths | Paths pseudo does not track. Base adds `S` and `B`. |
| `SIGGEN_EXCLUDE_SAFE_RECIPE_DEPS` | set in [`layer.conf`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/conf/layer.conf) | Dependencies that do not cause rebuilds. Base merges the lists of all multiconfigs. |

### Global settings

These belong in `local.conf` or the distro, not in a recipe.

| Variable | Default | What changing it does |
|---|---|---|
| `BB_DEFAULT_TASK` | `build` | The task run when `bitbake foo` has no `-c`. |
| `HOSTTOOLS` | a fixed list | Host commands the build may use. A missing one stops the build. |
| `HOSTTOOLS_NONFATAL` | a shorter list | The same, but a missing one is ignored. |
| `HOSTTOOLS_DIR` | `${TMPDIR}/hosttools` | Where they are linked. |
| `BB_ORIGENV` | set by BitBake | The original environment, whose `PATH` is used to find them. |
| `BUILDCFG_FUNCS` | three functions | Functions that produce the build banner. |
| `BUILDCFG_HEADER` | `Build Configuration:` | The banner title. Empty hides the banner. |
| `BUILDCFG_VARS` | `MACHINE`, `DISTRO` and others | Variables shown in the banner. |
| `BUILDCFG_NEEDEDVARS` | `TARGET_ARCH TARGET_OS` | Variables that must be set for a build to start. |
| `BBLAYERS` | from `bblayers.conf` | The layers whose revisions are shown in the banner. |
| `NATIVELSBSTRING` | detected | The name of the host distribution. |
| `ORIGNATIVELSBSTRING` | copy of the above | Keeps the detected value if another class changes the first. |
| `LSB_DISTRO_ADJUST` | unset | Name of a function that adjusts the detected host name. |
| `BB_VERSION` | set by base | The BitBake version. |
| `DISTRO_FEATURES`, `MACHINE_FEATURES` | from the configuration | Base appends the backfilled features. |
| `DISTRO_FEATURES_BACKFILL`, `MACHINE_FEATURES_BACKFILL` | set by [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/conf/bitbake.conf) | Features added automatically, such as `sysvinit`. |
| `DISTRO_FEATURES_BACKFILL_CONSIDERED`, `MACHINE_FEATURES_BACKFILL_CONSIDERED` | unset | Features you do not want backfilled. |

`PN`, the recipe name, is read throughout. `_exclude_incompatible-<package>` is internal, recording packages left out for their licence.

### Task flags

Flags can be changed per task, for example `do_compile[noexec] = "1"`.

| Flag set by base | Meaning |
|---|---|
| `do_fetch[network]` | Allows network access. |
| `do_fetch[dirs]`, `do_unpack[dirs]` | Directories created first; the task runs in the last one. |
| `do_configure[dirs]`, `do_compile[dirs]`, `do_install[dirs]` | The same, set to `${B}`. |
| `do_unpack[cleandirs]`, `do_install[cleandirs]` | Directories emptied first: `${S}` and `${D}`. If `S` is `WORKDIR`, only `${S}/patches` is emptied. |
| `do_fetch[file-checksums]`, `do_fetch[prefuncs]` | Make the task rerun when local files or source hashes change. |
| `do_unpack[postfuncs]` | Writes the source date after unpacking. |
| `do_install[fakeroot]`, `do_package[fakeroot]`, `do_devshell[fakeroot]` | Run under pseudo, so files can be owned by root. |
| `do_deploy_source_date_epoch[dirs]`, `do_deploy_source_date_epoch[sstate-plaindirs]` | Where the date is collected for shared state. |
| `do_build[noexec]` | The task has no code to run. |
| `do_build[recrdeptask]` | Also runs `do_deploy` for everything in the dependency tree. |
| `do_cleansstate[nostamp]`, `do_cleanall[nostamp]` | Always run, never considered up to date. |

Base also adds to the `depends` flag of several tasks, for pseudo and for the native tools derived from `SRC_URI`.

### From the inherited classes

The settings that [`patch`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/patch.bbclass), [`staging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/staging.bbclass) and the other inherited classes add for every recipe:

| Variable | Class | What changing it does |
|---|---|---|
| `PATCHTOOL` | [`patch`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/patch.bbclass) | `quilt` (default), `patch` or `git`. |
| `PATCHRESOLVE` | [`patch`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/patch.bbclass) | `noop` (default) fails on a bad patch; `user` opens a shell to fix it. |
| `PATCH_COMMIT_FUNCTIONS` | [`patch`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/patch.bbclass) | With `git`, `"1"` also commits changes made between unpack and patch. |
| `PATCH_GIT_USER_NAME`, `PATCH_GIT_USER_EMAIL` | [`patch`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/patch.bbclass) | Identity for those commits. |
| `PATCHDEPENDENCY` | [`patch`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/patch.bbclass) | Native tools `do_patch` depends on. |
| `QUILTRCFILE` | [`patch`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/patch.bbclass) | The quilt configuration, so your own does not interfere. |
| `OE_TERMINAL` | [`terminal`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes/terminal.bbclass) | Which terminal is opened for `devshell` and patch resolution. |
| `OE_TERMINAL_EXPORTS` | [`terminal`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes/terminal.bbclass) | Variables passed into it. |
| `XAUTHORITY`, `SHELL` | [`terminal`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes/terminal.bbclass) | Defaults for the terminal session. |
| `SYSROOT_DIRS` | [`staging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/staging.bbclass) | Directories of `${D}` shared with other recipes: headers, libraries, `datadir`. |
| `SYSROOT_DIRS_NATIVE` | [`staging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/staging.bbclass) | Added for native and cross recipes, such as `bindir`. |
| `SYSROOT_DIRS_IGNORE` | [`staging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/staging.bbclass) | Removed again, such as man pages and locales. |
| `SYSROOT_PREPROCESS_FUNCS` | [`staging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/staging.bbclass) | Functions run on the staged files. |
| `SYSROOT_DESTDIR` | [`staging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/staging.bbclass) | Where the files are staged. |
| `INHIBIT_SYSROOT_STRIP` | [`staging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/staging.bbclass) | `"1"` keeps staged binaries unstripped. |
| `SSTATECREATEFUNCS` | [`staging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/staging.bbclass) | Functions run when shared state is created. `staging` adds one that records sysroot dependencies. |
| `POPULATESYSROOTDEPS` | [`staging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/staging.bbclass) | The binutils dependency needed for stripping. |
| `MIRRORS` | [`mirrors`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/mirrors.bbclass) | Fallback locations, tried after `SRC_URI` fails. |
| `PREMIRRORS` | [`mirrors`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/mirrors.bbclass) | Locations tried before `SRC_URI`. |
| `BB_GIT_SHALLOW` | [`mirrors`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/mirrors.bbclass) | Turned on for a few large repositories, such as glibc and llvm. |
| `CLEANFUNCS` | [`utility-tasks`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/utility-tasks.bbclass) | Extra functions run by `do_clean`. |
| `LOGFIFO` | [`logging`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/logging.bbclass) | The pipe used by `bbnote` and similar. Internal. |
| `METADATA_BRANCH`, `METADATA_REVISION` | [`metadata_scm`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes/metadata_scm.bbclass) | The git branch and commit of the metadata. Computed. |

## How the variable list was extracted

The names were pulled out of the class with `grep` rather than collected by reading. Variables appear in four forms, so there is one pattern for each. Run from the root of the poky checkout:

```bash
F=meta/classes-global/base.bbclass

# 1. Assigned in BitBake syntax, including flags such as do_fetch[network]
grep -nE '^(export )?[A-Za-z_][A-Za-z0-9_:${}-]*(\[[^]]+\])? *(\?\?=|\?=|:=|\+=|=\+|\.=|=\.|=)' $F

# 2. Read from Python
grep -oE "(getVar|getVarFlags?|typed_value)\(['\"][^'\"]+" $F | sort -u

# 3. Written from Python
grep -nE "(setVar|appendVar|setVarFlag|appendVarFlag|delVar)\(" $F

# 4. Expanded in shell code or in other values
grep -oE '\$\{[A-Za-z_]+\}' $F | sort -u
```

The rest was done by hand:

- **Helper functions:** the patterns only see names written in [`base.bbclass`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/base.bbclass). Variables read by functions it calls came from reading those functions: `base_set_filespath` ([`utils.bbclass`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/utils.bbclass)), and [`license.py`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/lib/oe/license.py), [`utils.py`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/lib/oe/utils.py), [`reproducible.py`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/lib/oe/reproducible.py) and [`buildcfg.py`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/lib/oe/buildcfg.py) in [`meta/lib/oe`](https://github.com/yoctoproject/poky/tree/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/lib/oe).
- **Names passed as arguments:** `HOSTTOOLS`, for instance, is only visible as an argument to `setup_hosttools_dir`.
- **Inherited classes:** patterns 1, 2 and 4 were run on the classes base inherits. Only variables that act as settings are listed, not everything those classes read.
- **Defaults:** looked up in [`meta/conf/bitbake.conf`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/conf/bitbake.conf), which sets most of the variables that base only reads.

A script then checked that every name found in [`base.bbclass`](https://github.com/yoctoproject/poky/blob/682da15addebe9292c26e9d0f3877fd2712fa7b5/meta/classes-global/base.bbclass) appears in this note. To see where one variable gets its final value in a real build, use `bitbake-getvar -r <recipe> <variable>`, which prints every assignment with its file and line.

## Newer releases

Compared with openembedded-core master at [`d84f700`](https://github.com/openembedded/openembedded-core/tree/d84f700f340b10da635f06bc29265bccdbb0dec0) (27 December 2026):

- **Unpacking:** sources go to `UNPACKDIR` (`${WORKDIR}/sources`), and `S` defaults to `${UNPACKDIR}/${BP}`. `S = "${WORKDIR}"` and `S = "${WORKDIR}/git"` need changing. `do_unpack` empties `UNPACKDIR` instead of `S`.
- **Toolchain:** `TOOLCHAIN` and `PREFERRED_TOOLCHAIN_TARGET`, `_NATIVE` and `_SDK` select the compiler, `gcc` by default. `BASE_DEFAULT_DEPS` uses the neutral names `virtual/cross-cc` and `virtual/compilerlibs`.
- **Host tools per recipe:** `RECIPE_HOSTTOOLS` requests extra host commands for one recipe. Base fills it from `SRC_URI`, for example `ssh` for git over SSH.
- **Booleans:** `INHIBIT_DEFAULT_DEPS` and `CLEANBROKEN` are read as real booleans, so `INHIBIT_DEFAULT_DEPS = "0"` now means off.
- **Unpack tools:** `.zip` uses `libarchive-native`, `.7z` uses `7zip-native`, and `.bz2` gets an explicit `bzip2-native` dependency.
- **Removed from base:** `LSB_DISTRO_ADJUST`, the feature backfilling, the trailing slash warnings, and the `S` and `B` additions to `PSEUDO_IGNORE_PATHS`.
