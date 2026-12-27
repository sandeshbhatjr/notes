+++
title = 'base-passwd'
weight = 2
+++

# base-passwd

Version 3.6.8, in the image. Read from poky commit `682da15addebe9292c26e9d0f3877fd2712fa7b5` (scarthgap).

`base-passwd` provides the initial `/etc/passwd` and `/etc/group`, both in the image and in the sysroots of recipes that create users. The source is Debian's package of the same name, which also contains `update-passwd`, a small C tool that syncs an existing system with the master files.

## The recipe

`meta/recipes-core/base-passwd/base-passwd_3.6.8.bb`, trimmed:

```bitbake
SRC_URI = "https://launchpad.net/debian/.../${BPN}_${PV}.tar.xz \
           file://0001-Add-a-shutdown-group.patch \
           ..."
PACKAGECONFIG = "${@bb.utils.filter('DISTRO_FEATURES', 'selinux', d)}"
inherit autotools
EXTRA_OECONF += "--disable-debconf --disable-docs"
NOLOGIN ?= "${base_sbindir}/nologin"
...
SYSROOT_PREPROCESS_FUNCS += "base_passwd_tweaksysroot"

python populate_packages:prepend() {
    f = open(d.expand("${STAGING_DATADIR}/base-passwd/passwd.master"), 'r')
    ...
    preinst = """#!/bin/sh
mkdir -p $D${sysconfdir}
if [ ! -e $D${sysconfdir}/passwd ]; then
\tcat << 'EOF' > $D${sysconfdir}/passwd
""" + passwd + """EOF
fi
..."""
    d.setVar(d.expand('pkg_preinst:${PN}'), preinst)
}
addtask do_package after do_populate_sysroot

ALLOW_EMPTY:${PN} = "1"
PACKAGES =+ "${PN}-update"
FILES:${PN}-update = "${sbindir}/* ${datadir}/${PN}"
```

## Dependencies

**Build time.** The recipe sets no `DEPENDS` of its own. The classes add:

- `autoconf-native`, `automake-native`, `libtool-native` and `libtool-cross`, from `autotools.bbclass`
- the cross compiler, compiler runtime and libc, from `base.bbclass`
- `xz-native` for `do_unpack`, because the source is a `.tar.xz`
- `libselinux`, only if `selinux` is in `DISTRO_FEATURES`; poky does not set it

**Runtime.** The recipe sets no `RDEPENDS` or `RRECOMMENDS`. The compiled `update-passwd` is in `base-passwd-update`, so any automatic libc dependency lands on that package and not on `base-passwd`.

**Pulled in by.** `packagegroup-core-boot` lists it in `RDEPENDS`, and so does `sysvinit`, which also has it in `DEPENDS`. `useradd.bbclass` adds it to `DEPENDS` for target recipes and to `RDEPENDS` of each package in `USERADD_PACKAGES`.

## An empty package with a preinst

The main package contains no files, hence `ALLOW_EMPTY`. The full text of both master files is embedded in its preinst script, which writes `/etc/passwd` and `/etc/group` if they do not exist yet. They have to be there before the preinst scripts of other packages call `useradd` and `groupadd`, and a package's own files may not be unpacked when its preinst runs.

To build that script, `do_package` reads the master files back from the recipe's own sysroot. That explains the unusual `addtask do_package after do_populate_sysroot`.

Because of the existence check, upgrading `base-passwd` on a running device never changes its accounts. `base-passwd-update` is the package for that: it ships `update-passwd` and the master files, and runs the tool in its postinst, on the target only.

## Users in the build sysroot

`base_passwd_tweaksysroot` stages a `postinst-base-passwd` script in the sysroot. When another recipe's sysroot is populated, the script installs the master files as `/etc/passwd` and `/etc/group` there, then runs any `postinst-useradd-*` scripts. This lets `do_install` in a `useradd` recipe refer to its users by name, for example with `chown`.

`base-passwd` is in `SIGGEN_EXCLUDERECIPES_ABISAFE` in `meta/conf/layer.conf`, so changing it does not trigger a rebuild of the target recipes that depend on it. Images are the exception and are rebuilt.

## What the patches change

- Root's shell becomes `/bin/sh`, since minimal images may not have bash.
- Root's password field changes from `*` to empty.
- Extra groups: `input` (19), `kvm` (47), `sgx` (48), `shutdown` (70) and `wheel` (80).

The `sgx` group is a static entry for a reason given in its patch: udev needs the group, but adding it with `groupadd` would bring shadow's `login` into the image, and that fails on kernels built without `CONFIG_MULTIUSER`.

## Root password

The empty root password is only the starting point. `rootfs-postcommands.bbclass` runs `zap_empty_root_password`, which puts the `*` back, unless `IMAGE_FEATURES` contains `debug-tweaks` or `empty-root-password`. The default `local.conf` enables `debug-tweaks`, so root logs in without a password. Removing it for production locks the root password until one is set, for example with `extrausers`.

## Customising

`do_install` rewrites two values in `passwd.master`: root's home directory comes from `ROOT_HOME` (`/home/root` by default, `/root` with the systemd init manager include) and the `nologin` path from `NOLOGIN`. `ROOT_HOME` belongs in the distro configuration or `local.conf`, because other recipes use it too.

For a new system user, `useradd.bbclass` in the recipe that needs it is usually a better fit than another patch here.
