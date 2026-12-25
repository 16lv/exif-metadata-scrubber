# exif-metadata-scrubber

Inspects EXIF/GPS metadata on photos and writes clean copies without touching the originals. Built with Python 3.12 and Pillow.

## Install

```bash
pip install -e ".[dev]"
```

## Commands

```bash
exif-scrubber inspect photo.jpg
exif-scrubber scrub photo.jpg clean/photo.jpg --keep-icc
exif-scrubber scrub-dir raw_photos clean_photos --recursive --dry-run
```

`scrub-dir` accepts `--skip-errors` to keep going past unreadable files, skips symlinks, and refuses overlapping source/destination folders.

## Python API

```python
from pathlib import Path
from image_metadata.inspector import inspect_image, scrub_directory, strip_metadata_to_copy

report = inspect_image(Path("photo.jpg"))
print(report.has_gps_info, report.exif_fields)

strip_metadata_to_copy(Path("photo.jpg"), Path("clean/photo.jpg"))
scrub_directory(Path("raw_photos"), Path("clean_photos"))
```

## How it strips metadata

- GPS coordinates sit inside EXIF sub-IFD `34853`; inspection calls `exif_data.get_ifd(34853)` so nested tags are decoded instead of printing a raw pointer offset.
- Before copying pixels, `ImageOps.exif_transpose()` rotates the image upright so stripping the orientation tag does not leave phone photos sideways.
- Pixels are copied onto a fresh `Image.new(...)` instead of `img.copy()`, so format-specific `.info` dicts do not sneak metadata back into the output.
- Transparent RGBA/palette images flatten onto white when saving JPEG, and `CMYK`/`YCbCr` convert to `RGB` for PNG/WebP/BMP.

## Limitations

- Re-saving JPEGs is lossy compared with byte-level `APPn`/`COM` segment stripping.
- Multi-frame GIF/WebP inputs only write the first frame.

## Tests

```bash
ruff check .
pytest -v
```
