# png-squeeze entry

Lossless PNG re-encoder for 1280x720 RGBA screenshots (make.fun
png-squeeze-01-run-20261127). Reads `/input/<id>/image.png`, writes
`/output/<id>/image.png`.

## How it works

1. **Decode** the stored input PNG (inflate + unfilter) to raw RGBA.
2. **Analyse** each image: opaque? grey? how many distinct colours?
3. **Try every exact representation** that can hold it:
   - palette (colour type 3) when there are at most 256 distinct colours,
     ordered by count and by luminance (transparent entries first so the
     tRNS chunk stays short);
   - grey (0) / grey+alpha (4) / RGB (2) / RGBA (6), with a tRNS key
     instead of an alpha channel when the image has exactly one
     fully-transparent colour value that no opaque pixel uses.
4. **Filter search per row**: fixed filters 0/1/2/4, minimum-sum heuristic,
   fewest-distinct-pairs heuristic, and brute force (each of the 5 filters
   weighed by a small deflate run against the 32 KiB written before the row).
   Each candidate is screened with a level-6 deflate; the smallest total
   (stream + PLTE/tRNS overhead) wins.
5. **Write the winner** with a level-9 deflate.

## Properties

- Lossless: every channel of every pixel is reproduced exactly, including
  fully-transparent pixels' colours.
- Deterministic: no clock, no randomness, no environment input; all
  tie-breaks are fixed rules. Two runs produce byte-identical output.
- Only Node.js built-ins (`node:zlib`, `node:fs`, `node:path`); no
  dependencies. Runs on Node 22 (`node main.ts`).

## Local grading

From the kit directory:

```
node cli/makefun.mjs grade-local --kit . --bot <path to this repo> --driver process
```
