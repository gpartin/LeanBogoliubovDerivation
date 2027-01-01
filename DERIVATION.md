# Bogoliubov dispersion from the occupied C19 update

## Dependencies and discovery

The current pinned Lean 4.37.0 C19Core revision
`0604380407f4bf6806e378802ae226bcc0826383` supplies the exact
canonical FlatV37 action and synchronous centered rule. The v40.5 framework
specification and lock have SHA-256
`57b5efb0c7a2121d3c7c0f8bdf1db5f8d5d82b0e47b166c90dded42c4a61cb33` and
`aa0c54a4adb7a4cc34732a7f4ed6f0c84dc24c1792cdfc629b66cb1da963bc76`.

In the canonical force notation, let `S = |Ψ|² + |χ|²`,
`W = χ × Ψ`, `Gᵢ = Σₙ wₙ(Wᵢ − Wᵢ₊ₙ)`, and
`Hᵢ = Σₙ wₙ(χᵢ − χᵢ₊ₙ)`. The accelerations at each site are

```text
Ψ̈ = −S Ψ − (2/19²) (G × conj(χ))
χ̈ = −[|Ψ|² + 3(|χ|² − 19²)⁵/19⁸] χ − (2/19²) (conj(Ψ) × G) − 2H
```

The six face neighbors have weight 2 each and the twelve edge neighbors
have weight 1 each. Both complex triplets advance synchronously by the
canonical centered update. The invariant polarization is applied to the
prepared history; no force or register is added to the action.

The current pinned LeanJeansDerivation at `b413e9e6c3c2df8d5cc97e73b3f4f234c4de4c3f`
supplies the general `exact_history`, `determinant`, `modal_rows_of_det`,
`exact_history_derivative`, `exact_density_response`, and `axis_ripple_mode`.
The selected Jeans background and its joint near-vacuum limit do not enter
the new witness. The C19Workspace local discovery audit also surfaced a
negative-inertia Higgs example, which concerns a different rotating
background and is not a universal instability result. The public discovery
snapshot is unavailable locally. The verified dependency pins and the
accepted literature comparison are recorded directly.

## Stages and red-team criteria

1. Verify the chosen occupied background at squared regulator amplitude
   144 and derive its matter population from the bare balance.
2. Keep the four radial and angular variation equations. Derive the
   rescaled acoustic determinant exactly and distinguish both positive
   long-wave slopes.
3. Show roots persist on periodic refinements. Track the native Ψ density
   and verify that both fields follow the unmodified update from the same
   two perturbation layers.
4. Derive the unique admissible zero of the homogeneous radial restoring
   determinant. Approach it from the restoring side while decreasing
   the spatial pitch. Use the exact rescaled determinant to identify the
   slow acoustic branch and prove the resolved phase-frequency limit.
5. Audit added assumptions, proof scope, imports, and axioms. Prepare a
   downstream port only with the correct dependency base and the verifier.

Cubes evolve two complex triplets. The density observable is the first
variation of the onsite Ψ population along exact native histories. The
prepared matter carrier supplies the reference phase. The theorem reads
the modulation through its centered temporal multiplier on the same
periodic preparation and rescales the native update time by `t`. Spatial
pitch is the phase increment of the periodic mode. These dimensionless
measurements specify the limiting ruler and clock.
A fixed externally calibrated physical-scale claim requires a separate
proof.

The continuum comparator is Yvan Castin's
[Bogoliubov spectrum in a uniform Bose gas, Section 6.2.1, Eq. (261)](https://arxiv.org/pdf/cond-mat/0105058v1#page=74). Its square gives the quadratic-plus-quartic comparison form for the separately derived lattice squared-frequency limit.

## How the dispersion emerges

For the background with `|χ| = 12`, the long-wave determinant gives two
isolated positive roots. `two_matter_sound_speeds` proves that both roots
are limits of density-visible modes of the same centered update and that
their phase-speed intervals are disjoint.

The limiting Bogoliubov curve uses a different family of preparations.
Write `b = |χ|²`. The bare well slope equals one at the unique admissible
radial degeneracy `b* = 361 − (19⁸/15)^(1/4)`. The statement
`critical_density_unique` assumes `Background b`; `critical_background`
separately proves the explicit critical density admissible. The owner also
verifies the combined `critical_density_exists_unique` theorem. For each fixed resolved
axis wave number `ξ > 0`, set `t = (pitch/ξ)²` and prepare `b = b* − t`.
With native spatial symbol `k = t K` and centered temporal parameter
`d = −t² K S`, divide the exact determinant by `k² t`. Its limit is affine
in `S` and `K`, with `K → 6 ξ²`. The limit selects
`S = soundCoefficient + quantumCoefficient K`. The actual one-step phase
is on the positive principal branch. On the slow reference clock its
squared frequency tends to `6 soundCoefficient ξ² + 36 quantumCoefficient ξ⁴`.
Both coefficients are explicit and strictly positive in Lean. No measured
coupling is used.

## Red-team checks

- `LiveSound.native` certifies exact two-field evolution for every launch
  strength along the chosen history. `LiveSound.density` is the first
  variation of the actual onsite Ψ density on that same history, and
  `LiveSound.regulator` verifies a nonzero χ amplitude variation at launch.
- The compact-root selector chooses a witness from the zeros of the native
  determinant. The bracketing and persistence argument supplies actual
  roots on every sufficiently refined box. It does not drive the evolution.
- The finite-spacing phase is read from the actual centered multiplier.
  The quadratic-plus-quartic statement is a limit for each fixed resolved
  `ξ > 0` under the specified joint scaling. It does not assert the same
  curve at fixed occupation, a uniform limit over directions, or equality
  at finite spacing.
- These are prepared exact rotating histories and their first variations.
  The result leaves dynamical selection of the background, finite-amplitude
  stability, absolute physical calibration, and quantum many-body
  identification open.
