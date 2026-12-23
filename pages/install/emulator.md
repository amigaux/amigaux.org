---
title: "Install: emulator"
---

## Install: emulator

The 68030 image runs in an emulated A3000, as the emulated SCSI disk at id 6, and the
[IDE images](ide-disk.md) in an emulated A4000. The 68060 image is for a Z3660, which Amiberry 8.5.0
does not emulate: see [below](#k46).

- **Amiberry:** tested with the released Amiberry 8.5.0, on a Linux host: the published 68030 image,
  unzipped, from its first start to a halt (the first-boot questions, login, the network,
  `apkg install`, `ssh` and `scp`), with the lines below and the network lines of
  [way 1](../docs/emulator-network.md#user-mode).
- **WinUAE:** not tested with 1.1.

Bring your own Kickstart ROM image, and unzip the image first
([unzipping](../downloads/verify.md#unzip)).

### Ready-made Amiberry files {#uae-files}

Each of the first five files is a whole machine for one ready image, tested as it is on the released
Amiberry 8.5.0, on a Linux host: from the first start to a halt, with the first-boot questions,
login, the network, `apkg install`, `telnet`, `ssh` and `scp`. Change no line but the two paths. The
A4000T file installs from the install CD instead: [below](#uae-cd).

| File | Machine | Image | Kickstart |
|---|---|---|---|
| [amigaux-a3000-030-scsi.uae](../downloads/amiberry/amigaux-a3000-030-scsi.uae) | A3000, 68030 and 68882, SCSI | `amix-1.1.4-k30-4g` | 2.04 (37.175) for the A3000 |
| [amigaux-a4000-030-ide.uae](../downloads/amiberry/amigaux-a4000-030-ide.uae) | A4000, 68030 and 68882, IDE | `amix-1.1.4-k30-ide-2g` | 3.2.1 (47.102) for the A4000 |
| [amigaux-a4000-040-ide.uae](../downloads/amiberry/amigaux-a4000-040-ide.uae) | A4000, 68040, IDE | `amix-1.1.4-k46-ide-2g` | 3.1 (40.68) for the A4000 |
| [amigaux-a4000-060-ide.uae](../downloads/amiberry/amigaux-a4000-060-ide.uae) | A4000, 68060, IDE | `amix-1.1.4-k46-ide-2g` | 3.2.1 (47.102) for the A4000 |
| [amigaux-a4000-060-zz9000.uae](../downloads/amiberry/amigaux-a4000-060-zz9000.uae) | A4000, 68060, MNT ZZ9000, IDE | `amix-1.1.4-k46-ide-2g` | 3.2.1 (47.102) for the A4000 |
| [amigaux-a4000t-060-cd-install.uae](../downloads/amiberry/amigaux-a4000t-060-cd-install.uae) | A4000T, 68060, SCSI | the install CD `amix-1.1.4-install.iso`, onto an empty 1 GB disk | 3.2.1 (47.102) for the A4000T |

<!-- More files join this table once each has run as it is. -->

The files were tested with the 1.1.4 images and install CD named in the table. For 1.1.5, put the
1.1.5 file of the same kind in the image's path, such as `amix-1.1.5-k30-4g.img`.

The first lines of each file name its Kickstart by version and SHA-1 checksum; bring your own. On
the ZZ9000 file the network is the ZZ9000's, and X also ran on its graphics, with the CDE desktop
([X11](../docs/x11.md#zz9000)).

1. Unzip the image ([unzipping](../downloads/verify.md#unzip)).
2. In the file, replace the two `/path/to/` paths: your Kickstart ROM image and the image.
3. Start Amiberry from a shell where `trap '' PIPE` was run first, for example
   `trap '' PIPE; amiberry -f amigaux-a3000-030-scsi.uae`. Without it, an interrupted copy out of
   the machine ends Amiberry 8.5.0. Amiberry opens with the file loaded. If it says
   `First-run setup: Only the bundled AROS fallback was detected`, ignore it: the file names your
   own Kickstart. Press *Start*. Then [first boot](../docs/first-boot.md).
4. Once `login:` is on the machine's screen, log in from the host. Before that, `ssh` answers
   `Connection reset by peer`.

The network is [way 1](../docs/emulator-network.md#user-mode): from the host,
`telnet 127.0.0.1 2323` or `ssh -p 2222 root@127.0.0.1`, and `scp -O -P 2222`. A second `scp -r`
into a directory that already exists on the machine lands one level deeper, inside it: remove the
target first.

**These ports are open to your whole network.** Amiberry listens on 2222 and 2323 on all of the
host's network interfaces, not only on the local machine, and it has no setting to limit that.
Give root a real password at the first-boot questions. A firewall on the host that blocks the two
ports, or removing the two `slirp_redir` lines from the file, closes them:
[networking in the emulator](../docs/emulator-network.md#open-ports).

If the first start stops with `freeing free frag`, the image is read-only: make it writable with
`chmod u+w` and the image's name, on Linux and macOS ([known issues](../docs/known-issues.md#read-only-image)).

<span id="uae-cd"></span>**The A4000T file** installs from the install CD onto an empty disk on
the A4000T's own SCSI, the CD at id 3 and the disk at id 0. It was tested as it is on the released
Amiberry 8.5.0, on a Linux host, with every installer answer the default: the install, the first
start with the first-boot questions, `telnet`, `ssh` and `apkg update`, and a second start straight
to login.

1. Make an empty disk file of 1 GB: `truncate -s 1G amigaux-a4000t.img` on Linux.
2. In the file, replace the four `/path/to/` paths: your Kickstart ROM image, the boot floppy
   `amix-1.1.4-boot-k46-1.adf`, the install CD and the disk file.
3. Start Amiberry as above, `trap '' PIPE; amiberry -f` and the file's name, and press *Start*.
   When the screen says
   `L11 insert boot volume 2 of 2`, put `amix-1.1.4-boot-k46-2.adf` in DF0. Then
   [install](cd.md#install).
4. When the install is done, empty the `floppy0=` line in the file; the CD may stay. Start again:
   [first boot](../docs/first-boot.md).

### Your own `.uae` file {#lines}

**The 68030 image:** these lines in the machine's `.uae` file, with your own Kickstart 2.04
(37.175) for the A3000 and the path of the image:

```ini
cpu_model=68030
fpu_model=68882
mmu_model=68030
cpu_compatible=false
cpu_24bit_addressing=false
cpu_speed=max
cycle_exact=false
cachesize=0
chipset_compatible=A3000
chipmem_size=4
a3000mem_size=64
scsi_a3000=true
kickstart_rom_file=Kickstart v2.04 r37.175 (1991)(Commodore)(A3000).rom
hardfile2=rw,DH0:/path/to/amix-1.1.4-k30-4g.img,32,1,2,512,0,,scsi6_a3000
```

Keep the order, and add no `cpu_type` line: `cpu_model` clears the FPU set before it, and
`cpu_type` resets the model. With 24-bit addressing the screen stays grey; with cycle-exact timing
the first `apkg update` fails.

<span id="k46"></span>**The 68060 image** (`amix-1.1.5-k46-4g`) does not run on Amiberry 8.5.0,
which has no Z3660. It needs the Z3660 emulation of the amigaux build of Amiberry, not published
yet.

For the network, add the lines of one of the ways in
[networking in the emulator](../docs/emulator-network.md).

Then [first boot](../docs/first-boot.md).

Stuck? Report it in [%SUPPORT_REPO%](%SUPPORT_ISSUES%); see [Support](../about/index.md#support).
