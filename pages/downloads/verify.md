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
shasum -a 256 amix-1.1.4-k46-4g.zip
```

Compare the long number it prints with the file's line below or in `SHA256SUMS`.

**Windows (PowerShell):**

```
Get-FileHash -Algorithm SHA256 .\amix-1.1.4-k46-4g.zip
```

Compare the `Hash` it prints with the file's line below or in `SHA256SUMS` (upper or lower case
does not matter).

Use the name of the file you downloaded.

### Unzipping {#unzip}

Each zip holds one `.img` file of 3600 MiB, or 1800 MiB for an IDE or Buddha image; make sure there is room
for it.

- **Linux and macOS:** `unzip amix-1.1.4-k46-4g.zip`
- **Windows:** right-click the zip, *Extract All*; or in PowerShell,
  `Expand-Archive .\amix-1.1.4-k46-4g.zip -DestinationPath .`

**Then check that the image is writable.** A 1.1.4 zip downloaded from 2026-12-09 on unzips the
`.img` writable. One downloaded before then, and the ready-image zips of 1.1 and 1.1.2, store it
read-only, and unzipping on Linux and macOS keeps that; a copy made with `cp` is read-only too.
Amiberry opens a read-only image read-only, and the system's first start then stops
([known issues](../docs/known-issues.md#read-only-image)). On Linux and macOS, `ls -l` shows a
read-only image as `-r--r--r--`: make it writable with `chmod u+w amix-1.1.4-k46-4g.img`. On
Windows, if the file's *Properties* show *Read-only* ticked, untick it.

Then check the `.img` the same way, with its own line, and [write the image](write-image.md).

### The 1.1.4 sums {#sums}

The six ready-image zips were re-packed on 2026-12-09 so that the image unzips writable; the images
and their checksums are unchanged.

```
6b96c34ad3261843c38edb1b9227a5450465e2dc0f9208b52d8e2f392bf63423  amix-1.1.4-install.iso
9cdeac1b02d0a11fda12a3729fb72fa9c85857fff34ee0f3f626c1ecff8ca874  amix-1.1.4-netinstall.iso
c8bf13f2c487ee9261b0d4461994b225d94a530048a3016778cdbf6b08ef1f9a  amix-1.1.4-boot-k30-1.adf
bb2669190deb59ef48f80fb306f70baddafeecc6cb079f188bcec9657963383c  amix-1.1.4-boot-k30-2.adf
a207f5dd4729ef319508ea6d6fc5d29eb97df2d3b64048ecc42500625fd8e287  amix-1.1.4-boot-k46-1.adf
057abcdc8ed01cbecef4f31f0e9589ae3301c9c63b56ace30dc0d98a59cc75cf  amix-1.1.4-boot-k46-2.adf
915656211c53cee55f9df73c0c4586bb53da4b854ae1b66022f48244bc903440  amix-1.1.4-boot-z3660.hdf
45d9a5cad4179909a52e8e8183325b6291202be26d1e0a8881cd99d0b945302f  amix-1.1.4-k30-4g.zip
7a9a73ef334f2e33d843333bd0fef458e8a262df63343cef3d3572011be5f6ab  amix-1.1.4-k46-4g.zip
356db4aa294fe751327152ab64cc17fc47291f38b3746bfde11cea54c56ebe4c  amix-1.1.4-k30-4g.img
08c80e41c86c1de807980071b5160228a1a53f38c49490fbccbc2ecaa8b4877f  amix-1.1.4-k46-4g.img
df88ab1bb3930a5377b74b823a76b0a728b67785cca5c018ae0ded7461b91186  amix-1.1.4-k30-ide-2g.zip
6b947984f17c57a8a78f929ab81840afc39c1142b21f4d25f87cfed73eea3eb5  amix-1.1.4-k46-ide-2g.zip
a1742044dae75df1189baa34ff9bf4c66edddbff03789ead451342ead1926965  amix-1.1.4-k30-ide-2g.img
b9a7861eb820ac3832a999b4f0675010145353a8bf36ade028b249b6f4707325  amix-1.1.4-k46-ide-2g.img
53f0bb84c742366fc22b9b65e519e59ee52aa9f7f74642ccdd3d1332d78aa95d  amix-1.1.4-k30-buddha-2g.zip
8939cf576a56fd55f728757c9b66d85aec722b6367ca028bf8501344c2d384a3  amix-1.1.4-k46-buddha-2g.zip
f50cdec11b2c4a7e751cbcb3410eae232ba79e56d4921f0b39f1a4acf198413a  amix-1.1.4-k30-buddha-2g.img
d10994c9cfbf98a6a199a47eadfe07323d9432ec2d6fbfd883fb8ed6ce71d8a1  amix-1.1.4-k46-buddha-2g.img
```

The earlier files' sums are in each release's own `SHA256SUMS`: [1.1.2](%MEDIA_1_1_2%/SHA256SUMS)
(the Z3660 SD card kit and the firmware among them), [1.1.1](%MEDIA_1_1_1%/SHA256SUMS),
[1.1](%MEDIA_1_1%/SHA256SUMS).
