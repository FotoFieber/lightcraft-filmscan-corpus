# Film scans where Crop to Frame (PR 5786) misses the frame

109 camera scans (DNG, full size, about 9500 x 6300 pixels) of 35 mm and 120 film: colour negative, black-and-white
negative and slide. Each is a scan on which `crop.toFilmFrame` is more than
4 % off on some edge of the crop (at `a2d938ecf`), while the crop by hand is known. They are a selection of such scans, not all of them.

- **`crop-to-frame-355-frame-pr7143.csv`: the current references** (2026-12-27), with the results of
  https://github.com/storytold/lightcraft/pull/7143 per scan. It replaces the references in `truth.json`, `examples.csv` and the
  two `crop-to-frame-368*.csv` files, which are kept as they were. Some of those kept sprocket holes in the picture, ignored that the photo had been
  rotated, or were a chosen part of the picture. `ref_*` is the picture frame, 1 % of the short side inside its edge;
  `ref_source` is `measured` (from the frame's edges, without any detector's result) or `hand`. `err_*` is the largest edge
  difference, 1 = declined. Left out: ex058, ex076, ex078, ex160 and ex161 of the public scans, and eight others.
- `crop-to-frame-355-frame-pr7143-5bf1686ce.csv`: the same references and columns with the results of the pull request at
  `5bf1686ce` (2026-12-28); `err_auto_main`, `err_holder_main` and `err_zap` are unchanged from the file above.
- `crop-to-frame-355-frame-pr7143-b1a428e8c.csv`: the same again for the pull request at `b1a428e8c` (2026-12-29).
- `truth.json`: the hand-corrected crop per scan: `rect` = `[x0, y0, x1, y1]` normalized in the straightened
  frame, `angle` in degrees, `film` = `negative`, `bw` or `slide`.
- `examples.csv`: per scan the film, a failure class, the truth, the result of `crop.toFilmFrame` and of
  another detector, the largest edge error of each, the film base and the light through the sprocket holes
  (sRGB values 0..255 of the preview the finder reads, base = median of a ring 1..4 % outside the truth rect,
  hole light = mean of the brightest 0.5 % of pixels).
- Failure classes: `thin B&W` (black-and-white film at under half the hole light, light-struck or thin),
  `no frame found` (`NoFrame`), `wrong frame` (a frame is returned, at least 4 % off).

Errors are the largest difference of any edge of the rect to the truth, as a share of the scan.
`crop.toFilmFrame` reads the preview-size copy of the scan (2376 x 1584), so `preview_w`/`preview_h` give the size it saw.

## Download

The 109 DNGs are the assets of the release `v1`:
https://github.com/FotoFieber/lightcraft-filmscan-corpus/releases/tag/v1 (about 6 GB). Put them in one
folder next to `truth.json`; the file names are the keys of `truth.json` and the first column of `examples.csv`.

## Provenance and changes

Photographed and scanned by the contributor. Persons: scans that show people were left out. The files are
the originals re-written by the same DNG writer LightCraft exports with (lossless, same raw samples); the
capture time, GPS position, serial numbers, artist and every other tag were removed. Only make, model, size
and orientation remain. File names are numbers; the numbers are the same in `examples.csv` and `truth.json`.

`crop.toFilmFrame` and the other detector give the same rect on these files as on the originals.

## Licence

CC0 1.0 Universal (public domain dedication), https://creativecommons.org/publicdomain/zero/1.0/ . The contributor made the photographs and the scans and dedicates them to the public domain.
