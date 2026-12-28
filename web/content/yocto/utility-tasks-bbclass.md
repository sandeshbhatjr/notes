+++
title = 'utility-tasks.bbclass'
weight = 105
+++

# utility-tasks.bbclass

Read from poky commit [`d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1`](https://github.com/yoctoproject/poky/tree/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1) (walnascar, 5.2.4), file [`meta/classes-global/utility-tasks.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/utility-tasks.bbclass).

[`utility-tasks.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/utility-tasks.bbclass) adds three tasks that are run by hand, with `bitbake -c <task> <recipe>`. Nothing in a normal build depends on them. Every recipe gets it through [base.bbclass]({{< relref "base-bbclass.md" >}}).

## The tasks

| Task | What it does |
|---|---|
| `do_clean` | Deletes `WORKDIR` and the recipe's stamps, then runs `CLEANFUNCS`. |
| `do_listtasks` | Prints the recipe's tasks with a short description. |
| `do_checkuri` | Checks that every `SRC_URI` entry can be reached, without downloading it. |

`bitbake core-image-minimal --runall=checkuri` checks everything that goes into an image.

## The clean tasks

`do_clean` has two stronger versions, which are in [base.bbclass]({{< relref "base-bbclass.md" >}}):

| Task | Work directory and stamps | Shared state | Downloads |
|---|---|---|---|
| `do_clean` | removed | kept | kept |
| `do_cleansstate` | removed | removed | kept |
| `do_cleanall` | removed | removed | removed |

After `do_clean`, the next build may restore the recipe from shared state instead of compiling it. Use `do_cleansstate` to force a real build.

`do_clean` also removes what the recipe published, such as its sysroot files. That comes from [`sstate.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/sstate.bbclass), which adds `sstate_cleanall` to `CLEANFUNCS`. In spite of its name, it does not delete the shared state archives.

## Variables

| Variable | Default | What changing it does |
|---|---|---|
| `CLEANFUNCS` | empty; `sstate_cleanall` is added by [`sstate.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/sstate.bbclass) | Extra functions run by `do_clean`. Useful for a class that writes outside `WORKDIR`. |
| `T:task-clean` | `${LOG_DIR}/cleanlogs/${PN}` | Where `do_clean` writes its log, because the usual place is being deleted. |

It also reads `WORKDIR`, `STAMP`, `LOG_DIR`, `PN` and `SRC_URI`.

### Task flags

| Flag | Meaning |
|---|---|
| `do_clean[nostamp]`, `do_listtasks[nostamp]`, `do_checkuri[nostamp]` | Always run, never considered up to date. |
| `do_checkuri[network]` | Allows network access. |

The descriptions shown by `do_listtasks` come from the `doc` flag of each task. A recipe can set it for its own tasks, for example `do_flash[doc] = "Writes the image to the board"`.

## Newer releases

No change in behaviour in openembedded-core master at [`d84f700`](https://github.com/openembedded/openembedded-core/tree/d84f700f340b10da635f06bc29265bccdbb0dec0).
