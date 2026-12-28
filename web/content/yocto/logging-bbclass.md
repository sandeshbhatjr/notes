+++
title = 'logging.bbclass'
weight = 106
+++

# logging.bbclass

Read from poky commit [`d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1`](https://github.com/yoctoproject/poky/tree/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1) (walnascar, 5.2.4), file [`meta/classes-global/logging.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/logging.bbclass).

[`logging.bbclass`](https://github.com/yoctoproject/poky/blob/d0b46a6624ec9c61c47270745dd0b2d5abbe6ac1/meta/classes-global/logging.bbclass) provides the functions that shell tasks use to print messages. It adds no tasks. Every recipe gets it through [base.bbclass]({{< relref "base-bbclass.md" >}}).

## The functions

| Shell | Python | Log file | Console | Stops the task |
|---|---|---|---|---|
| `bbplain` | `bb.plain` | yes | yes | no |
| `bbnote` | `bb.note` | yes | no | no |
| `bbverbnote` | `bb.verbnote` | yes | yes | no |
| `bbwarn` | `bb.warn` | yes | yes | no |
| `bberror` | `bb.error` | yes | yes | no |
| `bbfatal` | `bb.fatal` | yes | yes | yes |
| `bbfatal_log` | `bb.fatal(..., forcelog=True)` | yes | yes, with the task log | yes |
| `bbdebug LEVEL` | `bb.debug` | yes | depends on the debug level | no |

- `bberror` lets the task carry on, but the build is reported as failed at the end.
- `bbfatal` hides the task log on the console, because the message is meant to explain the problem. Use `bbfatal_log` when the log is needed to understand it.
- `bbdebug` takes a level from 1 to 3 first. Without it, the task stops with a usage message.

```bitbake
do_install:append() {
	if [ ! -e ${D}${bindir}/foo ]; then
		bbfatal "foo was not built, check PACKAGECONFIG"
	fi
}
```

## How a message gets out

A shell task runs in a separate process, so it cannot call BitBake's Python functions. BitBake creates a named pipe for each task, and the functions write to it:

```bitbake
bbnote() {
	if [ -p ${LOGFIFO} ] ; then
		printf "%b\0" "bbnote $*" > ${LOGFIFO}
	else
		echo "NOTE: $*"
	fi
}
```

BitBake reads the pipe and calls the matching Python function. If the pipe is missing, for example when a `run.do_compile` script is started by hand, the message is just printed.

A plain `echo` in a task also ends up in the log file, but not on the console unless the task fails.

## Variables

| Variable | Default | What changing it does |
|---|---|---|
| `LOGFIFO` | `${T}/fifo.<process id>` | Path of the pipe. BitBake uses the same path, so do not change it. |

It also reads `T`, the directory for logs and run scripts.

## Newer releases

No change in openembedded-core master at [`d84f700`](https://github.com/openembedded/openembedded-core/tree/d84f700f340b10da635f06bc29265bccdbb0dec0).
