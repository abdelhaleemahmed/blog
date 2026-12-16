---
title: "حالات العمليات في لينكس: ما الذي يخبرك به ps فعلًا"
date: 2026-12-16
categories: ["software"]
tags: ["linux", "processes", "sysadmin", "documentation", "c", "gdb", "arabic", "open-source"]
---

يقرأ كل مدير أنظمة لينكس العمود `STAT` في مخرجات `ps` مرات كثيرة في اليوم:
`R` و`S` و`D` و`Z`. **[حالات العمليات في لينكس](https://abdelhaleemahmed.github.io/linux-process-states/ar/)**
([English](https://abdelhaleemahmed.github.io/linux-process-states/)) دليل عملي مجاني لا يكتفي بجدول للأحرف: برنامج صغير يضع
عملية في كل حالة، فترى المخرجات الحقيقية، ثم يأتي الشرح مما تراه على الشاشة.
وحين تتعلّق عملية، أو ترفض أن تنتهي، أو تتراكم عمليات الزومبي، ستعرف أين تبحث
وماذا تعني الأرقام.

![حالات العمليات في لينكس والانتقالات بينها](process-states.svg)

## أقوال شائعة تحت الاختبار

هذه أقوال تتكرر كثيرًا عن حالات العمليات، وكل واحد منها مُختبَر على نظام
حقيقي. كل المخرجات أدناه من آلة المختبر الافتراضية للدليل (Rocky Linux 9،
النواة 5.14، معالجان).

### "الأمر `kill -9` ينجح دائمًا"

لا ينجح مع عملية في الحالة `D`، أي السكون غير القابل للمقاطعة. تصنع
[مختبرات استكشاف الأعطال](https://abdelhaleemahmed.github.io/linux-process-states/ar/22-troubleshooting-labs.html) في الدليل
عملية كهذه فعلًا: تعلّق قرصًا صغيرًا من نوع device-mapper، فتنتظر الكتابة
عليه ردًّا لا يأتي.

```
$ sudo dmsetup suspend --nolockfs slowdisk
$ dd if=/dev/zero of=/mnt/slow/file bs=4k count=1 oflag=direct & d=$!
[1] 31996
$ kill -KILL $d; sleep 1; ps -o pid,stat,wchan:20,cmd -p $d
    PID STAT WCHAN                CMD
  31996 D    xfs_buf_submit       dd if=/dev/zero of=/mnt/slow/file bs=4k count=1 oflag=direct
```

تبقى الإشارة `SIGKILL` معلّقة حتى ينتهي الانتظار. ولحظة استئناف القرص تأخذ
مفعولها، فلا يجد `ps` شيئًا:

```
$ sudo dmsetup resume slowdisk; sleep 1; ps -o pid,stat,cmd -p $d
[1]+  Killed                  dd if=/dev/zero of=/mnt/slow/file bs=4k count=1 oflag=direct
    PID STAT CMD
```

### "العمود `b` في `vmstat` يعدّ العمليات في الحالة `D`"

أثناء التعليق نفسه، و`dd` في الحالة `D` ينتظر القرص:

```
$ vmstat 1 3
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 0  0      0 365412  86796 1344404    0    0   103   454  443  646  7  3 90  0  0
 0  0      0 365412  86796 1344404    0    0     0     0   55   64  0  0 100  0  0
 0  0      0 365412  86796 1344404    0    0     0     0   49   53  0  0 100  0  0
```

قيمة `b` صفر. فهو يعدّ فقط المهام التي تنتظر داخل دوال انتظار الإدخال
والإخراج في النواة، وهذه المهمة تنتظر في انتظار عام "حتى الاكتمال". أما المهمة
العالقة في `fsync()` تنتظر القرص فتظهر في `b`، كما تُظهر
[دراسة الحالة](https://abdelhaleemahmed.github.io/linux-process-states/ar/23-the-service-that-stopped-answering.html) في الدليل.
ابحث عن مهام `D` بالأمر `ps`، لا بالأمر `vmstat`.

### "يمكن قتل عملية الزومبي"

عملية الزومبي انتهت أصلًا، فلم يبقَ فيها ما يُقتل. هذه عملية أم تنشئ عملية ابنًا
كل ثانية ولا تستدعي `wait()` أبدًا:

```
$ python3 -c 'import os, time; [(os.fork() == 0 and os._exit(0)) or time.sleep(1) for _ in range(120)]' &
[1] 2146
$ ps -eo stat= | grep -c '^Z'; sleep 5; ps -eo stat= | grep -c '^Z'
6
11
```

عملية زومبي جديدة كل ثانية. والأمر `kill -9` على إحداها لا يغيّر شيئًا:

```
$ z=$(ps -eo pid=,stat= | awk '$2 ~ /^Z/ {print $1; exit}'); kill -KILL $z; ps -o pid,ppid,stat,cmd -p $z
    PID    PPID STAT CMD
   2147    2146 Z    [python3] <defunct>
```

إنهاء العملية *الأم* يزيلها كلها: تنتقل عمليات الزومبي التابعة لها إلى العملية
رقم 1، فتحصدها فورًا.

```
$ pp=$(ps -o ppid= -p $z); kill $pp; sleep 1; ps -eo stat= | grep -c '^Z'
[1]+  Terminated              python3 -c 'import os, time; [(os.fork() == 0 and os._exit(0)) or time.sleep(1) for _ in range(120)]'
0
```

والحل الدائم عملية أم تستدعي `wait()` لأبنائها، وهو ما يبنيه فصل
[الانتهاء: Z وX](https://abdelhaleemahmed.github.io/linux-process-states/ar/09-ending.html) بلغة C.

### "الحالة `K` حالة خيط نواة ساكن"

لم يعرض `ps` الحرف `K` قط. احتوى جدول أسماء الحالات في الأنوية من 2.6.33 إلى
3.13 على `K (wakekill)`، لكن النواة كانت تحذف هذا البت قبل الإبلاغ عن الحالة.
والبتات ما زالت موجودة اليوم، بل زادت. يعدّ هذا الأمر من `bpftrace` الحالة
الخام لبرنامج الدليل `dstate_demo` في كل مرة تغادر فيها إحدى مهامه المعالج؛
ويبقى `dstate_demo` معلّقًا في `vfork()`، أي في الحالة `D`، لمدة ثانيتين:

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

القيم مجموعات من البتات:

| القيمة | البتات | ما يعرضه `ps` |
|---|---|---|
| 8450 | `TASK_FREEZABLE \| TASK_WAKEKILL \| TASK_UNINTERRUPTIBLE`: انتظار العملية الأم في `vfork()` | `D` |
| 8193 | `TASK_FREEZABLE \| TASK_INTERRUPTIBLE`: سكون العملية الابن | `S` |
| 128 | `TASK_DEAD`: آخر تبديل لكل مهمة، عند انتهائها | (اختفت) |

لا يعرض `ps` إلا الحالة الأساسية، فيظهر الانتظار القابل للقتل والتجميد على أنه
`D` عادية. أما خيوط النواة الخاملة فلها حرف خاص بها فعلًا، هو `I`، منذ لينكس
4.14. ويسرد [مرجع الحالات](https://abdelhaleemahmed.github.io/linux-process-states/ar/11-state-reference.html) في الدليل كل حرف
مع شيفرة النواة التي تقف وراءه.

### "استدعاء النظام تبديلُ سياق"

بل هو تبديل نمط: تدخل المهمة نفسها إلى النواة ثم تعود، دون أن تتخلى عن
المعالج. ينفّذ `dd` بكتل حجمها بايت واحد مليونَي استدعاء نظام، مليون قراءة
ومليون كتابة:

```
$ sudo perf stat -e context-switches,cpu-migrations dd if=/dev/zero of=/dev/null bs=1 count=1000000
...
                10      context-switches
                 0      cpu-migrations

       1.421067695 seconds time elapsed

       0.729336000 seconds user
       0.650969000 seconds sys
```

عشرة تبديلات سياق، في 0.65 ثانية قضتها المهمة داخل النواة (`sys`). تأتي
التبديلات من الانتظار ومن مشاركة المعالج، لا من استدعاءات النظام. (وإن شغّلت
`perf stat` هذا دون `sudo` على نظام مشابه لـ RHEL بإعداداته الافتراضية فسيطبع 0
مهما حدث: لا يستطيع المستخدم غير المميّز حينها إلا عدّ نمط المستخدم، ويقول
`perf` ذلك بلاحقة `:u` صغيرة. وفي فصل
[تبديل السياق](https://abdelhaleemahmed.github.io/linux-process-states/ar/15-context-switching.html) التفاصيل.)

### "أولويات الوقت الحقيقي من 1 إلى 49 لسياسة FIFO ومن 50 إلى 99 لسياسة round-robin"

```
$ chrt -m
SCHED_OTHER min/max priority	: 0/0
SCHED_FIFO min/max priority	: 1/99
SCHED_RR min/max priority	: 1/99
SCHED_BATCH min/max priority	: 0/0
SCHED_IDLE min/max priority	: 0/0
SCHED_DEADLINE min/max priority	: 0/0
```

كلتا السياستين تستخدم المدى الكامل، والسياسة إعداد منفصل عن الأولوية. ومهمة
الوقت الحقيقي تتقدم على المهمة العادية تمامًا، حتى هامش أمان. مهمتان مشغولتان
على المعالج 0، حُوّلت إحداهما إلى `SCHED_FIFO` بأولوية 50:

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

95% مقابل 3%: تحتفظ النواة بآخر 5% من كل ثانية للمهام العادية. وهذا الهامش
للمهام العادية وحدها. فمهمتان من نوع `SCHED_FIFO` بالأولوية نفسها على معالج
واحد تحصلان على نحو 95% و0%: الأولى لا تتنازل عن المعالج أبدًا، والثانية لا
تحصل على شيء. ويعرض فصل [الأولويات](https://abdelhaleemahmed.github.io/linux-process-states/ar/16-priorities.html) في الدليل هذه
التجربة أيضًا.

### "قيم nice من ‎-20 إلى ‎-11 للمستخدم root فقط"

أي *خفض* لقيمة nice يحتاج إلى صلاحية، حتى لو كان من 5 إلى 0:

```
$ sleep 30 &
[1] 2138
$ renice -n 5 -p $!
2138 (process ID) old priority 0, new priority 5
$ renice -n 0 -p $!
renice: failed to set priority for 2138 (process ID): Permission denied
```

### "إذا قبل المنفذ الاتصالات فالخدمة تعمل"

خادم ويب صغير أُوقف بالإشارة `SIGSTOP` (كما يوقفه `Ctrl+Z`):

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

انتهت مهلة `curl` (حالة الخروج 28)، ومع ذلك أكملت النواة الاتصال ووضعته في
الطابور (`Recv-Q` قيمته 1) لبرنامج لن يأخذه أبدًا. فحص المنفذ يقول "تعمل"،
وطلب حقيقي وحده يكشف الحقيقة.

### "ربط منقّح الأخطاء بالعملية لا يضرها"

في الغالب لا يضرها. لكن مع عملية فيها خيط في الحالة `D` يتعلّق `gdb -p`: فعليه
أن يوقف كل الخيوط، والخيط في `D` لا يتوقف حتى ينتهي انتظاره. هنا `$p` خدمة
صغيرة أحد خيوطها عالق في `fsync()` على قرص معلّق:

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

والأسوأ أن طلب الإيقاف الذي أرسله يبقى معلّقًا. فلما عاد القرص توقفت الخدمة كلها
(تعرض المخرجات اثنين من خيوطها الخمسة):

```
$ sudo dmsetup resume datadisk; sleep 1; ps -L -o pid,lwp,stat,wchan:22,comm -p $p
    PID     LWP STAT WCHAN                  COMMAND
  34355   34355 Tl   do_signal_stop         logsvc
  34355   34357 Tl   do_signal_stop         logsvc
  ...
```

أُصلح التخزين والخدمة ما زالت متوقفة، حتى `kill -CONT`. وهذا من دراسة الحالة في
الدليل
[الخدمة التي توقفت عن الرد](https://abdelhaleemahmed.github.io/linux-process-states/ar/23-the-service-that-stopped-answering.html)،
حيث تتوقف خدمة عن الرد فتكتشف السبب طبقة بعد طبقة، دون أن توقفها.

## ماذا يغطي الدليل

27 فصلًا في خمسة أجزاء، يبدأ كل فصل بأفكاره الأساسية:

- **العمليات من الصفر** (الفصول 1–4): ما العملية، وكيف يصبح البرنامج عملية
  (`fork` و`exec` و`wait`، خطوة بخطوة تحت `strace`)، وما تحتاجه من النظام،
  وكيف تجدها وتراقبها.
- **الحالات عمليًا** (5–10): فصل لكل مجموعة من الحالات، `R`، ثم `S` و`D`
  و`I`، ثم `T` و`t`، ثم `Z` و`X`. في كل فصل يضع برنامج عملية في الحالة،
  فتراقبها وتختبرها. ويُظهر الفصل الأخير أن العملية متعددة الخيوط ليست لها حالة
  واحدة: قد يعمل خيط بينما يسكن آخر ويعلق ثالث في `D`.
- **مرجع الحالات** (11–12): كل حرف حالة مع تعريفه في النواة، وكل انتقال مع
  سببه، ومحاكٍ تفاعلي.
- **موضوعات متقدمة** (13–20): متوسط الحمل، ومعلومات توقف الضغط (PSI)، وتبديل
  السياق، والأولويات وجدولة الوقت الحقيقي، والإشارات ومعالجاتها، والنظر داخل
  العملية بالمنقّح `gdb`، والعملية رقم 1 داخل الحاوية، وأدوات BPF التي تبيّن
  أين يذهب وقت المهمة.
- **استكشاف الأعطال وإصلاحها** (21–27): أدوات المراقبة، وأربعة مختبرات (عمليات
  الزومبي، وتعليق في `D`، وخدمة موقوفة، ومعالجات مشبعة)، وأربع دراسات حالة
  (خدمة توقفت عن الرد، وتطبيق تجمّد في قفل متبادل، ومهمة أبطأها حدّ للمعالج على
  آلة خاملة، وفك ضغط استغرق ساعتين ونصفًا على خادم بأربعة وستين خيطًا)، ومسائل
  للتدريب.
- **الملاحق:** دليل الأعراض، وورقة مرجعية للأوامر، وجداول مرجعية، وقراءات إضافية،
  ومسرد للمصطلحات. وتبيّن مسارات التعلم في الصفحة الرئيسية من أين تبدأ.

لكل فصل عملي تسجيل للطرفية يعمل داخل الصفحة، و27 مخططًا ترسم ما يشرحه النص:
آلة الحالات، ومسار الإشارة، وحصاد عملية زومبي، وسلسلة الأقفال وراء خدمة متجمدة.
وكل برنامج مثال مشروح سطرًا سطرًا، وكل خيار في كل أداة مشروح. وتنتهي الفصول
بتمارين نُفّذت إجاباتها على الآلة الافتراضية نفسها، ويشغّل سكربت اختبار كل
البرامج ويتحقق من أن كلًّا منها يصل فعلًا إلى الحالة التي يقولها الدليل.

## روابط

- الدليل: [العربية](https://abdelhaleemahmed.github.io/linux-process-states/ar/) ·
  [English](https://abdelhaleemahmed.github.io/linux-process-states/)

النصوص مرخّصة بـ CC BY 4.0، وبرامج الأمثلة، التي يمكنك تنزيلها من كل فصل،
مرخّصة بـ MIT، فلك أن تستخدمها في تدريبك.
