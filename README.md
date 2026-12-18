# Updated Sony/Minolta A-mount Lens ID Table for ExifTool

A Sony/Minolta A-mount (α-series DSLR/SLT) lens LensType ID lookup table for [ExifTool](https://exiftool.org/), updated with **30+ new entries** — third-party lenses from Sigma, Tamron, Tokina, Vivitar and others. 

## Files

| File | Description |
|---|---|
| [`lenses-additions.txt`](./lenses-additions.txt) | The new IDs added in this update |
| [`Minolta.pm`](./Minolta.pm) | Updated drop-in ExifTool module |
| [`lenses-additions-sources.en.md`](./lenses-additions-sources.en.md) | Where the new IDs came from: source channels and supporting evidence ([中文版](./lenses-additions-sources.md)) |
| [`lenses-sample-references.md`](./lenses-sample-references.md) | Sample photos backing the lens IDs (links only — photos are not embedded or redistributed) |

## Usage

Drop-in replacement — copy it over the official module:

```bash
cp Minolta.pm /path/to/exiftool/lib/Image/ExifTool/Minolta.pm
```

No changes to `Sony.pm` are needed: the A-mount `%sonyLensTypes` table is derived at runtime from `%minoltaLensTypes`.

## License

- `Minolta.pm` is based on ExifTool (Copyright 2003-2026, Phil Harvey) and follows its original license (GPL v3, see the LICENSE file in the ExifTool repository)
- The lens data is compiled from public community sources and verified with real sample photos

## Acknowledgements

Based on the official `%minoltaLensTypes` of [ExifTool](https://github.com/exiftool/exiftool). Thanks to Phil Harvey and all past contributors.

---
