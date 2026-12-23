---
title: "What's new in amigaux"
---

## What's new

New packages and features, one line each, newest release first. Fixes and the rest are in the
release notes: [1.1.5](../release-notes/1.1.5.md), [1.1.4](../release-notes/1.1.4.md), [2026-11-29](../release-notes/2026-11-29.md), [1.1.3](../release-notes/1.1.3.md),
[1.1.2](../release-notes/1.1.2.md), [1.1.1](../release-notes/1.1.1.md), [1.1](../release-notes/1.1.md).

### Coming to 1.1 as packages {#packages}

Added to the repository as they are ready and installed with `apkg`; no new release is needed.

- A web browser with HTTPS (text mode first, then graphical), and the HTTPS library and root
  certificates it needs.
- More window managers.

### Planned for 1.2 {#planned}

From 1.1 on, later releases upgrade an installed 1.1 system in place, with its packages through
`apkg`: 1.1 is the last release that only installs clean.

Plans, with no dates; they may change.

- Offloading work such as crypto and video to the Z3660/ZZ9000's second core when one is present.
- The A600 (with a 68030 accelerator).
- Fast RAM at or above 1 GiB on the 68030 and 68040/68060, which opens the Blizzard
  1230-IV/1240/1260, TF536, TF330 and ACA cards.
- Shared libraries for the rest of the packages, to save memory and disk; X11, Motif and CDE
  already use them in 1.1.3.
- `crash` and `adb` on the 68040/68060 kernel, as a boot option.

### Packages of 2026-12-23, second update {#2026-12-23-2}

Updated and new packages in the 1.1 repository, with no new install media: `apkg update`, then
`apkg upgrade`, brings the updates; when it ends with `power-cycle to boot it`, switch the machine
off and on. `apkg install olha` adds the new one.

