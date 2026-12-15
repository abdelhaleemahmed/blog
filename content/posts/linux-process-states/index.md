---
title: "Linux process states: what ps is really telling you"
date: 2026-12-15
categories: ["software"]
tags: ["linux", "processes", "sysadmin", "documentation", "c", "arabic", "open-source"]
---

Every Linux admin reads the `STAT` column in `ps` many times a day: `R`, `S`,
`D`, `Z`. Most of us learned what the letters mean from blog posts and cheat
sheets, and so did I. In early 2025 I wrote a guide to process states for my
students, put it aside, and came back to it this month to publish it.

Before publishing I checked every claim and ran every example on a real
system. About 25 things in my own draft were wrong, and several of them are
mistakes you'll find in many articles online. The corrected guide is now live
in English and Arabic:
**[Linux Process States](https://abdelhaleemahmed.github.io/linux-process-states/)**
([العربية](https://abdelhaleemahmed.github.io/linux-process-states/ar/)).

![Linux process states and transitions](process-states.svg)

## What the guide covers

- every state `ps` can show today: `R`, `S`, `D`, `T`, `t`, `Z`, `X` and `I`,
  and why old articles mention `K` and `W`, which `ps` never actually showed
- what moves a process from one state to another, and how to watch it happen
- context switches, scheduling policies, nice values and signals
- a cheat sheet and troubleshooting scenarios

Each state comes with a small C program or shell script that puts a process
into it, so you can see it in `ps` yourself. The programs build without
warnings with `gcc -Wall -Wextra`, and the pages include their source
straight from the repository, so the code on the page is the code you build.

## Common myths, corrected

**"K is kernel thread sleep."** It isn't, and `ps` never showed it anyway.
Kernels 2.6.33 to 3.13 had `K (wakekill)` in their table of state names, for
a sleep that a fatal signal can still interrupt. But the kernel masked that
bit out before reporting the state, so a killable sleep has always appeared
as `D`. Idle kernel threads do have their own letter, `I`, since Linux 4.14,
and they don't count in the load average.

**"Real-time priorities 1–49 are FIFO and 50–99 are round-robin."** Both
`SCHED_FIFO` and `SCHED_RR` use the full range 1 to 99. The policy is a
separate setting.

**"Only root can use nice values -20 to -11."** Any *lowering* of a nice
value needs permission (`CAP_SYS_NICE` or `RLIMIT_NICE`), even going from 5
back to 0:

```
$ sleep 30 &
$ renice -n 5 -p $!
3234 (process ID) old priority 0, new priority 5
$ renice -n 0 -p $!
renice: failed to set priority for 3234 (process ID): Permission denied
```

**"To clean up zombies, send SIGHUP to the parent."** A zombie is already
dead; nothing you send it changes anything. It disappears when its parent
calls `wait()`, or when the parent exits and the zombie is handed to PID 1
(or a subreaper), which reaps it.

**"`echo w > /proc/sysrq-trigger` is an emergency kill."** `w` doesn't kill
anything. It prints a stack trace of every task in `D` to the kernel log,
which is very useful when you're debugging a hang.

## The same priority, four different numbers

The most confusing part was priority numbers. A process with nice 5 shows up
as 14, 85 or 25 depending on which tool you ask, and a `SCHED_FIFO` task
at priority 50 shows as 90, 9 or -51:

| Where you look | nice 5 | `SCHED_FIFO` 50 |
|---|---|---|
| `ps -o pri` | 14 | 90 |
| `ps -l`, `PRI` | 85 | 9 |
| `top`, `PR` | 25 | -51 |
| `/proc/PID/stat`, field 18 | 25 | -51 |

Each tool shifts the kernel's internal priority by a different offset. The
guide has the table with the formula for each column, checked on Ubuntu
24.04. Compare `NI` and `RTPRIO` when you want to know what was really set,
and never compare `PRI` from one tool with a number from another.

## Making a process stick in D

Uninterruptible sleep is the state everyone asks about and nobody can
reproduce. The usual advice, "run `sync`", rarely shows anything on a fast
disk. The guide's `dstate_demo` uses `vfork()`, which blocks the parent in
the kernel until the child exits:

```
$ ./basic/dstate_demo 30 &
$ ps -o pid,stat,wchan:20,cmd -p $!
    PID STAT WCHAN                CMD
   3036 D    kernel_clone         ./basic/dstate_demo 30
```

It is the killable kind of `D`, so `kill` ends it at once, while a signal the
program ignores does not wake it. A plain `D`, such as a process stuck on a
hung NFS mount, ignores even `SIGKILL`, yet `ps` shows both as `D`.

## Links

- Guide: [English](https://abdelhaleemahmed.github.io/linux-process-states/) ·
  [العربية](https://abdelhaleemahmed.github.io/linux-process-states/ar/)
- Source and examples: [github.com/abdelhaleemahmed/linux-process-states](https://github.com/abdelhaleemahmed/linux-process-states)

The text is CC BY 4.0 and the example code is MIT, so you're welcome to use
it in your own training.
