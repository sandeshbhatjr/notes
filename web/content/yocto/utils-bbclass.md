+++
title = 'utils.bbclass'
weight = 104
+++

# utils.bbclass

Read from poky commit [`d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1`](https://github.com/yoctoproject/poky/tree/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1) (walnascar, 5.2.4), file [`meta/classes-global/utils.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/utils.bbclass).

[`utils.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/utils.bbclass) is a library of helper functions. It adds no tasks and sets no variables. Every recipe gets it through [base.bbclass]({{< relref "base-bbclass.md" >}}), so the functions can be called from any task.

## Shell functions

| Function | What it does |
|---|---|
| `create_wrapper FILE VAR=VALUE...` | Renames a program to `FILE.real` and puts a script in its place that sets environment variables first. |
| `create_cmdline_wrapper FILE OPTIONS...` | The same, but adds command line options. |
| `create_cmdline_shebang_wrapper FILE OPTIONS...` | The same for scripts whose `#!` line is too long or has arguments. |
| `oe_soinstall FILE DIR` | Installs a versioned shared library and creates its links. |
| `oe_libinstall [-C DIR] [-s] [-a] [-so] NAME DIR` | Installs a library in all its forms. `-a` requires the static one, `-so` the shared one, `-s` is silent. |
| `hardlinkdir FROM TO` | Copies a directory tree with hard links. |
| `check_git_config` | Sets a git name and email in the current repository if there is none. |
| `reproducible_git_committer_author` | Sets fixed names and dates, so commits get the same hash on every build. |

`create_wrapper` is the one most often useful in a recipe. It is typical for native tools, which can be installed in a different place on each machine:

```bitbake
do_install:append:class-native() {
	create_wrapper ${D}${bindir}/foo FOO_DATA=${datadir}/foo
}
```

It replaces the fixed prefix with a path worked out when the tool runs.

## Python functions

| Function | What it does |
|---|---|
| `base_set_filespath(path, d)` | Builds `FILESPATH` from the recipe's directories, `FILESEXTRAPATHS` and `FILESOVERRIDES`. |
| `check_app_exists(app, d)` | Tells whether a program is in `PATH`. |
| `explode_deps(s)` | Splits a dependency string into names, without the version conditions. |
| `extend_variants(d, var, extend)` | Lists the variants in a variable such as `BBCLASSEXTEND`: `lib32` for `multilib:lib32`. |
| `multilib_pkg_extend(d, pkg)` | Returns a package name together with its multilib versions. |
| `get_multilib_datastore(variant, d)` | Returns the variables as seen by one multilib variant. |
| `all_multilib_tune_values(d, var)` | Collects the values of a variable across all multilib variants. |
| `all_multilib_tune_list(vars, d)` | The same for several variables, as lists. |

`base_set_filespath` decides which `file://` source is used. The most specific override comes first, and within each override the directories from `FILESEXTRAPATHS` come before the recipe's own:

```python
overrides = (":" + (d.getVar("FILESOVERRIDES") or "")).split(":")
overrides.reverse()
for o in overrides:
    for p in path:
        if p != "":
            filespath.append(os.path.join(p, o))
```

So a machine-specific file next to the recipe is found before a general one from a bbappend.

## Variables

It sets none. The functions read:

| Variable | Read by |
|---|---|
| `FILESEXTRAPATHS`, `FILESOVERRIDES` | `base_set_filespath` |
| `PATH` | `check_app_exists` |
| `MULTILIB_VARIANTS`, `WORKDIR` | the multilib functions |
| `D`, `base_prefix` | the wrapper functions |
| `OBJDUMP` | `oe_soinstall`, `oe_libinstall` |
| `PATCH_GIT_USER_NAME`, `PATCH_GIT_USER_EMAIL` | the git functions; set in [patch.bbclass]({{< relref "patch-bbclass.md" >}}) |
| `SOURCE_DATE_EPOCH` | `reproducible_git_committer_author` |

## Newer releases

In openembedded-core master at [`d84f700`](https://github.com/openembedded/openembedded-core/tree/d84f700f340b10da635f06bc29265bccdbb0dec0), the class contains only the shell functions.
