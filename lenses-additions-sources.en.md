[English](lenses-additions-sources.en.md) | [中文](lenses-additions-sources.md)

# New and Corrected LensType IDs — Source Notes

This document describes the source channels and supporting evidence for the **32 new** LensType IDs in [lenses-additions.txt](./lenses-additions.txt), plus **1 correction**.

The corrected / new IDs came from the following sources:

| Source | Description |
|---|---|
| **A. Actually tested** | Field-tested EXIF samples (Sony:LensType parsed with exiftool, cross-checked against the equipment used) |
| **B. Samples from others** | Later additions from other photographers' samples / external material (incomplete provenance, pending confirmation) |
| **C. Fotofoorum thread** | [fotofoorum.ee/viewtopic.php?t=4408](http://fotofoorum.ee/viewtopic.php?t=4408) — looks like an early version of alphalensinfo (the original alphalensinfo lens data file lenses.txt was published at `http://www.equational.org/importphotos/lenses.txt`; **the site is dead**, only cached copies remain) |
| **D. Dyxum database** | [dyxum.com/lenses/lensesmkrid.asp](https://www.dyxum.com/lenses/lensesmkrid.asp) — some entries are inaccurate and need screening |


Note: this table follows the fotofoorum.ee thread's `id = name` line format and `x.y` sub-key scheme; sub-keys are numbered consecutively, so they do not always match the sources — entries are matched by lens name. Re-badged lenses are no longer added.

---

## A. Actually tested (8 entries)

```text
129.3 = Tamron AF 80-210mm F4.5-5.6
23040 = Tokina SD AF 70-210mm F4-5.6
25511.6 = Sigma Master 35-70mm F3.5-4.5
25521.10 = Tokina AT-X 240 AF 24-40mm F2.8
25531.5 = Sigma 28-200mm 3.8-5.6 UC Aspherical
25551.4 = Sigma AF 75-200mm F3.8
25611.11 = Sigma 135-400mm F4.5-5.6 APO Aspherical
25661.2 = Sigma AF 18-35mm F3.5-4.5 Aspherical
```

## B. Samples from others (6 entries)

```text
25.8 = Sigma 28mm F1.8 EX DG Aspherical Macro
25551.6 = Sigma AF-β 60-200mm F4-5.6
25571.1 = Sigma 28mm F1.8 Aspherical High-Speed
25661.5 = Sigma 21-35mm F3.5-4.2

19830 = Sigma MC-11?
61357 = Metabones Adapter?
```

Notes:

- Adapters seem to use an offset plus another mount's ID; not added to the [Minolta.pm](./Minolta.pm) version for now
- Confirmation with sample shots is welcome from anyone owning the gear

## C. Fotofoorum thread (early alphalensinfo lineage, 10 entries)

The full lens ID table in the [fotofoorum.ee thread "Sonyle sobivad torud"](http://fotofoorum.ee/viewtopic.php?t=4408) (Nov 2010) looks, in both format and disambiguation approach, like an early version of the [alphalensinfo](http://www.equational.org/importphotos/alphalensinfo.html) lens data table — alphalensinfo's v0.9 header itself states that its base table came from ExifTool.


```text
24.8 = Sigma AF 24-135mm F2.8-4.5          (same lens as 24.9 in the thread)
25.6 = Sigma 24-70mm F2.8 EX DG Macro      (same lens as 25.1 in the thread)
25.7 = Sigma 105mm F2.8 EX DG Macro        (same ID and lens in the thread)
128.28 = Sigma AF 120-400mm F4.5-5.6 DG APO HSM (same lens as 128.7 in the thread)
25611.12 = Sigma AF 500mm F7.2 APO         (same lens as 25611.9 in the thread)
45771 = Vivitar AF 60-300mm F4.0-5.6       (same ID and lens in the thread)

1072 = Minolta/Sony AF 2x APO (D)          (two entries merged in the thread)
1080 = Minolta AF 2x APO II                (same in the thread)
1136 = Minolta/Sony AF 1.4x APO (D)        (two entries merged in the thread)
1144 = Minolta AF 1.4x APO II              (same in the thread)
```

Notes:
- The thread's sub-key numbering differs from this table (consecutive-registration scheme); entries are matched by lens name, with the thread's form shown in brackets
- Teleconverter IDs are uncertain; not added to the [Minolta.pm](./Minolta.pm) version for now


## D. Dyxum database direct matches (8 entries)

```text
24.5 = Sigma 18-125mm F3.5-5.6 DC   (ExifTool original: Sigma DC 18-125mm F4-5,6 D)
129.4 = Tamron SP AF 28-105mm F2.8 LD Aspherical IF
25521.11 = Tokina 20-35mm F2.8 AT-X 235 AF PRO
25551.5 = Sigma 70-210mm F2.8 APO
25661.3 = Sigma 18mm F3.5 Zen
25661.4 = Sigma 24mm F2.8 Super-Wide II
45831 = Tamron AF Telemacro 90-300 4.5-5.6
45841 = Tamron SP 90mm AF F2.5
```

Notes:

- dyxum has the widest coverage of third-party lens IDs, but some registered names do not match the physical lenses; when in doubt, cross-check against the fotofoorum thread / field-tested samples first

---