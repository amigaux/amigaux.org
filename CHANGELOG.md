# Changelog

## 2026-12-24 — 1.1.5 release notes: known issue, no root disk with Z3660 autoconfig_rtg YES

New known issue `autoconfig-rtg`: in 1.1 to 1.1.5, a Z3660 running its real 68060 with `autoconfig_rtg YES` cannot start Amix from its disk on the 68040/060 kernel (`PANIC: vfs_mountroot: cannot mount root: errno 5` after `z3660: board at 0x40000000 not answering the mailbox signature`). The way out is `autoconfig_rtg NO` in the preset and z3660cfg.txt; RTG and the disk work with it, and the SD card kit as shipped is not affected. The known issues page points to it under The Z3660.

## 2026-12-24 — 1.1.5 release notes: known issue, /home held after a Zorro III card change (ba98a27)

New known issue `home-held`: after a Zorro III card is fitted or taken out, amix-base 1.0-49 to 1.0-56 can stop mounting /home and the system disk's other file systems at every start. The way out is `sh /etc/init.d/MOUNTFSYS accept`, then `mount /home`; run on both kernel lines in emulation. The known issues page points to it under Disks and file systems.

## 2026-12-23 — fixes after the 1.1.5 release: Z3660 68030 mode, DHCP; packages of 2026-12-23 (820df8a, e2b0cba)

The z3660-030 known issue is marked fixed in z3660scsi 1.0.0-11 and z3660eth 1.0.0-15, with the way back after the 1.1.4 upgrade (switch off and on, `trial not confirmed`, then `apkg update`, `apkg upgrade`) and the note that the 1.1.5 media still carry the old drivers. dhcp-held is marked fixed in dhcp-client 1.0-11. What's new has the packages of 2026-12-23 (openssl 3.5.10-2.s shared) and its second update (Z3660 drivers, dhcp-client with amix-base 1.0-56, olha 0.4.4-1). The install CD and Z3660 SD pages say how to attach the install CD image on the Z3660 SD card (`iso4` plus `scsi4 4`).

## 2026-12-23 — 1.1.4 and 1.1.5 known issue: a DHCP interface left with no address (d63032b)

After a restart with no answer from the DHCP server, a DHCP interface can stay with no address, even with a static fallback (dhcp-client 1.0-10 and older). The entry gives the boot-log line and the console workaround `ifdown -a; ifup -a`, and is in both release notes with a pointer under Networking in the known issues page.

## 2026-12-23 — 1.1.5 known issue: Z3660 in 68030 mode on an A4000 (f0afcae, 1fea8eb)

The 1.1.5 release notes list a known issue: on an A4000 or A4000T with the Z3660 in its 68030 mode and an A3000 Kickstart, the 1.1.5 Z3660 drivers do not find the card. The entry gives the console line, what happens at boot and in the installer, what is not affected, the way back after an upgrade from 1.1.4 and the workarounds (68060 mode, or stay on 1.1.4). The Known issues page points to it under "The Z3660".

## 2026-12-23 — the 1.1.5 pages (719ebfb, f7707ae, b2b706b)

