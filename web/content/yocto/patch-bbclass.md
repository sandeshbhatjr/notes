+++
title = 'patch.bbclass'
weight = 101
+++

# patch.bbclass

Read from poky commit [`d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1`](https://github.com/yoctoproject/poky/tree/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1) (walnascar, 5.2.4), file [`meta/classes-global/patch.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/patch.bbclass).

[`patch.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/patch.bbclass) adds `do_patch`, which applies the patches listed in `SRC_URI` to the source tree. Every recipe gets it through [base.bbclass]({{< relref "base-bbclass.md" >}}). It inherits [terminal.bbclass]({{< relref "terminal-bbclass.md" >}}), so that it can open a shell when a patch fails.

## The task

| Task | Runs | What it does |
|---|---|---|
| `do_patch` | after `do_unpack` | Applies each patch in `SRC_URI` order, and stops at the first one that fails. |

It is exported with `EXPORT_FUNCTIONS`, so the code is in `patch_do_patch` and a recipe can replace or extend `do_patch`.

## Which files count as patches

The code is in [`meta/lib/oe/patch.py`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/lib/oe/patch.py). A `SRC_URI` entry is a patch if its name ends in `.patch` or `.diff`, also when compressed with gzip, bzip2 or xz. Parameters on the entry change this:

```bitbake
SRC_URI += "file://fix.patch;striplevel=0;patchdir=lib"
```

| Parameter | Default | What it does |
|---|---|---|
| `apply` | by extension | `no` skips a patch; `yes` applies a file with another extension. |
| `striplevel` | `1` | The `-p` level. `pnum` is the old name. |
| `patchdir` | `${S}` | Directory to apply it in, relative to `S`. |
| `pname` | file name | The name used in messages. |
| `minver`, `maxver` | unset | Apply only for these values of `PV`. |
| `minrev`, `maxrev`, `rev`, `notrev` | unset | Apply only for these values of `SRCREV`. |
| `mindate`, `maxdate` | unset | Apply only for these values of `SRCDATE`. |

## Patch tools

`PATCHTOOL` selects how patches are applied:

- `quilt`: the default. Keeps a `patches` directory in the source tree, so `quilt refresh` works there.
- `git`: applies with `git am` and makes one commit per patch, falling back to `git apply` for patches without the right headers. The source has to be a git repository.
- `patch`: plain `patch`. Used by recipes such as `quilt-native`, which cannot depend on itself.

## Variables

| Variable | Default | What changing it does |
|---|---|---|
| `PATCHTOOL` | `quilt` | The tool, as above. Set in [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/conf/bitbake.conf). |
| `PATCHRESOLVE` | `noop` | `noop` fails on a bad patch. `user` opens a shell to fix it, and continues after `quilt refresh`. Set in [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/conf/bitbake.conf) and in poky's default `local.conf`. |
| `PATCH_COMMIT_FUNCTIONS` | unset | With `git`, `"1"` also commits changes made by the tasks between unpack and patch. Used by `devtool`. |
| `PATCH_GIT_USER_NAME` | `OpenEmbedded` | Name for the commits. |
| `PATCH_GIT_USER_EMAIL` | `oe.patch@oe` | Email for the commits. |
| `PATCHDEPENDENCY` | `${PATCHTOOL}-native` | What `do_patch` depends on. Target recipes add `patch-replacement-native`, to avoid a bug in old host versions of `patch`. |
| `QUILTRCFILE` | `quiltrc` in the native sysroot | The quilt configuration, so that your own `~/.quiltrc` has no effect. |

It also reads `S`, `WORKDIR`, `PATH` and `STAGING_ETCDIR_NATIVE`. `PATCH_HAS_PATCHES_DIR` and `BB_RUNTASK` are internal: the first remembers that the source came with its own `patches` directory.

### Task flags

| Flag | Meaning |
|---|---|
| `do_patch[dirs]` | Runs in `${WORKDIR}`. |
| `do_patch[depends]` | Set to `PATCHDEPENDENCY`. |
| `patch_do_patch[vardepsexclude]` | Changing `PATCHRESOLVE` does not rerun the task. |

## Newer releases

No change in behaviour in openembedded-core master at [`d84f700`](https://github.com/openembedded/openembedded-core/tree/d84f700f340b10da635f06bc29265bccdbb0dec0). Only the error messages show the full path of the patch.
