+++
title = 'base-files'
weight = 1
+++

# base-files

Version 3.0.14, in the image. Read from poky commit [`d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1`](https://github.com/yoctoproject/poky/tree/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1) (walnascar, 5.2.4).

`base-files` creates the root filesystem skeleton: the top-level directories, the `/var` symlinks and a handful of files in `/etc`. It compiles nothing; every source is a local file next to the recipe.

## The recipe

[`meta/recipes-core/base-files/base-files_3.0.14.bb`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/base-files/base-files_3.0.14.bb), in file order. Checksums are shortened.

### Metadata

```bitbake
SUMMARY = "Miscellaneous files for the base system"
DESCRIPTION = "The base-files package creates the basic system directory structure ..."
SECTION = "base"
LICENSE = "GPL-2.0-only"
LIC_FILES_CHKSUM = "file://licenses/GPL-2;md5=..."
```

- `SUMMARY`, `DESCRIPTION`, `SECTION`: descriptive package metadata.
- `LICENSE`, `LIC_FILES_CHKSUM`: there is no upstream tarball, so the licence text is shipped next to the recipe and checked from there.

### Sources

```bitbake
SRC_URI = "file://rotation \
           file://nsswitch.conf \
           file://motd \
           file://hosts \
           file://host.conf \
           file://profile \
           file://shells \
           file://fstab \
           file://issue.net \
           file://issue \
           file://share/dot.bashrc \
           file://share/dot.profile \
           file://licenses/GPL-2 \
           "
SRC_URI:append:libc-glibc = "${@bb.utils.contains('DISTRO_FEATURES', 'systemd systemd-resolved', ' file://0001-add-nss-resolve-to-nsswitch.patch', '', d)}"
S = "${WORKDIR}/sources"
UNPACKDIR = "${S}"
INHIBIT_DEFAULT_DEPS = "1"
```

- `SRC_URI`: local files only. Any of them can be replaced from a bbappend. `motd`, `issue` and `issue.net` are empty files.
- `SRC_URI:append:libc-glibc`: on glibc, and only with both `systemd` and `systemd-resolved` in `DISTRO_FEATURES`, patches [`nsswitch.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/base-files/base-files/nsswitch.conf) to use `nss-resolve`.
- `S`, `UNPACKDIR`: there is no archive to unpack, so the local files go straight into the source directory. `S = "${WORKDIR}"`, the old way to do this, is now an error.
- `INHIBIT_DEFAULT_DEPS`: nothing is compiled, so no toolchain or libc is needed.

### Directory lists

```bitbake
docdir:append = "/${P}"
dirs1777 = "/tmp ${localstatedir}/${@bb.utils.contains('FILESYSTEM_PERMS_TABLES', 'files/fs-perms-volatile-tmp.txt', 'volatile/', '', d)}tmp"
dirs2775 = ""
dirs555 = "/sys /proc"
dirs755 = "/boot /dev ${base_bindir} ${base_sbindir} ${base_libdir} \
           ${sysconfdir} ${sysconfdir}/default \
           ${sysconfdir}/skel ${nonarch_base_libdir} /mnt ${ROOT_HOME} /run \
           ...
           ${localstatedir}/${@bb.utils.contains('FILESYSTEM_PERMS_TABLES', 'files/fs-perms-volatile-log.txt', 'volatile/', '', d)}log \
           /home ${prefix}/src ${localstatedir}/local \
           /media"
dirs755-lsb = "/srv ${prefix}/local ${prefix}/local/bin ..."
dirs2775-lsb = "/var/mail"
volatiles = "${@bb.utils.contains('FILESYSTEM_PERMS_TABLES', 'files/fs-perms-volatile-log.txt', 'log', '', d)} \
             ${@bb.utils.contains('FILESYSTEM_PERMS_TABLES', 'files/fs-perms-volatile-tmp.txt', 'tmp', '', d)}"
```

- `docdir:append`: makes the doc directory `/usr/share/doc/base-files-3.0.14`.
- `dirsNNNN`: plain recipe variables named after the mode their directories get. `1777` is world-writable with the sticky bit; `2775` is setgid, and empty by default.
- The inline Python creates `/var/volatile/log` or `/var/log`, and `/var/volatile/tmp` or `/var/tmp`. It checks whether the matching file is in `FILESYSTEM_PERMS_TABLES`; both are by default.
- `dirs755-lsb`, `dirs2775-lsb`: extra directories, used only with the `linuxstdbase` override.
- `volatiles`: names in `/var` that become links into `/var/volatile`, by default `log` and `tmp`.

### Other variables

```bitbake
conffiles = "${sysconfdir}/debian_version ${sysconfdir}/host.conf ..."
hostname = "${MACHINE}"
BASEFILESISSUEINSTALL ?= "do_install_basefilesissue"
```

- `conffiles`: not used anywhere in the recipe. The list that counts is the uppercase `CONFFILES` at the end.
- `hostname`: written to `/etc/hostname`.
- `BASEFILESISSUEINSTALL`: the name of the function that installs `issue` and `issue.net`. A distro can point it at its own function.

### do_install: directories and links

```bitbake
do_install () {
	for d in ${dirs555}; do
		install -m 0555 -d ${D}$d
	done
	for d in ${dirs755}; do
		install -m 0755 -d ${D}$d
	done
	for d in ${dirs1777}; do
		install -m 1777 -d ${D}$d
	done
	for d in ${dirs2775}; do
		install -m 2775 -d ${D}$d
	done
	for d in ${volatiles}; do
		ln -sf volatile/$d ${D}${localstatedir}/$d
	done

	ln -snf ../run ${D}${localstatedir}/run
	ln -snf ../run/lock ${D}${localstatedir}/lock
```

- The first four loops create each list with its mode.
- The `volatiles` loop creates `/var/log -> volatile/log` and `/var/tmp -> volatile/tmp`. The links are relative, so they also resolve inside an unbooted rootfs.
- The last two lines create `/var/run -> ../run` and `/var/lock -> ../run/lock`. `-n` stops `ln` from following a link that already exists.

### do_install: files in /etc

```bitbake
	install -m 0644 ${S}/hosts ${D}${sysconfdir}/hosts
	${BASEFILESISSUEINSTALL}

	rotation=`cat ${S}/rotation`
	if [ "$rotation" != "0" ]; then
		install -m 0644 ${S}/rotation ${D}${sysconfdir}/rotation
	fi

	install -m 0644 ${S}/fstab ${D}${sysconfdir}/fstab
	install -m 0644 ${S}/profile ${D}${sysconfdir}/profile
	sed -i 's#ROOTHOME#${ROOT_HOME}#' ${D}${sysconfdir}/profile
	sed -i 's#@BINDIR@#${bindir}#g' ${D}${sysconfdir}/profile
	install -m 0644 ${S}/shells ${D}${sysconfdir}/shells
	install -m 0755 ${S}/share/dot.profile ${D}${sysconfdir}/skel/.profile
	install -m 0755 ${S}/share/dot.bashrc ${D}${sysconfdir}/skel/.bashrc
	install -m 0644 ${S}/host.conf ${D}${sysconfdir}/host.conf
	install -m 0644 ${S}/motd ${D}${sysconfdir}/motd

	ln -sf /proc/mounts ${D}${sysconfdir}/mtab
```

- `${BASEFILESISSUEINSTALL}`: expands to the function name, so this line is a function call.
- `rotation`: the screen rotation, read by the `psplash` init script. The stock value is `0`, so the file is not installed.
- First `sed`: `profile` adds the `sbin` directories to `PATH` when `$HOME` is root's home.
- Second `sed`: `profile` defines its own `resize` function when `${bindir}/resize` is missing.
- `shells`: lists only `/bin/sh`.
- `skel`: the default dotfiles `useradd` copies into new home directories.
- `mtab`: a link to `/proc/mounts`, so it always matches the kernel's view.

### do_install: hostname and IPv6

```bitbake
	if [ "${hostname}" ]; then
		echo ${hostname} > ${D}${sysconfdir}/hostname
		echo "127.0.1.1 ${hostname}" >> ${D}${sysconfdir}/hosts
	fi

	if ${@bb.utils.contains('DISTRO_FEATURES', 'ipv6', 'false', 'true', d)}; then
		sed -i '/^::1/s/ localhost//' ${D}${sysconfdir}/hosts
	fi
}

do_install:append:libc-glibc () {
	install -m 0644 ${S}/nsswitch.conf ${D}${sysconfdir}/nsswitch.conf
}
```

- First `if`: skipped when `hostname` is empty.
- Second `if`: BitBake expands the condition to the command `true` or `false`. Without the `ipv6` distro feature, `localhost` is removed from the `::1` line so it resolves to `127.0.0.1` only.
- The append: [`nsswitch.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/base-files/base-files/nsswitch.conf) is installed for glibc only.

### The login banner

```bitbake
DISTRO_VERSION[vardepsexclude] += "DATE"
do_install_basefilesissue () {
	install -m 644 ${S}/issue*  ${D}${sysconfdir}
	if [ -n "${DISTRO_NAME}" ]; then
		printf "${DISTRO_NAME} " >> ${D}${sysconfdir}/issue
		printf "${DISTRO_NAME} " >> ${D}${sysconfdir}/issue.net
		if [ -n "${DISTRO_VERSION}" ]; then
			distro_version_nodate="${@d.getVar('DISTRO_VERSION').replace('snapshot-${DATE}','snapshot').replace('${DATE}','')}"
			printf "%s " $distro_version_nodate >> ${D}${sysconfdir}/issue
			printf "%s " $distro_version_nodate >> ${D}${sysconfdir}/issue.net
		fi
		printf "\\\n \\\l\n" >> ${D}${sysconfdir}/issue
		echo >> ${D}${sysconfdir}/issue
		echo "%h"    >> ${D}${sysconfdir}/issue.net
		echo >> ${D}${sysconfdir}/issue.net
	fi
}
do_install_basefilesissue[vardepsexclude] += "DATE"
```

- `install`: copies the two empty files, which the rest of the function appends to.
- `DISTRO_NAME`, `DISTRO_VERSION`: the distro name and version at the start of the banner.
- `distro_version_nodate`: strips the build date from snapshot versions.
- `\\\n \\\l`: ends up in `/etc/issue` as `\n \l`, which getty replaces with the hostname and the tty.
- `%h`: the hostname placeholder for network logins, in `issue.net`.
- The two `vardepsexclude` flags: keep `DATE` out of the task signature, so the recipe is not rebuilt every day.

### LSB directories

```bitbake
do_install:append:linuxstdbase() {
	for d in ${dirs755-lsb}; do
		install -m 0755 -d ${D}$d
	done
	for d in ${dirs2775-lsb}; do
		install -m 2775 -d ${D}$d
	done
}
```

Creates the two `-lsb` lists. It has no effect unless a distro adds `linuxstdbase` to its overrides.

### Sysroot and packaging

```bitbake
SYSROOT_DIRS += "${sysconfdir}/skel"

PACKAGES = "${PN}-doc ${PN} ${PN}-dev ${PN}-dbg"
FILES:${PN} = "/"
FILES:${PN}-doc = "${docdir} ${datadir}/common-licenses"

PACKAGE_ARCH = "${MACHINE_ARCH}"

CONFFILES:${PN} = "${sysconfdir}/fstab ${@['', '${sysconfdir}/hostname ${sysconfdir}/hosts'][(d.getVar('hostname') != '')]} ${sysconfdir}/shells"
CONFFILES:${PN} += "${sysconfdir}/motd ${sysconfdir}/nsswitch.conf ${sysconfdir}/profile"

INSANE_SKIP:${PN} += "empty-dirs"
```

- `SYSROOT_DIRS`: `/etc` is not staged by default; recipes that create users need `skel`.
- `PACKAGES`, `FILES`: the main package claims everything, so `-doc` is listed before it.
- `PACKAGE_ARCH`: the contents depend on the machine, starting with the hostname.
- `CONFFILES`: files the package manager treats as configuration on upgrade. The Python expression uses the comparison as a list index, so `hostname` and `hosts` are included only when a hostname is set.
- `INSANE_SKIP`: the `empty-dirs` check expects `/var/volatile`, among others, to be empty. This recipe creates `tmp` and `log` in it.

## Dependencies

**Build time.** The recipe sets no `DEPENDS`, inherits no class explicitly, and `INHIBIT_DEFAULT_DEPS` drops the cross compiler, compiler runtime and libc that [`base.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/base.bbclass) would add. What remains is mainly task dependencies from the globally inherited classes:

- `virtual/fakeroot-native` (pseudo) for `do_install` and packaging, from [`base.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/base.bbclass)
- `rpm-native`, `dwarfsrcfiles-native` and `file-native` for `do_package`, from [`package.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/package.bbclass)
- `rpm-native` again for `do_package_write_rpm`, since poky defaults to `package_rpm`

**Runtime.** The recipe sets no `RDEPENDS` or `RRECOMMENDS`.

**Pulled in by.** `packagegroup-core-boot` lists it in `RDEPENDS`. Other recipes need it too: [`useradd.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/useradd.bbclass) adds it to `DEPENDS` for target recipes, and to `RDEPENDS` of each package in `USERADD_PACKAGES`, because `/etc/skel` lives here. That is also why the recipe adds `/etc/skel` to `SYSROOT_DIRS`. `bash` has a runtime dependency on it as well.

## /var symlinks and volatile storage

`/var/log` and `/var/tmp` are links into `/var/volatile`, which the stock `fstab` mounts as tmpfs, so logs do not survive a reboot. `/var/run` and `/var/lock` point into `/run`, also a tmpfs. With sysvinit, the directories behind these links are listed in the `volatiles` file of `initscripts` and created at boot.

Which of the two are volatile is decided by `FILESYSTEM_PERMS_TABLES`. [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/conf/bitbake.conf) sets it to three files:

```bitbake
FILESYSTEM_PERMS_TABLES ?=  "files/fs-perms.txt \
                             files/fs-perms-volatile-log.txt \
                             files/fs-perms-volatile-tmp.txt"
```

Leaving out [`files/fs-perms-volatile-log.txt`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/files/fs-perms-volatile-log.txt) makes `/var/log` a real directory, so logs persist. Leaving out the `tmp` file does the same for `/var/tmp`. Set it globally (distro or `local.conf`) and not in a `base-files` bbappend, because `initscripts`, `systemd` and packaging read it too. It replaces `VOLATILE_LOG_DIR` and `VOLATILE_TMP_DIR`, which are obsolete.

## Hostname

The hostname defaults to `${MACHINE}`. It is written to `/etc/hostname` and added to `/etc/hosts` as `127.0.1.1`. To change it without a bbappend:

```bitbake
hostname:pn-base-files = "my-host-name"
```

An empty value means no `/etc/hostname` is written, which suits systems that get their name dynamically.

## Packaging details

- `FILES:${PN} = "/"` claims everything, so `${PN}-doc` has to come first in `PACKAGES` to get its files.
- `PACKAGE_ARCH` is the machine architecture, which fits the machine-specific hostname and `fstab`.
- `base-files` is in `SIGGEN_EXCLUDERECIPES_ABISAFE` in [`meta/conf/layer.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/conf/layer.conf), so changing it does not trigger a rebuild of the target recipes that depend on it. Images are the exception and are rebuilt.

## Customising fstab

The stock `fstab` says in its first line that you probably want a machine-specific one. The usual way is a bbappend that prepends to `FILESEXTRAPATHS` and ships its own `fstab`:

```bitbake
# base-files_%.bbappend
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"
```
