---
title: "Install: emulator"
---

## Install: emulator

The 68030 image runs in an emulated A3000, as the emulated SCSI disk at id 6. The 68060 image is for
a Z3660, which Amiberry 8.5.0 does not emulate: see [below](#k46).

- **Amiberry:** tested with the released Amiberry 8.5.0, on a Linux host: the published 68030 image,
  unzipped and made writable, from its first start to a halt (the first-boot questions, login, the
  network, `apkg install`, `ssh` and `scp`), with the lines below and the network lines of
  [way 1](../docs/emulator-network.md#user-mode).
- **WinUAE:** not tested with 1.1.

Bring your own Kickstart ROM image.

Unzip the image and make it writable first: `chmod u+w amix-1.1.4-k30-4g.img` on Linux and macOS
([unzipping](../downloads/verify.md#unzip)). Amiberry opens a read-only image read-only, and the
first start then stops.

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

<span id="k46"></span>**The 68060 image** (`amix-1.1.4-k46-4g`) does not run on Amiberry 8.5.0,
which has no Z3660. It needs the Z3660 emulation of the amigaux build of Amiberry, not published
yet.

For the network, add the lines of one of the ways in
[networking in the emulator](../docs/emulator-network.md).

Then [first boot](../docs/first-boot.md).

Stuck? Report it in [%SUPPORT_REPO%](%SUPPORT_ISSUES%); see [Support](../about/index.md#support).
