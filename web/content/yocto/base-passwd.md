+++
title = 'base-passwd'
weight = 2
+++

# base-passwd

Version 3.6.6, in the image. Read from poky commit [`d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1`](https://github.com/yoctoproject/poky/tree/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1) (walnascar, 5.2.4).

`base-passwd` provides the initial `/etc/passwd` and `/etc/group`, both in the image and in the sysroots of recipes that create users. The source is Debian's package of the same name, which also contains `update-passwd`, a small C tool that syncs an existing system with the master files.

## The recipe

[`meta/recipes-core/base-passwd/base-passwd_3.6.6.bb`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/base-passwd/base-passwd_3.6.6.bb), in file order. Checksums are shortened.

### Metadata

```bitbake
SUMMARY = "Base system master password/group files"
DESCRIPTION = "The master copies of the user database files ..."
HOMEPAGE = "https://launchpad.net/base-passwd"
SECTION = "base"
LICENSE = "GPL-2.0-only"
LIC_FILES_CHKSUM = "file://COPYING;md5=..."
```

- `SUMMARY`, `DESCRIPTION`, `HOMEPAGE`, `SECTION`: descriptive package metadata.
- `LICENSE`, `LIC_FILES_CHKSUM`: the build complains if upstream's `COPYING` changes.

### Source

```bitbake
SRC_URI = "https://launchpad.net/debian/+archive/primary/+files/${BPN}_${PV}.tar.xz \
           file://0001-Add-a-shutdown-group.patch \
           file://0002-Use-bin-sh-instead-of-bin-bash-for-the-root-user.patch \
           file://0003-Remove-for-root-since-we-do-not-have-an-etc-shadow.patch \
           file://0004-Add-an-input-group-for-the-dev-input-devices.patch \
           file://0005-Add-kvm-group.patch \
           file://0007-Add-wheel-group.patch \
           file://0001-base-passwd-Add-the-sgx-group.patch \
           "
SRC_URI[sha256sum] = "..."
UPSTREAM_CHECK_URI = "${DEBIAN_MIRROR}/main/b/base-passwd/"
S = "${WORKDIR}/work"
```

- Tarball: Debian's source package. `BPN` is the name without prefixes or suffixes such as `lib32-`.
- Patches: they only edit `passwd.master` and `group.master`, and apply in the order listed. The `sgx` patch comes last because its context lines include the `kvm` group added by 0005.
- `UPSTREAM_CHECK_URI`: where the version check looks for new releases, because the Launchpad URL is static and goes stale.
- `S`: the tarball unpacks to `work/`, not the default `${BPN}-${PV}`.

### Configuration

```bitbake
PACKAGECONFIG = "${@bb.utils.filter('DISTRO_FEATURES', 'selinux', d)}"
PACKAGECONFIG[selinux] = "--enable-selinux, --disable-selinux, libselinux"
inherit autotools
EXTRA_OECONF += "--disable-debconf --disable-docs"
NOLOGIN ?= "${base_sbindir}/nologin"
```

- `PACKAGECONFIG`: becomes `selinux` if the distro has that feature, otherwise empty.
- `PACKAGECONFIG[selinux]`: the flag if on, the flag if off, and the extra `DEPENDS` if on.
- `inherit autotools`: supplies configure and compile. Its install step is replaced below.
- `EXTRA_OECONF`: turns off debconf (Debian's prompt system) and the docs build.
- `NOLOGIN`: a recipe variable, used by `sed` below. `?=` lets it be overridden.

### do_install: the tool and its man pages

```bitbake
do_install () {
	install -d -m 755 ${D}${sbindir}
	install -o root -g root -p -m 755 ${B}/update-passwd ${D}${sbindir}/
	install -d -m 755 ${D}${mandir}/man8 ${D}${mandir}/pl/man8
	install -p -m 644 ${S}/man/update-passwd.8 ${D}${mandir}/man8/
	install -p -m 644 ${S}/man/update-passwd.pl.8 \
		${D}${mandir}/pl/man8/update-passwd.8
	gzip -9 ${D}${mandir}/man8/* ${D}${mandir}/pl/man8/*
```

- `update-passwd`: the only compiled program, so it comes from the build directory `${B}`. Everything else comes from `${S}`.
- Man pages: English and Polish, compressed. The Polish one loses its `.pl` suffix because its directory gives the language.

### do_install: the master files

```bitbake
	install -d -m 755 ${D}${datadir}/base-passwd
	install -o root -g root -p -m 644 ${S}/passwd.master ${D}${datadir}/base-passwd/
	sed -i 's#:/root:#:${ROOT_HOME}:#' ${D}${datadir}/base-passwd/passwd.master
	sed -i 's#/usr/sbin/nologin#${NOLOGIN}#' ${D}${datadir}/base-passwd/passwd.master
	install -o root -g root -p -m 644 ${S}/group.master ${D}${datadir}/base-passwd/
```

- The files go to `/usr/share/base-passwd`, not `/etc`.
- First `sed`: sets root's home directory.
- Second `sed`: changes the nologin path to `/sbin/nologin`. The `#` delimiter avoids escaping the slashes.

### do_install: documentation

```bitbake
	install -d -m 755 ${D}${docdir}/${BPN}
	install -p -m 644 ${S}/debian/changelog ${D}${docdir}/${BPN}/
	gzip -9 ${D}${docdir}/${BPN}/*
	install -p -m 644 ${S}/README ${D}${docdir}/${BPN}/
	install -p -m 644 ${S}/debian/copyright ${D}${docdir}/${BPN}/
}
```

`gzip` runs before the last two copies, so only the changelog is compressed.

### The sysroot script

```bitbake
basepasswd_sysroot_postinst() {
#!/bin/sh -e

# Install passwd.master and group.master to sysconfdir
install -d -m 755 ${STAGING_DIR_TARGET}${sysconfdir}
for i in passwd group; do
	install -p -m 644 ${STAGING_DIR_TARGET}${datadir}/base-passwd/\$i.master \
		${STAGING_DIR_TARGET}${sysconfdir}/\$i
done

# Run any useradd postinsts
for script in ${STAGING_DIR_TARGET}${bindir}/postinst-useradd-*; do
	if [ -f \$script ]; then
		\$script
	fi
done
}
```

This is never called as a function; its body is used as the text of a script.

- First loop: copies the master files to `/etc/passwd` and `/etc/group` in the sysroot of the recipe being built.
- Second loop: runs the scripts staged by [`useradd.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/useradd.bbclass), which may have been waiting for `/etc/passwd`. `[ -f ]` covers the case where the glob matches nothing.
- `\$`: keeps the variable literal while the script is written out by the next function.

### Staging the script

```bitbake
SYSROOT_DIRS += "${sysconfdir}"
SYSROOT_PREPROCESS_FUNCS += "base_passwd_tweaksysroot"

base_passwd_tweaksysroot () {
	mkdir -p ${SYSROOT_DESTDIR}${bindir}
	dest=${SYSROOT_DESTDIR}${bindir}/postinst-${PN}
	echo "${basepasswd_sysroot_postinst}" > $dest
	chmod 0755 $dest
}
```

- `SYSROOT_DIRS`: also stages `/etc`. `do_install` puts nothing there, so it appears to have no effect.
- `SYSROOT_PREPROCESS_FUNCS`: runs the function during `do_populate_sysroot`.
- The function writes the text above to `/usr/bin/postinst-base-passwd`. [`staging.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/staging.bbclass) runs any `/usr/bin/postinst-*` file when it fills a sysroot.

### Generating the preinst

```bitbake
python populate_packages:prepend() {
    f = open(d.expand("${STAGING_DATADIR}/base-passwd/passwd.master"), 'r')
    passwd = "".join(f.readlines())
    f.close()
    f = open(d.expand("${STAGING_DATADIR}/base-passwd/group.master"), 'r')
    group = "".join(f.readlines())
    f.close()

    preinst = """#!/bin/sh
mkdir -p $D${sysconfdir}
if [ ! -e $D${sysconfdir}/passwd ]; then
\tcat << 'EOF' > $D${sysconfdir}/passwd
""" + passwd + """EOF
fi
if [ ! -e $D${sysconfdir}/group ]; then
\tcat << 'EOF' > $D${sysconfdir}/group
""" + group + """EOF
fi
"""
    d.setVar(d.expand('pkg_preinst:${PN}'), preinst)
}

addtask do_package after do_populate_sysroot
```

- `:prepend`: runs at the start of `populate_packages`, within `do_package`.
- The two reads: load the master files, already edited by `sed`, from the recipe's own sysroot.
- `$D`: the rootfs path during image creation, and empty on a running device.
- `[ ! -e ... ]`: never overwrites existing files.
- `'EOF'` in quotes: the shell writes the contents unmodified.
- `d.setVar`: makes this the preinst of the main package.
- `addtask`: `do_package` does not normally wait for `do_populate_sysroot`. Here it must, or the files read above would not be there.

### Packaging

```bitbake
ALLOW_EMPTY:${PN} = "1"

PACKAGES =+ "${PN}-update"
FILES:${PN}-update = "${sbindir}/* ${datadir}/${PN}"

pkg_postinst:${PN}-update () {
#!/bin/sh
if [ -n "$D" ]; then
	exit 0
fi
${sbindir}/update-passwd
}
```

- `ALLOW_EMPTY`: the main package has a preinst but no files, so it would otherwise not be created.
- `PACKAGES =+`: prepends, so `-update` claims its files before the main package can.
- `FILES`: `update-passwd` and the master files. Man pages and docs go to `-doc`.
- `pkg_postinst`: does nothing during image creation. On a device, it syncs the existing accounts with the master files.

## Dependencies

**Build time.** The recipe sets no `DEPENDS` of its own. The classes add:

- `autoconf-native`, `automake-native`, `libtool-native` and `libtool-cross`, from [`autotools.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-recipe/autotools.bbclass)
- the cross compiler, compiler runtime and libc, from [`base.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/base.bbclass)
- `xz-native` for `do_unpack`, because the source is a `.tar.xz`
- `libselinux`, only if `selinux` is in `DISTRO_FEATURES`; poky does not set it

**Runtime.** The recipe sets no `RDEPENDS` or `RRECOMMENDS`. The compiled `update-passwd` is in `base-passwd-update`, so any automatic libc dependency lands on that package and not on `base-passwd`.

**Pulled in by.** `packagegroup-core-boot` lists it in `RDEPENDS`, and so does `sysvinit`, which also has it in `DEPENDS`. [`useradd.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/useradd.bbclass) adds it to `DEPENDS` for target recipes and to `RDEPENDS` of each package in `USERADD_PACKAGES`.

## An empty package with a preinst

The main package contains no files, hence `ALLOW_EMPTY`. The full text of both master files is embedded in its preinst script, which writes `/etc/passwd` and `/etc/group` if they do not exist yet. They have to be there before the preinst scripts of other packages call `useradd` and `groupadd`, and a package's own files may not be unpacked when its preinst runs.

To build that script, `do_package` reads the master files back from the recipe's own sysroot. That explains the unusual `addtask do_package after do_populate_sysroot`.

Because of the existence check, upgrading `base-passwd` on a running device never changes its accounts. `base-passwd-update` is the package for that: it ships `update-passwd` and the master files, and runs the tool in its postinst, on the target only.

## Users in the build sysroot

`base_passwd_tweaksysroot` stages a `postinst-base-passwd` script in the sysroot. When another recipe's sysroot is populated, the script installs the master files as `/etc/passwd` and `/etc/group` there, then runs any `postinst-useradd-*` scripts. This lets `do_install` in a `useradd` recipe refer to its users by name, for example with `chown`.

`base-passwd` is in `SIGGEN_EXCLUDERECIPES_ABISAFE` in [`meta/conf/layer.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/conf/layer.conf), so changing it does not trigger a rebuild of the target recipes that depend on it. Images are the exception and are rebuilt.

## What the patches change

- Root's shell becomes `/bin/sh`, since minimal images may not have bash.
- Root's password field changes from `*` to empty.
- Extra groups: `input` (19), `kvm` (47), `sgx` (48), `shutdown` (70) and `wheel` (80).

The `sgx` group is a static entry for a reason given in its patch: udev needs the group, but adding it with `groupadd` would bring shadow's `login` into the image, and that fails on kernels built without `CONFIG_MULTIUSER`.

## Root password

The empty root password is only the starting point. [`rootfs-postcommands.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-recipe/rootfs-postcommands.bbclass) runs `zap_empty_root_password`, which puts the `*` back, unless `IMAGE_FEATURES` contains `empty-root-password`. The default `local.conf` enables it, together with `allow-empty-password` and `allow-root-login`, so root logs in without a password. These three replace the `debug-tweaks` feature, which was removed. Leaving out `empty-root-password` for production locks the root password until one is set, for example with `extrausers`.

## Customising

`do_install` rewrites two values in `passwd.master`: root's home directory comes from `ROOT_HOME` (`/home/root` by default, `/root` with the systemd init manager include) and the `nologin` path from `NOLOGIN`. `ROOT_HOME` belongs in the distro configuration or `local.conf`, because other recipes use it too.

For a new system user, [`useradd.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/useradd.bbclass) in the recipe that needs it is usually a better fit than another patch here.
