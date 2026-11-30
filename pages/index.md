## Amiga UNIX, again

Amigaux.org is a compilation of hobby projects trying to make Commodore's original Amiga UNIX
more easily accessible, and to get it running on newer Amiga hardware.

Amiga Unix was Commodore's System V Release 4 for the Amiga. It was notoriously picky on
hardware and was basically only installable on the original hardware it was shipped on: the
A2500UX and A3000UX.

What that means today: a 68040/68060 port, native drivers for the Z3660 and the A4091/A4092, an
installer that does the whole job, and a package repository with modern GNU tools.

<section class="note" markdown>

### amigaux 1.1.4

1.1 with the MNT ZZ9000's Ethernet on the install media, so a machine whose only network card is a
ZZ9000 comes up on the network (tested in emulation only, never on a real card), the socket
libraries without their memory leak on every install, and updated packages, which an installed 1.1
system takes through `apkg upgrade`. The install media are 1.1.4's: ready-installed disk images for
the Z3660, the A3000, the IDE port and a Buddha, one install CD for every supported machine, and a
network install. Drivers load as modules; SSH is on from the first boot. Released %DATE_1_1_4%.

[Install](install/index.md) · [Downloads](downloads/index.md) · [Release notes](release-notes/1.1.4.md)

</section>

## Latest

<ul class="news">
  <li><time>%DATE_1_1_4%</time>amigaux 1.1.4: the MNT ZZ9000's Ethernet on every new install (tested in emulation only), the fixed socket libraries, new install media and images. <a href="release-notes/1.1.4/">Release notes</a>, <a href="downloads/">downloads</a>.</li>
  <li><time>2026-11-29</time>New packages: the MNT ZZ9000's Ethernet (tested in emulation only) and the socket libraries without their memory leak, through <code>apkg install</code>. <a href="release-notes/2026-11-29/">Release notes</a>.</li>
  <li><time>%DATE_1_1_3%</time>amigaux 1.1.3: CDE, the Common Desktop Environment, with Motif, and X11R6.3 built with shared libraries, through <code>apkg</code>. <a href="release-notes/1.1.3/">Release notes</a>.</li>
</ul>

[All news](news/index.md)

<div class="tiles">
  <a href="install/"><b>Install</b><span>Pick your machine and medium; one page per route.</span></a>
  <a href="downloads/"><b>Downloads</b><span>Every file with its size, and one SHA256SUMS to check them.</span></a>
  <a href="hardware/"><b>Hardware</b><span>What runs 1.1, and what is tested where.</span></a>
</div>
