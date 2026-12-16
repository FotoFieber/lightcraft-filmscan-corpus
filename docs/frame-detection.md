# How Zap! finds the frame on a camera scan

Zap! is the frame detection in [LightCraft Film Scan](https://github.com/FotoFieber/lightcraft-filmscan), a fork of
LightCraft. This note describes how it works, which parts earn their keep on real scans, and how it differs from
`crop.toFilmFrame` in [storytold/lightcraft#5786](https://github.com/storytold/lightcraft/pull/5786). It is written for
anyone building a frame finder; the ideas are free to take, with or without the code.

Code, at the version measured here:
[`negative_frame.rs`][frame] (detector, one scan) and [`negative_zap.rs`][zap] (crop, straightening, rolls).

## The idea in one paragraph

Don't look for the picture. Look for the things around it that are more predictable than a photograph: the holder is
darker than any film, its window has straight edges, the unexposed film is flat and close to one colour, sprocket holes
repeat, and the gap between two frames is unexposed all the way across. Collect a few candidate positions for each of
the four edges from that evidence, and only then choose the four that make sense *together*.

## The steps

Everything runs on a copy of the scan with a 1000 px long edge, in linear sRGB.

1. **Film or holder.** Film is what is brighter than 8 % of the scan's highlights (99th percentile of luma).
2. **Angle, from the holder.** On each of the four sides, take the first film pixel along every line across the central
   60 % and fit a Theil–Sen line. A side counts only if two thirds of its points lie on the line. The angle is the
   weighted mean of the sides within 0.5° of their median. The picture's content plays no part.
   ([`level_angle`][angle])
3. **Sprocket holes.** A row of holes is a run of bright, regular crossings: at least four, with pitch and length
   within tolerance. It also records whether the holes show whole or are cut by the holder, which matters for the
   crop later.
4. **A first guess of the film base.** Median colour of narrow bands just inside the film's edges, without the light
   through the holes. If the film fills the scan, those bands are picture, so the base comes from the film between
   the holes, or from an even, narrow strip at a film edge.
5. **Gaps between frames.** Lines across the film that hardly vary in brightness, are about as thin as the base, are
   clearly thinner than the film's typical line, and form a narrow run. A gap is a near-certain end of the picture,
   and nothing outside it can be picture, even where a bright gap at the film's end looks like picture running to
   the edge. ([`frame_gaps`][gaps])
6. **Candidates for each edge.** From the film's edge inward, the median log-colour distance to the base along the
   side. Rebate is flat and near the base; a candidate is where the profile leaves it for good. Where the picture is
   as thin as the base (a shadow next to the frame line), a straight step across the whole side, the edge of the
   camera's gate, is a candidate too. The thresholds scale with the film's contrast. ([`candidates`][cands])
7. **Choose the four edges together.** Every combination of one candidate (or none) per side is scored: the
   candidates' own cost, plus a penalty for rebates of very different depth, plus, if the user chose a format, a
   penalty for the wrong aspect. A side with no candidate is placed by the format, or as deep as the side across from
   it. Fewer than two sides found is an error. ([`choose`][choose])
8. **Thin film: look again.** If there was no frame, or holes along one side only, the dense-looking film may have
   been taken for holder. Run again with the film threshold at 2 % instead of 8 %, read the holes against their own
   light, and accept the result only if it shows both rows of holes and a clearly larger strip. On such scans a fogged
   rebate passes for picture, so the long edges go just inside the holes. ([`detect`][detect])
9. **The crop goes by the holes.** On a long side with holes, the crop edge is placed from them and not from the
   picture edge: just outside holes that show whole, just inside holes the holder cuts. ([`Frame::crop`][crop])

Two habits run through all of it. A step that is unsure offers a candidate and leaves the decision to step 7. And a
second method is only allowed to replace the first when it can show independent evidence (in step 8: both rows of holes).

## What matters, measured

368 camera scans with hand-corrected crops (35 mm and 120; 274 colour negatives, 63 B&W negatives, 31 slides), each
detected on its own, no format given. A hit means **every** edge is within 1, 2 or 4 % of the scan. Each row is the
same detector with one part switched off.

| | within 1 % | within 2 % | within 4 % |
|---|---:|---:|---:|
| **Zap!** | **143** | **183** | **209** |
| without the second look for thin film (8) | 121 | 158 | 185 |
| without sprocket holes in the first pass (3) | 131 | 169 | 197 |
| without frame gaps (5) | 95 | 145 | 200 |
| without the base from a plateau at the film's edge | 133 | 175 | 207 |
| without the base from the film between the holes (4) | 142 | 182 | 208 |

Reading it:

- **The second look is all or nothing.** On a thin, fogged B&W roll of 25 scans it is the difference between 25 and 1
  within 4 %. On colour negatives it changes nothing.
- **Frame gaps are about precision.** At 4 % they look minor (−9). At 1 % they are the most important part (−48). If
  you only track a loose threshold, you will not see them.
- **Holes help B&W most** (58 → 47 of 63 without them, nearly all of it on the thin roll). Colour negatives hardly move
  (143 → 142 of 274), so holes alone are unlikely to carry a detector there.
- **A better base estimate buys less than I expected.** Both special-case estimators together touch a handful of
  frames at 4 %. Getting edge candidates and their combination right mattered more.

The parts interact (step 8 needs step 3, for instance), so the losses don't add up.

## Using the whole roll

Frames of one roll, scanned in one holder, sit in the same place on their scans. When several are detected as one roll,
Zap! does one more thing: for each of the four edges it takes the median over the frames of one orientation, and if at
least 75 % of them lie within 5 % of that median, any frame further away gets the roll's edge. It needs four frames,
a mixed selection agrees on nothing and is left alone, and a moved edge is refused if it would take in blank film (the
half-exposed last frame). ([`agree`][agree])

| | within 1 % | within 2 % | within 4 % |
|---|---:|---:|---:|
| each scan on its own | 143 | 183 | 209 |
| as rolls | 148 | 190 | 218 |

A modest gain overall (21 scans better, 6 worse), and a large one where it fits: a 6×6 roll on which a bright
horizontal line in the scene kept stealing the bottom edge went from 10 to 12 of 12 within 4 %, and its mean edge error
halved. It is a second stage on top of a detector, and no substitute for one.

(The roll's frames are also *measured* together for the conversion's levels and colour. That has no effect on the crop.)

## Compared with `crop.toFilmFrame` at `a79bad174`

This compares against the version I ran; the detector in that PR is being replaced. Corrections welcome if I have
misread it.

| | `crop.toFilmFrame` (`a79bad174`) | Zap! |
|---|---|---|
| Primary evidence | which cells are picture: darker than the base, or textured | what surrounds the picture: holder, rebate, holes, gaps |
| Resolution of the decision | grid of about 320 cells on the long side | lines of a 1000 px copy |
| Angle | the turn that makes the picture mask's row and column profiles sharpest | straight lines fitted to the holder's edges |
| Edges | longest run of rows and columns that are mostly picture | candidates per side, the four chosen jointly |
| Film base | estimate, then the rebate beyond the long edges | bands, holes or edge strip, then the rebate outside the chosen picture |
| Thin film | second classification closer to the base | second pass at a lower film threshold, accepted only with both hole rows |
| Sprocket holes | not used to place edges | place the long edges of the crop |
| Frame gaps | not used | hard limit for the short edges |
| Several frames | per photo | optional roll agreement |
| Within 1 / 2 / 4 % of 368 | 20 / 31 / 73 | 143 / 183 / 209 |

The difference I'd single out: a picture can look like anything, including film base (a sky) or rebate with an edge
(a horizon). Classifying picture cells makes the content decide where the frame is. Starting from the film makes the
content a tie-breaker.

## What Zap! does not solve, and what these numbers are not

- 159 of 368 scans are still more than 4 % off on some edge. A recurring case is a strong straight line in the scene
  close to a weak frame edge. An extra candidate for slow-rising edges fixed some of these and broke about as many
  exact ones, so it is not in.
- Slides have their own, much simpler detector and it is weak: 8 of 31 within 4 %.
- **This is not a blind benchmark for Zap!.** It was developed against part of these scans and tuned on failures from
  several of the rolls, and all scans come from one photographer, one camera and a few holders. `crop.toFilmFrame` had
  seen none of them. The ablation rows compare Zap! with itself and don't have that problem; the last row of the
  comparison table does.
- The 109 scans published in this repository are a selection of cases that were hard for `crop.toFilmFrame`. They are
  good test input and a biased sample: don't compute a success rate from them.

[frame]: https://github.com/FotoFieber/lightcraft-filmscan/blob/v0.23.0-filmscan.1/crates/pipeline/src/negative_frame.rs
[zap]: https://github.com/FotoFieber/lightcraft-filmscan/blob/v0.23.0-filmscan.1/crates/engine/src/negative_zap.rs
[angle]: https://github.com/FotoFieber/lightcraft-filmscan/blob/v0.23.0-filmscan.1/crates/pipeline/src/negative_frame.rs#L721
[gaps]: https://github.com/FotoFieber/lightcraft-filmscan/blob/v0.23.0-filmscan.1/crates/pipeline/src/negative_frame.rs#L1023
[cands]: https://github.com/FotoFieber/lightcraft-filmscan/blob/v0.23.0-filmscan.1/crates/pipeline/src/negative_frame.rs#L1293
[choose]: https://github.com/FotoFieber/lightcraft-filmscan/blob/v0.23.0-filmscan.1/crates/pipeline/src/negative_frame.rs#L1520
[detect]: https://github.com/FotoFieber/lightcraft-filmscan/blob/v0.23.0-filmscan.1/crates/pipeline/src/negative_frame.rs#L260
[crop]: https://github.com/FotoFieber/lightcraft-filmscan/blob/v0.23.0-filmscan.1/crates/pipeline/src/negative_frame.rs#L217
[agree]: https://github.com/FotoFieber/lightcraft-filmscan/blob/v0.23.0-filmscan.1/crates/engine/src/negative_zap.rs#L382
