---
title: "Linux process states: what ps is really telling you"
date: 2026-12-15
categories: ["software"]
tags: ["linux", "processes", "sysadmin", "documentation", "c", "gdb", "arabic", "open-source"]
---

Every Linux admin reads the `STAT` column in `ps` many times a day: `R`, `S`,
`D`, `Z`. Most of us learned what the letters mean from blog posts and cheat
sheets, and so did I. In early 2025 I wrote a guide to process states for my
students, put it aside, and came back to it this month to publish it.

Checking it before publishing changed the whole guide. About 25 things in my
own draft were wrong, and several of them are mistakes you'll find in many
articles online. Fixing the sentences wasn't enough: a reader has no reason
to believe my corrected sentence over someone else's wrong one. So I rewrote
the guide around one rule: **nothing is claimed that isn't shown.** Every
chapter runs a small program, shows the real output from a lab VM, and only
then explains it.

The guide: **[Linux Process States](https://abdelhaleemahmed.github.io/linux-process-states/)**
([العربية](https://abdelhaleemahmed.github.io/linux-process-states/ar/)).

![Linux process states and transitions](process-states.svg)

## Myths, and the output that settles them

Every output below comes from the guide's lab VM (Rocky Linux 9, kernel
5.14, 2 CPUs).

### "`kill -9` always works"

Not on a process in `D`, uninterruptible sleep. The guide makes a real one:
it suspends a small device-mapper disk, so a write to it waits for an answer
that doesn't come.

```
$ dd if=/dev/zero of=/mnt/slow/file bs=4k count=1 oflag=direct & d=$!
$ kill -KILL $d; sleep 1; ps -o pid,stat,wchan:20,cmd -p $d
    PID STAT WCHAN                CMD
  31996 D    xfs_buf_submit       dd if=/dev/zero of=/mnt/slow/file bs=4k count=1 oflag=direct
```

The `SIGKILL` stays pending until the wait ends. The moment the disk is
resumed, it takes effect:

```
$ sudo dmsetup resume slowdisk; sleep 1; ps -o pid,stat,cmd -p $d
[1]+  Killed                  dd if=/dev/zero of=/mnt/slow/file bs=4k count=1 oflag=direct
```

### "The `b` column of `vmstat` counts the processes in `D`"

During that same hang, with `dd` in `D` waiting for a disk:

```
$ vmstat 1 3
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 0  0      0 365412  86796 1344404    0    0   103   454  443  646  7  3 90  0  0
 0  0      0 365412  86796 1344404    0    0     0     0   55   64  0  0 100  0  0
 0  0      0 365412  86796 1344404    0    0     0     0   49   53  0  0 100  0  0
```

`b` is 0. It counts only tasks that wait in the kernel's I/O-wait functions,
and this one waits in a general "wait for completion". A process stuck in
`fsync()` does show up in `b`; this one doesn't. Use `ps` to find `D` tasks,
not `vmstat`.

### "Zombies can be killed"

They are already dead. A parent that forks a child every second and never
calls `wait()`:

```
$ ps -eo stat= | grep -c '^Z'; sleep 5; ps -eo stat= | grep -c '^Z'
6
11
$ kill $pp; sleep 1; ps -eo stat= | grep -c '^Z'
0
```

Killing the *parent* clears them: its zombies go to PID 1, which reaps them
at once. Sending signals to the zombies, or `SIGHUP` to the parent, does
nothing useful.

### "`K` is the state of a sleeping kernel thread"

`ps` never showed `K`. Kernels 2.6.33 to 3.13 had `K (wakekill)` in their
table of state names, but the kernel masked that bit out before reporting
the state. The bits are still there today, and more of them: tracing the
scheduler with `bpftrace`, the `vfork()` wait of the guide's `dstate_demo`
has the state value 8450.

```
@[dstate_demo, 8450]: 1
@[dstate_demo, 8193]: 1
@[dstate_demo, 128]: 2
```

8450 is `TASK_FREEZABLE | TASK_WAKEKILL | TASK_UNINTERRUPTIBLE`, and `ps`
reports it as a plain `D`. Idle kernel threads do have their own letter,
`I`, since Linux 4.14.

### "A system call is a context switch"

It's a mode switch: the same task enters the kernel and comes back, without
giving up the CPU. `dd` with one-byte blocks makes two million system calls:

```
$ sudo perf stat -e context-switches,cpu-migrations dd if=/dev/zero of=/dev/null bs=1 count=1000000
...
                10      context-switches
                 0      cpu-migrations

       1.421067695 seconds time elapsed

       0.729336000 seconds user
       0.650969000 seconds sys
```

Ten context switches, in 0.65 seconds spent in the kernel (`sys`). Switches come from waiting and from sharing a CPU.
(Run that `perf stat` without `sudo` on a default RHEL-like system and it
prints 0, whatever happens: it can then only count user mode, and says so
with a quiet `:u`.)

### "Real-time priorities 1–49 are FIFO and 50–99 are round-robin"

```
$ chrt -m
SCHED_OTHER min/max priority	: 0/0
SCHED_FIFO min/max priority	: 1/99
SCHED_RR min/max priority	: 1/99
SCHED_BATCH min/max priority	: 0/0
SCHED_IDLE min/max priority	: 0/0
SCHED_DEADLINE min/max priority	: 0/0
```

Both policies use the full range; the policy is a separate setting. And
real-time beats normal completely, up to a safety margin: a `SCHED_FIFO`
task against a normal one on the same CPU got 95% against 3%. Two
`SCHED_FIFO` tasks of the same priority got 94.7% and **0.0%**: the margin is
reserved for normal tasks, not for the other real-time task.

### "Only root can use nice values -20 to -11"

Any *lowering* of a nice value needs permission, even going from 5 back to
0:

```
$ renice -n 5 -p $!
3234 (process ID) old priority 0, new priority 5
$ renice -n 0 -p $!
renice: failed to set priority for 3234 (process ID): Permission denied
```

### "If the port accepts connections, the service is up"

A stopped web server (`T`, someone pressed `Ctrl+Z` or sent `SIGSTOP`):

```
$ curl -s -o /dev/null -w '%{http_code}\n' --max-time 3 http://127.0.0.1:8000/; echo "curl exit status $?"
000
curl exit status 28
$ ss -ltn 'sport = :8000'
State        Recv-Q       Send-Q             Local Address:Port             Peer Address:Port
LISTEN       1            5                      127.0.0.1:8000                  0.0.0.0:*
```

The kernel completed the connection and queued it (`Recv-Q` 1) for a program
that will never pick it up. A port check says "up"; only a real request
tells the truth.

### "Attaching a debugger is harmless"

Usually it is. But on a process with a thread in `D`, `gdb -p` hangs: it
must stop every thread, and a thread in `D` can't stop until its wait ends.

```
$ time timeout -s KILL 10 gdb -q -batch -p $p -ex "info threads"
[New LWP 34360]
[New LWP 34359]
[New LWP 34358]
[New LWP 34357]
Killed

real	0m10.004s
user	0m0.000s
sys	0m0.003s
```

Worse, the stop it requested stays pending. When the disk came back, the
whole service stopped:

```
$ sudo dmsetup resume datadisk; sleep 1; ps -L -o pid,lwp,stat,wchan:22,comm -p $p
    PID     LWP STAT WCHAN                  COMMAND
  34355   34355 Tl   do_signal_stop         logsvc
  34355   34357 Tl   do_signal_stop         logsvc
  ...
```

The storage was fixed and the service was still down, until `kill -CONT`.
This comes from the guide's case study, where a small service stops
answering and you find out why, layer by layer, using only `/proc`.

## What the guide covers

- **Processes from scratch:** what a process is, how a program becomes one
  (`fork`, `exec`, `wait`, step by step under `strace`), and what it needs
  from the system.
- **The states, hands-on:** one chapter per group of states, `R`, then `S`,
  `D` and `I`, then `T` and `t`, then `Z` and `X`. In each, a program puts a
  process into the state, and you watch and poke it.
- **Signals and signal handlers:** why programs handle signals, how the
  kernel delivers them, `EINTR` and `SA_RESTART`, and what a handler may do.
- **Looking inside a process with gdb:** `fork` seen from both processes, a
  program stopped inside its signal handler, attaching to a running service,
  and core dumps.
- **Context switches, priorities, containers and observability:**
  measured, not described: `perf`, `chrt`, PID 1 in a container, BPF tools.
- **Four troubleshooting labs** (zombies, a hang in `D`, a stopped service,
  saturated CPUs), a **case study**, a cheat sheet and a glossary.

Every example program is explained line by line, every tool option by
option, and every chapter ends with exercises whose answers were run on the
same VM. A test script runs all the programs and checks that each really
reaches the state the guide says it does.

## Links

- Guide: [English](https://abdelhaleemahmed.github.io/linux-process-states/) ·
  [العربية](https://abdelhaleemahmed.github.io/linux-process-states/ar/)
- Source and examples: [github.com/abdelhaleemahmed/linux-process-states](https://github.com/abdelhaleemahmed/linux-process-states)

The text is CC BY 4.0 and the example code is MIT, so you're welcome to use
it in your own training.
