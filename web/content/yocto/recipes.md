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

`INHERIT` (uppercase) is a configuration variable and affects every recipe. `inherit` (lowercase) is a line in a recipe and affects only that one.

No single file sets the list. Each configuration file can add to it with `+=`, and BitBake reads the result once, after the last file. With poky's default settings it ends up as:

```bitbake
INHERIT = "poky-sanity uninative create-spdx package_rpm buildstats debian devshell sstate license remove-libtool create-spdx sanity"
```

#### Where the entries come from

The files are read in this order, set by [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/conf/bitbake.conf). An entry added with `+=` lands after those from the files above it.

| File | Adds by default | Notes |
|---|---|---|
| `bblayers.conf`, then each `layer.conf` | nothing | Read before [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/conf/bitbake.conf). A layer can add a class here, but it then applies to every build that uses the layer. |
| `site.conf`, `auto.conf`, `local.conf` | nothing | Your own additions. The default `local.conf` sets `USER_CLASSES`, but not `INHERIT`. |
| Configuration fragments | nothing | The files named in `OE_FRAGMENTS`. |
| Multiconfig file | nothing | Applies only to that multiconfig. |
| Machine and SDK machine files | nothing | Possible, but a class rarely belongs to one machine. |
| [`poky.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta-poky/conf/distro/poky.conf) | [`poky-sanity`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta-poky/classes/poky-sanity.bbclass), [`uninative`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/uninative.bbclass), [`create-spdx`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/create-spdx.bbclass) | The distro file, chosen by `DISTRO`. |
| [`defaultsetup.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/conf/distro/defaultsetup.conf) | [`package_rpm`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/package_rpm.bbclass), [`buildstats`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/buildstats.bbclass), [`debian`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/debian.bbclass), [`devshell`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/devshell.bbclass), [`sstate`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/sstate.bbclass), [`license`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/license.bbclass), [`remove-libtool`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/remove-libtool.bbclass), [`create-spdx`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/create-spdx.bbclass) | From the three variables below. Read for every distro. |
| [`sanity.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/conf/sanity.conf) | [`sanity`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/sanity.bbclass) | Always added. |

Two more classes depend on what you build: [`multilib.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/conf/multilib.conf) adds [`multilib_global`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/multilib_global.bbclass) when `local.conf` includes it, and the `poky-bleeding` distro adds the [`poky-bleeding`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta-poky/classes/poky-bleeding.bbclass) class.

On the command line, `bitbake -r file.conf` reads an extra file before all of these, and `-R file.conf` after them.

#### The three variables behind it

Most of the list comes from one line in [`defaultsetup.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/conf/distro/defaultsetup.conf):

```bitbake
USER_CLASSES ?= ""
PACKAGE_CLASSES ?= "package_ipk"
INHERIT_DISTRO ?= "debian devshell sstate license remove-libtool create-spdx"
INHERIT += "${PACKAGE_CLASSES} ${USER_CLASSES} ${INHERIT_DISTRO}"
```

All three use `?=`, so the first file to set one decides:

| Variable | Meant for | Value in poky |
|---|---|---|
| `PACKAGE_CLASSES` | Package formats. The first one is used to build images. | `package_rpm`, set in [`poky.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta-poky/conf/distro/poky.conf). Without a distro it is `package_ipk`. |
| `USER_CLASSES` | Optional extras chosen per build | `buildstats`, set in the default `local.conf`. Empty if your `local.conf` does not set it. |
| `INHERIT_DISTRO` | Classes the distro wants for every recipe | The default above. A distro can replace it. |

#### What each class does

| Class | Purpose |
|---|---|
| [`package_rpm`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/package_rpm.bbclass) | Splits the output into packages and writes RPMs |
| [`buildstats`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/buildstats.bbclass) | Records build times and resource use |
| [`debian`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/debian.bbclass) | Renames library packages the Debian way, such as `libz1` |
| [`devshell`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/devshell.bbclass) | `do_devshell` and `do_pydevshell` |
| [`sstate`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/sstate.bbclass) | The shared state cache |
| [`license`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/license.bbclass) | Collects licence texts, with `do_populate_lic` |
| [`remove-libtool`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/remove-libtool.bbclass) | Deletes `.la` files after `do_install` |
| [`create-spdx`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/create-spdx.bbclass) | Writes the software bill of materials |
| [`uninative`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/uninative.bbclass) | A common libc, so native tools can be shared between hosts |
| [`poky-sanity`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta-poky/classes/poky-sanity.bbclass) | Checks and updates poky's own configuration files |
| [`sanity`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/sanity.bbclass) | Checks the host and the configuration before a build |

#### From the list to loaded classes

- **Order:** BitBake loads `base`, then the list from left to right. A later class can override what an earlier one set.
- **Duplicates:** a class is loaded only the first time. [`create-spdx`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/create-spdx.bbclass) is listed twice and loaded once.
- **Nested classes:** these classes inherit others. The 12 entries above, together with `base`, load 27 classes. [`package_rpm`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/package_rpm.bbclass), for example, brings in [`package`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/package.bbclass), [`packagedata`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/packagedata.bbclass) and [`insane`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/insane.bbclass).
- **Where a class is searched:** `classes-global`, then `classes`, in the directories of `BBPATH`. A class in `classes-recipe`, such as [`autotools`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-recipe/autotools.bbclass), cannot be used here and stops BitBake with "Could not inherit file".
- **Timing:** the list is read once, before any class is loaded. Changing `INHERIT` in a class or a recipe has no effect.

#### Changing the list

These go in `local.conf` or the distro file:

| To | Use |
|---|---|
| Add a class | `INHERIT += "rm_work"` |
| Add it at the very end | `INHERIT:append = " rm_work"` |
| Remove a class | `INHERIT:remove = "create-spdx"` |
| Change the package format | `PACKAGE_CLASSES = "package_ipk"` |
| Turn off the optional extras | `USER_CLASSES = ""` |

- `:remove` takes out every copy, wherever it came from. Removing [`create-spdx`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/create-spdx.bbclass) from `INHERIT_DISTRO` alone is not enough, because [`poky.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta-poky/conf/distro/poky.conf) adds it a second time.
- `INHERIT = "..."` in `local.conf` does not clear the list, because the files read later still add to it. In a distro file it does drop what `local.conf` added, so use `+=` there.

`bitbake-getvar INHERIT` shows the final list and which file and line added each part.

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
