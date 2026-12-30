# The Aaronson–Bromberg–Nakada (2017) Discrepancy Walk Problem Is Solved: Bounded Rational Ergodicity Holds for Every Irrational Angle

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-30)  
**Permanent record:** https://mathpreprints.org/QMHGK.MBNCR  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25774295  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25774294

## Abstract

Rotate the circle by an irrational angle. Let a walk on the integers step up by one when the orbit is in a fixed half of the circle and down by one when it is not. Aaronson, Bromberg and Nakada (2017) proved for badly approximable angles that the largest number of returns to zero up to a given time, over all starting points, is at most a constant times the average number. This property makes the associated infinite measure preserving map boundedly rationally ergodic. They asked whether such a comparison holds, at least along some subsequence of times, for a set of angles of full or even of positive measure. We prove that it holds for every irrational angle and at all times. The half circle can be replaced by an interval of any rational length $a/M$ in lowest terms, with the centered number of visits multiplied by $M$. We determine, up to constants that depend only on $M$, the average number of returns and the largest number of visits to a single site, the latter uniformly in the starting point. If $`q_0,q_1,\dots`$ are the denominators of the continued fraction convergents of the angle, then at time $`q_j`$ both are of the order of $`q_j`$ divided by the square root of one plus the sum of $`(q_{i+1}/q_i)^2`$ over all $i<j$ for which $M$ does not divide $`q_i`$. We also give the order at the times between the $`q_j`$. The result extends to step functions that are constant on $M$ equal intervals, with integer values of sum zero and greatest common divisor one that are all congruent modulo $M$ to one number coprime to $M$. The proof uses random time shifts and a variance estimate on rational grids.

## Contents

- `paper/discrepancy_walks_irrational_rotations_v1.pdf`: the paper (v1, 9 pages).
- `paper/discrepancy_walks_irrational_rotations_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-30 03:10:50 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982248** (`2026-12-30 03:31:29 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