New page: the 1.1.5 release notes (the Z3660 drivers' window check, so an A1200 with a TF1260 starts; kbootset -52; the packages since 1.1.4; gmp 6.3.0-1, contributed; the Z3660 firmware 1.1.5, E459ECAE; what was tested; known issues). Downloads, the checksum page, writing an image and the install pages name the 1.1.5 files; the SD card kit and firmware 1.1.5 have their own rows, firmware 1.1 in the 1.1.2 release is the way back. What's new, the front page and News carry 1.1.5. Known issues and hardware: the TF1260 stop fixed; an install works with the A3000 CD drive at any id; a new entry for the Z3660 black screen at start-up, fixed in firmware 1.1.5, beside the old Kickstart stop line; the two start-up lines on a machine without a Z3660; the network installer's two silent waits.

## 2026-12-21 — Install CD: the CD drive goes at SCSI id 4 on an A3000 (3ed4e4c)

On an A3000's own SCSI the CD drive goes at id 4, and the disc comes out before repair; on a 68030 the 1.1.4 installer stops with a disc at id 0 or 5, and repair also at 1, 2 or 3 (tested in emulation). Known issue added; links from the hardware, install index, 68030 disk and network install pages. The outdated known issue on disks at id 5 is removed.

## 2026-12-21 — Install pages: the A3000 SCSI warning (ed5d819)

The install index, the 68030 disk and install CD pages and the known issues warn that on the A3000's own SCSI a device the Kickstart put into synchronous transfers cannot be read (ZuluSCSI: MaxSyncSpeed = 0), linking to the hardware page's A3000 SCSI row, which adds that the setting costs transfer speed only.

## 2026-12-20 — 1.1.4 known issues: TF1260, A3000 SCSI in synchronous transfers (071e92d)

Release notes and hardware page: 1.1.4 stops with an Illegal Instruction panic at boot on a TF1260, no workaround in 1.1.4; on the A3000's own SCSI a device in synchronous transfers cannot be read, on a ZuluSCSI set MaxSyncSpeed = 0.

## 2026-12-18 — Known issues: the Z3660's CPU RAM and amix_mode (4e31d64)

On the Z3660 in real-CPU mode, keep cpu_ram YES and amix_mode NO; either change runs the system in motherboard memory and turns off SCSI boot.

## 2026-12-17 — What's new: the packages of 2026-12-17 (66ee8aa, 5091c24, d41bda6)

libsockfix 1.0-2, openssl 3.5.10-2, ncftp 3.2.7-3 and wget 1.25.0-2. Known issues: ncftp passive uploads fixed, passive downloads as fast as active ones, so-bufsize and -B best left unset on 1.1. Packages: the libsockfix line names 1.0-2's connect fix.

## 2026-12-16 — What's new: the packages of 2026-12-16, second update (5845f31)

openssl 3.5.10-1, ca-cert 2026.11.20-1, wget 1.25.0-1, ncftp 3.2.7-1 and dopewars 1.4.8-1, contributed ports. Known issues: an NcFTP upload in passive mode can lose part of the file (active mode, the default, is not affected); openssl and wget install only on UFS.

## 2026-12-16 — What's new: the packages of 2026-12-16; the file-size limit fixed (dc5136a, 987ea80)

amix-base 1.0-54: what the boot starts gets a login's 2 GiB file-size limit; apkg 0.3.18.4: remove and purge keep a kernel module another installed module needs. Known issues: the file-size entry says it is fixed by amix-base 1.0-54, with the restart and an edited inittab. The Packages page names the new refusal, and the 2026-12-16 section points a system that skipped 2026-12-15 to its second upgrade.

## 2026-12-15 — Known issues: the 256 MiB file-size limit outside a login (7400855)

The limit holds outside a login at the console or over telnet: SSH, rsh, rexec, cron, boot scripts and graphical logins. The entry gives the ulimit for sh, ksh and bash, and notes the bash 1.12.2 crash.

## 2026-12-15 — What's new: the packages of 2026-12-15 (bb171c3)

apkg 0.3.18.3 and apkgeng 1.12.13: apkg's own pkgrm refuses an essential or kernel-module package. The Packages page's pkgrm sentence follows.

## 2026-12-15 — Packages: which package commands to type (0750a97, f2a620b)

Packages: install and remove with apkg, and why; which pkgadd, pkgrm, pkgchk and pkginfo a typed name runs; a downloaded .pkg installs with /usr/apkg/bin/pkgadd -n -a /var/apkg/admin. Each command measured on 1.1.4, on both kernel lines.

## 2026-12-11 — the packages of 2026-12-11 (7ea8583)

What's new for the packages of 2026-12-11: z3660rtg-k46 and z3660rtg-k30 1.1.2-5 (zrtg46, zrtg30) and prngd 0.9.29-6, installed with apkg update, then apkg upgrade. With a Zorro III ZZ9000 on a 68040/68060: no X since boot, then halt and power-cycle, then check with pkginfo. Known issues: the Zorro III ZZ9000 address-space fault, marked fixed in 1.1.2-5, and the File Manager freeze at the second use of its Home icon, with the work-around. X page: a Zorro III ZZ9000 on a 68040/68060 needs z3660rtg-k46 1.1.2-5.

## 2026-12-10 — the packages of 2026-12-10 (0869a5e)

What's new for the packages of 2026-12-10 (apkg 0.3.18.2 with apkgeng 1.12.12, kbootset 1.1.0.261209-51), installed with apkg update, apkg upgrade apkg, apkg upgrade, with no switch-off while they run. Known issues: kbootset check fixed in -51, and what apkg installs is on the disk when it returns. Amiberry files: a sixth, an A4000T with a 68060 installing 1.1.4 from the install CD. Install CD page: the 1.1.4 disc's set names and sizes. Packages page: a downloaded package file is given to pkgadd -d by its full path.

## 2026-12-09 — the packages of 2026-12-09 (0e772a1)

What's new for the packages of 2026-12-09 (amix-base 1.0-49, amix-benchmark-gcc14 1.3-12, dropbear 2026.94-11, kbootset 1.1.0.261209-50, python3 3.11.18-7). Known issues: disk names after a controller change rewritten for amix-base 1.0-49, a new kbootset check entry, switching off too soon, and the Z3660 blank screen after the disk check. Deployed 2026-12-09 with the man pages of that package tree.

## 2026-12-09 — the 1.1.2 Z3660 SD card kit re-packed

Z3660 SD card kit: the 1.1.2 kit zip was re-packed so its system disk unzips writable (new zip checksum on the Z3660 page); a kit downloaded earlier needs only the read-only attribute cleared on hdf/amix-1.1.2-k46.hdf.

## 2026-12-09 — the 1.1.4 ready-image zips re-packed

Downloads: the six 1.1.4 ready-image zips were re-packed so the image unzips writable (images and their sums unchanged); new zip sums, and the writable check kept for earlier downloads and the ready-image zips of 1.1 and 1.1.2.

## 2026-12-09 — read-only ready images; Amiberry machine files

Ready images: the unzip steps say to make the image writable (`chmod u+w`; the zips store it read-only), and a known issue explains the first-start panic in Amiberry when it is not. The Amiberry 8.5.0 tested lines say what ran: the 68030 image from its first start; the Z3660 image does not run on 8.5.0. Install: emulator: five ready-made Amiberry 8.5.0 machine files (A3000/68030 SCSI; A4000 with a 68030, 68040 or 68060 on IDE; A4000/68060 with a ZZ9000), each tested as published from the first start to a halt.

## 2026-12-08 — dropbear 2026.94-9

What's new: the packages of 2026-12-08, dropbear 2026.94-9. Known issues: the pty entry names the interrupted pt_chmod wait and the upgrade's server restart; a new entry covers the first SSH login on a 68030 that can end without output. dropbear(8) rebuilt from the 2026-12-08 tree.

## 2026-12-07 — syslog 1.0-3

What's new: syslog 1.0-3 added to the packages of 2026-12-07. Known issues: the system log that sometimes does not start is fixed in 1.0-3, with the work-around kept for systems not yet updated; the entry names /var/log instead of /var/adm/messages.

## 2026-12-07 — dropbear 2026.94-8

What's new lists dropbear 2026.94-8: an ssh login no longer fails when the system cannot give it a terminal, the session runs without one and the cause is logged. Known issues gains the entry for the failure on older versions, with the work-around and the repair.

## 2026-12-07 — networking in the emulator

New page Docs › Networking in the emulator: three ways to connect an emulated machine, easiest first (Amiberry's own network, a tap in an existing bridge with DHCP, a routed tap by the grimoire's script), tested with Amiberry 8.5.0. Install › Emulator gives the A3000 machine lines the 68030 image runs with; the 68060 image needs the amigaux build's Z3660 emulation. Linked from Install › Emulator and Networking.

## 2026-12-07 — the packages of 2026-12-07; a known issue updated

What's new: amix-base 1.0-44, whose start adds a swap slice only from the root disk or a vfstab line marked otherdisk. Known issues: disk names after a change of controllers — what 1.0-44 changes and what holds before it; fitting or taking out a board whose driver is installed renames disks too; kbootset cards gives the new names. The man pages are built from the 2026-12-07 served tree (catalog 03af5936).

## 2026-12-07 — a known issue corrected

Known issues: the /etc/vfstab names after a controller change — start the machine again after writing the new names before checking with mount and swap -l, write the new name on the root line too, and the same holds for a disk moved to another controller.

## 2026-12-06 — a known issue; the packages of 2026-12-06

Known issues: adding or removing a disk controller's driver renames the disks numbered after it, and /etc/vfstab's swap and /home lines keep the old names; what to do before the next start. What's new: the 2026-12-06 package update (kbootset 1.1.0.261206-49, amix-base 1.0-42), a shorter start. The man pages are built from the 2026-12-06 served tree (catalog e5f07c17).

## 2026-12-06 — three known issues

Known issues: a program that has mapped about 2 GiB and reads its memory map through /proc stops the
machine for minutes; writing a file from a mapping of the same file can write leftover memory instead of
the data, a data loss and leak a local user can cause; a dd with no count to a partition's block device
hangs the machine (use /dev/rdsk or give a count). The 68030 kernel that follows 1.1 fixes all three.

## 2026-12-05 — another known issue

Known issues: on the 68030 kernel, a program that takes signals (such as the interval timer signals, used
by threaded Python) can crash at random when a signal arrives while the stack is growing; running the
handlers on an alternate signal stack (sigaltstack, SA_ONSTACK) avoids it; fixed in the kernel that follows
1.1.

## 2026-12-05 — a known issue

Known issues: on the 68030 kernel, starting a program from one that has crowded its address space
with mappings can halt the machine with a kernel panic or give the new program a wrong stack; any
local user can cause it on purpose; no work-around on 1.1, fixed in the kernel that follows 1.1.

## 2026-12-03 — two known issues

Known issues: two caught signals delivered back to back can make a program misjudge a comparison
(seen with two interval timers at once; use one timer, or block the other signal in each handler's
sa_mask); after a reboot syslogd is sometimes not started when its old process number is in use,
with the check and the fix (rm /etc/syslog.pid, then sh /etc/init.d/syslogd start).

## 2026-12-01 — amix-base 1.0-41

X on a graphics card starts as root only: the X page says so and gains a Starting CDE section
(xstart -dtlogin, start dtlogin at boot, leaving with EXIT, the three harmless boot lines of
1.0-40); known issues and the 1.1.4 notes list the silent fall-back to the Amiga's own display,
fixed by amix-base 1.0-41. The 68030 image boots on a Z3660 as unit 6 or after moving the system
disk, whose step now gives the Z3660's id (tested in emulation only). The ZZ9000 graphics row and
the X page note a user's report of X on a real card. The man pages are built from the package
tree with amix-base 1.0-41: xstart(1) and display.d(4).

## 2026-11-30 — 1.1.4

The 1.1.4 pages: the release notes; the downloads with the 1.1.4 media, images, sizes and SHA-256
sums; the front page, News and What's new; the install pages naming the 1.1.4 files, and the
first-boot question for the ZZ9000's station address. Known issues gain the CDE File Manager and
/etc/netstat_data lines, and the Z3660 X line is corrected. A 68030 needs a 68881 or 68882
floating-point unit, said on the hardware, install, FAQ and known-issues pages. Joliet CDs are
listed as working. The offline ZZ9000 install names the 1.1.4 files and apkg's /cd guard.

## 2026-11-30

pkg.amigaux.org answers / and /1.1/ with short pages in place of the 403: what the host is, where
the 1.1 packages are, a link to amigaux.org, and, for a 1.0 system, that 1.1 is a clean install
(Coming from 1.0). The pages live in server/pkg-index/ and are installed outside the package tree;
catalog and package URLs answer exactly as before. Installed on the server.

## 2026-11-29

The 2026-11-29 page explains how to install the ZZ9000 Ethernet driver without a network: from a CD
(Rock Ridge or Joliet) or an Amiga floppy made on another computer, with the extra step for 1.1.1
and warnings about pkgadd, a full upgrade from /cdrom, and an unreachable name server. Tested in
emulation only. The hardware page links to it, and the page now links zz9knet(7).

Pages for the 2026-11-29 packages: release notes for zz9knet 1.0.0-1 (the MNT ZZ9000's Ethernet as
zzn0, tested in emulation only) and libsockfix 1.0-1 (the socket libraries without their memory
leak), with the ZZ9000 Ethernet in the hardware and network tables, libsockfix on the packages
page, What's new, and CDE notes on the release notes, the X page and the known issues. The man
pages are built from the 2026-11-29 package tree, with zz9knet(7) and libsockfix(1M).

## 2026-11-17

The amigaux.org site in its public repository: the pages, the theme, the MkDocs build and its
checks, the man-page build, the deploy script and the server configuration, as deployed for the
amigaux 1.1.2 release.
