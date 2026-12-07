---
title: "Install: emulator"
---

## Install: emulator

Both images run in an emulator: the 68030 image in an emulated A3000, the 68060 image on an
emulated Z3660. The disk image is the emulated SCSI disk at id 6 (on the Z3660: unit 6).

- **Amiberry:** tested with Amiberry 8.5.0, on a Linux host.
- **WinUAE:** not tested with 1.1.

Bring your own Kickstart ROM image.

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

**The 68060 image** needs the Z3660 emulation of the amigaux build of Amiberry, not published yet.

For the network, add the lines of one of the ways in
[networking in the emulator](../docs/emulator-network.md).

Then [first boot](../docs/first-boot.md).

Stuck? Report it in [%SUPPORT_REPO%](%SUPPORT_ISSUES%); see [Support](../about/index.md#support).
