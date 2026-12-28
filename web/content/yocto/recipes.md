+++
title = 'How recipes are constructed'
weight = 99
+++

# How recipes are constructed

Read from poky commit [`d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1`](https://github.com/yoctoproject/poky/tree/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1) (walnascar, 5.2.4).

A recipe file is short because most of what gets built comes from elsewhere. This page shows how the pieces combine, then how to write a recipe on top of them.

## How the pieces combine

BitBake puts a recipe together in this order:

1. **Configuration:** [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/conf/bitbake.conf), which also includes `local.conf` and the distro and machine files. Sets defaults such as `WORKDIR`, `S` and `B`.
2. **[`base.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/base.bbclass):** the main tasks and their order. Described in [its own note]({{< relref "base-bbclass.md" >}}).
3. **The global `INHERIT` list:** classes applied to every recipe.
4. **The recipe,** read from top to bottom. Each `inherit` line loads its classes at that point.
5. **bbappends,** added to the end of the recipe.
6. **Overrides and `:append`, `:prepend`, `:remove`,** resolved last.

No recipe says `inherit base`. BitBake puts it in front of the global list itself, in [`bitbake/lib/bb/cookerdata.py`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/bitbake/lib/bb/cookerdata.py#L484-L486):

```python
bbclasses  = ["base"] + (data.getVar('INHERIT') or "").split()
for bbclass in bbclasses:
    data = _inherit(bbclass, data)
```

Steps 1 to 3 happen once. Each recipe is then parsed on top of a copy of the result.

### The global INHERIT list

`INHERIT` (uppercase) is a configuration variable and affects every recipe. `inherit` (lowercase) is a line in a recipe and affects only that one. With poky's defaults, `INHERIT` contains:

- [`package_rpm`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/package_rpm.bbclass), from `PACKAGE_CLASSES`: packaging
- [`buildstats`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/buildstats.bbclass), from `USER_CLASSES`: build timings
- [`debian`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/debian.bbclass), [`devshell`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/devshell.bbclass), [`sstate`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/sstate.bbclass), [`license`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/license.bbclass), [`remove-libtool`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/remove-libtool.bbclass) and [`create-spdx`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/create-spdx.bbclass), from `INHERIT_DISTRO`
- [`poky-sanity`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta-poky/classes/poky-sanity.bbclass), [`uninative`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/uninative.bbclass) and [`sanity`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/sanity.bbclass): checks on the setup, and a common libc for native tools

`bitbake-getvar INHERIT` shows the list for a build and which file added each entry.

### Who wins

Later assignments replace earlier ones, so the order above decides:

- **Recipe against base:** the recipe is parsed later, so a plain `=` in a recipe or bbappend replaces a value from base.
- **`local.conf` against base:** base is parsed later, so its plain `=` replaces a plain `=` from `local.conf`. An override still works, because overrides are resolved at the end: `CLEANBROKEN:pn-foo = "1"`.
- **`?=` and `??=` in base:** defaults that `local.conf` can set normally.
- **Recipe against an inherited class:** the position of the `inherit` line matters. A plain `=` in the class replaces what the recipe set above that line, and the recipe replaces it below.

### Tasks from classes

Classes provide tasks through `EXPORT_FUNCTIONS`. In base:

```bitbake
EXPORT_FUNCTIONS do_fetch do_unpack do_configure do_compile do_install
```

The real code is in `base_do_compile` and so on. This line makes `do_compile` a small wrapper that calls it. The version that runs is decided like this:

- A class inherited later, such as [`autotools`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-recipe/autotools.bbclass), exports its own version and the wrapper now calls that one.
- A `do_compile` written in the recipe replaces the wrapper, whichever classes are inherited.

## Writing a recipe

### A minimal recipe

For a project with a plain makefile, saved as `hello_1.0.bb`:

```bitbake
SUMMARY = "Example program"
HOMEPAGE = "https://example.com/hello"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://LICENSE;md5=..."

DEPENDS = "zlib"

SRC_URI = "https://example.com/hello-${PV}.tar.gz"
SRC_URI[sha256sum] = "..."

do_install() {
	oe_runmake install DESTDIR=${D} PREFIX=${prefix}
}
```

There is no `do_compile`, because base already runs `make`. `S` is not set either, because the default matches an archive that unpacks to `hello-1.0`.

### Guidelines

1. **Name the file** `<name>_<version>.bb`. `PN` and `PV` come from it.
2. **Describe the source** with `SRC_URI`, plus a checksum for archives or `SRCREV` for git.
3. **Set the licence.** Parsing fails without `LICENSE`. `LIC_FILES_CHKSUM` makes the build stop when the licence text changes.
4. **Set `S` only if needed.** For git, use `S = "${WORKDIR}/git"`. For a recipe with only local files, walnascar's own recipes use `S = "${WORKDIR}/sources"` with `UNPACKDIR = "${S}"`. `S = "${WORKDIR}"` is an error.
5. **Inherit the class for the build system** instead of writing the tasks. Look at what it already does first.
6. **List build dependencies** in `DEPENDS`, or in `PACKAGECONFIG` if they are optional. Most shared library dependencies at runtime are detected during packaging, so `RDEPENDS` is for the rest, such as scripts and interpreters.
7. **Install into `${D}`,** with variables such as `${bindir}` and `${sysconfdir}` instead of fixed paths.
8. **Set `FILES`** only for files outside the default split.

### Extending or replacing a task

To add a step before or after a task, use `:prepend` or `:append`. This keeps whichever version of the task is in effect, including one from a class such as [`cmake`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-recipe/cmake.bbclass):

```bitbake
do_compile:prepend() {
    ${S}/generate-headers.sh
}
```

The script is called through `${S}` because the task runs in `${B}`, which can be a separate directory.

Write your own `do_compile` only to replace the step or to wrap it, for example in a loop. It can still call base's version by name, but that skips any version from a class:

```bitbake
do_compile() {
    for dir in lib tools; do
        cd ${S}/$dir
        base_do_compile
    done
}
```
