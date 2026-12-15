---
title: "virtio-vbox: صناديق Vagrant تُعيد إليك مساحة القرص"
date: 2026-12-15
categories: ["cloud"]
tags: ["vagrant", "virtualbox", "packer", "vdi", "trim", "devops", "open-source"]
---

أُنشئ كثيرًا من الأجهزة الافتراضية المؤقتة للتدريس والاختبار، وكان VirtualBox
يلتهم قرصي باستمرار. يكتب الجهاز الافتراضي بضعة جيجابايتات، ثم تحذفها داخل
النظام الضيف، فيبقى ملف القرص على الجهاز المضيف بالحجم نفسه. الحل موجود في
VirtualBox منذ سنوات: قرص بصيغة **VDI** مع تفعيل خاصية **discard** يتقلّص عندما
يُشغّل النظام الضيف أمر TRIM. لكن صناديق Vagrant العامة التي كنت أستخدمها لا تدعم
ذلك، فبنيت صناديقي بنفسي.

والنتيجة هي [**virtio-vbox**](https://github.com/abdelhaleemahmed/virtio-vbox):
خمسة صناديق لينكس، الإصدار 1.0.0، مبنية بأداة Packer انطلاقًا من قوالب
[Bento](https://github.com/chef/bento) التابعة لشركة Chef، ومنشورة كإصدار على
[GitHub](https://github.com/abdelhaleemahmed/virtio-vbox/releases/tag/v1.0.0).

```bash
vagrant init virtio-vbox/rockylinux-9 https://abdelhaleemahmed.github.io/virtio-vbox/catalog/rockylinux-9.json
vagrant up
```

الرابط هو ملف فهرس صغير (بيانات وصفية لصندوق Vagrant) يسرد كل إصدار مع رابط
التنزيل ومجموع التحقق SHA256، فيتحقق Vagrant من الملف المُنزَّل، ويظل أمر
`vagrant box outdated` يُعلمك بصدور إصدار جديد. كنت أنوي استخدام سجل HCP Vagrant،
لكن HashiCorp توقفت عن قبول صناديق جديدة فيه في 1 أكتوبر 2026، وستوقفه نهائيًا
في 31 ديسمبر 2026.

## ماذا يوجد في الصندوق

| النظام | الصندوق | ملف الفهرس (`box_url`) |
|---|---|---|
| Rocky Linux 8.10 | `virtio-vbox/rockylinux-8` | [rockylinux-8.json](https://abdelhaleemahmed.github.io/virtio-vbox/catalog/rockylinux-8.json) |
| Rocky Linux 9.8 | `virtio-vbox/rockylinux-9` | [rockylinux-9.json](https://abdelhaleemahmed.github.io/virtio-vbox/catalog/rockylinux-9.json) |
| Rocky Linux 10.2 | `virtio-vbox/rockylinux-10` | [rockylinux-10.json](https://abdelhaleemahmed.github.io/virtio-vbox/catalog/rockylinux-10.json) |
| Ubuntu 26.04 | `virtio-vbox/ubuntu-26.04` | [ubuntu-26.04.json](https://abdelhaleemahmed.github.io/virtio-vbox/catalog/ubuntu-26.04.json) |
| Debian 13.5 | `virtio-vbox/debian-13` | [debian-13.json](https://abdelhaleemahmed.github.io/virtio-vbox/catalog/debian-13.json) |

في كل صندوق:

- **قرص VDI مع خاصيتي discard والقرص غير الدوّار**، فيصل أمر TRIM من داخل
  النظام الضيف إلى الملف على الجهاز المضيف
- تخزين **VirtIO** وإقلاع EFI وذاكرة 3 جيجابايت وقرص ديناميكي بسعة 64 جيجابايت
  بنظام ملفات ext4 للجذر
- **إضافات الضيف (Guest Additions)** مثبتة مسبقًا
- الأدوات التي كنت أثبتها يدويًا في كل مرة: `bat` و`eza` و`btop` و`ncdu`
  و`fzf` و`termshark`، إضافة إلى موجّه أوامر ملوّن، وسجل أوامر بطوابع زمنية،
  ورسالة ترحيب تعرض عنوان IP والمساحة الحرة

بنيت أيضًا صندوقَي Ubuntu 20.04 و24.04، لكنهما خرجا بتخزين SATA وإقلاع BIOS،
فأعيد بناءهما على VirtIO قبل أن ينضما إلى القائمة.

وبنيت كذلك صندوقَي Windows 10 LTSC وWindows Server 2022 من القوالب نفسها،
لكنهما يبقيان على جهازي: ترخيص مايكروسوفت لا يسمح بمشاركة صور Windows جاهزة.
ملفات الإجابة موجودة في المستودع، فيمكنك بناؤهما من نسختك الخاصة.

## صيغة VDI التي رفضها VirtualBox

كانت خطتي الأولى بسيطة: أبني الجهاز على قرص VDI وأضع هذا القرص في الصندوق.
إضافة VirtualBox لأداة Packer تُنشئ قرص VDI أثناء البناء أصلًا، لكن الأمر
`VBoxManage export` يحوّله إلى VMDK في كل مرة، وهذا مثبّت في شيفرة التصدير
داخل VirtualBox.

فعدّلت الإضافة في أبريل. أضفت خيار `disk_format` وخطوة تحوّل قرص VMDK المُصدَّر
إلى VDI من جديد وتعدّل ملف OVF ليشير إليه. نجح البناء، وفتحت طلب دمج في المشروع
الأصلي:
[hashicorp/packer-plugin-virtualbox#176](https://github.com/hashicorp/packer-plugin-virtualbox/pull/176).

ثم حاولت استيراد الصندوق:

```
VBoxManage: error: Unsupported format for virtual disk image box-disk001.vdi in OVF:
"http://www.virtualbox.org/VirtualBox/ExtPack/VDI"
```

مستورِد OVF في VirtualBox لا يقبل إلا أقراص **VMDK وRAW**. وVagrant يستورد كل
صندوق عبر هذا المستورِد، فوضع قرص VDI داخل صندوق طريق مسدود أيًّا كان من يبنيه.
خطوة التصدير التي كتبتها كانت تُنتج صناديق لا يستطيع أحد استخدامها.

## التحويل عند الإقلاع الأول

الحل الذي نجح ينقل التحويل إلى جهاز المستخدم. يحمل الصندوق قرص VMDK عاديًا،
ويحتوي ملف Vagrantfile الخاص بالصندوق على مُشغِّل (trigger) يعمل بعد أول
`vagrant up`:

1. يجد قرص الجهاز عبر `VBoxManage showvminfo`
2. يطفئ الجهاز بزر الطاقة ACPI، ليُفرغ النظام الضيف ذاكرته المؤقتة
3. ينسخ قرص VMDK إلى VDI بالأمر `VBoxManage clonemedium`
4. يفصل قرص VMDK ويربط قرص VDI مع `--discard on --nonrotational on`
5. يحذف قرص VMDK ويُشغّل الجهاز من جديد

يستغرق أول `vagrant up` دقيقة إضافية. وفي كل إقلاع بعده يجد المُشغِّل قرص VDI،
فيكتفي بالتأكد من أن discard ما زال مفعّلًا. وداخل النظام الضيف، يُعيد الأمر
`sudo fstrim -av` الكتل المحررة إلى الجهاز المضيف، وتشغّله صناديق Rocky
أسبوعيًا عبر `fstrim.timer`.

## ما الذي أصبحت عليه الإضافة

لم يكن طلب الدمج يستحق أن يموت مع الفكرة. الجزء الذي يعمل فعلًا هو اختيار صيغة
القرص الذي يعمل عليه الجهاز **أثناء** البناء، وكانت الإضافة تثبّتها على VDI.
فقلّصت طلب الدمج إلى هذا فقط: `disk_format = "VDI" | "VMDK" | "VHD"`، والقيمة
الافتراضية VDI حتى لا يتغير شيء على المستخدمين الحاليين، مع رسالة خطأ إذا طلبت
TRIM على قرص ليس VDI. حذفت تحويل التصدير وأضفت اختبارات.

وإلى أن يُراجَع الطلب في المشروع الأصلي، للنسخة المتفرعة إصدارها الخاص:

```hcl
packer {
  required_plugins {
    virtualbox = {
      version = "~> 1.2"
      source  = "github.com/abdelhaleemahmed/virtualbox"
    }
  }
}
```

## مشكلات واجهتها في الطريق

بناء تسعة أنظمة تشغيل على حاسوب محمول واحد بنظام Windows كشف بعض المشكلات التي
تستحق التدوين، وحلّ كل منها موجود في المستودع:

- **إضافات الضيف لم تُبنَ على Rocky 9.8.** نواته نقلت الدالة
  `timer_container_of()` وحذفت `from_timer()`، ففشل الإصداران 7.1.18 و7.2.8
  في بناء `vboxguest`. نجح إصدار أحدث هو 7.2.9، فأضفت إلى القوالب خيار
  `vbox_guest_additions_url` لاستبدال ملف الإضافات.
- **مثبّت Rocky أبلغ عن "Kickstart insufficient"** مع تقسيم بسيط من نوع
  `part / --grow`، لأنه أراد التصريح بقسم إقلاع BIOS. سطر واحد هو `reqpart`
  في ملف kickstart حلّ المشكلة.
- **توقف Debian 13 عند شاشة "Select a language".** كان الجهاز المضيف يُسقط بعض
  ضغطات المفاتيح بينما يكتب Packer أمر الإقلاع الطويل. إبطاء الكتابة بالخيار
  `boot_keygroup_interval = "250ms"` وتحميل النواة من سطر أوامر GRUB حلّ ذلك.
- **علِق بناء Ubuntu إلى الأبد** عند سؤال Wireshark: هل يُسمح لغير المستخدم الجذر
  بالتقاط الحزم؟ الحل كان تحديد الإجابة مسبقًا بالأمر `debconf-set-selections`.
- **تجاهل مثبّت Windows ملف الإجابة.** كاتب الأقراص المرنة في Packer يحفظ الملف
  `Autounattend.xml` باسم قصير هو `AUTOUN~1.XML`، والمثبّت لا يبحث عنه. صار سكربت
  PowerShell صغير يبني صورة قرص مضغوط بالاسم الطويل، باستخدام واجهة IMAPI2 المدمجة
  في Windows ودون أي أدوات إضافية.

## جرّبها

- الصناديق والقوالب: [github.com/abdelhaleemahmed/virtio-vbox](https://github.com/abdelhaleemahmed/virtio-vbox)
- التوثيق بالعربية: [abdelhaleemahmed.github.io/virtio-vbox/ar](https://abdelhaleemahmed.github.io/virtio-vbox/ar/)
- النسخة المتفرعة من الإضافة: [github.com/abdelhaleemahmed/packer-plugin-virtualbox](https://github.com/abdelhaleemahmed/packer-plugin-virtualbox)

لكل صندوق سكربت اختبار من 30 فحصًا، هو `tests/test-box.sh`، يتحقق من نظام الملفات
والأدوات وإضافات الضيف ومن أن discard مفعّل فعلًا. إذا فشل أحد الفحوص على جهازك،
فافتح بلاغًا في المستودع من فضلك.
