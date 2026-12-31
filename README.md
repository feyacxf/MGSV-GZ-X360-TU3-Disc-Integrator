# MGSV: Ground Zeroes (Xbox 360) — TU3 Disc Integration

Used to integrate Title Update 3 (TU3 / Ver. 1.11) directly into the Xbox 360 retail disc image of *Metal Gear Solid V: Ground Zeroes*.

---

## Prerequisites (Base Files)
* **Retail ISO (Redump):** `Metal Gear Solid V - Ground Zeroes (USA, Europe) (En,Ja,Fr,De,Es,It,Pt,Ru)`
* **Title Update 3 (TU3):** `Metal Gear Solid V - Ground Zeroes (Europe, USA) (En) (v3) (085097D1) (Title Update)`
* **Tools:** [extract-xiso](https://github.com/XboxDev/extract-xiso), [XexTool](http://web.archive.org/web/20240303152711/http://xorloser.com/blog/?p=395) (v6.3+), and any Xbox 360 LIVE/PIRS container extractor (e.g., [Velocity](https://github.com/hetelek/Velocity), or [wxPirs](http://gael360.free.fr/wxPirs.php))

---

## Step-by-Step Guide

### 1. Extract Base Files
* Extract all contents from the retail `.iso` using `extract-xiso`.
* Extract all contents from the **TU3** container package.

### 2. Patch `default.xex`
* Locate `default.xex` from the extracted ISO folder and `default.xexp` from the extracted TU3 folder.
* Apply the `.xexp` patch using **XexTool**:

```bash
xextool.exe -p default.xexp -o default_patched.xex -u default.xex
```

* Expected checksums for `default_patched.xex`:

> * **Size:** `21,610,496` bytes
> * **MD5:** `EB1C230ED51944C08C85BAB5F785E174`
> * **SHA-1:** `4A7BC3198DB0D5991379209BE54C5BB13644BDB0`
> * **CRC32:** `F173BD03`

* Rename `default_patched.xex` to `default.xex` and overwrite the original `default.xex` in your extracted ISO directory.

### 3. Merge TU3 Assets
* Copy the `as` folder and `texture2.qar` from the extracted TU3 directory into the root of your extracted ISO directory.
* When prompted, **overwrite all 52 existing files**.

### 4. Replace Index & Installer Manifest Files
* Download `data.qar` (**Disc Installer Manifest**) and `pathid_list_x36.bin` (**Path Hash Index**) from this repository.
* Copy both files into the root of your extracted ISO directory, overwriting the original files.

### 5. Rebuild ISO (Optional)
* Repack the modified directory back into a bootable `.iso` using `extract-xiso`:

```bash
extract-xiso.exe -c <extracted_iso_folder> MGSV_GZ_TU3.iso
```

---

## Result
* Launch `default.xex` (via RGH/JTAG console or Xenia emulator) to trigger the built-in disc installation process.
* Once installation completes, the game will boot directly into **Ver. 1.11** with all TU3 updates and extra missions unlocked—no external TU package needed.

> [!WARNING]
> If you previously installed v1.00 of the game, you must delete the old installation folder (`Content\0000000000000000\4B4E085C\00000001\gamedata_na`) on your Xbox 360 HDD before launching this patched build; otherwise, the game will skip installation and crash on boot.
