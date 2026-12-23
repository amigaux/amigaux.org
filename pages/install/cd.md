---
title: "Install: install CD"
---

## Install: install CD

One install CD for every supported machine and both kernel lines, the 68060 and the 68030:
[`amix-1.1.5-install.iso`](../downloads/index.md#media). It installs onto a disk you choose, which is
erased: 1.1 is a clean install. From 1.1 on, later releases upgrade an installed 1.1 system in
place, with its packages through `apkg`: 1.1 is the last release that only installs clean.

### You need

- the install CD, burnt to a disc, or as an image on a CD emulator or on the Z3660's SD card
  ([below](#z3660-iso));
- a way to start it, one of:
    - the CD itself, with the drive on an A4091 whose boot ROM carries a CD filesystem (tested in
      emulation). An A4092, or any other controller, does not boot the CD: start from the
      floppies or the Z3660 boot disk, then install from the CD as usual (tested on an A4000 with
      an A4092);
    - the two boot floppies for your line: `amix-1.1.5-boot-k46-1.adf` and `-2.adf` (68040/68060),
      or `amix-1.1.5-boot-k30-1.adf` and `-2.adf` (68030). The machines with the CD on the IDE port,
      the A1200 among them, start this way: Kickstart does not boot an IDE CD;
    - on a Z3660, the boot disk `amix-1.1.5-boot-z3660.hdf` in a preset;
- a target disk on one of the [supported controllers](../hardware/index.md#drivers), of at least
  200 MiB for the standard set or 640 MiB for everything (the smallest disks tested);
- the Kickstart ROM for your machine, from your own ROMs.

The CD drive goes on a SCSI controller, on the IDE port as the slave, or on a Buddha. On a SCSI
controller other than the A3000's own, any id from 0 to 6 works (0, 3, 4 and 5 tested in emulation,
on an A4091).

<span id="z3660-iso"></span>**The install CD as an image on the Z3660's SD card** goes in an `iso`
line of `z3660cfg.txt`, not an `hdf` line: with an `hdf` line the image is a hard disk, and the
installer finds no disc. The number in `isoN` is both the image slot and the SCSI unit, from 0 to
6: take one that no `hdf` line uses and that is neither the boot disk's unit nor the target's, and
in the preset you boot map that unit to the same number. With the [SD card kit](z3660-sd.md#kit)
and the image copied into `hdf/`, for its CD install preset 1, add to `z3660cfg.txt`:

```
iso4 hdf/amix-1.1.5-install.iso
```

and in `presets/preset1.txt` change `scsi4 -1` to `scsi4 4`. The Z3660 then offers the image as a
read-only CD drive at unit 4. Not yet tested by us on real hardware. On an A4000 with the Z3660 in
its 68030 mode the 1.1.5 installer does not find the card at all:
[known issue](../release-notes/1.1.5.md#z3660-030).

<span id="a3000-cd"></span>**On the A3000's own SCSI, the CD drive can be at any id for an
install** with the 1.1.5 disc. *Repair* asks for the disc to be taken out before it looks for
disks: take it out, then press RETURN; repair does not need the CD. On a 68030, a disc left in the
drive at id 0 to 3 or 5 can still stop repair at `Scanning SCSI bus for hard disks...`; at id 4 it
does not. The 1.1.4 installer stopped on a 68030 with the disc at id 0 or 5, before the keyboard
question: use the 1.1.5 disc.

On a 68040 or 68060 the kernel can print some lines that start `a3p` or `a3091dbg` while the
disks are read, and carries on, which is harmless. If it stops there, see the warning below.
Tested in emulation, with a 68030 and a 68040.

**On the A3000's own SCSI, a ZuluSCSI or other device that the Kickstart has put into synchronous
transfers cannot be read**: the installer and the installed system stop at the first disk read, with
`Bad address` or I/O errors. On a ZuluSCSI, set `MaxSyncSpeed = 0` under `[SCSI]` in `zuluscsi.ini`
before you start: [details](../hardware/index.md#a3000-sync).

### Install

1. Start from the CD, the floppies or the Z3660 boot disk.
2. The installer finds the controllers, the CD and the disks by itself. It shows each disk with
   its controller and what it holds; choose the target by its id. It offers the disk's own size,
   also over an older layout. Then choose the package set: *Standard Amiga UNIX installation* or
   *Everything on the disc*. The menu shows each set's whole size, and a root too small for the set
   is refused before anything is written, with the root size that holds it.
3. When it is done, take out the floppies or the boot disk, and the CD. A boot disk left in place
   can win over the new install: Kickstart boots the bootable partition with the highest
   priority, and the new disk's is 2.
4. Switch off and on. The new system asks its questions once, root's password among them:
   [first boot](../docs/first-boot.md). Root has no password and cannot log in until then.

A disk at the install CD's own address is not offered as a target; any other, SCSI id 5
included, is. (The 1.1 install CD keeps every disk at id 5 out.) It takes an install disc for the
machine's processor line and calls it an "amigaux install disc": a disc that does not fit is
named with its build date and skipped, and when two fitting discs answer, it can list them with
their build dates and ask which. Use the 1.1.5 disc: the installer does not check the version,
and an older disc would install its own packages, the kernel among them.

On the IDE port of an A1200 or A4000 the installer installs onto the master; the CD may then be
the slave. Tested in emulation (A1200 and A4000), not yet on real hardware. A single drive
on the motherboard's IDE port must be jumpered as master (or sit beside a master): a drive alone as
slave is not found. A CD-ROM alone on the port works, without interrupts.

The installer also installs onto a disk on a Buddha, master or slave on either port, or on a
Catweasel Z-II: [on a Buddha](ide-disk.md#buddha).

<p class="next" markdown="span">[Network install](network.md) · [Install](index.md)</p>
