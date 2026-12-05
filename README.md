# csqv submissions history

This repository traces, in chronological order, every batch of csqv packings whose sending is documented, submitted to the Packomania table (maintainer: E. Specht, packomania.com).

These results come from the EventCompute research project: methods, context and the mathematical note on the sum of radii are presented at [eventcompute.com](https://eventcompute.com/en/results/).

csqv: for a given N, place N non-overlapping circles with free radii inside the unit square so that the sum of the radii is as large as possible. Packomania publishes the best known sum for each N.

At the time of sending, the Packomania table had no entry for 9622 of the 9844 values of N sent here (reference tables recorded at the time; 100 values without a recorded table). On 2026-12-02, the table credits 4641 entries to reference [22], 4571 of them for N <= 5000.

## Content

- `HISTORY.md`: one line per submission (send date, number of files, range of N, number of files that beat the table of the day when the batch manifest says so, archive name and sha256).
- `COVERAGE.csv` and `COVERAGE.md`: for each N from 1 to 10000, first send date, state of the Packomania table at that time, our best sent sum, the table value read on 2026-12-02, and whether the two are identical; counts per range of 1000 values of N.
- `PROVENANCE.md`: the N for which the packing sent was obtained from a search started from a packing published in the Packomania table by another author, with that author and the batch.
- `submissions/<date>_<label>/submission.csv`: for each file of the batch, `N,sum_radii,sha256,file`. The sums and hashes are recomputed from the `.pck` files.
- `MANIFESTE_SHA256.txt`: `sha256  path` for every tracked file, plus `sha256  release/<archive>` for every release archive.
- The `.pck` files themselves are not stored in git. Each batch is attached to a GitHub release as one zip archive whose content is exactly what was sent.

Some packings that improve an existing table entry (state "improved" in `COVERAGE.csv`) were obtained starting from the packing published in the table for that N; the earlier packing is credited in the table to its author. The documented cases are listed in `PROVENANCE.md`.

## The .pck format

A `csqvN.pck` file is a plain text file with N + 2 lines:

1. the radius of the largest circle;
2. the author line (`Jean-Rene Denoual` in the first batch, then `Jean-Ren&eacute; Denoual`, the HTML entity used by the table);
3. then N lines `x y r`: centre coordinates and radius of one circle, sorted by increasing radius, in the unit square centred at the origin (side 1, so x and y lie between -0.5 and 0.5).

The score of a file is the sum of the N radii.

## How to check a file, in words

1. Count the lines: N + 2, with N the number in the file name. Check that the first line equals the largest radius and that radii do not decrease down the file.
2. Add up the N radii: this is the score listed in `submission.csv` (15 decimals).
3. Check that every circle lies inside the square: its centre is at least one radius away from each side, that is |x| + r <= 0.5 and |y| + r <= 0.5.
4. Check that no two circles overlap: the distance between two centres is at least the sum of their radii.
5. Compare the sha256 of the file with the one listed in `submission.csv`.

Rounding at the 1e-12 level is expected, since coordinates are printed with 16 to 20 digits.

### Two worked examples (first batch)

- `csqv54.pck`: first line 0.09822965222105773, author `Jean-Rene Denoual`, 54 circles, sum of radii 3.842678286690508. Smallest margin to the square: 1.0e-14. Smallest gap between two circles: 3.0e-14. sha256 `f22b9433abff2da716ede7434932a4db3aa7903511699bf52f91729fc28d89e7`.
- `csqv101.pck`: first line 0.06982894269352811, author `Jean-Rene Denoual`, 101 circles, sum of radii 5.291214017820604. Smallest margin to the square: 1.0e-14. Smallest gap between two circles: 2.5e-14. sha256 `afe00575a2b251d36d10d8a437ae664e073c3d7aa0b232de9d1c39eb700ff411`.

A margin or a gap of the order of 1e-14 or less means that, at the printed precision, the circle touches the wall or its neighbour.

## Limits

- The packings are numerical (floating-point coordinates). No optimality is claimed for any N.
- The table values were read on 2026-12-02 and change over time. On that date, most packings sent for N > 5000 were not yet listed in the table (see `COVERAGE.md`).
- Some send dates are approximate (see the notes in `HISTORY.md`). Batches prepared but without any record of being sent are not included.
- Commit dates are those of the construction of this repository (2026-12-02), not send dates.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/legalcode . Copyright 2026, the owner of github.com/Prev56. See `LICENSE`. The column `table_today` of `COVERAGE.csv`, and any value taken from the Packomania table, belong to their authors and to E. Specht and are not covered by this licence.

## Citation

Zenodo concept DOI of the associated note: https://doi.org/10.5281/zenodo.24044720
