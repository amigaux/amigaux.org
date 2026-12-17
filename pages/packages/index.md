## Packages

`apkg` fetches packages from **pkg.amigaux.org**, from the 1.1 tree. Every 1.1 install has it set up.

<div class="term"><span class="u"># apkg update</span>              fetch the catalog
<span class="u"># apkg list</span>                what is there, and what you have
<span class="u"># apkg list installed</span>      only what you have
<span class="u"># apkg search gzip</span>
<span class="u"># apkg info less</span>
<span class="u"># apkg install less</span>        with its dependencies
<span class="u"># apkg upgrade less</span>
<span class="u"># apkg upgrade</span>             everything that has a newer version
<span class="u"># apkg upgrade apkg</span>        the client itself
<span class="u"># apkg remove less</span></div>

**Install and remove with `apkg`**: `apkg install <name>` and `apkg remove <name>`. `apkg` refuses
to remove an essential package, and, since the
[packages of 2026-12-16](../whats-new/index.md#2026-12-16), a kernel module that another installed
module needs; it keeps the kernel-module record and the boot generation right, and runs a package's
removal scripts without questions. The original `pkgrm`, which a typed `pkgrm` runs, skips these
checks and cannot remove a package that has removal scripts. Since the
[packages of 2026-12-15](../whats-new/index.md#2026-12-15), `apkg`'s own `/usr/apkg/bin/pkgrm`
refuses an essential or kernel-module package.

A `pkgadd`, `pkgrm` or `pkgchk` typed by name is the original 1991 tool in `/usr/sbin`, and
`pkginfo` the one in `/usr/bin`; the ones `apkg` uses are in `/usr/apkg/bin`. Both work on the same
package database, so the original `pkginfo` and `pkgchk` are fine for looking at what is installed.
Remove packages with `apkg remove`.

Run `apkg update` before an install or upgrade. A download goes to `/var/apkg/cache` on the root:
check the free space with `df -k /` first, as a full disk shows only as a network error. Settings:
`/etc/apkg.conf` (`repo`, timeouts); `-v` with any command, such as `apkg -v update`, prints them
first. A 1.1 system has `repo=http://pkg.amigaux.org/1.1`.

A package file you downloaded yourself installs, as root, with `apkg`'s own `pkgadd`:

```
/usr/apkg/bin/pkgadd -n -a /var/apkg/admin -d /var/tmp/less-704-10.pkg all
```

It installs no dependencies (install them first with `apkg install`) and does none of `apkg`'s
steps: a kernel, loader or module package installs only with `apkg install`. A package that is in
the catalog installs or upgrades better with `apkg install` or `apkg upgrade`. The original `pkgadd`
may stop to ask, and cannot install every package. Allow about twice the file's size free in
`/var/tmp`.

`libcfix` replaces a file of the core package, `/usr/lib/libc.so.1`: install it with
`apkg install libcfix`. `apkg` will not remove an essential package, such as `libcfix` or
`amix-base`. `libsockfix` replaces the socket libraries the same way, with
`apkg install libsockfix`; removing it puts the original files back.

The name `pkg.amigaux.org` is looked up through the name servers your DHCP server gives, or the
ones you set; without any, add a `dns` line to `/etc/inet/interfaces`
([changing the network](../docs/first-boot.md#network)).

The full list: [the catalog](https://pkg.amigaux.org/1.1/catalog), one package per line, or
`apkg list` on the machine.

### The base set

Every 1.1 install has these packages from its first boot. The essential ones cannot be removed.

- `amix-base`: the base system: the boot steps and `/etc/rc.conf` that switches them on and off;
  the network set-up from `/etc/inet/interfaces` (DHCP or a fixed address, and name servers); swap
  added at boot; the clock set from time servers at boot and hourly; the graphical login; and
  `man`. Essential.
- `amixrt`: the runtime library (`libamixrt.so.1`) that shared libraries built with the current
  compiler need, one copy for every program that loads them. Essential.
- `cdfs`: reads CDs. The CD filesystem's mount helper (`mount -F cdfs <card>,<unit> <dir>`,
  read-only, with `/cdrom` as the mount point); the filesystem itself is a kernel module that
  loads when you mount.
- `dhcp-client`: gets the machine's network address from a DHCP server and keeps it, with the
  name servers and time servers the server names.
- `dropbear`: SSH, the server and client in one small program, with `scp`. On by default;
  `dropbear=no` in `/etc/rc.conf` turns the server off.
- `ftpdfix`: the original FTP server (`in.ftpd`) with downloads that arrive whole: it no longer
  cuts off the end of a passive-mode download while reporting `226 Transfer complete`; a client
  that never closes is let go after 60 s. Essential.
- `heirloom-tar`: the system `tar`, replacing the 1992 one, which crashed on modern archives.
  Reads GNU, ustar and pax archives, long names, and gzip or bzip2 compressed ones. Essential:
  there is no original copy to put back.
- `libcfix`: the system's C library (`libc.so.1`) with two memory-allocation faults fixed: a
  program that ran short of memory could have its data overwritten without any error (Vim saved
  files with lines missing). Essential.
- `libsockfix`, from 1.1.4: the socket libraries without the memory they lost on every reused socket
  or accept, under their stock names; from 1.0-2, a connect on a non-blocking socket no longer loses
  the start of what is sent. Removing it puts the stock files back. A system installed before 1.1.4
  adds it with `apkg install libsockfix`.
- `rdate`: sets the clock from a time server (SNTP or the older time protocol). The base system's
  clock sync runs it at boot and hourly; there is nothing to configure.
- `syslog`: starts the system log at boot, from the original `/etc/syslog.conf`; `syslogd=no` in
  `/etc/rc.conf` turns it off.