- `z3660scsi-k30`, `z3660scsi-k46` 1.0.0-11 and `z3660eth-k30`, `z3660eth-k46` 1.0.0-15: the
  Z3660 is found again in its 68030 mode on an A4000 or A4000T, where 1.1.5's drivers took it for
  absent. Tested on a real A4000 with the Z3660 in its 68030 mode.
  [Known issues](../release-notes/1.1.5.md#z3660-030)
- `dhcp-client` 1.0-11, with `amix-base` 1.0-56: after a restart with no answer from the DHCP
  server, an interface gets its static fallback address, and the lease once the server answers;
  before, it could stay with no address. Tested in emulation, on the 68030 and 68060 kernels.
  [Known issues](../release-notes/1.1.5.md#dhcp-held)
- `olha` 0.4.4-1, new, a contributed port: create and extract LHA (`.lha`, `.lzh`) archives, also
  as `lha`. `olha(1)`. Tested in emulation, on the 68030 and 68060 kernels; with thanks to
  SonnyJim.

### Packages of 2026-12-23 {#2026-12-23}

An updated package in the 1.1 repository, with no new install media: `apkg update`, then
`apkg upgrade`, brings it.

- `openssl` 3.5.10-2.s: with shared libraries, `libssl.so.3` and `libcrypto.so.3` in
  `/opt/amix/lib` beside the static ones, and the `openssl` command linked against them. Tested in
  emulation, on the 68030 and 68060 kernels, and on a real A4000T with a 68060.

### 1.1.5

A point release with new install media, ready images, a Z3660 SD card kit and the Z3660 firmware
1.1.5, released %DATE_1_1_5%. Its packages go into the 1.1 repository
(`http://pkg.amigaux.org/1.1`), and an installed 1.1 system takes them in place with `apkg`
([upgrading](../release-notes/1.1.5.md#upgrade)).

- An A1200 with a TF1260 starts again: the Z3660 drivers no longer write to the Z3660's fixed
  memory window before they know a Z3660 is there (`z3660scsi-k30`, `z3660scsi-k46` 1.0.0-10,
  `z3660eth-k30`, `z3660eth-k46` 1.0.0-14, with `kbootset` 1.1.0.261221-52). One line in
  `/etc/conf/modreg.local.d/z3660-window` sets the window's probe for both drivers.
  [Release notes](../release-notes/1.1.5.md#whats-new)
- The 68030 installer starts with the CD drive at any SCSI id of an A3000's own controller, and
  *repair* asks for the disc to be taken out before it looks for disks.
  [The CD drive on an A3000](../install/cd.md#a3000-cd)
- The Z3660 firmware 1.1.5 (E459ECAE) fixes an occasional black screen at start-up with a real
  68060 or 68040. [Z3660 SD card](../install/z3660-sd.md#firmware)
- A new Z3660 SD card kit with the firmware 1.1.5 and the 1.1.5 system.
  [Downloads](../downloads/index.md#kit)
- The media install the packages published since 1.1.4, among them `apkg` 0.3.18.4, `amix-base`
  1.0-55, `dropbear` 2026.94-12 with `sftp-server` 10.6p2-1, `libsockfix` 1.0-2 and `x11r6.3`
  6.3-17.s; `sftp-server` is in the base set, so a new system has SFTP from the start.
- `gmp` 6.3.0-1, new, a contributed port: GNU MP, the arbitrary-precision arithmetic library, for
  programs built with the GCC 14 cross-toolchain, with `gmp-test` to check it; it needs a
  floating-point unit. `apkg install gmp`. `gmp(3)`; with thanks to SonnyJim.

### Packages of 2026-12-17 {#2026-12-17}

Updated packages in the 1.1 repository, with no new install media: `apkg update`, then
`apkg upgrade`, brings them.

- `libsockfix` 1.0-2: a program that connects on a socket set non-blocking (`O_NONBLOCK`) no longer
  loses the start of what it sends: the connection counts as made only once it is, and a refused one
  is reported. Tested in emulation, on the 68030 and 68060 kernels.
- `openssl` 3.5.10-2: 68k assembly for its arithmetic. RSA is 1.5 to 1.7 times and P-256 1.3 to 1.5
  times as fast, ChaCha20-Poly1305 up to 1.8 times, on the 68030 and the 68060. Tested in emulation,
  on the 68030 and 68060 kernels, and on an A4000T with a 68060.
- `ncftp` 3.2.7-3: uploads in passive mode arrive whole, and passive mode is the default again, as
  upstream; passive downloads are as fast as active ones. On 1.1, leave `so-bufsize` and `-B` unset:
  [known issues](../docs/known-issues.md#ncftp-passive). Tested in emulation, on the 68030 and 68060
  kernels, and on an A4000T with a 68060.
- `wget` 1.25.0-2: rebuilt on `openssl` 3.5.10-2; an HTTPS connection is set up about a tenth
  faster. Tested in emulation, on the 68030 and 68060 kernels.

### Packages of 2026-12-16, second update {#2026-12-16-2}

New packages in the 1.1 repository, with no new install media: `apkg update`, then `apkg install`
with the package's name, adds them; `apkg install wget` brings `ca-cert` with it.

- `openssl` 3.5.10-1, new, a contributed port: the `openssl` command, and the static `libcrypto` and
  `libssl` libraries with their headers for building programs. It needs a floating-point unit (on a
  68030, a 68881 or 68882) and `/dev/urandom`, from the `random` kernel module. It installs only
  where `/opt` is on a UFS file system, as on every system the installer makes:
  [known issues](../docs/known-issues.md#ufs-only). `openssl(1)`, and a page for each command, such
  as `ossl-s_client(1)`. Tested in emulation, on the 68030 and 68060 kernels, and on an A4000T with
  a 68060; with thanks to SonnyJim.
- `ca-cert` 2026.11.20-1, new, contributed: Mozilla's root certificates, as
  `/opt/amix/ssl/cert.pem`, where `openssl` and `wget` look for them. Newer certificates come as new
  versions of the package. Tested with `openssl`, in emulation and on an A4000T with a 68060; with
  thanks to SonnyJim.
- `wget` 1.25.0-1, new, a contributed port: GNU Wget, downloads over HTTP, HTTPS and FTP. It checks
  a server's certificate against those of `ca-cert`, which it brings with it. Like `openssl`, it
  needs a floating-point unit and a UFS file system. `wget(1)`, `wgetrc(5)`. Tested in emulation, on
  the 68030 and 68060 kernels; with thanks to SonnyJim.
- `ncftp` 3.2.7-1, new, a contributed port: the NcFTP client, `ncftp`, with `ncftpget`, `ncftpput`
  and `ncftpls` for scripts. On Amix it uses active mode by default, as a passive-mode upload can
  lose part of the file: [known issues](../docs/known-issues.md#ncftp-passive). It needs a
  floating-point unit. `ncftp(1)`. Tested in emulation, on the 68030 and 68060 kernels; with thanks
  to SonnyJim.
- `dopewars` 1.4.8-1, new, a contributed port: a turn-based trading game in a terminal,
  single-player or over the network; `dopewars -n` starts a single-player game at once. Tested in
  emulation, on the 68030 and 68060 kernels; with thanks to SonnyJim.

### Packages of 2026-12-16 {#2026-12-16}

Updated packages in the 1.1 repository, with no new install media: `apkg update`, then
`apkg upgrade`, brings them; then restart the machine, as the new file-size limit takes effect from
the next start. On 1.1, 1.1.1 or 1.1.2 without the [packages of 2026-12-15](#2026-12-15), run
`apkg upgrade` a second time for the engine, as given there.

- `amix-base` 1.0-54: what the boot starts, such as SSH sessions, `rsh` and `rexec`, `cron` jobs and
  the sessions of the login screen, gets a login's 2 GiB file-size limit instead of 256 MiB, from
  the next start. An `/etc/inittab` edited by hand is kept, with the new one beside it as
  `/etc/inittab.new`, and the update says so; merge it for the change to apply: `initlimit(1M)`,
  [known issues](../docs/known-issues.md#file-size).
- `apkg` 0.3.18.4: `apkg remove` and `apkg purge` refuse a kernel module that another installed
  module needs, and name the module that needs it and what to remove first. If such a module was
  removed before, `apkg install` it again. `apkg(1)`.

### Packages of 2026-12-15 {#2026-12-15}

Updated packages in the 1.1 repository, with no new install media: `apkg update`, then
`apkg upgrade`, brings them. On 1.1.3 and 1.1.4 one `apkg upgrade` brings both; on 1.1, 1.1.1 and 1.1.2,
run `apkg upgrade` a second time for the engine. If the removal of a kernel-module package was tried
after the engine was updated but before `apkg` was, and is left pending: `apkg -f recover`, then
`apkg upgrade`.

- `apkg` 0.3.18.3 and its package engine, `apkgeng` 1.12.13: `apkg`'s own `pkgrm`,
  `/usr/apkg/bin/pkgrm`, typed by hand, no longer removes an essential package or a kernel-module
  package. It refuses with one line that names `apkg`, and removes nothing. Remove packages with
  `apkg remove`, an essential one with `apkg --force-remove-essential remove`; `pkgrm -E` overrides
  by hand. The original `/usr/sbin/pkgrm` is unchanged. `apkg(1)` and `pkgrm-apkgeng(1M)`, the page
  of `apkg`'s own `pkgrm`, say which command to type: [packages](../packages/index.md).

### Packages of 2026-12-13, third update {#2026-12-13-3}

New packages in the 1.1 repository, with no new install media: `apkg update`, then
`apkg install nano` or `apkg install thttpd`, adds them.

- `nano` 9.3-1, new, a contributed port: GNU nano, a small and friendly editor, with `rnano`,
  `nanorc(5)`, 44 syntax files and a sample nanorc. Syntax colours need a terminal entry with at
  least 16 colour pairs; the stock entries and CDE's `dtterm` have fewer, so highlighting loads but
  shows no colour there. `nano(1)`. Tested in emulation, on the 68030 kernel; with thanks to
  SonnyJim.
- `thttpd` 2.29-1, new, a contributed port: a small web server, off until `/etc/rc.conf` says
  `thttpd=yes`; a statistics page ships as an example to switch on. It needs a floating-point unit:
  on a 68030, a 68881 or 68882. `thttpd(8)`, [services](../docs/services.md#web-server). Tested in
  emulation, on the 68030 kernel; with thanks to SonnyJim.

### Packages of 2026-12-13, second update {#2026-12-13-2}

A new package in the 1.1 repository, with no new install media: `apkg update`, then
`apkg install watch`, adds it.

- `watch` 0.4.0-1, new, a contributed port: it runs a command at an interval and shows its output.
  `watch(1)`. Tested in emulation, on the 68030 kernel; with thanks to SonnyJim.

### Packages of 2026-12-13 {#2026-12-13}

Updated packages in the 1.1 repository, with no new install media: `apkg update`, then
`apkg upgrade`, then `apkg install sftp-server`, brings them. `apkg upgrade` does not bring the new
`sftp-server` by itself; it says so and names that command.

- `sftp-server` 10.6p2-1, new: OpenSSH's SFTP server, for `dropbear`. A recent OpenSSH's `scp`,
  without `-O`, and its `sftp` now work against Amix: `sftp-server(8)`. Tested in emulation, on the
  68030 kernel.
- `dropbear` 2026.94-12: it depends on `sftp-server`, and an upgrade says so when `sftp-server` is
  missing, with the command that installs it; `scp -O` works meanwhile. A new
  `apkg install dropbear` installs `sftp-server` first. `dropbear(8)`, `scp(1)`.

### Packages of 2026-12-11, second update {#2026-12-11-2}

Updated packages in the 1.1 repository, with no new install media: `apkg update`, then
`apkg upgrade`, brings them. No power cycle is needed, but a running X server and CDE keep the old
programs until X starts again, in the way given below.

- `x11r6.3` 6.3-17.s: the X server no longer hangs when local programs connect one after another.
  A local program that connects at the very moment the last one leaves is still refused, and the
  server goes on: [known issues](../docs/known-issues.md#x-refused).
- `cde` 2.5.3-5.s: the File Manager no longer freezes at the Home icon of the front panel or after
  a path is typed.

With CDE's login screen, after `apkg upgrade`: log out of CDE, log in as root on a text login or
over the network, and type

```
kill `cat /var/dt/Xpid`
sleep 10
sh /etc/init.d/display start
```

Stay logged in there until the login screen is back: a logout before that stops `dtlogin` while it
starts. An X started with `xstart`: end the session and start it again. Starting the machine again does it
too. A File Manager that had frozen outlives the logout: end it with `kill`
([known issues](../docs/known-issues.md#x)), or start the machine again.

### Packages of 2026-12-11 {#2026-12-11}

Updated packages in the 1.1 repository, with no new install media: `apkg update`, then
`apkg upgrade`, brings them. With a ZZ9000 in Zorro III mode on a 68040 or 68060, follow the steps
below instead.

- `z3660rtg-k46` and `z3660rtg-k30` 1.1.2-5 (packages `zrtg46`, `zrtg30`): on a 68040 or 68060
  with a ZZ9000 in Zorro III mode, the display driver took almost all of the kernel's address space
  once X was running, so programs, large writes and package upgrades could fail, and the machine
  could stop. The new driver leaves the kernel room. On the 68030 kernel its code is unchanged.
  Tested in emulation only, not on a real card: [known issues](../docs/known-issues.md#zz9000-z3).
- `prngd` 0.9.29-6: only its description changed. It now says that 1.1 has `/dev/random` and that
  nothing in 1.1 needs `prngd`; the programs are unchanged.

With a ZZ9000 in Zorro III mode on a 68040 or 68060:

1. Start the machine and do not start X. If the graphical login starts at boot, type
   `echo display=no >> /etc/rc.conf` as root, then halt and switch off and on.
2. As root on the console, `apkg update`, then `apkg upgrade`.
3. Halt with `init 0`, then switch off and on: a reset is not enough.
4. Check with `pkginfo -l zrtg46 | grep VERSION`: it shows 1.1.2-5. If you added the `display=no`
   line, remove it from `/etc/rc.conf` again.

### Packages of 2026-12-10 {#2026-12-10}

Updated packages in the 1.1 repository, with no new install media. Bring them in this order:
`apkg update`, then `apkg upgrade apkg`, then `apkg upgrade`, and do not switch the machine off
while any of them is running. The new `apkg` then updates its own engine and guards that step, as
below; a single `apkg upgrade` ends the same, but updates the engine with the old `apkg`, without
that guard.

- `apkg` 0.3.18.2 and its package engine, `apkgeng` 1.12.12: the files an install or upgrade writes,
  the package records and the directories it makes are on the disk before `apkg` goes on, so a power
  cut after it no longer leaves them empty or lost. With this `apkg` installed, a power cut while it
  updates the engine is put right by the next `apkg upgrade` or `apkg recover`, which says so in one
  line and installs the engine again: `apkg(1)`,
  [switching off too soon](../docs/known-issues.md#switch-off).
- `kbootset` 1.1.0.261209-51: `kbootset check` no longer reports a boot generation that an older
  `kbootset` composed, such as a 1.1 install's, as a problem: it names the majors that generation
  lacks in a note: [known issues](../docs/known-issues.md#kbootset-check).

### Packages of 2026-12-09 {#2026-12-09}

Updated packages in the 1.1 repository, with no new install media: `apkg update`, then
`apkg upgrade`, brings them.

- `amix-base` 1.0-49: after a change of disk controllers, a mount line of `/etc/vfstab` whose disk
  is on a card that changed is held at the start, not mounted, where before its old name was checked
  and mounted wherever it now pointed, another disk included. The console and `/var/adm/rc.log` name
  the line, the disk's new name when its card can be told, and what to edit; the other lines are
  mounted as before, and `/etc/vfstab` is never written. The start after the edit takes the new
  numbering, or `sh /etc/init.d/MOUNTFSYS accept` for a line that is right as it stands. The root
  disk's swap slice is added under its new name when `/etc/vfstab` still has the old one:
  [known issues](../docs/known-issues.md#disk-names), `mountfsys(1M)`.
- `amix-benchmark-gcc14` 1.3-12: the same benchmarks; its build notes name the compiler by its
  version.
- `dropbear` 2026.94-11: a short command run on a terminal (`ssh -t` and a command) keeps its
  output, where about one in four lost it on a 68030; and the system's own `ssh` client runs a
  command with its input from `/dev/null`, where it ended with `Error in select`. `dropbear(8)` says
  a login shell must be listed in `/etc/shells`.
- `kbootset` 1.1.0.261209-50: building or committing a boot generation needs much less memory. When
  memory runs short, it says so and writes nothing: `not enough swap`, with what to do (add swap
  with `swap -a`, or free memory, and run it again), where before the shortage showed as a failed
  check.
- `python3` 3.11.18-7: `re.search`, `re.sub`, `re.findall`, `re.split` and `re.finditer` find their
  matches when the pattern begins with two or more plain characters and the text holds a character
  from U+0100 to U+FFFF; in 3.11.18-6 they found nothing there, through a compiler fault.

### Packages of 2026-12-08 {#2026-12-08}

An updated package in the 1.1 repository, with no new install media: `apkg update`, then
`apkg upgrade`, brings it.

- `dropbear` 2026.94-9: users other than root can log in over SSH at a terminal, where the login
  ended at once before; a login keeps its terminal when the pty helper is slow to start; and an
  upgrade restarts a running server (`apkg upgrade dropbear`). On a 68030 the first login after the
  server starts can still end without output: [known
  issues](../docs/known-issues.md#ssh-first-login).

### Packages of 2026-12-07 {#2026-12-07}

Updated packages in the 1.1 repository, with no new install media: `apkg update`, then
`apkg upgrade`, brings them.

- `amix-base` 1.0-44: at the start, a swap slice is added only from the root disk, or from a line
  of `/etc/vfstab` marked `otherdisk`. After disks are renamed by a change of controllers, a swap
  line with an old name is left alone and named on the console, instead of overwriting another
  disk's slice: [known issues](../docs/known-issues.md#disk-names), `bootswap(1M)`.
- `dropbear` 2026.94-8: an SSH login that cannot get a pty (all 32 in use, or `/dev/ptmx`,
  `/dev/pts` or `pt_chmod` missing) now gets a working shell without one instead of a closed
  connection; `dropbear(8)` says how to find and repair the cause:
  [known issues](../docs/known-issues.md#ssh-no-pty).
- `syslog` 1.0-3: the system log now starts on every boot. Before, on some boots (seen on the first
  boot after a package update, on the 68030 and 68060 lines) a process number left from the previous
  boot made the start step skip it without a word, and the shutdown could send a stop signal to an
  unrelated process: [known issues](../docs/known-issues.md#syslog-not-started).

### Packages of 2026-12-06 {#2026-12-06}

Updated packages in the 1.1 repository, with no new install media: `apkg update`, then
`apkg upgrade`, brings them.

- A shorter start: `kbootset` 1.1.0.261206-49 makes the kernel's symbol list without reading the
  whole kernel and every module, and `amix-base` 1.0-42 checks only the driver modules' device
  nodes while no package has changed. From the loader to the login prompt, 87 s becomes 35 s on a
  68030 kernel and 82 s about 60 s on a 68040/68060 kernel (in emulation, with 64 MB).
- `amix-base` 1.0-42: `devnodes` no longer removes and remakes every device node when it cannot
  list them; `bootswap(1M)` shows how to add a new swap file in 32 MiB areas (64 MiB on a
  68040/68060 kernel).

### 1.1.4

A point release with new install media and ready images, released %DATE_1_1_4%. Its packages go
into the 1.1 repository (`http://pkg.amigaux.org/1.1`), and an installed 1.1 system takes them in
place with `apkg` ([upgrading](../release-notes/1.1.4.md#upgrade)). The ZZ9000 Ethernet is tested in
emulation only, never on a real card.

- The MNT ZZ9000's Ethernet on every new install, from the install CD, the boot floppies, the
  Z3660 boot disk, the network installer and the ready images; the first-boot dialog offers `zzn0`
  and asks for its station address (`zz9knet-k30`, `zz9knet-k46` 1.1.0-1).
  [Release notes](../release-notes/1.1.4.md#media)
- `zz9knet` 1.1.0-1 works with both ZZ9000 firmware lines, MNT's own and BlitterStudio's
  2.8.0–2.9.1, and no longer loses received frames on firmware 2.8 and later; with thanks to
  pete02a.
- The socket libraries without their memory leak on every new install (`libsockfix` 1.0-1);
  an upgraded system adds them with `apkg install libsockfix`.
- `kbootset` 1.1.0.261130-48: knows the ZZ9000 Ethernet, and removes the stale
  `/etc/netstat_data` when it writes a new kernel.
- `apkg` 0.3.18: a real description for each kernel module package in `info`, `list` and `search`;
  a CD repository on `/cdrom` that an upgrade would lay over is refused, with `/cd` named instead;
  a CD without Rock Ridge or Joliet names is named as such.
- `dropbear` 2026.94-7: a command run over SSH finds the programs a login does, in the stock
  order.
- The install media: the swap question on an 8 MB 68030 warns past 107 MB, what the kernel can
  use there; the network installer's RAM disk on the 68040/68060 line grows to 6.5 MiB.

### Packages of 2026-11-29 {#2026-11-29}

New packages in the 1.1 repository, with no new install media: `apkg install` adds them.

- MNT ZZ9000 Ethernet, as the interface `zzn0` (`zz9knet-k30`, `zz9knet-k46` 1.0.0-1, with
  `kbootset` 1.1.0.261128-47); tested in emulation only, never on a real card.
  [Setting it up](../release-notes/2026-11-29.md#zz9knet)
- The socket libraries without their memory leak (`libsockfix` 1.0-1); `apkg install libsockfix`.

### 1.1.3

Packages only, released %DATE_1_1_3%, with no new install media. A 1.1, 1.1.1 or 1.1.2 system
takes them in place with `apkg` from the 1.1 repository (`http://pkg.amigaux.org/1.1`); a new
install uses the 1.1.2 media, then `apkg`.

- CDE, the Common Desktop Environment, with the desktop Korn shell `dtksh` (`cde` 2.5.3-4.s).
  Installing it takes three steps, in order: `apkg upgrade apkg`, `apkg upgrade`, `apkg install
  cde`, with a power cycle after the second when `apkg` ends with `power-cycle to boot it`.
  [Installing CDE](../release-notes/1.1.3.md#cde)
- X11R6.3, Motif and CDE built with shared libraries, on our patched C library runtime (`x11r6.3`
  6.3-15.s, `motif` 2.3.8-3.s, `amixrt` 1.0-5); only the shared versions ship. A CDE session uses
  about 3.5–4 MB less memory; login takes about 5–6 s longer, and each program starts about
  0.4–0.9 s slower.
- Motif, the toolkit, with the `mwm` window manager (`motif` 2.3.8-3.s).
- New X clients, `xeyes` and `xedit` (`x11contrib` 6.0-1.s); `apkg install x11contrib`.
- New libraries that come with CDE: the C++ runtime (`cxxrt` 1.0-1), POSIX regular expressions
  (`regex` 3.8-2) and JPEG (`libjpeg` 9f-1).
- `xztop` upgraded, in the shared form (`xztop` 1.1.1-3.s).
- `apkg` 0.3.15: an install or upgrade that stops part-way is reported as partially installed,
  with the command that lays the package again.

### 1.1.2

A point release with new kernels on both lines. Its packages go into the 1.1 repository
(`http://pkg.amigaux.org/1.1`), and a 1.1 or 1.1.1 system takes them in place with `apkg`; the
1.1 module packages keep working with the new kernels.
The VA2000 and ZZ9000 support is tested in emulation only, not on real cards.

- The MNT VA2000 graphics card: its kernel module (`va2000-k30`, `va2000-k46` 1.1.0-2,
  `/dev/va2000`) and X on it, started with `xstart` from the card file the package installs
  (`/etc/display.d/va2000`); beside another card, `card` in `/etc/display` chooses.
  [Hardware](../hardware/index.md#drivers)
- The MNT ZZ9000 in Zorro II or Zorro III, on its own or beside the Z3660, then as the second
  display unit `/dev/zz9001` (`z3660rtg-k30`, `z3660rtg-k46` 1.1.2-3); `zz9k_probe` tells which
  board is behind each unit. A Zorro III ZZ9000 on the 68030 needs the new 68030 kernel.
- On a Z3660 running its emulated 68030, the Z3660's graphics are found automatically; 1.1 and
  1.1.1 needed a hand-set `param fixed=1`. `fixed` is now a number: 0 (the default) automatic, 1
  as before, -1 never (`z3660rtg` 1.1.2-3). [Upgrading](../release-notes/1.1.2.md#upgrade)
- X: one server, `Xrtg`, for every card it knows (Z3660, ZZ9000, VA2000), with `-card` and `-dev`
  to choose; a TERM to `xinit` ends the session and the server, as a hangup does. An upgrade keeps
  edited X configuration files and puts the new ones beside them as `.new` (`x11r63` 6.3-11).
  [X and RTG](../docs/x11.md)
- `xstart` picks the display by asking each card file's probe which board is there, and ends a
  server that `xinit` left running; `shutdown` waits until the system has really changed state
  (`amix-base` 1.0-36).
- The X-Surf-100 and X-Surf follow the link (state, speed, duplex) and say when it is lost; the
  probe accepts more cards and gives the reason when it refuses one; the new `xsf` tool shows the
  board, its link and counters (`xsurf-k30`, `xsurf-k46` 1.0.0-4).
  [Networking](../docs/networking.md#interfaces)
- The 68040/68060 kernel `kern46m` k46.1.6.261115-67: a graphics card's framebuffer can use the
  fast non-cacheable class, and a root disk that cannot be mounted panics once, not twice.
- The 68030 kernel `kern30m` k30.1.5.261115-78: programs drawing on a Zorro III graphics card are
  no longer killed at random, a root disk that cannot be mounted panics once, and the panic
  backtrace stops at the outermost frame.
- `kbootset` 1.1.0.261115-46, which knows the VA2000 module.
- `apkg` 0.3.13: a plain `apkg upgrade` repairs an install that was cut short, a module package
  brings the `kbootset` it needs first, and a file that becomes a configuration file takes the new
  version when nobody edited it. [Upgrading](../release-notes/1.1.2.md#upgrade)
- `prngd` 0.9.29-4: `prngd.conf` is kept across upgrades.
- Memory limits are as in 1.1 and 1.1.1, on both kernel lines: a program's data and address space
  are unlimited, soft and hard, and only its stack is limited, to 16 MiB; `ulimit -d` and
  `ulimit -v` set a limit. A later kernel brings back the stock 16 MiB soft limits for data and
  address space as the default.

### 1.1.1

A point release on the 1.1 kernels. Its packages go into the 1.1 repository
(`http://pkg.amigaux.org/1.1`), and a 1.1 system takes them in place with `apkg`.
Both new drivers are tested in emulation only, not on real cards.

- The Individual Computers Buddha and Catweasel Z-II IDE ports: disks and ATAPI CD-ROM drives, the
  root disk included (`buddha-k30`, `buddha-k46` 1.1.0-4). [The system disk](../hardware/index.md#system-disk)
- The Individual Computers X-Surf-100 and X-Surf ethernet cards, as the interface `xsf0`
  (`xsurf-k30`, `xsurf-k46` 1.0.0-3). [Networking](../docs/networking.md)
- `kbootset` 1.1.0.261114-45, which knows both drivers.
  [Adding them to an installed 1.1](../release-notes/1.1.1.md#upgrade)
- New media replace 1.1's: the install CD, the network installer, the boot floppies and the Z3660
  boot disk install onto a disk on a Buddha, and the CD and the network installer also onto one on
  a Catweasel Z-II. [Downloads](../downloads/index.md)
- Every installed system carries both new drivers, and the network installer can also install over
  an X-Surf. [Network install](../install/network.md)
- Two new ready installed disk images, for the first port's master of a Buddha: one for the 68030,
  one for the 68040/68060. [On a Buddha](../install/ide-disk.md#buddha)

### 1.1

- Loadable kernel modules on the 68030 and the 68040/68060, loaded at boot or on demand.
  [Modules](../docs/modules.md)
- Filesystems as modules, loaded when a filesystem of their type is mounted.
- One install CD for every 1.1 machine and both kernel lines, booted from the CD, boot floppies or
  a Z3660 boot disk. [Install CD](../install/cd.md)
- Install over the network, or from RAM-disk boot floppies. [Network install](../install/network.md)
- RAM-disk boot beside a software MapROM copy or a reset-proof `RAD:`: the boot loader places the
  image below the memory AmigaOS keeps at the top (tested in emulation: the A1200 with a 68030 and
  a 68040).
- The A4000's IDE disk as an install target and root disk (`gayle-ide`).
- The A4000T's onboard SCSI controller as the root disk (`a4kt710`).
- The A1200 with a 68030, 68040 or 68060 accelerator whose fast RAM sits below 1 GiB, rooted on its
  own IDE port (tested: Blizzard 1230-III, DKB 1240). [Hardware](../hardware/index.md#the-a1200)
- The A3000, its onboard SCSI as the root disk.
- The Z3660 in its 68030 mode.
- X11R6.3 on the Z3660 graphics card (`x11r6.3`, `z3660rtg`). [X and RTG](../docs/x11.md)
- Paula audio: the `paula` driver and `/dev/paula`. [Sound](../docs/sound.md)
- `ztop` and `xztop`: the Z3660 board's sensors in a terminal and in an X window.
- SSH: `dropbear`, the server and client with scp, in the base set and on by default
  (`dropbear=no` in `/etc/rc.conf` turns it off), with a faster key exchange.
  [Remote login](../docs/services.md#remote-login)
- Time sync: the clock set from time servers at boot and hourly (`ntp=yes`, the default;
  DHCP-announced servers first, then the pool), and the battery clock written with a corrected
  `setclk`. [The clock](../docs/services.md#the-clock)
- CDs: the `cdfs` filesystem module and its mount helper, in the base set.
- `libcfix`, in the base set: the system's C library with two memory-allocation faults fixed; a
  program that ran short of memory could have its data overwritten without any error (Vim saved
  files with lines missing).
- A `tar` that reads modern archives (GNU, ustar, pax) without crashing, from the Heirloom
  Toolchest.
- `/dev/random`: the `random` module.
- `sar`, `sadc` and `timex -s` work with the filesystems loaded as modules.
- `crash` starts on the 68030 line.
- New packages: `python3`, `vim`, `rsync`, `ncurses`, `pth`, `bzip2`, `prngd`, `coreutils`,
  `diffutils`, `libzz9k`. [Packages](../packages/index.md)
- Shared libraries with GCC 14 (`gcc -shared`).
- Package repositories per release (`http://pkg.amigaux.org/1.1`). [Packages](../packages/index.md)
- `make dist` builds the release reproducibly from the source repository.
- Memory limits: a program's data and address space are unlimited, soft and hard, and only its
  stack is limited, to 16 MiB. A user, or `/etc/profile` for everyone, can set a limit with
  `ulimit -d` and `ulimit -v`.
- Network and print services that few machines need start only when `/etc/rc.conf` turns them on.
  [Services](../docs/services.md)
