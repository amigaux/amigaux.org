---
title: "Checking a download"
---

## Checking a download

`SHA256SUMS` lists one line per file: its SHA-256 and its name. It covers both the zip files you
download and the `.img` files inside them, so you can check each before and after unzipping. Put
it in the folder that holds your downloads, then check them there.

**Linux:**

```
sha256sum -c --ignore-missing SHA256SUMS
```

Every file you have prints `OK`. Anything else, download that file again.

**macOS:**

```
shasum -a 256 amix-1.1.5-k46-4g.zip
```

Compare the long number it prints with the file's line below or in `SHA256SUMS`.

**Windows (PowerShell):**

```
Get-FileHash -Algorithm SHA256 .\amix-1.1.5-k46-4g.zip
```

Compare the `Hash` it prints with the file's line below or in `SHA256SUMS` (upper or lower case
does not matter).

Use the name of the file you downloaded.

### Unzipping {#unzip}

Each zip holds one `.img` file of 3600 MiB, or 1800 MiB for an IDE or Buddha image; make sure there is room
for it.

- **Linux and macOS:** `unzip amix-1.1.5-k46-4g.zip`
- **Windows:** right-click the zip, *Extract All*; or in PowerShell,
  `Expand-Archive .\amix-1.1.5-k46-4g.zip -DestinationPath .`

**Then check that the image is writable.** A 1.1.5 zip unzips the `.img` writable, and so does a
1.1.4 zip downloaded from 2026-12-09 on. A 1.1.4 zip downloaded before then, and the ready-image
zips of 1.1 and 1.1.2, store it
read-only, and unzipping on Linux and macOS keeps that; a copy made with `cp` is read-only too.
Amiberry opens a read-only image read-only, and the system's first start then stops
([known issues](../docs/known-issues.md#read-only-image)). On Linux and macOS, `ls -l` shows a
read-only image as `-r--r--r--`: make it writable with `chmod u+w amix-1.1.5-k46-4g.img`. On
Windows, if the file's *Properties* show *Read-only* ticked, untick it.

Then check the `.img` the same way, with its own line, and [write the image](write-image.md).

### The 1.1.5 sums {#sums}

```
a0a7e57363977f4ae1f12548b64ec6736d3ae4819d3eb1c25d345e87cdda3cab  amix-1.1.5-install.iso
c29ce0dc473207fc181655803298babc92594460c3610ab6b1ef624c30ac05e4  amix-1.1.5-netinstall.iso
9b130f8f0ebc8eb7c34b9151f2fa06d612519c5d35ba57e91ce119fc878c2f14  amix-1.1.5-boot-k30-1.adf
7293c4769acb638650e836c91b42bac65b3d5c0ac125684957df99cfb6f60523  amix-1.1.5-boot-k30-2.adf
ac5fc8b3defb4387df097379ddbc934bfc22bea7ae83c73e4cabb424d5747785  amix-1.1.5-boot-k46-1.adf
ba595be16d9a18f12c97f08233224eaa3e1f7c8fc349cd97fdf18ca233927c89  amix-1.1.5-boot-k46-2.adf
36cfc6ea832613bcba04e571d8f6a4c59ea3ebaeb05185688050fbb2c1b19899  amix-1.1.5-boot-z3660.hdf
710879767ab6bab4f2853df97ca29f4619775b8949da0080c9f2a2a2f2d0d58d  amix-1.1.5-k30-4g.zip
6f3814dfd60e8639308f042fd8552044f4c417e72e540fe67a189d6bd0de3ad1  amix-1.1.5-k46-4g.zip
17a3644dc5a5a55c36a7fa097e26d4fa853e5219c6878ec2c735b18b8f5dd129  amix-1.1.5-k30-4g.img
ccfb0aeb04bc98aaffcdf11a99dd33203217a45c10330f12085f0ca278c4c015  amix-1.1.5-k46-4g.img
6a8b97c2018187e8c838388df28c226cc3ade514fee5805c76c935e845440e73  amix-1.1.5-k30-ide-2g.zip
c09beb10ad394aad8157c96598b374415616cb64a1addbc2990f1e6b6ef4bfdc  amix-1.1.5-k46-ide-2g.zip
bb7b3cc914659949f6111f44484d6d1f2a61105df9d59d1256789d1a391ebf8d  amix-1.1.5-k30-ide-2g.img
ff1f8e857e67efb2c114ca8d4dc7e92b2809005e8c3b7dbafcc3667600d41cdc  amix-1.1.5-k46-ide-2g.img
e77f887cffcf4b6517fda90becf3e9110bb9ca4b501d2aec710471eec3ce1631  amix-1.1.5-k30-buddha-2g.zip
a4ab719a4b7848186fb6b895449342402a7cc07b76905c57d3357ea8408cbbeb  amix-1.1.5-k46-buddha-2g.zip
f5bf59d72a9ee706a1741629f31318018c625ce0fe40567ded16e365fcaca5c0  amix-1.1.5-k30-buddha-2g.img
54f12af4bc05bce9d9476b7240c32972e01d54bd3598a1308589035f0905f1dc  amix-1.1.5-k46-buddha-2g.img
c5252d51b76a5e6587064f505d350279d660d1aa3be222d350784170854ef345  amix-1.1.5-z3660-sd-kit.zip
d37400a7874a573766d7bc3b30cfd15cba77d6d57491d30412abd521e2034825  z3660-firmware-1.1.5-E459ECAE.bin
807653ab317ea9f99b301e6be3412b6f20b95e89bc3adcdb62ce513a5c6a655a  z3660-firmware-1.1.5-README.txt
```

The earlier files' sums are in each release's own `SHA256SUMS`: [1.1.4](%MEDIA_1_1_4%/SHA256SUMS),
[1.1.2](%MEDIA_1_1_2%/SHA256SUMS) (the 1.1.2 Z3660 SD card kit and the firmware 1.1 among them),
[1.1.1](%MEDIA_1_1_1%/SHA256SUMS), [1.1](%MEDIA_1_1%/SHA256SUMS).
