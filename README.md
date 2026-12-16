# Film scans where Crop to Frame (PR 5786) misses the frame

109 camera scans (DNG, full size, about 9500 x 6300 pixels) of 35 mm and 120 film: colour negative, black-and-white
negative and slide. Each is a scan on which `crop.toFilmFrame` (branch head `a2d938ecf`) is more than
4 % off on some edge of the crop, while the crop by hand is known.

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

## Provenance and changes

Photographed and scanned by the contributor. Persons: scans that show people were left out. The files are
the originals re-written by the same DNG writer LightCraft exports with (lossless, same raw samples); the
capture time, GPS position, serial numbers, artist and every other tag were removed. Only make, model, size
and orientation remain. File names are numbers; the numbers are the same in `examples.csv` and `truth.json`.

`crop.toFilmFrame` and the other detector give the same rect on these files as on the originals.

## Licence

CC0 1.0 Universal (public domain dedication), https://creativecommons.org/publicdomain/zero/1.0/ . The contributor made the photographs and the scans and dedicates them to the public domain.
