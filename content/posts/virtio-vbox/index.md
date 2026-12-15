---
title: "virtio-vbox: Vagrant boxes that give your disk space back"
date: 2026-12-15
categories: ["cloud"]
tags: ["vagrant", "virtualbox", "packer", "vdi", "trim", "devops", "open-source"]
---

I build a lot of throwaway VMs for teaching and testing, and VirtualBox kept
eating my disk. A VM writes a few gigabytes, you delete them inside the guest,
and the disk file on the host stays just as big. The fix has been in VirtualBox
for years: a **VDI** disk with **discard** turned on shrinks when the guest runs
TRIM. The public Vagrant boxes I used didn't have it, so I built my own.

The result is [**virtio-vbox**](https://github.com/abdelhaleemahmed/virtio-vbox):
five Linux boxes, version 1.0.0, built with Packer from Chef's
[Bento](https://github.com/chef/bento) templates and published as a
[GitHub release](https://github.com/abdelhaleemahmed/virtio-vbox/releases/tag/v1.0.0).

```bash
vagrant init virtio-vbox/rockylinux-9 https://abdelhaleemahmed.github.io/virtio-vbox/catalog/rockylinux-9.json
vagrant up
```

The URL is a small catalog file (Vagrant box metadata) that lists each version
with its download link and SHA256 checksum, so Vagrant verifies the download and
`vagrant box outdated` still tells you when a new version is out. I had planned
to use the HCP Vagrant Registry, but HashiCorp stopped accepting new boxes there
on October 1, 2026 and shuts it down on December 31, 2026.

## What's in a box

| OS | Box | Catalog (`box_url`) |
|---|---|---|
| Rocky Linux 8.10 | `virtio-vbox/rockylinux-8` | [rockylinux-8.json](https://abdelhaleemahmed.github.io/virtio-vbox/catalog/rockylinux-8.json) |
| Rocky Linux 9.8 | `virtio-vbox/rockylinux-9` | [rockylinux-9.json](https://abdelhaleemahmed.github.io/virtio-vbox/catalog/rockylinux-9.json) |
| Rocky Linux 10.2 | `virtio-vbox/rockylinux-10` | [rockylinux-10.json](https://abdelhaleemahmed.github.io/virtio-vbox/catalog/rockylinux-10.json) |
| Ubuntu 26.04 | `virtio-vbox/ubuntu-26.04` | [ubuntu-26.04.json](https://abdelhaleemahmed.github.io/virtio-vbox/catalog/ubuntu-26.04.json) |
| Debian 13.5 | `virtio-vbox/debian-13` | [debian-13.json](https://abdelhaleemahmed.github.io/virtio-vbox/catalog/debian-13.json) |

Every box has:

- a **VDI disk with discard and non-rotational flags**, so TRIM in the guest
  reaches the host file
- **VirtIO** storage, EFI firmware, 3 GB of RAM and a 64 GB dynamic disk
  with an ext4 root filesystem
- **Guest Additions** already installed
- the tools I always install by hand anyway: `bat`, `eza`, `btop`, `ncdu`,
  `fzf` and `termshark`, plus a colored prompt, timestamped history and a
  MOTD that shows the IP address and free disk

Ubuntu 20.04 and 24.04 are built too, but those two came out with SATA
storage and BIOS firmware, so I'm rebuilding them on VirtIO before they join
the list.

I also built Windows 10 LTSC and Windows Server 2022 boxes from the same
templates. Those stay on my machine: Microsoft's licence doesn't allow
sharing pre-built Windows images. The answer files are in the repo, so you can
build them from your own ISO.

## The VDI that VirtualBox refused

My first plan was simple: build the VM on a VDI disk and ship that VDI in the
box. Packer's VirtualBox plugin already creates a VDI during the build, but
`VBoxManage export` turns it into a VMDK every time. That's hard-coded in
VirtualBox's export code.

So in April I patched the plugin. I added a `disk_format` option and a step
that converted the exported VMDK back to VDI and rewrote the OVF to point at
it. It built. I opened a pull request upstream,
[hashicorp/packer-plugin-virtualbox#176](https://github.com/hashicorp/packer-plugin-virtualbox/pull/176).

Then I tried to import the box:

```
VBoxManage: error: Unsupported format for virtual disk image box-disk001.vdi in OVF:
"http://www.virtualbox.org/VirtualBox/ExtPack/VDI"
```

VirtualBox's OVF importer accepts only **VMDK and RAW** disks. Vagrant imports
every box through that importer, so a VDI inside a box is a dead end, whoever
builds it. The export step I had written produced boxes nobody could use.

## Converting on first boot

The working answer moves the conversion to the user's machine. The box ships a
normal VMDK, and the box's own Vagrantfile carries a trigger that runs after the
first `vagrant up`:

1. find the VM's disk with `VBoxManage showvminfo`
2. shut the VM down with the ACPI power button, so the guest flushes its cache
3. `VBoxManage clonemedium` the VMDK to a VDI
4. detach the VMDK, attach the VDI with `--discard on --nonrotational on`
5. delete the VMDK and start the VM again

The first `vagrant up` takes a minute longer. Every boot after that sees a VDI
and only makes sure discard is still on. Inside the guest, `sudo fstrim -av`
hands the freed blocks back to the host; the Rocky boxes also run it weekly
with `fstrim.timer`.

## What the plugin became

The pull request didn't deserve to die with the idea. The part that does work
is choosing the format of the disk the VM runs on **during** the build, which
the plugin had hard-coded to VDI. So I cut the PR down to exactly that:
`disk_format = "VDI" | "VMDK" | "VHD"`, default VDI so nothing changes for
existing users, and an error if you ask for TRIM on a non-VDI disk. I removed
the export conversion and added tests.

Until it's reviewed upstream, the fork has its own release:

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

## Things that broke along the way

Building nine operating systems on one Windows laptop turned up a few problems
worth writing down. Each fix is in the repo:

- **Guest Additions wouldn't compile on Rocky 9.8.** Its kernel backported
  `timer_container_of()` and dropped `from_timer()`, and both GA 7.1.18 and
  7.2.8 failed to build `vboxguest` against it. A newer 7.2.9 GA build worked,
  so the templates gained a `vbox_guest_additions_url` override.
- **Rocky's installer reported "Kickstart insufficient"** for a plain
  `part / --grow` layout: it wanted the BIOS boot partition declared. One
  `reqpart` line in the kickstart fixed it.
- **Debian 13 sat at "Select a language".** The host was dropping keystrokes
  while Packer typed the long boot command. Slowing the typing with
  `boot_keygroup_interval = "250ms"` and loading the kernel from the GRUB
  console fixed it.
- **The Ubuntu build hung forever** on Wireshark's "should non-superusers
  capture packets?" question. Preseeding the answer with
  `debconf-set-selections` fixed it.
- **Windows Setup ignored its answer file.** Packer's floppy writer stores
  `Autounattend.xml` as the short name `AUTOUN~1.XML`, which Setup doesn't
  look for. A small PowerShell script now builds a CD image with the long name,
  using Windows' own IMAPI2 and no extra tools.

## Try it

- Boxes and templates: [github.com/abdelhaleemahmed/virtio-vbox](https://github.com/abdelhaleemahmed/virtio-vbox)
- Documentation, in English and Arabic: [abdelhaleemahmed.github.io/virtio-vbox](https://abdelhaleemahmed.github.io/virtio-vbox/)
- Plugin fork: [github.com/abdelhaleemahmed/packer-plugin-virtualbox](https://github.com/abdelhaleemahmed/packer-plugin-virtualbox)

Each box has a 30-check test script, `tests/test-box.sh`, that checks the
filesystem, the tools, Guest Additions and that discard is really on. If one of
them fails on your machine, please open an issue.
