# Changelog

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
catalog and package URLs answer exactly as before. Not on the server yet.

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
