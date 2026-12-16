---
title: "Linux process states: what ps is really telling you"
date: 2026-12-16
categories: ["software"]
tags: ["linux", "processes", "sysadmin", "documentation", "c", "gdb", "arabic", "open-source"]
---

Every Linux admin reads the `STAT` column in `ps` many times a day: `R`, `S`,
`D`, `Z`. **[Linux Process States](https://abdelhaleemahmed.github.io/linux-process-states/)**
([العربية](https://abdelhaleemahmed.github.io/linux-process-states/ar/)) is a
free, hands-on guide that doesn't stop at a table of letters: a small
program puts a process into each state, you see the real output, and the
explanation follows from what is on the screen. When a process hangs,
refuses to die or piles up zombies, you'll know where to look and what the
numbers mean.

![Linux process states and transitions](process-states.svg)

## Common beliefs, tested

Here are some things often said about process states, each put to the test
on a real system. Every output below comes from the guide's lab VM (Rocky
Linux 9, kernel 5.14, 2 CPUs).

### "`kill -9` always works"

Not on a process in `D`, uninterruptible sleep. The guide's
[troubleshooting labs](https://abdelhaleemahmed.github.io/linux-process-states/22-troubleshooting-labs.html) make a real one:
it suspends a small device-mapper disk, so a write to it waits for an answer
that doesn't come.

```
$ sudo dmsetup suspend --nolockfs slowdisk
$ dd if=/dev/zero of=/mnt/slow/file bs=4k count=1 oflag=direct & d=$!
[1] 31996
$ kill -KILL $d; sleep 1; ps -o pid,stat,wchan:20,cmd -p $d
    PID STAT WCHAN                CMD
  31996 D    xfs_buf_submit       dd if=/dev/zero of=/mnt/slow/file bs=4k count=1 oflag=direct
```

The `SIGKILL` stays pending until the wait ends. The moment the disk is
resumed, it takes effect, and `ps` finds nothing left:

```
$ sudo dmsetup resume slowdisk; sleep 1; ps -o pid,stat,cmd -p $d
[1]+  Killed                  dd if=/dev/zero of=/mnt/slow/file bs=4k count=1 oflag=direct
    PID STAT CMD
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
and this one waits in a general "wait for completion". A task stuck in
`fsync()` waiting for the disk does show up in `b`, as the guide's
[case study](https://abdelhaleemahmed.github.io/linux-process-states/23-the-service-that-stopped-answering.html) shows. Use `ps` to find `D` tasks, not `vmstat`.

### "A zombie can be killed"

A zombie has already exited; there is nothing left to kill. Here is a
parent that forks a child every second and never calls `wait()`:

```
$ python3 -c 'import os, time; [(os.fork() == 0 and os._exit(0)) or time.sleep(1) for _ in range(120)]' &
[1] 2146
$ ps -eo stat= | grep -c '^Z'; sleep 5; ps -eo stat= | grep -c '^Z'
6
11
```

One more zombie every second. `kill -9` on one of them changes nothing:

```
$ z=$(ps -eo pid=,stat= | awk '$2 ~ /^Z/ {print $1; exit}'); kill -KILL $z; ps -o pid,ppid,stat,cmd -p $z
    PID    PPID STAT CMD
   2147    2146 Z    [python3] <defunct>
```

Ending the *parent* clears them all: its zombies go to PID 1, which reaps
them at once.

```
$ pp=$(ps -o ppid= -p $z); kill $pp; sleep 1; ps -eo stat= | grep -c '^Z'
[1]+  Terminated              python3 -c 'import os, time; [(os.fork() == 0 and os._exit(0)) or time.sleep(1) for _ in range(120)]'
0
```

The lasting fix is a parent that calls `wait()` for its children, which the
chapter [Ending: Z and X](https://abdelhaleemahmed.github.io/linux-process-states/09-ending.html) builds in C.

### "`K` is the state of a sleeping kernel thread"

`ps` never showed `K`. Kernels 2.6.33 to 3.13 had `K (wakekill)` in their
table of state names, but the kernel masked that bit out before reporting
the state. The bits are still there today, and more of them. This
`bpftrace` one-liner counts the raw state of the guide's `dstate_demo`
each time one of its tasks leaves the CPU; `dstate_demo` blocks in
`vfork()`, the `D` state, for 2 seconds:

```
$ (sleep 4; ./basic/dstate_demo 2) & sudo bpftrace -e 'rawtracepoint:sched_switch /comm == "dstate_demo"/ { @[comm, args.prev->__state] = count(); } interval:s:9 { exit(); }'
[4] 5621
WARNING: Kernel version (5.14.0-687.12.1.el9_8.x86_64) is lower than the minimum supported kernel version (5.15.0). Some features/scripts may not work as expected.
Attached 2 probes
parent PID 5634 will be in state D for about 2 seconds. Try:
  ps -o pid,stat,wchan:20,cmd -p 5634
parent resumed; child 5635 has exited


@[dstate_demo, 8450]: 1
@[dstate_demo, 8193]: 1
@[dstate_demo, 128]: 2
```

The values are sets of bits:

| Value | Bits | `ps` shows |
|---|---|---|
| 8450 | `TASK_FREEZABLE \| TASK_WAKEKILL \| TASK_UNINTERRUPTIBLE`: the parent's wait in `vfork()` | `D` |
| 8193 | `TASK_FREEZABLE \| TASK_INTERRUPTIBLE`: the child's sleep | `S` |
| 128 | `TASK_DEAD`: each task's last switch, at exit | (gone) |

`ps` reports only the basic state, so the killable, freezable wait is a
plain `D`. Idle kernel threads do have their own letter, `I`, since Linux
4.14. The guide's [state reference](https://abdelhaleemahmed.github.io/linux-process-states/11-state-reference.html) lists every
letter with the kernel code behind it.

### "A system call is a context switch"

It's a mode switch: the same task enters the kernel and comes back, without
giving up the CPU. `dd` with one-byte blocks makes two million system calls,
a million reads and a million writes:

```
$ sudo perf stat -e context-switches,cpu-migrations dd if=/dev/zero of=/dev/null bs=1 count=1000000
...
                10      context-switches
                 0      cpu-migrations

       1.421067695 seconds time elapsed

       0.729336000 seconds user
       0.650969000 seconds sys
```

Ten context switches, in 0.65 seconds spent in the kernel (`sys`). Switches
come from waiting and from sharing a CPU, not from system calls. (Run that
`perf stat` without `sudo` on a default RHEL-like system and it prints 0,
whatever happens: an unprivileged user can then count only user mode, and
`perf` says so with a quiet `:u`. The chapter
[Context Switching](https://abdelhaleemahmed.github.io/linux-process-states/15-context-switching.html) has the details.)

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

Both policies use the full range; the policy is a separate setting. And a
real-time task beats a normal one completely, up to a safety margin. Two
busy tasks on CPU 0, one of them switched to `SCHED_FIFO` priority 50:

```
$ taskset -c 0 ./basic/cpu_bound 10 > /dev/null & n=$!; taskset -c 0 ./basic/cpu_bound 10 > /dev/null & r=$!
[1] 3512
[2] 3513
$ sudo chrt -f -p 50 $r
$ chrt -p $r; chrt -p $n
pid 3513's current scheduling policy: SCHED_FIFO
pid 3513's current scheduling priority: 50
pid 3512's current scheduling policy: SCHED_OTHER
pid 3512's current scheduling priority: 0
$ top -b -n 2 -d 3 -p $n,$r | tail -3; ps -o pid,cls,rtprio,ni,pri,stat,cmd -p $n,$r
    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   3513 vagrant  -51   0    2656   1600   1496 R  95.0   0.1   0:05.37 cpu_bound
   3512 vagrant   20   0    2656   1604   1500 R   3.0   0.1   0:00.64 cpu_bound
    PID CLS RTPRIO  NI PRI STAT CMD
   3512  TS      -   0  19 R    ./basic/cpu_bound 10
   3513  FF     50   -  90 R    ./basic/cpu_bound 10
```

95% against 3%: the kernel keeps the last 5% of each second for normal
tasks. That margin is for normal tasks only. Two `SCHED_FIFO` tasks of the
same priority on one CPU get about 95% and 0%: the first never yields, and
the second gets nothing. The guide's
[Priorities](https://abdelhaleemahmed.github.io/linux-process-states/16-priorities.html) chapter shows that run too.

### "Only root can use nice values -20 to -11"

Any *lowering* of a nice value needs permission, even going from 5 back to
0:

```
$ sleep 30 &
[1] 2138
$ renice -n 5 -p $!
2138 (process ID) old priority 0, new priority 5
$ renice -n 0 -p $!
renice: failed to set priority for 2138 (process ID): Permission denied
```

### "If the port accepts connections, the service is up"

A small web server, stopped with `SIGSTOP` (as `Ctrl+Z` would stop it):

```
$ python3 -m http.server 8000 --bind 127.0.0.1 > /dev/null 2>&1 & w=$!
[1] 32430
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/
200
$ kill -STOP $w
$ curl -s -o /dev/null -w '%{http_code}\n' --max-time 3 http://127.0.0.1:8000/; echo "curl exit status $?"
000

[1]+  Stopped                 python3 -m http.server 8000 --bind 127.0.0.1 > /dev/null 2>&1
curl exit status 28
$ ss -ltn 'sport = :8000'
State        Recv-Q       Send-Q             Local Address:Port             Peer Address:Port
LISTEN       1            5                      127.0.0.1:8000                  0.0.0.0:*
```

`curl` timed out (exit status 28), yet the kernel completed the connection
and queued it (`Recv-Q` 1) for a program that will never pick it up. A
port check says "up"; only a real request tells the truth.

### "Attaching a debugger is harmless"

Usually it is. But on a process with a thread in `D`, `gdb -p` hangs: it
must stop every thread, and a thread in `D` can't stop until its wait ends.
Here `$p` is a small service with one thread stuck in `fsync()` on a
suspended disk:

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
whole service stopped (the output shows two of its five threads):

```
$ sudo dmsetup resume datadisk; sleep 1; ps -L -o pid,lwp,stat,wchan:22,comm -p $p
    PID     LWP STAT WCHAN                  COMMAND
  34355   34355 Tl   do_signal_stop         logsvc
  34355   34357 Tl   do_signal_stop         logsvc
  ...
```

The storage was fixed and the service was still down, until `kill -CONT`.
This comes from the guide's case study
[The Service That Stopped Answering](https://abdelhaleemahmed.github.io/linux-process-states/23-the-service-that-stopped-answering.html),
where a service stops answering and you find out why, layer by layer,
without stopping it.

## What the guide covers

27 chapters in five parts, each chapter opening with its core ideas:

- **Processes from scratch** (chapters 1–4): what a process is, how a
  program becomes one (`fork`, `exec`, `wait`, step by step under
  `strace`), what it needs from the system, and how to find and watch it.
- **The states, hands-on** (5–10): one chapter per group of states, `R`,
  then `S`, `D` and `I`, then `T` and `t`, then `Z` and `X`. In each, a
  program puts a process into the state, and you watch and poke it. The
  last chapter shows that a multithreaded process has no single state: one
  thread can run while another sleeps and a third is stuck in `D`.
- **State reference** (11–12): every state letter with its kernel
  definition, every transition with its cause, and an interactive
  simulator.
- **Advanced topics** (13–20): the load average, Pressure Stall
  Information, context switches, priorities and real-time scheduling,
  signals and signal handlers, looking inside a process with `gdb`, PID 1
  in a container, and BPF tools that show where a task's time goes.
- **Troubleshooting** (21–27): monitoring tools, four labs (zombies, a hang
  in `D`, a stopped service, saturated CPUs), four case studies (a service
  that stopped answering, an application that froze in a deadlock, a job
  slowed down by a CPU limit on an idle machine, and a 2.5-hour unzip on a
  64-thread server), and practice problems.
- **Appendices:** a symptom guide, a cheat sheet, reference tables, further
  reading and a glossary. Learning paths on the home page show where to
  start.

Every hands-on chapter has a terminal recording that plays in the page,
and 27 diagrams draw what the text explains: the state machine, the path of
a signal, a zombie being reaped, the lock chain behind a frozen service.
Every example program is explained line by line and every tool option by
option. The chapters end with exercises whose answers were run on the same
VM, and a test script runs all the programs and checks that each really
reaches the state the guide says it does.

## Links

- Guide: [English](https://abdelhaleemahmed.github.io/linux-process-states/) ·
  [العربية](https://abdelhaleemahmed.github.io/linux-process-states/ar/)

The text is CC BY 4.0, and the example programs, which you can download
from each chapter, are MIT, so you're welcome to use them in your own
training.
