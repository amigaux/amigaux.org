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

**Then make the image writable.** The zip stores the `.img` read-only, and unzipping on Linux and
macOS keeps that; a copy made with `cp` is read-only too. Amiberry opens a read-only image
read-only, and the system's first start then stops ([known
issues](../docs/known-issues.md#read-only-image)). On Linux and macOS: `chmod u+w
amix-1.1.4-k46-4g.img`. On Windows, if the file's *Properties* show *Read-only* ticked, untick it.

Then check the `.img` the same way, with its own line, and [write the image](write-image.md).

### The 1.1.4 sums {#sums}

```
6b96c34ad3261843c38edb1b9227a5450465e2dc0f9208b52d8e2f392bf63423  amix-1.1.4-install.iso
9cdeac1b02d0a11fda12a3729fb72fa9c85857fff34ee0f3f626c1ecff8ca874  amix-1.1.4-netinstall.iso
c8bf13f2c487ee9261b0d4461994b225d94a530048a3016778cdbf6b08ef1f9a  amix-1.1.4-boot-k30-1.adf
bb2669190deb59ef48f80fb306f70baddafeecc6cb079f188bcec9657963383c  amix-1.1.4-boot-k30-2.adf
a207f5dd4729ef319508ea6d6fc5d29eb97df2d3b64048ecc42500625fd8e287  amix-1.1.4-boot-k46-1.adf
057abcdc8ed01cbecef4f31f0e9589ae3301c9c63b56ace30dc0d98a59cc75cf  amix-1.1.4-boot-k46-2.adf
915656211c53cee55f9df73c0c4586bb53da4b854ae1b66022f48244bc903440  amix-1.1.4-boot-z3660.hdf
3a993af1d5db753b07e3758833537441675de3a64d44f341e374e9b629222029  amix-1.1.4-k30-4g.zip
84e36e0c7f081b27e24c75bf1aea2f127983f939fefcc72267e20e7443ce0ed0  amix-1.1.4-k46-4g.zip
356db4aa294fe751327152ab64cc17fc47291f38b3746bfde11cea54c56ebe4c  amix-1.1.4-k30-4g.img
08c80e41c86c1de807980071b5160228a1a53f38c49490fbccbc2ecaa8b4877f  amix-1.1.4-k46-4g.img
367e051ab61b5389a83b8567824faa89a998212cc04c9fcd61e957a936becf17  amix-1.1.4-k30-ide-2g.zip
e621164fdfa53467b503691a173bcf17d08f1bdb59637f0552aa9b116625f647  amix-1.1.4-k46-ide-2g.zip
a1742044dae75df1189baa34ff9bf4c66edddbff03789ead451342ead1926965  amix-1.1.4-k30-ide-2g.img
b9a7861eb820ac3832a999b4f0675010145353a8bf36ade028b249b6f4707325  amix-1.1.4-k46-ide-2g.img
0d75d364b75a37d094303db2de7a24481a2b76c623f9cc1808f4000000947ed2  amix-1.1.4-k30-buddha-2g.zip
e1e91a19462769b8cfa9aeaeb4238808b8802c95de5004fa0050a858757c69e2  amix-1.1.4-k46-buddha-2g.zip
f50cdec11b2c4a7e751cbcb3410eae232ba79e56d4921f0b39f1a4acf198413a  amix-1.1.4-k30-buddha-2g.img
d10994c9cfbf98a6a199a47eadfe07323d9432ec2d6fbfd883fb8ed6ce71d8a1  amix-1.1.4-k46-buddha-2g.img
```

The earlier files' sums are in each release's own `SHA256SUMS`: [1.1.2](%MEDIA_1_1_2%/SHA256SUMS)
(the Z3660 SD card kit and the firmware among them), [1.1.1](%MEDIA_1_1_1%/SHA256SUMS),
[1.1](%MEDIA_1_1%/SHA256SUMS).
