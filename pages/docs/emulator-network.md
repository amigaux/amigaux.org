---
title: "Networking in the emulator"
---

## Networking in the emulator

Three ways to connect an emulated machine to the network, the easiest first. Most users need only
the first. The other two put the machine on your own network; why each of their steps is there:
the grimoire's [Putting Amix on your real LAN](%GRIMOIRE%getting-started/networking-on-the-lan/).

1. [No host set-up](#user-mode)
2. [A bridge, with DHCP](#bridge)
3. [A routed tap, with a fixed address](#routed)

Tested with Amiberry 8.5.0, on a Linux host, with the machine lines of
[Install: emulator](../install/emulator.md).

### 1. No host set-up {#user-mode}

**Pick it** to reach the internet and pkg.amigaux.org from the machine, with nothing set up on the
host; it suits a laptop on Wi-Fi too.

**In the machine's `.uae` file,** for its A2065:

```
a2065=slirp
```

For an X-Surf-100 instead, the two lines `xsurf100z2_rom_file=:ENABLED` and
`xsurf100z2_rom_options=slirp`.

**In amigaux,** nothing: the `* dhcp` line a new install writes takes the address Amiberry gives.

**Check** it from amigaux: `ping pkg.amigaux.org` says `amigaux.org is alive`, and `apkg update`
reads the catalog.

As set up so far, the machine reaches out and nothing reaches it; one card per emulator can use
this network. To log in from the host, add a line per port to the `.uae` file; the host's port
must be 1024 or higher:

```
slirp_redir=tcp:2323:23:10.0.2.15
slirp_redir=tcp:2222:22:10.0.2.15
```

Then, on the host, `telnet 127.0.0.1 2323` or `ssh -p 2222 root@127.0.0.1`; the SSH server runs
already. Copy files with `scp -O -P 2222`. A second `scp -r` into a directory that already exists
on the machine lands one level deeper, inside it: remove the target first, for example
`ssh -p 2222 root@127.0.0.1 'rm -rf /tmp/stage'`.

<span id="open-ports"></span>**These ports are open to your whole network.** Amiberry listens on
2222 and 2323 on all of the host's network interfaces, not only on the local machine, and it has no
setting to limit that. Other computers on your network can then reach the machine's login. Give
root a real password at the [first-boot questions](first-boot.md). A firewall on the host that
blocks the two ports, or removing the two `slirp_redir` lines, closes them.

**If it fails:**

- Amiberry's choice to open ports to the machine (`slirp_inbound`) opens nothing for an ordinary
  user, and says nothing; `ssh -p 22 localhost` then reaches the host's own SSH server. Use the
  lines above.
- `scp` ends with `Connection closed`: add `-O`.
- `ssh` answers `Connection reset by peer`: the machine is still starting. Wait for `login:` on its
  screen.
- Amiberry 8.5.0 ends, and the machine with it, when a copy out of the machine (`scp` from the
  machine to the host) is interrupted. Start Amiberry from a shell where `trap '' PIPE` was run
  first, and it stays up: `trap '' PIPE; amiberry -f` and the file's name. The machine repairs its
  disk at the next start.
- Amiberry 8.5.0 also closed when the machine sent a `ping` with a large packet (4000 bytes). Keep
  `ping` to its usual size.

### 2. A bridge, with DHCP {#bridge}

**Pick it** when the host already has a bridge on your wired network, as for virtual machines,
and the machine should take its address from your DHCP server.

**On the host,** as root, with your bridge's name in place of `br0`:

```
ip tuntap add dev tap0 mode tap user <your user name>
ip link set tap0 master br0
ip link set tap0 up
```

**In the machine's `.uae` file,** for its A2065:

```
a2065=tap0
```

**In amigaux,** nothing: the `* dhcp` line a new install writes asks your DHCP server.

**Check** it from amigaux: `ping pkg.amigaux.org` says `amigaux.org is alive`.

### 3. A routed tap, with a fixed address {#routed}

**Pick it** when the host has no bridge and the machine should have a fixed address on your wired
network.

**On the host,** fetch the grimoire's script and run it as root. It picks two free addresses of
your network, sets up the tap, and prints the lines for amigaux:

```
curl -O https://raw.githubusercontent.com/amigaux/grimoire/master/tools/host-net/amix-lan-up.sh
sudo sh amix-lan-up.sh
```

**In the machine's `.uae` file,** for its A2065, this line alone: with a `mac=` line after it the
card uses Amiberry's own network instead.

```
a2065=tap0
```

**In amigaux,** put the two lines the script prints into `/etc/inet/interfaces`, as root, for
example:

```
aen0  static  192.0.2.38/24  gw 192.0.2.1
dns   192.0.2.1
```

then `ifup aen0`.

**Check** it from amigaux: `ping pkg.amigaux.org` says `amigaux.org is alive`.

To take it down again, fetch `amix-lan-down.sh` from the same place and run it as root.

**If it fails:**

- The script stops when the host's network card is Wi-Fi: this way needs a wired one. Use the
  [first way](#user-mode).
- `aen0` stays down after `ifup`: `ifup -n` shows the mistake in the lines.

<p class="next" markdown="span">[Networking](networking.md) · [Install: emulator](../install/emulator.md)</p>
