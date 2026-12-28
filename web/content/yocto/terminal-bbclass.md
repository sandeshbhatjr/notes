+++
title = 'terminal.bbclass'
weight = 108
+++

# terminal.bbclass

Read from poky commit [`d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1`](https://github.com/yoctoproject/poky/tree/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1) (walnascar, 5.2.4), file [`meta/classes/terminal.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/terminal.bbclass).

[`terminal.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/terminal.bbclass) opens an interactive terminal from inside a task. It adds no tasks, only the function `oe_terminal`. [patch.bbclass]({{< relref "patch-bbclass.md" >}}) inherits it, so every recipe gets it, even though [base.bbclass]({{< relref "base-bbclass.md" >}}) does not name it.

## Who uses it

- [`devshell.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/devshell.bbclass): `do_devshell` and `do_pydevshell`
- [`cml1.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-recipe/cml1.bbclass): `do_menuconfig`, for the kernel, busybox and similar
- [`ccmake.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes/ccmake.bbclass): `do_ccmake`
- [patch.bbclass]({{< relref "patch-bbclass.md" >}}): fixing a failed patch, with `PATCHRESOLVE = "user"`

A class or recipe can call it too:

```bitbake
python do_inspect() {
    oe_terminal("bash", "Inspect the build", d)
}
addtask inspect after do_compile
do_inspect[nostamp] = "1"
do_inspect[dirs] = "${B}"
```

## Which terminal is opened

With `auto`, each known terminal is tried in order of priority until one starts. The list is in [`meta/lib/oe/terminal.py`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/lib/oe/terminal.py):

1. The command in `OE_TERMINAL_CUSTOMCMD`, if set
2. A new pane, then a new window, in tmux, if BitBake itself runs in tmux
3. The desktop terminals: GNOME, MATE, Xfce, Terminology, Konsole
4. `xterm`, `rxvt`, `urxvt`
5. A detached tmux or screen session, which you attach to yourself

On a server without a display, running BitBake inside tmux is therefore the easiest way to get a usable `devshell`.

## The environment inside

The terminal gets the environment of the task, the variables in `OE_TERMINAL_EXPORTS`, and everything from your own environment that the task did not set. Your `PATH` is added after the task's, so your own tools work but the build's come first. `PS1` is left out, because a complex prompt is hard to escape.

## Variables

| Variable | Default | What changing it does |
|---|---|---|
| `OE_TERMINAL` | `auto` | A terminal name such as `xterm`, `screen` or `konsole`. `none` turns interactive tasks off. An unknown one falls back to `auto` with a warning. |
| `OE_TERMINAL_CUSTOMCMD` | unset | Your own command. `{command}` in it is replaced, or added at the end. |
| `OE_TERMINAL_EXPORTS` | `EXTRA_OEMAKE CACHED_CONFIGUREVARS CONFIGUREOPTS EXTRA_OECONF` | Variables passed into the terminal. |
| `XAUTHORITY` | `${HOME}/.Xauthority` | Needed to open a window on the display. |
| `SHELL` | `bash` | The shell to use if your environment does not set one. |

It also reads `PATH`, `HOME`, `T`, `BB_RUNFMT`, which names the script it writes, and `BB_ORIGENV`, your original environment. The flags `OE_TERMINAL[type]`, `OE_TERMINAL[choices]` and `OE_TERMINAL_EXPORTS[type]` describe the allowed values. Changing `BB_ORIGENV` does not rerun tasks, because it is in `oe_terminal[vardepsexclude]`.

## Newer releases

No change in behaviour in openembedded-core master at [`d84f700`](https://github.com/openembedded/openembedded-core/tree/d84f700f340b10da635f06bc29265bccdbb0dec0).
