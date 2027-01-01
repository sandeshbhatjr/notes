+++
title = 'mirrors.bbclass'
weight = 103
+++

# mirrors.bbclass

Read from poky commit [`d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1`](https://github.com/yoctoproject/poky/tree/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1) (walnascar, 5.2.4), file [`meta/classes-global/mirrors.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/mirrors.bbclass).

[`mirrors.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/mirrors.bbclass) lists fallback locations for downloads. It adds no tasks, only variables that `do_fetch` reads. Every recipe gets it through [base.bbclass]({{< relref "base-bbclass.md" >}}).

## Where a download is looked for

1. In `DL_DIR`, if it was fetched before
2. `PREMIRRORS`
3. The address in `SRC_URI`
4. `MIRRORS`

## The format

Both variables are lists of pairs: a pattern for the original address, and the address to use instead.

```bitbake
MIRRORS += "\
...
git://.*/.*     http://downloads.yoctoproject.org/mirror/sources/ \
https?://.*/.*  http://downloads.yoctoproject.org/mirror/sources/ \
...
"
```

The pattern is a regular expression, matched separately on each part of the address. `HOST` and `PATH` in the replacement stand for those parts of the original:

```bitbake
git://.*/.*     git://HOST/PATH;protocol=https \
```

This line retries any git repository over HTTPS, for networks that block the git protocol.

## What it contains

- Alternatives for well-known sites: Debian, GNU, kernel.org, GnuPG, Apache, Savannah, CPAN and others
- The Yocto Project source mirror and `sources.openembedded.org`, for every type of address
- HTTPS variants for git repositories
- `PREMIRRORS` for the glibc and binutils repositories, which are large and slow to clone
- Shallow clones for a few large recipes

## Using your own mirror

[`own-mirrors.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/own-mirrors.bbclass) puts one server in front of everything else. In `local.conf` or the distro:

```bitbake
INHERIT += "own-mirrors"
SOURCE_MIRROR_URL = "https://mirror.example.com/sources"
```

To fill such a mirror from a build, set `BB_GENERATE_MIRROR_TARBALLS = "1"`, so git repositories are saved as tarballs too, and copy `DL_DIR` to the server.

## Variables

| Variable | Default | What changing it does |
|---|---|---|
| `MIRRORS` | the list above | Tried after `SRC_URI` fails. The class adds with `+=`, so entries from `local.conf` stay and are tried first. |
| `PREMIRRORS` | glibc and binutils | Tried before `SRC_URI`. Also added with `+=`. |
| `BB_GIT_SHALLOW:pn-<recipe>` | `"1"` for `binutils`, `glibc`, `llvm` and their variants, and `cross-localedef-native` | Fetches only the needed commit instead of the whole history. |

The class reads `DEBIAN_MIRROR`, `GNU_MIRROR`, `KERNELORG_MIRROR`, `GNUPG_MIRROR`, `APACHE_MIRROR`, `SAVANNAH_GNU_MIRROR`, `SAVANNAH_NONGNU_MIRROR` and `CPAN_MIRROR`, which [`bitbake.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/conf/bitbake.conf) sets to the main address of each site. Recipes use the same names in `SRC_URI`. `TARGET_ARCH`, `TRANSLATED_TARGET_ARCH` and `SDK_SYS` only build the names of the cross binutils recipes.

## Newer releases

In openembedded-core master at [`d84f700`](https://github.com/openembedded/openembedded-core/tree/d84f700f340b10da635f06bc29265bccdbb0dec0), the Yocto Project mirrors move to a variable of their own, `YOCTO_MIRRORS`, so they can be turned off. `sources.openembedded.org` is removed.
