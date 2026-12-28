+++
title = 'metadata_scm.bbclass'
weight = 107
+++

# metadata_scm.bbclass

Read from poky commit [`d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1`](https://github.com/yoctoproject/poky/tree/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1) (walnascar, 5.2.4), file [`meta/classes/metadata_scm.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/metadata_scm.bbclass).

[`metadata_scm.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/metadata_scm.bbclass) records which version of the metadata a build uses. It adds no tasks. Every recipe gets it through [base.bbclass]({{< relref "base-bbclass.md" >}}).

This is the whole class:

```bitbake
METADATA_BRANCH := "${@oe.buildcfg.detect_branch(d)}"
METADATA_BRANCH[vardepvalue] = "${METADATA_BRANCH}"
METADATA_REVISION := "${@oe.buildcfg.detect_revision(d)}"
METADATA_REVISION[vardepvalue] = "${METADATA_REVISION}"
```

- `:=` runs git once, when the class is loaded, instead of each time the variable is used.
- `vardepvalue` makes task hashes use the value itself. A task that uses `METADATA_REVISION` therefore reruns after every new commit, so avoid it in recipes that are slow to build.

The functions are in [`meta/lib/oe/buildcfg.py`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/lib/oe/buildcfg.py). They look at the repository that contains `meta`, so with poky this is the poky commit. It says nothing about your own layers.

## Variables

| Variable | Default | What changing it does |
|---|---|---|
| `METADATA_BRANCH` | current branch | `HEAD` when a commit is checked out without a branch. |
| `METADATA_REVISION` | current commit | The full hash. |

Both are `<unknown>` if git fails, for example when the layer was unpacked from an archive. They read `COREBASE` to find the repository.

## Where they are used

- [`toolchain-scripts-base.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-recipe/toolchain-scripts-base.bbclass) writes the revision to the version file of an SDK.
- [`populate_sdk_ext.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-recipe/populate_sdk_ext.bbclass) stores it in the extensible SDK.
- [`poky.conf`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta-poky/conf/distro/poky.conf) removes it from the SDK version of snapshot builds.

The layer revisions in the banner at the start of a build come from the same Python file, but cover every layer in `BBLAYERS`.

## Newer releases

No change in openembedded-core master at [`d84f700`](https://github.com/openembedded/openembedded-core/tree/d84f700f340b10da635f06bc29265bccdbb0dec0).
