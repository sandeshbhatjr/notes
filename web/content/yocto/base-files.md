+++
title = 'base-files'
weight = 1
+++

# base-files

Version 3.0.14, in the image. Read from poky commit `682da15addebe9292c26e9d0f3877fd2712fa7b5` (scarthgap).

`base-files` creates the root filesystem skeleton: the top-level directories, the `/var` symlinks and a handful of files in `/etc`. It compiles nothing; every source is a local file next to the recipe.

## The recipe

`meta/recipes-core/base-files/base-files_3.0.14.bb`, trimmed:

```bitbake
SRC_URI = "file://rotation file://nsswitch.conf ... file://fstab ..."
S = "${WORKDIR}"
INHIBIT_DEFAULT_DEPS = "1"

dirs1777 = "/tmp ${localstatedir}/volatile/tmp"
dirs555 = "/sys /proc"
dirs755 = "/boot /dev ${base_bindir} ${base_sbindir} ${base_libdir} ..."
volatiles = "${@'log' if oe.types.boolean('${VOLATILE_LOG_DIR}') else ''} tmp"

hostname = "${MACHINE}"

do_install () {
	...
	for d in ${volatiles}; do
		ln -sf volatile/$d ${D}${localstatedir}/$d
	done
	ln -snf ../run ${D}${localstatedir}/run
	ln -snf ../run/lock ${D}${localstatedir}/lock
	...
}

SYSROOT_DIRS += "${sysconfdir}/skel"
PACKAGES = "${PN}-doc ${PN} ${PN}-dev ${PN}-dbg"
FILES:${PN} = "/"
PACKAGE_ARCH = "${MACHINE_ARCH}"
INSANE_SKIP:${PN} += "empty-dirs"
```

## Dependencies

**Build time.** The recipe sets no `DEPENDS`, inherits no class explicitly, and `INHIBIT_DEFAULT_DEPS` drops the cross compiler, compiler runtime and libc that `base.bbclass` would add. What remains is mainly task dependencies from the globally inherited classes:

- `virtual/fakeroot-native` (pseudo) for `do_install` and packaging, from `base.bbclass`
- `rpm-native`, `dwarfsrcfiles-native` and `file-native` for `do_package`, from `package.bbclass`
- `rpm-native` again for `do_package_write_rpm`, since poky defaults to `package_rpm`

**Runtime.** The recipe sets no `RDEPENDS` or `RRECOMMENDS`.

**Pulled in by.** `packagegroup-core-boot` lists it in `RDEPENDS`. Other recipes need it too: `useradd.bbclass` adds it to `DEPENDS` for target recipes, and to `RDEPENDS` of each package in `USERADD_PACKAGES`, because `/etc/skel` lives here. That is also why the recipe adds `/etc/skel` to `SYSROOT_DIRS`. `bash` has a runtime dependency on it as well.

## /var symlinks and volatile storage

`/var/log` and `/var/tmp` are links into `/var/volatile`, which the stock `fstab` mounts as tmpfs, so logs do not survive a reboot. `/var/run` and `/var/lock` point into `/run`, also a tmpfs. With sysvinit, the directories behind these links are listed in the `volatiles` file of `initscripts` and created at boot.

`VOLATILE_LOG_DIR = "no"` makes `/var/log` a real directory. It has to be set globally (distro or `local.conf`) and not in a `base-files` bbappend, because `initscripts` reads it too, and `bitbake.conf` uses it to choose the permissions table (`fs-perms.txt` or `fs-perms-persistent-log.txt`).

## Hostname

The hostname defaults to `${MACHINE}`. It is written to `/etc/hostname` and added to `/etc/hosts` as `127.0.1.1`. To change it without a bbappend:

```bitbake
hostname:pn-base-files = "my-host-name"
```

An empty value means no `/etc/hostname` is written, which suits systems that get their name dynamically.

## Packaging details

- `FILES:${PN} = "/"` claims everything, so `${PN}-doc` has to come first in `PACKAGES` to get its files.
- `PACKAGE_ARCH` is the machine architecture, which fits the machine-specific hostname and `fstab`.
- `base-files` is in `SIGGEN_EXCLUDERECIPES_ABISAFE` in `meta/conf/layer.conf`, so changing it does not trigger a rebuild of the target recipes that depend on it. Images are the exception and are rebuilt.

## Customising fstab

The stock `fstab` says in its first line that you probably want a machine-specific one. The usual way is a bbappend that prepends to `FILESEXTRAPATHS` and ships its own `fstab`:

```bitbake
# base-files_%.bbappend
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"
```
