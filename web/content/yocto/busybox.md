+++
title = 'busybox'
weight = 3
+++

# busybox

Version 1.37.0, in the image. Read from poky commit [`d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1`](https://github.com/yoctoproject/poky/tree/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1) (walnascar, 5.2.4).

`busybox` provides the shell, the core command line tools, `login` and `getty`, the DHCP client, syslog and the hardware clock tool, all as applets of one program. The recipe builds that program twice, once for the applets that need setuid root and once for everything else, and registers every applet with `update-alternatives` so that full-size tools can replace them.

## The recipe

[`meta/recipes-core/busybox/busybox_1.37.0.bb`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox_1.37.0.bb) holds the version and the sources. Everything else is in [`meta/recipes-core/busybox/busybox.inc`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox.inc), which it requires on its first line. Checksums are shortened and cuts are marked with `...`.

### Sources (busybox_1.37.0.bb)

```bitbake
require busybox.inc

SRC_URI = "https://busybox.net/downloads/busybox-${PV}.tar.bz2;name=tarball \
           file://0001-depmod-Ignore-.debug-directories.patch \
           ...
           file://defconfig \
           ...
           file://login-utilities.cfg \
           ...
           ${@["", "file://init.cfg"][(d.getVar('VIRTUAL-RUNTIME_init_manager') == 'busybox')]} \
           ${@["", "file://rcS.default"][(d.getVar('VIRTUAL-RUNTIME_init_manager') == 'busybox')]} \
           ${@["", "file://mdev.cfg"][(d.getVar('VIRTUAL-RUNTIME_dev_manager') == 'busybox-mdev')]} \
           file://syslog.cfg \
           ...
           file://CVE-2023-39810.patch \
           "
SRC_URI:append:libc-musl = " file://musl.cfg"
SRC_URI:append:x86-64 = " file://sha_accel.cfg"
SRC_URI[tarball.sha256sum] = "..."
```

- `defconfig`: the base configuration. It replaces upstream's.
- `*.cfg`: kconfig fragments merged on top of it, in `SRC_URI` order.
- [`init.cfg`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/init.cfg), `rcS.default`, [`mdev.cfg`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/mdev.cfg): the `["", x][condition]` form indexes a list with a boolean. They are added only when BusyBox is the init or device manager, so not with sysvinit and udev.
- [`musl.cfg`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/musl.cfg): turns off options that do not suit musl, such as the RPC-based ones and `CONFIG_FEATURE_MOUNT_NFS`.
- [`sha_accel.cfg`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/sha_accel.cfg): turns on the SHA hardware acceleration, on 64-bit x86 only. [`sha1sum.cfg`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/sha1sum.cfg) and [`sha256sum.cfg`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/sha256sum.cfg) turn it off for everything else. This one is appended, so it is merged last and wins.
- The other local files are init scripts, their configuration, the udhcpc scripts and the ptest runner.

There are 17 patches. The interesting ones:

- Three carry a `CVE:` tag. Two of them fix CVE-2022-28391, where DNS results could send escape sequences to the terminal, and the third is CVE-2023-39810, a path traversal when unpacking archives.
- [`busybox-1.36.1-no-cbq.patch`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/busybox-1.36.1-no-cbq.patch): removes CBQ support from `tc`, because the kernel headers no longer have it.
- [`0001-syslogd-fix-wrong-OPT_locallog-flag-detection.patch`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/0001-syslogd-fix-wrong-OPT_locallog-flag-detection.patch): without it, `syslogd` logs nothing locally.
- [`fail_on_no_media.patch`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/fail_on_no_media.patch): makes `mount` stop when there is no media instead of trying every filesystem type. Upstream rejected it.
- [`recognize_connmand.patch`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/recognize_connmand.patch): makes `ifup` treat ConnMan as a DHCP client.
- [`0001-depmod-Ignore-.debug-directories.patch`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/0001-depmod-Ignore-.debug-directories.patch): skips the split debug files that Yocto puts next to kernel modules.
- [`busybox-cross-menuconfig.patch`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/busybox-cross-menuconfig.patch): lets `menuconfig` use the ncurses from the sysroot.
- [`makefile-libbb-race.patch`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/makefile-libbb-race.patch): builds `libbb` last, to avoid a race in parallel builds.

### Metadata and build variables (busybox.inc)

```bitbake
SUMMARY = "Tiny versions of many common UNIX utilities in a single small executable"
...
DEPENDS += "kern-tools-native virtual/crypt"

# bzip2 applet in busybox is based on lightly-modified bzip2-1.0.4 source
# the GPL is version 2 only
LICENSE = "GPL-2.0-only & bzip2-1.0.6"
LIC_FILES_CHKSUM = "file://LICENSE;md5=... \
                    file://archival/libarchive/bz/LICENSE;md5=..."

SECTION = "base"

# Whether to split the suid apps into a seperate binary
BUSYBOX_SPLIT_SUID ?= "1"

export EXTRA_CFLAGS = "${CFLAGS}"
export EXTRA_LDFLAGS = "${LDFLAGS}"

EXTRA_OEMAKE = "CC='${CC}' LD='${CCLD}' V=1 ARCH=${TARGET_ARCH} CROSS_COMPILE=${TARGET_PREFIX} SKIP_STRIP=y HOSTCC='${BUILD_CC}' HOSTCPP='${BUILD_CPP}'"
```

- `kern-tools-native`: provides `merge_config.sh`, the script that merges the fragments.
- `virtual/crypt`: password hashing, provided by `libxcrypt`.
- `BUSYBOX_SPLIT_SUID`: `1` builds the two binaries, `0` a single one.
- `EXTRA_CFLAGS`, `EXTRA_LDFLAGS`: BusyBox uses kbuild, which has its own `CFLAGS`. The Yocto flags are passed through these variables instead, and `do_compile` unsets the usual ones.
- `LD='${CCLD}'`: links through the compiler driver.
- `SKIP_STRIP=y`: leaves stripping to `do_package`, so that debug packages work.
- `HOSTCC`, `HOSTCPP`: compile kconfig and the applet table generators for the build host.

### Packages and init scripts

```bitbake
PACKAGES =+ "${PN}-httpd ${PN}-udhcpd ${PN}-udhcpc ${PN}-syslog ${PN}-mdev ${PN}-hwclock"

FILES:${PN}-httpd = "${sysconfdir}/init.d/busybox-httpd /srv/www"
FILES:${PN}-syslog = "${sysconfdir}/init.d/syslog* ..."
...
FILES:${PN}-udhcpc = "${sysconfdir}/udhcpc.d ${datadir}/udhcpc"
FILES:${PN}-hwclock = "${sysconfdir}/init.d/hwclock.sh"

INITSCRIPT_PACKAGES = "${PN}-httpd ${PN}-syslog ${PN}-udhcpd ${PN}-mdev ${PN}-hwclock"

INITSCRIPT_NAME:${PN}-httpd = "busybox-httpd"
INITSCRIPT_NAME:${PN}-hwclock = "hwclock.sh"
INITSCRIPT_PARAMS:${PN}-hwclock = "start 40 S . stop 20 0 1 6 ."
...
```

- `PACKAGES`: the split packages contain only scripts and configuration. The code of every applet is in the main package.
- `INITSCRIPT_*`: one init script per package, registered by [`update-rc.d.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-recipe/update-rc.d.bbclass).
- `hwclock.sh`: sets the system time from the RTC early in boot (`S`, priority 40) and writes it back in runlevels 0, 1 and 6. `mdev` starts at `S` priority 04. The others use the class default, `defaults`.

### Dependencies between the packages

```bitbake
SYSTEMD_PACKAGES = "${PN}-syslog"
SYSTEMD_SERVICE:${PN}-syslog = "${@bb.utils.contains('SRC_URI', 'file://syslog.cfg', 'busybox-syslog.service', '', d)}"

RDEPENDS:${PN}-syslog = "busybox"
CONFFILES:${PN}-syslog = "${sysconfdir}/syslog-startup.conf"
RCONFLICTS:${PN}-syslog = "rsyslog sysklogd syslog-ng"

CONFFILES:${PN}-mdev = "${sysconfdir}/mdev.conf"

RRECOMMENDS:${PN} = "${PN}-udhcpc"

RDEPENDS:${PN} = "${@["", "busybox-inittab"][(d.getVar('VIRTUAL-RUNTIME_init_manager') == 'busybox')]}"

inherit cml1 systemd update-rc.d ptest

# busybox's unzip test case needs zip command, which busybox itself does not provide
RDEPENDS:${PN}-ptest = "zip"
```

- `SYSTEMD_SERVICE`: names the unit only if [`syslog.cfg`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/recipes-core/busybox/busybox/syslog.cfg) is still in `SRC_URI`, so a layer can drop syslog by removing that file.
- `RCONFLICTS`: only one syslog daemon can be installed.
- `RRECOMMENDS`: `udhcpc` needs a script to apply the lease it gets, and that script is in the `-udhcpc` package.
- `busybox-inittab`: a separate recipe, needed only with BusyBox init.
- `cml1`: adds `menuconfig`, `diffconfig` and the `oldconfig` step.

### Distro features to kconfig

```bitbake
# internal helper
def busybox_cfg(feature, tokens, cnf, rem):
    if type(tokens) == type(""):
        tokens = [tokens]
    rem.extend(['/^[# ]*' + token + '[ =]/d' for token in tokens])
    if feature:
        cnf.extend([token + '=y' for token in tokens])
    else:
        cnf.extend(['# ' + token + ' is not set' for token in tokens])

# Map distro features to config settings
def features_to_busybox_settings(d):
    cnf, rem = ([], [])
    busybox_cfg(bb.utils.contains('DISTRO_FEATURES', 'ipv6', True, False, d), 'CONFIG_FEATURE_IPV6', cnf, rem)
    busybox_cfg(True, 'CONFIG_LFS', cnf, rem)
    busybox_cfg(True, 'CONFIG_FDISK_SUPPORT_LARGE_DISKS', cnf, rem)
    busybox_cfg(bb.utils.contains('DISTRO_FEATURES', 'nls', True, False, d), 'CONFIG_LOCALE_SUPPORT', cnf, rem)
    ...
    return "\n".join(cnf), "\n".join(rem)
```

- `busybox_cfg`: for each option it produces two things, a `sed` command that deletes the existing line (`rem`) and the new line to add (`cnf`).
- `features_to_busybox_settings`: `ipv6`, `ipv4` and `nls` control the matching options, and `bluetooth` or `wifi` turns on `rfkill`. Large file and large disk support are always on.

```bitbake
def features_to_busybox_conf(d):
    cnf, rem = features_to_busybox_settings(d)
    return cnf
def features_to_busybox_del(d):
    cnf, rem = features_to_busybox_settings(d)
    return rem

configmangle = '/CONFIG_EXTRA_CFLAGS/d; \
		'
OE_FEATURES := "${@features_to_busybox_conf(d)}"
OE_DEL      := "${@features_to_busybox_del(d)}"
DO_IPv4 := "${@bb.utils.contains('DISTRO_FEATURES', 'ipv4', 1, 0, d)}"
DO_IPv6 := "${@bb.utils.contains('DISTRO_FEATURES', 'ipv6', 1, 0, d)}"

python () {
  if "${OE_DEL}":
    d.setVar('configmangle:append', "${OE_DEL}" + "\n")
  if "${OE_FEATURES}":
    d.setVar('configmangle:append',
                   "/^### DISTRO FEATURES$/a\\\n%s\n\n" %
                   ("\\n".join((d.expand("${OE_FEATURES}").split("\n")))))
  d.setVar('configmangle:append',
                 "/^### CROSS$/a\\\n%s\n" %
                  ("\\n".join(["CONFIG_EXTRA_CFLAGS=\"${CFLAGS} ${HOST_CC_ARCH}\""
                        ])
                  ))
}
```

- The two small functions split the pair, because BitBake variables cannot take both values from one call.
- `configmangle`: a `sed` script assembled at parse time. It deletes the old lines, then inserts the new ones after two marker comments.
- `### DISTRO FEATURES` and `### CROSS`: the markers. `do_prepare_config` adds them to the file.

### do_prepare_config

```bitbake
do_prepare_config () {
	export KCONFIG_NOTIMESTAMP=1

	sed -e '/CONFIG_STATIC/d' \
		< ${UNPACKDIR}/defconfig > ${S}/.config
	echo "# CONFIG_STATIC is not set" >> .config
	for i in 'CROSS' 'DISTRO FEATURES'; do echo "### $i"; done >> \
		${S}/.config
	sed -i -e '${configmangle}' ${S}/.config
	if test ${DO_IPv4} -eq 0 && test ${DO_IPv6} -eq 0; then
		# disable networking applets
		mv ${S}/.config ${S}/.config.oe-tmp
		awk 'BEGIN{net=0}
		...
		${S}/.config.oe-tmp > ${S}/.config
	fi
	sed -i 's/CONFIG_IFUPDOWN_UDHCPC_CMD_OPTIONS="-R -n"/CONFIG_IFUPDOWN_UDHCPC_CMD_OPTIONS="-R -b"/' ${S}/.config
	if [ -n "${DEBUG_PREFIX_MAP}" ]; then
		sed -i 's|${DEBUG_PREFIX_MAP}||g' ${S}/.config
	fi
}
```

This is a helper called from `do_configure`, not a task.

- `KCONFIG_NOTIMESTAMP`: keeps the date out of the generated files, for reproducible builds.
- `CONFIG_STATIC`: always forced off here, even if `defconfig` sets it. A fragment still can turn it on, because fragments are merged later.
- `awk`: with neither IPv4 nor IPv6, turns off everything in the "Networking Utilities" section.
- `-R -n` to `-R -b`: `udhcpc -b` goes to the background and keeps trying when there is no lease, where `-n` exits. The `defconfig` in the recipe already has `-R -b`, so this only matters for a replacement `defconfig`.
- `DEBUG_PREFIX_MAP`: removes the flags that contain build paths from the saved configuration. The compiler still gets them through `EXTRA_CFLAGS`.

### do_configure

```bitbake
do_configure () {
	set -x
	do_prepare_config
	merge_config.sh -m .config ${@" ".join(find_cfgs(d))}
	cml1_do_configure

	# Save a copy of .config and autoconf.h.
	cp .config .config.orig
	cp include/autoconf.h include/autoconf.h.orig
}
```

- `merge_config.sh -m`: merges the fragments over the prepared `.config`. The last one to set an option wins, so a fragment also overrides the distro feature settings.
- `find_cfgs`: from [`cml1.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-recipe/cml1.bbclass), returns every `.cfg` file in `SRC_URI`.
- `cml1_do_configure`: runs `make oldconfig` and accepts the default for every new option.
- `.config.orig`: `do_compile` changes `.config` several times and needs the original back.

### do_compile: finding the setuid applets

```bitbake
do_compile() {
	unset CFLAGS CPPFLAGS CXXFLAGS LDFLAGS
	export KCONFIG_NOTIMESTAMP=1

	# Ensure we start do_compile with the original .config and autoconf.h.
	# These files should always have matching timestamps.
	cp .config.orig .config
	cp include/autoconf.h.orig include/autoconf.h

	if [ "${BUSYBOX_SPLIT_SUID}" = "1" -a x`grep "CONFIG_FEATURE_INDIVIDUAL=y" .config` = x ]; then
		# Guard againt interrupted do_compile: clean temporary files.
		rm -f .config.app.suid .config.app.nosuid .config.disable.apps .config.nonapps

		# split the .config into two parts, and make two busybox binaries
		oe_runmake busybox.cfg.suid
		oe_runmake busybox.cfg.nosuid

		# workaround for suid bug 10346
		if ! grep -q "CONFIG_SH_IS_NONE" busybox.cfg.nosuid; then
			echo "CONFIG_SH_IS_NONE" >> busybox.cfg.suid
		fi
```

- `CONFIG_FEATURE_INDIVIDUAL`: a BusyBox mode that builds one program per applet around a shared library. It has no use for the split.
- `busybox.cfg.suid`, `busybox.cfg.nosuid`: make targets in BusyBox itself. They list the options of enabled applets that need or may need setuid, and of those that do not.
- Bug 10346: which applet provides `sh` is a kconfig choice that defaults to ash. The setuid configuration has all shell options removed, so the choice would fall back to ash and put a shell in the setuid binary. Adding `CONFIG_SH_IS_NONE` prevents that.

### do_compile: building twice

```bitbake
		for i in `cat busybox.cfg.suid busybox.cfg.nosuid`; do
			echo "# $i is not set" >> .config.disable.apps
		done
		merge_config.sh -m .config.orig .config.disable.apps
		cp .config .config.nonapps
		for s in suid nosuid; do
			cat busybox.cfg.$s | while read item; do
				grep -w "$item" .config.orig
			done > .config.app.$s

			# workaround for suid bug 10346
			if [ "$s" = "suid" ] ; then
				sed "s/.*CONFIG_SH_IS_NONE.*$/CONFIG_SH_IS_NONE=y/" -i .config.app.suid
			fi

			merge_config.sh -m .config.nonapps .config.app.$s
			oe_runmake busybox_unstripped
			mv busybox_unstripped busybox.$s
			oe_runmake busybox.links
			sort busybox.links > busybox.links.$s
			rm busybox.links
		done
```

- `.config.nonapps`: the configuration with every applet turned off, leaving the general options.
- The loop: adds back one group of applets at a time, builds, and keeps the result as `busybox.suid` or `busybox.nosuid`.
- `busybox.links.*`: the full paths of the applets in that binary, one per line. Installation, packaging and the postinst all work from these lists.

### do_compile: check and cleanup

```bitbake
		# hard fail if sh is being linked to the suid busybox (detects bug 10346)
		if grep -q -x "/bin/sh" busybox.links.suid; then
			bbfatal "busybox suid binary incorrectly provides /bin/sh"
		fi

		# cleanup
		rm .config.app.suid .config.app.nosuid .config.disable.apps .config.nonapps
	else
		oe_runmake busybox_unstripped
		cp busybox_unstripped busybox
		oe_runmake busybox.links
	fi

	# restore original .config and autoconf.h, because the install process
	# may check these files
	cp .config.orig .config
	cp include/autoconf.h.orig include/autoconf.h
}
```

- `bbfatal`: a setuid shell would be a security hole, so the build stops.
- The `else` branch is the single-binary build.
- The last two lines matter: `do_install` looks in `.config` to decide what to install, and at this point it would otherwise be the non-setuid half.

### do_install: rewriting the link paths

```bitbake
do_install () {
	sed -i "s:^/bin/:BASE_BINDIR/:" busybox.links*
	sed -i "s:^/sbin/:BASE_SBINDIR/:" busybox.links*
	...
	# Move arch/base32/link to BINDIR to match coreutils
	sed -i "s:^BASE_BINDIR/arch:BINDIR/arch:" busybox.links*
	sed -i "s:^BASE_BINDIR/base32:BINDIR/base32:" busybox.links*
	sed -i "s:^BASE_BINDIR/link:BINDIR/link:" busybox.links*

	# Move start-stop-daemon to SBINDIR to match dpkg
	sed -i "s:^BASE_SBINDIR/start-stop-daemon:SBINDIR/start-stop-daemon:" busybox.links*

	sed -i "s:^BASE_BINDIR/:${base_bindir}/:" busybox.links*
	sed -i "s:^BASE_SBINDIR/:${base_sbindir}/:" busybox.links*
	...
```

- Two passes through placeholders: BusyBox hardcodes `/bin`, `/usr/bin` and so on. The placeholders keep one replacement from matching the output of another, which would happen with `usrmerge`, where `base_bindir` is `/usr/bin`.
- `arch`, `base32`, `link` and `start-stop-daemon`: alternatives need the same link path in every package that provides the command.

### do_install: the binaries

```bitbake
	install -d ${D}${sysconfdir}/init.d

	if ! grep -q "CONFIG_FEATURE_INDIVIDUAL=y" ${B}/.config; then
		...
		install -d ${D}${base_bindir}
		if [ "${BUSYBOX_SPLIT_SUID}" = "1" ]; then
			install -m 4755 ${B}/busybox.suid ${D}${base_bindir}
			install -m 0755 ${B}/busybox.nosuid ${D}${base_bindir}
			install -m 0644 ${S}/busybox.links.suid ${D}${sysconfdir}
			install -m 0644 ${S}/busybox.links.nosuid ${D}${sysconfdir}
			if grep -q "CONFIG_SH_IS_ASH=y" ${B}/.config; then
				ln -sf busybox.nosuid ${D}${base_bindir}/sh
			fi
			...
			ln -sf busybox.nosuid ${D}${base_bindir}/busybox
		else
			if grep -q "CONFIG_FEATURE_SUID=y" ${B}/.config; then
				install -m 4755 ${B}/busybox ${D}${base_bindir}
			else
				install -m 0755 ${B}/busybox ${D}${base_bindir}
			fi
			...
			ln -sf busybox ${D}${base_bindir}/busybox.nosuid
		fi
	else
		...
	fi
```

- `4755`: only `busybox.suid` is setuid root.
- `/etc/busybox.links.*`: installed on the target too, because the postinst reads them.
- `sh`: the only applet link in the package itself. The postinst is a shell script and needs it before the alternatives exist.
- `busybox` to `busybox.nosuid`: for running `busybox <applet>` by hand and from the postinst. The setuid applets are not reachable this way.
- Single binary: setuid if `CONFIG_FEATURE_SUID` is on, which it is in this `defconfig`. Every applet then starts from a setuid program and BusyBox has to drop the privileges itself.
- The `busybox.nosuid` link in the single-binary case: keeps old links working while a device upgrades from the split version. The postinst removes it.
- The last `else`: the individual mode. It installs one program per applet with a `.busybox` suffix, plus `libbusybox.so`, and sets the setuid bit from the applet table.

### do_install: services

```bitbake
	if grep -q "CONFIG_SYSLOGD=y" ${B}/.config; then
		install -m 0755 ${UNPACKDIR}/syslog ${D}${sysconfdir}/init.d/syslog
		install -m 644 ${UNPACKDIR}/syslog-startup.conf ${D}${sysconfdir}/syslog-startup.conf
		install -m 644 ${UNPACKDIR}/syslog.conf ${D}${sysconfdir}/syslog.conf
	fi
	...
	if grep -q "CONFIG_UDHCPC=y" ${B}/.config; then
		install -d ${D}${sysconfdir}/udhcpc.d
		install -d ${D}${datadir}/udhcpc
		install -m 0755 ${UNPACKDIR}/simple.script ${D}${sysconfdir}/udhcpc.d/50default
		sed -i "s:/SBIN_DIR/:${base_sbindir}/:" ${D}${sysconfdir}/udhcpc.d/50default
		install -m 0755 ${UNPACKDIR}/default.script ${D}${datadir}/udhcpc/default.script
	fi
	if grep -q "CONFIG_INETD=y" ${B}/.config; then
		...
	fi
	...
	if grep -q "CONFIG_INIT=y" ${B}/.config && ${@bb.utils.contains('VIRTUAL-RUNTIME_init_manager','busybox','true','false',d)}; then
		install -D -m 0755 ${UNPACKDIR}/rcS ${D}${sysconfdir}/init.d/rcS
		...
	fi
```

- Each block installs the support files of one applet only if it is enabled. The blocks left out handle `crond`, `httpd`, `udhcpd`, `hwclock`, `inetd` and `mdev`.
- With the default configuration, `syslogd`, `udhcpd`, `hwclock` and `udhcpc` are on. `crond`, `httpd`, `inetd`, `mdev` and `init` are off, so the `-httpd` and `-mdev` packages end up without files.
- `default.script`: the path compiled into `udhcpc`. It only runs `run-parts` on `/etc/udhcpc.d`, so another package can add a hook there.
- `50default`: applies the lease: address, routes and `/etc/resolv.conf`.

### do_install: systemd

```bitbake
	if ${@bb.utils.contains('DISTRO_FEATURES','systemd','true','false',d)}; then
		if grep -q "CONFIG_KLOGD=y" ${B}/.config; then
			...
		fi

		if grep -q "CONFIG_SYSLOGD=y" ${B}/.config; then
			...
			if  [ ! -e ${D}${systemd_system_unitdir}/busybox-klogd.service ] ; then
				sed -i '/klog/d' ${D}${systemd_system_unitdir}/busybox-syslog.service
			fi
			...
		fi
	fi

	# Remove the sysvinit specific configuration file for systemd systems to avoid confusion
	if ${@bb.utils.contains('DISTRO_FEATURES', 'sysvinit', 'false', 'true', d)}; then
		rm -f ${D}${sysconfdir}/syslog-startup.conf
	fi
}
```

Not used with sysvinit. It installs units for `klogd` and `syslogd`, and removes the reference to `klogd` from the syslog unit if that applet is off.

### ptest

```bitbake
PTEST_BINDIR = "1"

do_install_ptest () {
	cp -r ${B}/testsuite ${D}${PTEST_PATH}/
        # These access the internet which is not guaranteed to work on machines running the tests
        rm -rf ${D}${PTEST_PATH}/testsuite/wget
	sort ${B}/.config > ${D}${PTEST_PATH}/.config
	ln -s ${base_bindir}/busybox   ${D}${PTEST_PATH}/busybox
}
```

- `PTEST_BINDIR`: makes [`ptest.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-recipe/ptest.bbclass) create a directory of links to the BusyBox applets, so the tests run those even if another package owns the command.
- `.config`: the test suite reads it to skip tests for options that are off.

### Registering the applets as alternatives

```bitbake
inherit update-alternatives

ALTERNATIVE_PRIORITY = "50"

python do_package:prepend () {
    # We need to load the full set of busybox provides from the /etc/busybox.links
    # Use this to see the update-alternatives with the right information

    dvar = d.getVar('D')
    pn = d.getVar('PN')
    def set_alternative_vars(links, target):
        ...
        for alt_link_name in f:
            alt_link_name = alt_link_name.strip()
            alt_name = os.path.basename(alt_link_name)
            # Match coreutils
            if alt_name == '[':
                alt_name = 'lbracket'
            if alt_name == 'klogd' or alt_name == 'syslogd':
                d.appendVar('ALTERNATIVE:%s-syslog' % (pn), ' ' + alt_name)
            else:
                d.appendVar('ALTERNATIVE:%s' % (pn), ' ' + alt_name)
            d.setVarFlag('ALTERNATIVE_LINK_NAME', alt_name, alt_link_name)
            if os.path.exists('%s%s' % (dvar, target)):
                d.setVarFlag('ALTERNATIVE_TARGET', alt_name, target)
        ...

    if os.path.exists('%s/etc/busybox.links' % (dvar)):
        set_alternative_vars("${sysconfdir}/busybox.links", "${base_bindir}/busybox")
    else:
        set_alternative_vars("${sysconfdir}/busybox.links.nosuid", "${base_bindir}/busybox.nosuid")
        set_alternative_vars("${sysconfdir}/busybox.links.suid", "${base_bindir}/busybox.suid")
}
```

- `do_package:prepend`: the applet list is known only after the build, so `ALTERNATIVE` and its flags are filled in here instead of being written in the recipe.
- `lbracket`: the name coreutils uses for `[`. Both have to use the same name to be alternatives of each other.
- `klogd`, `syslogd`: their links belong to `busybox-syslog`. Without that package, the code is in the binary but there is no `/sbin/syslogd`.
- `ALTERNATIVE_TARGET`: points each name at the right one of the two binaries.

### Fixing links before the alternatives run

```bitbake
python populate_packages_updatealternatives:append() {
    postinst = """
test -n 2 > /dev/null || alias test='busybox test'
if test "x$D" = "x"; then
    ...
    if test -h ${base_bindir}/busybox.nosuid; then
        rm -f ${base_bindir}/busybox.nosuid
    fi
    for suffix in "" ".nosuid" ".suid"; do
        if test -e ${sysconfdir}/busybox.links$suffix; then
            while read link; do
                if test ! -e "$link"; then
                    ...
                    busybox rm -f $link
                    busybox ln -s "${base_bindir}/busybox$suffix" $link
                fi
            done < ${sysconfdir}/busybox.links$suffix
        fi
    done
fi
if grep -q "^${base_bindir}/bash$" $D${sysconfdir}/busybox.links*; then
    grep -q "^${base_bindir}/bash$" $D${sysconfdir}/shells || echo ${base_bindir}/bash >> $D${sysconfdir}/shells
fi

"""
    d.prependVar('pkg_postinst:%s' % pkg, postinst)
}
```

- The problem: `update-alternatives` is a shell script that uses tools such as `sed`, which may be BusyBox links that an upgrade has just broken.
- The loop: on a running device only (`$D` is empty), recreates every missing applet link by calling `busybox` directly.
- `:append` to the class function plus `prependVar`: places this text ahead of the `update-alternatives` calls the class has generated.
- `pkg`: a variable left over from the loop in the class. It holds the last entry of `PACKAGES`, which is `busybox`.
- `bash`: if BusyBox is configured to provide `/bin/bash`, adds it to `/etc/shells`.

### Install and removal scripts

```bitbake
pkg_postinst:${PN}:prepend () {
        ...
           for busybox_rmdir in /tmp/busyboxrm-*; do
        ...
}

pkg_postinst:${PN}:append () {
        # If busybox exists in the remove directory it is because it was the only shell left.
        if [ "x$D" = "x" ] ; then
           if [ "x$BUSYBOX" != "x" ] ; then
              update-alternatives --remove sh $BUSYBOX
              rm -f $BUSYBOX
           fi
        fi
}

pkg_prerm:${PN} () {
	...
	tmpdir=`mktemp -d /tmp/busyboxrm-XXXXXX`
	ln -s ${base_bindir}/busybox $tmpdir/[
	ln -s ${base_bindir}/busybox $tmpdir/test
	...
	export PATH=$PATH:$tmpdir

        ...
        if [ -n "$(readlink -f /bin/sh | grep busybox)" ] ; then
           BUSYBOX=$(readlink -f /bin/sh)
           cp $BUSYBOX $tmpdir/$(basename $BUSYBOX)
           update-alternatives --install /bin/sh sh $tmpdir/$(basename $BUSYBOX) 1
        fi
}
```

These only matter when the package is upgraded or removed on a device.

- `pkg_prerm`: the removal scripts need the tools that are being removed. It puts links to 14 of them in a temporary directory on `PATH`.
- `cp $BUSYBOX`: if `/bin/sh` is BusyBox, a copy is registered as a shell with priority 1, so that there is always a shell.
- `pkg_postinst`: finds that directory again, puts it on `PATH`, and removes the saved shell once the new package has one.

```bitbake
pkg_postrm:${PN} () {
        ...
	if grep -q "^${base_bindir}/bash$" $D${sysconfdir}/busybox.links* && [ ! -e $D${base_bindir}/bash ]; then
		printf "$(grep -v "^${base_bindir}/bash$" $D${sysconfdir}/shells)\n" > $D${sysconfdir}/shells
	fi
}

pkg_prerm:${PN}-syslog () {
	# remove syslog
	if test "x$D" = "x"; then
		if test "$1" = "upgrade" -o "$1" = "remove"; then
			${sysconfdir}/init.d/syslog stop || :
		fi
	fi
}

RPROVIDES:${PN} += "${@bb.utils.contains('DISTRO_FEATURES', 'usrmerge', '/bin/sh /bin/ash', '', d)}"
```

- `pkg_postrm`: also uses the saved tools, and takes `/bin/bash` out of `/etc/shells` if nothing provides it any more.
- `pkg_prerm:${PN}-syslog`: stops the daemon before its script goes away.
- `RPROVIDES`: with `usrmerge` the shell is packaged as `/usr/bin/sh`, but scripts still ask for `/bin/sh`.

## Dependencies

**Build time.** The recipe sets `kern-tools-native` and `virtual/crypt` (`libxcrypt`). The classes add:

- the cross compiler, compiler runtime and libc, from [`base.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/base.bbclass)
- `update-rc.d` and `initscripts`, from [`update-rc.d.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-recipe/update-rc.d.bbclass), because `sysvinit` is in `DISTRO_FEATURES`
- `virtual/update-alternatives` (`opkg-utils`), from [`update-alternatives.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-recipe/update-alternatives.bbclass)
- `update-rc.d-native` and `virtual/update-alternatives-native`, needed only when the packages are written and installed into the image

**Runtime.** The recipe itself sets:

- `busybox` recommends `busybox-udhcpc`. It depends on `busybox-inittab` only with BusyBox init.
- `busybox-syslog` depends on `busybox`.
- `busybox-ptest` depends on `zip`.

The classes add `update-alternatives-opkg` as a dependency of the packages that have alternatives, and a recommendation of `update-rc.d` for the packages in `INITSCRIPT_PACKAGES`. Shared library dependencies are detected during packaging and come on top.

**Pulled in by.** `packagegroup-core-boot` asks for it in several ways, all through variables:

- `VIRTUAL-RUNTIME_base-utils` and `VIRTUAL-RUNTIME_login_manager`: both `busybox`
- `VIRTUAL-RUNTIME_base-utils-hwclock`: `busybox-hwclock`, because `rtc` is in `MACHINE_FEATURES`
- `VIRTUAL-RUNTIME_base-utils-syslog`: `busybox-syslog`, as a recommendation

## Two binaries

A BusyBox binary has one owner and one set of mode bits for all its applets. If one applet needs setuid root, they all start with it. The split limits this to a small program. With the default configuration, `busybox.suid` contains seven applets: `login`, `passwd`, `su`, `vlock`, `ping`, `ping6` and `traceroute`. The other 179 are in `busybox.nosuid`.

These numbers come from repeating the recipe's configuration steps on the patched 1.37.0 source, not from a finished build. On a device, `/etc/busybox.links.suid` and `/etc/busybox.links.nosuid` have the actual lists.

`BUSYBOX_SPLIT_SUID = "0"` saves a little space, at the cost of making the single binary setuid.

## Priorities

BusyBox registers with priority 50, so it loses to most full-size versions: `kmod` uses 70, `util-linux` 80, `bash` and `coreutils` 100, and `sysvinit` 200. Installing one of those packages is enough to replace the applets. The code of the replaced applets stays in the BusyBox binary until the configuration turns them off.

## Changing the configuration

A fragment in a bbappend is enough:

```bitbake
# busybox_%.bbappend
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"
SRC_URI += "file://httpd.cfg"
```

With `CONFIG_HTTPD=y` in `httpd.cfg`, the init script is installed and the `busybox-httpd` package gets its contents. It still has to be added to the image.

To find the options interactively, run `bitbake -c menuconfig busybox` and then `bitbake -c diffconfig busybox`, which writes the difference to `fragment.cfg` in the work directory. Unlike with the kernel, building straight after `menuconfig` does not pick up the change: `do_compile` starts by copying `.config.orig` over `.config`, and `menuconfig` saves the old configuration as `.config.orig`. The fragment has to go into `SRC_URI`.

## Logging

`syslogd` reads its settings from `/etc/syslog-startup.conf` through the init script. By default it logs to `/var/log/messages`. `DESTINATION=buffer` logs to a ring buffer in memory instead, read with `logread`, and `remote` sends the log to another host. To leave syslog out of the image, set `VIRTUAL-RUNTIME_base-utils-syslog` to an empty value.
