---
title: "Known issues"
---

## Known issues

### The processor

- **A 68030 needs a 68881 or 68882 floating-point unit.** Commodore's own programs, the C compiler
  `cc` among them, are built for it and do not run on a 68030 without one:
  [hardware](../hardware/index.md).
- **An early 68060, revision 5 or lower, can use stale data** when the accelerator's firmware or
  AmigaOS has turned on its superscalar dispatch before Amix starts (Motorola errata I14 and I15).
  The 1.1 kernel does not work around this. Not seen in our tests: on the boards we measured, the
  feature is off when Amix starts.

### Starting and stopping

- **No software reboot on a real 68060.** `reboot` and `shutdown -i6` can leave the 68060 unable to
  start until you switch off and on. Halt, then switch off and on:
  [starting and stopping safely](start-stop.md).
- **Halt from the console.** A change of run level asked for over `telnet` can stall. Use `init 0`
  from a root shell on the console; if it does not halt, `sync; sync; /sbin/uadmin 2 0`.
- <span id="switch-off"></span>**Switching off too soon can lose recent changes.** The system writes
  changes to the disk in the background, up to about two minutes after they are made. After a power
  cut, or a switch-off without a halt, recently written files can be lost or empty, and so can new
  directories and symbolic links. This is how Amiga UNIX 2.1 behaves; it is not new in 1.1. Always
  halt first, with `init 0` as root on the console ([starting and stopping safely](start-stop.md)),
  and once the console says the system is halted, wait 10 seconds before switching off or resetting:
  the last writes may still be going to the disk, and the disk is already marked clean, so the next
  start does not check it. If you cannot halt, type `sync` and wait two minutes before switching
  off: `sync` starts the writes but does not wait for them. The files and directories that `apkg`
  0.3.18.2 with `apkgeng` 1.12.12 installs are on the disk when `apkg` returns; the rest of the
  system still writes in the background, so halt first all the same. On a Z3660, if the first start
  after a crash or power cut goes blank after the disk check,
  [switch off and on once](../hardware/index.md#z3660-blank).
- **Wait before switching off.** The Z3660 keeps your disks as files on its SD card and may still be
  writing for a few seconds after the halt: wait 10 seconds.
- **`shutdown` can return before the system halts.** After a lot of disk writing on a machine with
  16 MB, `shutdown` may print its messages and return to the prompt while the system keeps running;
  it halts by itself within five minutes. Do not switch off until the console says the system is
  halted. If `who -r` still shows the old run level half a minute after the shutdown, type
  `/sbin/init 0` (or `/sbin/init 6` for a restart) once more; the system then halts at once.
- <span id="halt-message"></span>**The halt message can appear at the top of the screen.** After
  `init 0`, the console sometimes draws `The system is halted; you may reboot or turn off power.` on
  the top line of the screen instead of the bottom, so the screen seems to stop at
  `The system is down.` and `dlm: halt pass: N module(s) stopped`. The system is halted all the
  same: wait 10 seconds as usual, then switch off or reset. Every 1.1 kernel does this on the
  Amiga's own screen; 1.1 has no fix.
- <span id="syslog-not-started"></span>**After a reboot the system log is sometimes not started**,
  with `syslog` 1.0-2, the one in 1.1.4. The start script reads the previous boot's `syslogd`
  process number from `/etc/syslog.pid`; when another program happens to have that number now, it
  takes the daemon as running and skips it, and that boot logs nothing to the files in `/var/log`,
  `/var/log/security` among them. `ps -e | grep syslogd` then shows nothing. Seen in emulation on
  the first boot after a package update, on the 68030 and 68060 lines. Fixed in `syslog` 1.0-3:
  `apkg update`, then `apkg upgrade`; it takes effect from the next boot. Until then, as root: `rm
  /etc/syslog.pid`, then `sh /etc/init.d/syslogd start`, or reboot. Do not run `sh
  /etc/init.d/syslogd stop` while `syslogd` is not running: it signals whatever process has the
  recorded number.

### What the boot messages mean {#boot-messages}

- **`no fast memory below 0x40000000 to run the kernel in`**, from the boot loader: the machine
  has no fast memory below 1 GiB, and the kernel runs only there. An accelerator that places all
  its memory at `0x40000000` or above cannot boot 1.1: [memory](../hardware/index.md#memory).
- **`cannot mount root: errno 6`**, from the kernel: it cannot open the system disk (errno 6: no
  such device). Most often the disk is on a controller this version has no driver for, such as a
  Buddha on 1.1: the boot loader read the disk through the card's own ROM, but the kernel cannot.
  Move the disk to a [supported controller](../hardware/index.md#system-disk); for the IDE images,
  the IDE port on the motherboard.
- **`z3660: no Z3660 expected on an A600/A1200-class machine; 0x10000000 left alone (fixed=1
  probes it)`** and **`dlm: boot module z3660eth not loaded: error 6`**, from 1.1.5 on a machine
  without a Z3660: the Z3660 drivers left the Z3660's memory window alone, and the Ethernet module
  found no card. Both are normal there. The window's setting is one line `param fixed=<n>` in
  `/etc/conf/modreg.local.d/z3660-window`: [1.1.5](../release-notes/1.1.5.md#whats-new).

### The Z3660

- <span id="z3660-copy"></span>**Z3660 graphics:** on some starts of the machine, with `z3660rtg`
  1.1.2-5, the Z3660's own graphics can draw a thin horizontal strip of the screen wrongly, or in a
  few cases a set of thin lines across the whole copied area, when a large area is copied, as in
  scrolling or moving a window. It has been seen only on a real Z3660, never in an emulator, and so
  far only in our test programs: on our machine in 2 of 11 starts with the 68060. The wrong strip
  stays until that part of the screen is drawn again. In our tests the next start of the machine
  was free of it each time, so restarting the machine is the way out for now. A driver update is
  planned.
- **With `autoconfig_rtg YES`, the 68040/060 kernel cannot start from the Z3660's disk**, in 1.1
  to 1.1.5: the start stops with `cannot mount root: errno 5`. Keep `autoconfig_rtg NO`, as every
  preset in the SD card kit has it; RTG and the disk work with it:
  [1.1.5](../release-notes/1.1.5.md#autoconfig-rtg).
- **1.1.5 does not find a Z3660 in its 68030 mode on an A4000 or A4000T.** Fixed in `z3660scsi`
  1.0.0-11 and `z3660eth` 1.0.0-15: `apkg update`, then `apkg upgrade`, then switch off and on. If
  the upgrade from 1.1.4 left the system stopping with `cannot mount root`, switch off and on once
  first: [1.1.5](../release-notes/1.1.5.md#z3660-030).
- **It can stop after loading the Kickstart**, rarely. Switch off and on.
- **It can stop at a black screen at start-up**, rarely, with a real 68040 or 68060: a start from
  power-off stops right after the Z3660's boot screen, a few times in a hundred. Switch off and on.
  The firmware 1.1 and the stock firmware have it; fixed in the Z3660 firmware 1.1.5:
  [the Z3660 page](../install/z3660-sd.md#firmware).
- **Every card has the same Ethernet address** until you change `mac_address` in `z3660cfg.txt`
  (digits only): [the Z3660 page](../install/z3660-sd.md).
- <span id="z3660-cpu-ram"></span>**In the real-CPU mode, keep the card's CPU RAM on and `amix_mode`
  off**, as they are by default. With `cpu_ram NO`, or with `amix_mode YES` under `bootmode CPU`,
  Amix runs in the motherboard's memory, and on an A4000T that has shown a bus error during the disk
  check at boot. Either setting also turns off booting from the Z3660's SCSI. Both are lines in
  `z3660cfg.txt` on the card's SD, and a line in the preset you boot overrides it: keep
  `cpu_ram YES` and `amix_mode NO` in both ([the Z3660 page](../install/z3660-sd.md)). Under
  AmigaOS, ZTop's *CPU RAM enabled* box is the same switch as `cpu_ram`; ZTop has none for
  `amix_mode`.

### Disks and file systems

- **After a Zorro III card is fitted or taken out, `/home` can stay unmounted** at every start,
  with `amix-base` 1.0-49 to 1.0-56, as in 1.1.5. As root, `sh /etc/init.d/MOUNTFSYS accept`, then
  `mount /home`; it is mounted at every start after that: [1.1.5](../release-notes/1.1.5.md#home-held).
- **A file system holds at most 2047 MiB**; on a bigger disk, make more partitions.
- **On the motherboard's IDE port a single drive must be jumpered as master** (or sit beside a
  master): a drive alone as slave is not found. A CD-ROM alone on the port works, without
  interrupts. The Buddha and Catweasel ports do not have this limit.
- **A second disk on the A3000's own SCSI** has stopped Kickstart 3.2 from booting the first one.
- <span id="a3000-sync"></span>**On the A3000's own SCSI, a ZuluSCSI or other device that the
  Kickstart has put into synchronous transfers cannot be read**: the installer and the installed
  system stop at the first disk read, with `Bad address` or I/O errors. On a ZuluSCSI, set
  `MaxSyncSpeed = 0` under `[SCSI]` in `zuluscsi.ini` before you start:
  [details](../hardware/index.md#a3000-sync).
- **A copy with no size limit to a partition's block device hangs the machine.** A fault of the
  original kernel, in every 1.1 release. A copy to `/dev/dsk/...` with no count, such as
  `dd if=/dev/zero of=/dev/dsk/c5d0s1 bs=8k`, does not stop at the partition's end: each write
  reports success, and after about 40 seconds the machine stops responding and needs a reset.
  Nothing is written past the partition, and file systems are not affected. For a whole-partition
  copy use the raw device (`/dev/rdsk/...`), or give `dd` a `count`. The 68030 kernel that follows
  1.1 fixes it. Measured on the 68030 kernel.
- <span id="disk-names"></span>**A change of disk controllers, or a disk moved to another
  controller, can rename disks.** A disk's name carries its card number, and the cards are numbered
  among the disk controllers that have a driver loaded: the Z3660's SCSI first, then Zorro SCSI
  cards, then the motherboard's SCSI, then IDE. A driver is loaded only when its board is fitted. So
  fitting or taking out a board whose driver is installed, or installing or removing a driver
  (`a4091`, `z3660scsi`, `gayle` and the like) with `apkg` while its board is fitted, renames from
  the next start the disks of every controller numbered after it: an A3000's built-in disk is `ced0`
  with an A4091 and its driver, and `c6d0` without. Every install from 1.1.4 on carries the A4091's driver,
  so fitting an A4091 is enough. A disk moved to another controller, such as from an A3000's own
  SCSI to a Z3660 ([moving the system disk](../hardware/index.md#moving-disk)), takes that
  controller's card number. This concerns an A3000 with an A4091 or A4092, an A4000T with a Zorro
  SCSI card, the Z3660's SCSI beside another controller, and any SCSI controller beside the
  motherboard's IDE port; not a Buddha, which is numbered last. Both kernel lines. The system still
  starts, as it finds its root disk by itself, but `/etc/vfstab` names the swap slice and `/home` by
  the card number they had at the first start. Update `amix-base` first (`apkg update`, then
  `apkg upgrade`), before changing controllers or moving a disk. From `amix-base` 1.0-49 the start
  compares the cards with those of the last start it accepted: a mount line of `/etc/vfstab` whose
  disk is on a card that changed, such as `/home`, is held, not checked or mounted, and the console
  and `/var/adm/rc.log` name the line, the disk's new name when its card can be told, and what to
  edit; the other lines are mounted as before, and `/etc/vfstab` is never written (`mountfsys(1M)`).
  Write the new name in each line named, and in the root's line (the root is mounted from the
  kernel's own record, but its line should not keep the old name); the next start takes the new
  numbering and mounts the edited lines, which `mount` shows. For a line that is right as it stands,
  as for a disk moved with its controller, `sh /etc/init.d/MOUNTFSYS accept` lets it go. The root
  disk's swap slice is added under its new name when its line still has the old one. A swap line for
  another disk is added only when it has `otherdisk` in its mount options (the last field), as from
  1.0-44; one whose old name now opens no disk, or another disk, is left alone and named, so nothing
  is overwritten (`bootswap(1M)`). A line marked `otherdisk` is used as it stands; check it after
  the change, and check the `/var` and `/stand` lines too, which are mounted before this step. On an
  `amix-base` older than 1.0-49, a mount line uses whatever its old name opens: a name that opens no
  disk is not mounted, and one that opens another disk mounts what is there; older than 1.0-44, a
  swap line with an old name that opens another disk adds that disk's slice as swap and overwrites
  what is on it. So with an older `amix-base`, after the change and before starting the machine
  again, put a `#` before the lines of `/etc/vfstab` other than the root's: the mount lines, and
  before 1.0-44 the swap line (type `swap`) too. After the start, write the new names in every line,
  the root's too, and take the `#` off. Then start the machine again: only from that start is
  `/home` mounted and the whole swap slice added, which `mount` and `swap -l` show. `kbootset cards`
  lists the cards as the running start numbers them, each with the names of its disks
  (`card 1: c8-cf mobo:gayle`): the number after `c` is the unit plus 8 for each card before it, in
  hexadecimal, so unit 6 is `c6d0` on the first card, `ced0` on the second, `c16d0` on the third.
- **`/etc/rdb -V` shows a slice of 2 GiB or more with a negative size in bytes.** The block counts
  on the same line are right; only the display is wrong.
- <span id="file-size"></span>**A file over 256 MiB can need the `ulimit` raised.** A login at the
  console or over `telnet` has it raised to 2 GiB, by `/etc/default/login`, and so has what is
  started from that login. Before `amix-base` 1.0-54, everything else keeps the system's default of
  256 MiB: an SSH session (`dropbear`), `rsh` and `rexec`, `cron` jobs, the boot scripts, and a
  graphical login at the login screen (CDE or `xdm`). There a write past 256 MiB fails with
  `File too large`; the original `bash`, 1.12.2, can crash instead, and an interactive `bash`
  session then ends. Fixed in `amix-base` 1.0-54: `apkg update`, then `apkg upgrade`, then restart
  the machine; what the boot starts then gets 2 GiB too. A program started from a CDE session gets 2
  GiB as its soft limit, the one a write meets; its hard limit stays unlimited. An `/etc/inittab`
  edited by hand is kept, and the new one is put beside it as `/etc/inittab.new`: the fix applies
  once your file's entries run `/sbin/initlimit` as the new one's do (`initlimit(1M)`). Until then,
  raise the limit in the session, or at the top of the script: in `sh`, `ulimit 4194303`; in `ksh`,
  `ulimit -f 4194303`; in `bash`, `ulimit -f 2097151`, as `bash` counts in KiB and refuses 4194303.
- <span id="ufs-only"></span>**`openssl` and `wget` install only on a UFS file system.** Some of
  their files have names longer than the 14 characters an s5 file system takes, so `apkg` refuses
  them where `/opt` is on s5. Every system the installer makes has a UFS root; only one set up
  another way can have `/opt` on s5.

### Memory and swap

- **A program's data and address space have no limit by default**, soft or hard, not the
  original 16 MiB; only the stack is limited, to 16 MiB. To set a limit, use `ulimit -d` (data)
  and `ulimit -v` (address space), with a size in KiB, in the shell or in a profile
  (`/etc/profile` for everyone); it holds for that shell and what it starts. A later kernel brings
  the original 16 MiB back as the default soft limits, with the hard limits unlimited so that they
  can be raised.
- **The memory programs can use is the swap size**, whatever the RAM. The installer offers a swap
  partition by memory: 64 MB on a machine with less than 32 MB, 128 MB with 32 MB or more, never
  more than a quarter of the disk. Every boot adds the whole partition, or as much as the kernel
  takes, and says so on the console when it is less. For more swap, make a file `/SWAPFILE`, for
  example `dd if=/dev/zero of=/SWAPFILE bs=1024k count=64`: every boot adds it. `swap -a` adds
  swap only until the next reboot; `swap -l` shows what is in use.

### Installing

- <span id="read-only-image"></span>**A ready image from a zip downloaded before 2026-12-09 is
  read-only** when unzipped on Linux or macOS, as that zip stores it; so is one from the ready-image
  zips of 1.1 and 1.1.2. The 1.1.4 zips were re-packed on 2026-12-09 and unzip writable, as the
  1.1.5 zips and SD card kit do. Started
  read-only in Amiberry, the system cannot write to its disk, and the first start stops with a UFS
  panic, `freeing free frag`. Nothing was written to the image: make it writable (`chmod u+w` and
  the image's name) and start again: [unzipping](../downloads/verify.md#unzip). On a Z3660, an image
  that is read-only on the card is not offered as a disk at all; as the system disk, nothing starts
  from it (read from the firmware, not seen on a machine). A Z3660 SD card kit downloaded before
  2026-12-09 stores its system disk, `amix-1.1.2-k46.hdf`, read-only too:
  [clear its read-only attribute](../install/z3660-sd.md#kit-read-only).
- <span id="a3000-cd"></span>**On an A3000 with a 68030, *repair* can stop when the CD drive is on
  the A3000's own SCSI** with a disc left in it, at id 0 to 3 or 5, while it looks for disks. Take
  the disc out when repair asks, or put the drive at id 4:
  [the CD drive on an A3000](../install/cd.md#a3000-cd). An install no longer stops at any id from
  1.1.5; the 1.1.4 installer stopped with the disc at id 0 or 5 before the keyboard question.
  Tested in emulation.
- <span id="netinstall-wait"></span>**The network installer is silent for minutes, twice,** while
  it works out the sizes of the sets from the repository: before the set menu, which then comes a
  line at a time (on a Z3660 about 5 minutes in all), and after the set is chosen, before
  `Verbose install?` (about 2.5 minutes). It has not stopped: wait for the question.
- **A reinstall can keep the old layout's size.** The installer offers a disk's own size, but in
  two cases it keeps the size of the layout already on the disk, and says so: on the A3000's own
  SCSI controller, and for a disk on a third or fourth disk card (the IDE port beside a Z3660 and
  a Zorro SCSI card, for example).
- **Another bootable disk can win over the new install.** The new disk's boot partition has
  priority 2; Kickstart boots the bootable partition with the highest priority on any disk. An
  AmigaOS disk at the usual 0 loses to it; an older Amix install, a disk behind an A4091 or A4092
  or on the Z3660, or a boot disk can win. The installer names any disk whose priority is above
  the new one's. Lower that partition's priority or raise the new disk's (HDToolBox, or the Early
  Startup menu for one boot), or take that disk out, and take out any boot floppy or boot disk
  before the first boot.

### Networking

- **After a restart with no answer from the DHCP server, an interface can stay with no address**,
  also with a static fallback address, in 1.1.4 and 1.1.5. Fixed in `dhcp-client` 1.0-11:
  `apkg update`, then `apkg upgrade`: [1.1.5](../release-notes/1.1.5.md#dhcp-held).
- **`netstat` after moving a disk to another machine.** With a `kbootset` older than
  1.1.0.261130-48, `netstat` and `ifconfig -a` can print wrong figures once the disk has been
  started on a machine whose memory is laid out differently; `rm /etc/netstat_data` puts it right.
  `apkg upgrade` brings the `kbootset` that does this at every start
  ([1.1.4](../release-notes/1.1.4.md#known-issues)).
- **`netstat -rn` does not work**; `netstat -in` does. The default route is in
  `/var/adm/rclog/ifup`: [networking](networking.md).
- **The package repository is reached by name**, `pkg.amigaux.org`. A fixed address with no name
  server (**n** to `Enable DNS?` at the first boot) does not reach it, and `apkg` says it cannot
  resolve the name, until you add a `dns` line to `/etc/inet/interfaces`:
  [changing the network](first-boot.md#network).
- **If the disk fills while `apkg` downloads a package**, `apkg` reports it as a network error and
  tries three times before giving up; nothing is left installed. Check the free space with
  `df -k /` first: the download goes to `/var/apkg/cache` on the root.
- **An upload from the system can arrive short.** A program on Amix that closes a network
  connection right after sending can lose the end of what it sent, with no error. The original
  `ftp` client does this when it sends a file. `scp` and `rsync` are not affected
  ([remote login](services.md#remote-login)); after an FTP upload, compare the size at the other
  end. Downloads from the system's own FTP server arrive whole: `ftpdfix`, in the base set, fixes
  that server.
- <span id="ncftp-passive"></span>**An upload with `ncftp` 3.2.7-1 in passive mode can lose part of
  the file** on 1.1, while the transfer still reports success; 3.2.7-1 uses active mode by default
  for that reason. Fixed in `ncftp` 3.2.7-3: `apkg update`, then `apkg upgrade`. Uploads then arrive
  whole in both modes, passive mode is the default again, as upstream, and passive downloads are as
  fast as active ones. On 1.1, leave `so-bufsize` in `ncftp` and `-B` on `ncftpget` unset: a receive
  buffer larger than the system's 4 KB makes a transfer slower, not faster. A user who ran `ncftp`
  3.2.7-1 keeps active mode in `ncftp`, as that version saved it in the user's settings;
  `set passive optional` in `ncftp` returns to the default.
- <span id="ssh-no-pty"></span>**An SSH login can end at once with `PTY allocation request failed on
  channel 0`** and `shell request failed on channel 0`, with `dropbear` 2026.94-7, the one in 1.1.4,
  or -6, in 1.1.3. The cause is on the machine, not the network: the server could not give the
  session a pty. As root, on the console or over `telnet`, `grep dropbear /var/log/security | tail
  -20` shows which, on the line before `No pty was allocated, couldn't execute`: `pty_allocate:
  /dev/ptmx: No such device` (its end may be cut off), all 32 ptys are in use, and `who` lists the
  sessions that hold them; `pty_allocate: /dev/ptmx: No such file or directory`, `/dev/ptmx` is
  missing; `grantpt: No such file or directory` followed by `grantpt: Interrupted system call`,
  `/usr/lib/pt_chmod` is missing; `grantpt: Interrupted system call` alone, most often on a 68030
  just after a package upgrade: the wait for `pt_chmod` was cut short, fixed in 2026.94-9; `grantpt:
  Invalid argument`, the `/dev/pts` nodes are missing. No lines at all, and `ps -e | grep syslogd`
  shows nothing: the log is not running ([above](#syslog-not-started)). Until it is fixed, `ssh -T`,
  or a command given to `ssh`, logs in without a pty. Fixed in `dropbear` 2026.94-8: `apkg update`,
  then `apkg upgrade`, which also brings `amix-base` 1.0-44 and, from 2026.94-9, restarts a running
  server; then, as root, `sh /etc/init.d/devnodes start` makes a missing `/dev/ptmx` or `/dev/pts`
  node again (`devnodes(1M)`). A login that still cannot get a pty gets a shell without one, and the
  log names the cause (`dropbear(8)`).
- <span id="ssh-first-login"></span>**On a 68030 the first SSH login after the server starts can end
  without output**; the next one works. Seen in emulation with `dropbear` 2026.94-7 and 2026.94-9.

### The clock

- **`setclk -p` prints the year as three digits** from 2000 on (2026 is 126); the clock itself is
  right.

### Not yet tested on 1.1

- The 68030 line on real hardware (it is tested in emulation).
- `useradd -m` and `userdel -r`.
- Adding a second disk.

### The kernel

- **No crash dump.** A panic's message on the console screen is the only record.
- **`sysdef` stops with `/etc/master.d not a directory`**: in 1.1 the drivers are modules. Use
  `modadmin -s` for what is loaded, `kbootset status` for the kernel you booted.
- <span id="kbootset-check"></span>**`kbootset check` says
  `generation N: its major table differs from this kbootset's registry`** for older boot
  generations, generation 1 included, and exits 1. It is harmless: such a generation boots normally.
  Only the modules added since it was made, `xsurf`, `va2000` and `zz9knet`, do not load while it
  runs. Seen with every `kbootset` from 1.1.0.261114-45 to 1.1.0.261209-50. Fixed in `kbootset`
  1.1.0.261209-51: install it with [the packages of 2026-12-10](../whats-new/index.md#2026-12-10),
  in the order given there. `kbootset check` then names the majors such a generation lacks in a
  note, and exits 0 when it finds nothing else.
- **`crash` does not work on the 68060 kernel** yet, and `adb -k` there reads the kernel's own
  variables right but can show wrong values at addresses from `0x40000000` on (the kernel heap, the
  u-area); read those through `/dev/kmem`. On the 68030 kernel both work; there `crash`'s `od`
  needs its physical form, `od -p` (for example `od -p -x ninode 1`).
- **68060: `cas2` and a misaligned `cas` stop the program.** The other integer instructions the
  68060 lacks (64-bit multiply and divide, `movep`, `cmp2`, `chk2`) are emulated. No installed
  program uses either.
- **Ending an X session** has twice crashed a 68060 machine.
- **A logged-in user can stop the system with a crafted program**: the kernel does not check a
  floating-point state that a program restores with its context. Commodore's original kernel has
  the same fault. It matters only on a system with users you do not trust; 1.1 has no fix.

### X

- **X on the Z3660's RTG needs X11R6.3**: the *x11* set from the install CD, the *full* set over
  the network, or `apkg install x11r6.3`. On a standard install `xstart` uses the Amiga's own
  display: [X and RTG](x11.md).
- **X on a graphics card starts as root only.** As an ordinary user, `xstart` on 1.1.4 passes over
  the Z3660, ZZ9000 or VA2000 without saying so and starts the Amiga's own display's X server,
  whose screen is behind the console. The console text stays and no prompt comes back. Left
  Alt-Esc shows that screen; ending its `twm` ends the session. Start X as root, or use CDE's login
  screen, where you log in as yourself: [starting CDE](x11.md#cde-start). Fixed in `amix-base`
  1.0-41 (`apkg update`, then `apkg upgrade`): `xstart` then stops and says why.
- **CDE programs run as root leave a `/.dt` directory**, and the login screen can then hang. Run
  them as an ordinary user.
- <span id="zz9000-z3"></span>**A ZZ9000 in Zorro III mode on a 68040 or 68060 left the kernel too
  little room once X was running.** Programs, large writes and package upgrades could then fail,
  and the machine could stop. Fixed in `z3660rtg-k46` 1.1.2-5 (package `zrtg46`): install it with
  [the packages of 2026-12-11](../whats-new/index.md#2026-12-11), in the way given there, with X
  not started since the last boot. Tested in emulation only, not on a real card.
- **On a rare login the CDE desktop comes up without the File Manager.** Log out and log in again;
  if it keeps happening, start the machine again.
- **The File Manager window could freeze on the second use of its Home icon,** or after a path was
  typed. Fixed in `cde` 2.5.3-5.s: `apkg update`, then `apkg upgrade`, then start X again as given
  in [the packages of 2026-12-11, second update](../whats-new/index.md#2026-12-11-2). A File
  Manager that froze before that outlives a logout: `ps -e | grep dtfile` shows its process
  number, and `kill -9` with that number ends it.
- <span id="x-refused"></span>**A local X program can be refused** when it connects at the very
  moment the last other local program leaves. The X server goes on: run the program again. Before
  `x11r6.3` 6.3-17.s the server could hang instead:
  [the packages of 2026-12-11, second update](../whats-new/index.md#2026-12-11-2).
- **After `sh /etc/init.d/display start`, stay logged in until the login screen is back.** A
  logout before that stops `dtlogin` while it starts.
- **A graphical login at boot** (`start xdm`) is not yet tested on 1.1 hardware:
  [X and RTG](x11.md).

### For programmers

- **Two faults of the original socket library.** A program that peeks (`recv` with `MSG_PEEK`) at
  a listening socket can no longer accept on it: every later `accept` fails with `EINVAL`; do not
  peek at listeners (`poll` and `select` on them are fine). A non-blocking `send` that meets a
  nearly full socket reports all its bytes as sent and drops what did not fit (with no room at all
  it fails with `ENOMEM`, not `EAGAIN`); on non-blocking stream sockets use `write(2)`, which
  returns the count that went and `EAGAIN`. Blocking sends are not affected, nor are Python and
  programs built on GNU Pth.
- **Two caught signals back to back can upset a comparison.** A fault of the original kernel, in
  every 1.1 release: when a program catches two signals and the second arrives just as the first
  handler returns, the interrupted code can go on with the processor's condition codes cleared, so
  a comparison made just before it is judged wrongly. One caught signal at a time is not affected.
  Seen with two interval timers at once (`SIGALRM` and `SIGVTALRM` every 10 ms, for example): a
  rare wrong branch or a crash (`SIGSEGV`), at about 1 to 2 % of the signals in a program making
  system calls and far more often in a pure computation loop. Use one timer; blocking the other
  signal in each handler's `sa_mask` (`sigaction(2)`) should avoid it too. Measured on the 68030
  kernel in emulation; the 68040/68060 kernel has the same code.
- **On the 68030 kernel, a program that takes signals can crash at random.** A fault of the
  original kernel, in every 1.1 release. On the 68040/68060 kernel, going by the processors'
  documentation, a 68040 is probably affected the same way and a 68060 is not; neither has been
  tested. When a signal arrives just as a function is saving
  registers onto a stack page that is not ready yet (not in memory, or not yet copied after a
  `fork`), the kernel builds the signal's frame over the registers already saved; after the
  handler returns, the function goes on with wrong values and usually dies with `SIGSEGV`. It is
  rare: seen with the interval timer signals (`SIGALRM`, `SIGVTALRM`), for example in threaded
  Python scripts, whose threads use a timer signal, where about 1 to 2 runs in 80 of a network test
  crashed. A program that takes no signals is not affected; one that fails only now and then can
  be run again. What helps: run the signal handlers on an alternate signal stack
  (`sigaltstack(2)`, and `SA_ONSTACK` in the `sigaction` of every signal that can arrive, such as
  `SIGALRM`, `SIGVTALRM` and `SIGPROF`). The kernel then builds the frame on that stack, so the
  fault does not occur in code running on the normal stack. The kernel that follows 1.1 fixes it.
  Measured on the 68030 kernel in emulation.
- **On the 68030 kernel, starting a program in a crowded address space can halt the machine.** A
  fault of the original kernel, in every 1.1 release; the 68040/68060 kernel is not affected. When
  a program has filled its address space with mappings, so that the stack of a program it starts
  has to be built in a gap that does not sit on a 128 KiB boundary, starting that program (`exec`)
  can stop the machine with a kernel panic, or start the program with wrong stack contents. It
  takes a program written to crowd its address space that way, and it has not been seen in
  ordinary use; but any local user can do it on purpose, so on a machine with local users you do
  not trust it is a way to stop the machine. There is no work-around on 1.1; the kernel that
  follows 1.1 fixes it. Measured on the 68030 kernel in emulation.
- **Reading a large memory map through `/proc` stops the machine for minutes.** A fault of the
  original kernel, in every 1.1 release. When a program that has mapped about 2 GiB of address
  space reads its own memory map through `/proc`, the kernel walks every page, and the whole
  machine stops meanwhile: about two minutes on an A4000T running the 68030 kernel, with the
  network and the keyboard dead. Any user can do it. Nothing in the system or the packages reads
  `/proc` this way, so ordinary use does not meet it. The 68030 kernel that follows 1.1 fixes it.
  Measured on the 68030 kernel.
- **Writing a file from a mapping of the same file can write other memory instead.** A fault of
  the original kernel, on both kernels, in every 1.1 release. When a program writes to a file from
  its own memory mapping of that file, from a point past the mapping's first page, the first 8 KiB
  of each write can receive leftover memory from other processes instead of the data, while the
  write reports success. That is both data loss and a leak of other programs' memory, and a local
  user can cause it on purpose. No tool in the system or the packages is known to write a file
  this way. Writing from a mapping of another file is not affected. The 68030 kernel that follows
  1.1 fixes it.
- **Closing a TCP socket right after writing can lose the data not yet sent.** Call
  `shutdown(fd, 1)`, read to end of file, then `close`. A kernel fix is planned after 1.1.

Not listed here? Report it in [%SUPPORT_REPO%](%SUPPORT_ISSUES%); see [Support](../about/index.md#support).
