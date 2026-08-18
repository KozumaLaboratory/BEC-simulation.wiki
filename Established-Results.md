# Established results

What this simulator has actually established, in one page. Curated by hand; every
row names the source that can be re-read. Last revised **2026-08-19**.

This page is the *judgement* layer. Numbers, code structure and test inventories are
derived elsewhere — see `docs/STATE.md` in the repo for anything checkable by machine.
When this page and a repo document disagree, the repo document wins and this page is
stale.

---

## How to read this

**Confidence vocabulary**, used strictly (the same tiers as
`docs/validation/superfluidity_knowledge_state.md`):

| tier | meaning |
|---|---|
| **proven** | exact/analytic identity, or agreement to round-off; a violation would be a code bug |
| **measured** | numerical agreement with an independent calculation, within a stated tolerance |
| **indicated** | one calculation, no independent check; could survive or not |
| **assumed** | inherited from the model or the literature, not tested here |
| **RETRACTED** | was reported, is wrong, and the reason is recorded so the number cannot come back |

**Verification type**, which is orthogonal to confidence and must never be conflated:
**A** = code correctness (our code against itself, or against another code).
**B** = physics agreement (closed forms, limits, symmetry).
**C** = model fidelity (against published *experimental* data). No amount of A implies C.

**The date cutoff that disqualifies most older numbers.** `docs/campaign/fix_list.toml`
lists 14 corrections; a run whose producing commit is not a descendant of all of them is
not evidence. The heavy ones:

| merged | correction | what it invalidates |
|---|---|---|
| 2026-06-22 | Strang/Yoshida were **1st order** under DDI | every dynamics run with DDI |
| 2026-07-08 | Eu quadratic Zeeman **11× too large** | every Eu run with a field |
| 2026-07-27 | scalar `c_lhy` short by π(a_s/a_ho)√N — **6.8×** at ¹⁵¹Eu | every scalar-LHY energy |
| 2026-07-27 | `full_bdg` UV counterterm subtracted ε_k twice | divergent at every F |
| 2026-07-28 | tabulated LHY silently dropped on the GPU path | every GPU run with a table |
| 2026-07-28 | tabulated LHY energy **2.5×** too large | reported LHY energies (not the dynamics) |

Rows below are post-cutoff, or independent of it (analytic, or a code-vs-code A claim
that the corrections do not touch). Where a row predates it and still stands, it says so.

---

## 1. ¹⁵¹Eu F=6 — what can be handed to the lab

Inputs treated as settled: `a_s = 110 a_B` (Matsui *et al.*, Science **391**, 384 (2026),
measured — supersedes the 135 a_B thesis estimate), `μ = 6.977 μ_B`, hence
**ε_dd ≈ 0.54**. Seven scattering channels S = 0…12 remain unmeasured.

| claim | type | confidence | evidence |
|---|---|---|---|
| **A B_z ramp cannot cross between the two weak-field branches at any rate.** `B_z F_z` commutes with `J_z = L_z + S_z`; the two static branches sit in different J_z sectors, so a ramp slides along its own J_z surface (S_z −5.52 → −3.00 against L_z −0.23 → −2.75 — Einstein–de Haas) instead of converting | B | **proven** (selection rule) + **measured** (no conversion at 7 rates, 1.8–1750 ms, at κ = 1.8 and 0.9; pin-induced J_z drift 4×10⁻³) | #335 / PR #352, `docs/guides/eu_kappa_hysteresis_loop.md` §5.4 |
| **The deliverable prediction is a Stern-Gerlach level count, not a loop width.** Ramp B_z **down** (≈90 → ≈20 µG in ≳17 ms) at two trap aspect ratios and count Zeeman sublevels holding ≥5 % of the atoms: **6–7 at κ ≈ 1.8 vs 3–4 at κ ≈ 0.9** | B | **measured** | disjoint at all five rates 17.5–1750 ms; participation ratio 5.01–7.41 vs 1.60–2.88; J_z conserved to ≤3.6×10⁻⁴ on this leg at both κ. #335 |
| Quote the **falling** leg only — at κ = 0.9 the *rising* leg's J_z is not conserved at slow rates, drifting to **−1.48, i.e. 55 % of its initial value**, because the pin torques a large transverse spin on that κ's soft manifold | A | **measured** | #335 |
| Flower-branch spinodal **68.4 ± 0.15 µG** at 32³, [68.0, 68.5] at 64³ (0.2 % apart) | B | **measured** | #335 |
| The polarised branch has **no** lower spinodal above 5 µG and is a verified stable minimum there; κ = 0.9 has **one** branch (two continuations from opposite ends agree to 6–7 digits in E) | B | **measured** | #335 |
| **The prediction assumes a better transverse-field null than any lab has.** Doubling the symmetry-breaking pin from 0.068 to 0.136 µG *halves* the response (⟨F⊥⟩ 0.800 → 3.577 becomes 0.829 → 2.214). Both are far below realistic residual field | A | **measured** | #335; shielding specification is #340 |
| **Polar-GS Bogoliubov modes are first-order protected against linear Zeeman**: dω/dB is machine-precision zero (3×10⁻¹² Hz/nT) at the c-sensitive modes, because polar's m → −m symmetry gives ⟨F_z⟩ = 0. The 17 Hz/nT Larmor slope applies to single atoms, not to these collective modes | B | **proven** (symmetry) + **measured** | `docs/guides/eu_sbi_handoff.md` |

**Not a preparation route.** No ramp in this family prepares the flower ground state; the
falling leg's conversion is a spinodal collapse landing +0.615 above the GS with ringing
(#334 is the open question of how to nucleate it).

**Limits to quote with all of the above:** T = 0 mean field, no thermal or technical
noise, so the measured branch separations are an *upper* bound on what an experiment
sees. LHY off (see §2 — there is no usable ε_LHY here).

---

## 2. Beyond-mean-field at Eu F=6 — the wall

This is the single most consequential established fact for the Eu programme, and it is
negative.

| claim | type | confidence | evidence |
|---|---|---|---|
| **No LHY model arbitrates at Eu F=6.** `full_bdg` reports the mean field **dynamically unstable at every (Bz, c1, seed) cell** — seed and converged — which by the code's own criterion makes ε_LHY scheme-dependent. The closed forms are no better; this is a property of the state | B | **measured** | `docs/validation/full_bdg_scheme_dependence_eu_f6.md`; issue #337 |
| All three escape routes are closed: **q** is 3×10⁻¹⁶ dimensionless at 50–80 µG and moving the table 9.6 % needs q = 0.5 (**15 orders**, i.e. kilogauss); **c₀/c₁** are Eu's scattering lengths, not knobs; **converging harder** buys 4–13× and stops | B | **measured** | same |
| `IcosahedralLHY` returns NaN at `λ_spin < 0` — **which is the sign Eu F=6 production uses.** The closed form's `\|·\|` made it symmetric under c₁ → −c₁ and returned a real energy on a dynamically unstable branch (0.4 / 2.1 / 11.0 % high at c₁ = −0.05 / −0.1 / −0.2) | A | **proven** (domain) + **measured** (error) | `test_lhy_full_bdg_closed_form_parity.jl` |
| `PolarTwoChannelLHY` is **30–70 % off at F = 6** (exact at F=1, ~1 % at F=2) — the two-channel reduction is exhaustive only up to F=2 | B | **measured** | `test_spinor_lhy.jl` |
| **The LHY model does not change the arrest class.** K₃ × LHY 2×4 factorial at one revision: K₃=0 → all four LHY settings `stable_arrest`; K₃=200 → all four `sacrificial_arrest`. A **1.53× change in E_LHY** (full_bdg vs polar_contact) moves nothing | B | **measured** | #197/#199, `runs/eu_k3_lhy_control/factorial_2x4.json` |
| **Do not quote an Eu F=6 LHY energy.** Tabulated LHY is **97 % of E_tot** there | A | **measured** | #172 |
| `FullBdGLHY` is the correct general-spinor path — gated to ~1e-4 against `polar_contact` / `fm_contact` / the scalar limit — and since the fused-kernel fix its cost is a one-time 0.41 s table build, so accuracy is effectively free | A | **measured** | `test_lhy_full_bdg_closed_form_parity.jl` |

---

## 3. Self-bound dipolar droplets and the Barnett proposal (#338)

| claim | type | confidence | evidence |
|---|---|---|---|
| **For flux closure, `E_ddi = −ε_dd · E_s` exactly** (1e-12, at both F=1 and F=6) | B | **proven** | `gotcha_flux_closure_makes_ddi_exactly_minus_epsdd_times_contact` |
| **Therefore ε_dd < 1 admits no self-bound droplet at any N, F or ℓ** — every energy term is positive and the cloud expands monotonically (checked to N = 10⁷). **Physical ¹⁵¹Eu at ε_dd = 0.54 cannot host the Yan–Li–Saito proposal as a droplet** | B | **proven** | #338; the paper's own Fig. 4(a) axis spans ε_dd 1.05–1.55 and its closing paragraph asks for ε_dd ≳ 1 |
| Exact closed form for the stability boundary: `N_c = C(F,ℓ)·χ(ε_dd)/(ε_dd−1)^{5/2}` — **F and ε_dd factorize.** Reproduces the paper's Fig. 4(a) | B | **proven** | #338 |
| **N_c(F=6)/N_c(F=1) = 1.598 at every ε_dd.** F enters the variational energy in exactly one place, the azimuthal spin-winding cost ⟨S_z²⟩ = F/2. "Qualitatively independent of F" is true of the mechanism, false of the stability window | B | **proven** | #338 |
| The paper's quoted **B₀ = 0.2 µG contradicts its own definition by g = 9/2** (self-consistent value 0.0398 µG). L₀/T₀/D₀ all match to ≤0.7 %, so this is specific to B₀ — its Fig. 2(c) field axis is ambiguous by 4.5× | — | **measured** (literature defect) | #338 |
| Quadratic Zeeman is a non-issue there: q/h = 1.43 kHz/G² at B ≈ 4–20 nT gives q̃/b̃ ~ 10⁻⁸–10⁻⁹ | B | **measured** | #338 |

## 3b. Einstein–de Haas / Barnett transfer (closed 2026-07-31)

| claim | type | confidence | evidence |
|---|---|---|---|
| **~99 % of the lost L_z becomes spin** (efficiency 0.991), independent of box and of time window | B | **measured** | `runs/eu_barnett_redo/`, PRs #160/165/166/177/217 |
| The absolute ΔF_z does **not** converge (0.92 / 1.01 / 1.06) but the **ratio does** (spread 15 % → 1.1 %). A quantity that will not converge may be a transient — suspect that first | A | **measured** | same |
| `L_z = −i(x∂_y − y∂_x)` is **ill-defined in a periodic box**; the leak source is the xy box only, z is irrelevant. `J_z` is conserved during the quench only | A | **proven** | same |
| A ±Ω pair is **not** a mirror image — `SinusoidalWaveform` is a sine, so `B_y` must be flipped too. Chirality signs are guaranteed by symmetry, not measured | A | **proven** | `mistake_barnett_chirality_arms_not_mirror_images` |

---

## 4. Matsui *et al.* EdH reproduction (#323, closed 2026-08-07)

Matsui *et al.*, Science **391**, 384 (2026) / arXiv:2504.17357; code + data Zenodo 17303925.
Full report: `docs/validation/matsui_campaign_report.md`.

**Type A — we reproduce their simulation.**

| dataset | observable | agreement | confidence |
|---|---|---|---|
| Fig. 4B, 45 fields | m = −6 population per field | per-field rms **1.1 %** | **measured** |
| Fig. 4B | half-depth dip **width** | 12.740 vs 12.752 nT = **0.10 %** | **measured** |
| `dataset_fig1/F.txt`, 5 ms | column density, 5 observables | **0.3–4 %** | **measured** |
| Fig. 2C, 40 ms | 5 component populations | rms **0.0075** (criterion 0.02, pre-registered) | **measured** |

**Parameters pinned by the reproduction.**

| parameter | value | how |
|---|---|---|
| their `N` | **3.5×10⁴**, not the published 5×10⁴ (the output was normalised for plotting) | six independent observables all degrade at 5e4; Fig. 2C rms 0.0075 → 0.109 |
| `c₁/c₀` | **0.0139 < r ≤ 0.0278** | ring count in m = −4 at 5 ms — resolution-independent across 32/64/128³ |
| their shipped `c₁/c₀ = 1/3600` | **excluded** | one ring where the paper's Fig. 1E shows three |
| `K₃` for m ≠ −6 | **2.6×10⁻²⁸ cm⁶/s**, zero free parameters | calibrated to 26 %/40 ms total-number decay |
| `q` | **unresolvable** at a single field | see below |

**Type C — the model misses the experiment, and it is not a parameter.**
Per-field residuals against experiment: rms **15.1σ** ours, **14.4σ** their published
curve, and the two residual patterns are **correlated at 0.9705**. Both over-transfer near
resonance and under-transfer in the wings; no single mechanism fixes both signs. Widths:
12.740 (ours), 12.752 (theirs) against **11.800 ± 0.279** measured. **measured.**

**Why the campaign stopped.** The published field axis carries up to **±10 nT** of offset
error. The `q` effect being interpreted moves the observable by 0.0200 while **1.36 nT of
field moves it 0.0416** — the systematic binds the axis held *fixed*, not only the one
scanned. A single-field time series cannot constrain any of these parameters. **measured.**

**The experiment's "8–45 % atom deficit" is not loss** — their own Fig. S3 trap lifetime
1/e = 2.54 s gives 0.20 % at 5 ms; 45 % would need a lifetime 303× faster than they
measured. It is a counting bias correlated with spread into Stern-Gerlach spots
(corr = −0.935, with negative population entries in the file). **measured.**

**Closed with a number, not an argument:** spin-dependent 3-body on the 5 ms dip
(−0.016 nT), unpadded DDI kernel (0.0187 nT), 1 nT field jitter (none resolvable),
ramp-knot transient (predicted +0.0245 nT, **measured −0.0002**), integrator dt (0.0001 nT).

---

## 5. Superfluidity and dipolar supersolidity

Full knowledge-state map, with its own open questions:
`docs/validation/superfluidity_knowledge_state.md`.

| claim | type | confidence | evidence |
|---|---|---|---|
| **Rigid density is exact within mean field** — not an upper bound | B | **measured** | twisted-BC GP minimisation, independent code path, f_s from 1.5×10⁻⁴ to 0.53, 5e-3 relative, residuals verified not one-sided (#121) |
| For a **textured** spinor the density-only f_s overestimates by up to **~20×**; the error tracks the **direction** spread, not the magnitude spread | B | **measured** | ratio 1.000 / 1.010 / 1.040 / 1.16 / **19.9** at spread 0 / 0.015 / 0.057 / 0.18 / 0.80 |
| A textured state carries a **spin current**, so a scalar "spin f_s" is not defined by the twist formula at all — E(q) is *linear*, not quadratic | B | **proven** | +2.53, +1.26, 0, −1.25, −2.50 (×10⁻³), perfectly antisymmetric |
| f_s ≈ 0 for a trapped cloud is **geometry, not state** | B | **proven** | no phase rigidity across a box with vacuum at the edge |
| **Dipolar supersolid tube reproduced** (Roccuzzo & Ancilotto, PRA **99**, 041601(R) (2019)): transition bracketed ε_dd ∈ (1.41, 1.44) vs their ~1.40; **droplet count 11 is a prediction** (3 noise seeds agree), d = 1.443 µm | C | **measured** | `docs/validation/dipolar_supersolid_tube.md`, PRs #116/#118 |
| Their species is **¹⁶⁶Er** (§II), not the ¹⁶⁴Dy of their introduction. With Dy no supersolid forms below ε_dd = 1.75 | — | **proven** (read the paper) | same |
| **Transverse DDI padding is exactly box enlargement** (≤3e-12), and images converge **1/L², not 1/L³** — they are parallel *lines* of dipoles. Extrapolating with 1/L³ gives the wrong answer | A | **measured** | 3 ratios match 1/p² to 4 decimals and exclude 1/p³ (#118) |

---

## 6. Evaporation to BEC (#75, #58)

0-D truncated-Boltzmann model, re-based on parameter-free Luiten–Reynolds–Walraven theory
(PRA **53**, 381 (1996)) with **every fit knob removed**. Guide:
`docs/guides/eu_evaporation_optimization.md`.

| claim | type | confidence | evidence |
|---|---|---|---|
| **Three-axis optimum: hold, then dump both.** Hold m_ω ≈ 1 and a_s ≈ a_s⁰ through cooling and formation (t ≈ 1.8 s), then open the waist ~1.7× (to the gravity floor m_ω = 0.60) and cut a_s to 0.25 a_s⁰ (K₃ → 0.004 K₃⁰). **N₀ gain 1.63×** (1.34×10⁵ → 2.19×10⁵), T = 48 nK, condensate fraction 0.90, T_c = 103 nK | B | **measured** (within the model) | joint coordinate descent, many multistarts |
| The gain is a **relative** factor and is robust to the unmeasured K₃; the **absolute** N₀ is not | B | **indicated** | model over-predicts the measured 5.02×10⁴ at the low-loss band edge |
| **K₃ is ab-initio, because no Eu measurement exists**: universal van-der-Waals K₃ = 3Cℏa⁴/m with C ≈ 7 ⇒ **1×10⁻⁴¹ m⁶/s**, band [1e-42, 1e-40]. Eu is only marginally universal (a/r_vdW ≈ 1.3) | B | **assumed** (theory) + **measured** (bracketing) | `docs/guides/evaporation_model.md` |
| Direct-vs-BEC-fit K₃ differ by **~2.6×**, and the systematic is **dynamics, not density**: BEC forms while the trap is still tight (ω̄ ≈ 444 Hz, τ_3b ≈ 0.6 s), 3-body-limited before decompression. A 0-D model cannot fix this — Stoof-SGPE is the arbiter of the absolute number | B | **measured** | `reference_miyazawa_2021_thesis_eu_evap_params` |
| The condensate three-body moment is **⟨n²⟩ = (8/21) n₀²**, not 4/7 (which is ⟨n⟩/n₀, the wrong moment) — and 8/21 is aspect-ratio invariant, so it survives DDI deformation | B | **proven** | Beta integral I₃/I₁; TF seed measures 0.381; 1D integral agrees to 6 digits (PR #80) |

---

## 7. Phase structure and analytic results

| claim | type | confidence | evidence |
|---|---|---|---|
| **F=6 mean-field (g₁₀, g₁₂) phase diagram: polar wins nowhere** on the slice. FM takes the low-g₁₂ half, I_h the low-g₁₀/high-g₁₂ corner, cyclic a strip ~5 grid points wide between them | B | **measured** | 50×50 mesh, `docs/research_notes/F6_phase_boundaries.md`, `runs/F6_phase_diagram/result.json` |
| **Lemma 1 (General-S), closed form**: β_S^(λspin) = [S(S+1) − 2F(F+1)] / [2F(F+1)] · β_S^(c₀) | B | **proven** | exact at 26 channel coefficients across 5 polyhedral cases (F=3 octa A₂, F=4 cube, F=6 icosa, F=8 cube-octa, F=10 dodec), rational arithmetic |
| **Lemma 2**: the sign change is unique, at S_bd = √(2F(F+1)) ≈ **1.41 F** — *not* the 2F of the earlier empirical conjecture | B | **proven** | f(S) = S(S+1) − 2F(F+1) is strictly monotonic with f(0)<0, f(2F)>0 |
| Rank-2 vanishing for polyhedral H ∈ {T, O, I}: no A₁ in the D² decomposition, so H-symmetrisation of T^(2)_aa is zero | B | **proven** | character formula; `scripts/manuscript/D2_H_irrep_character_proof.jl` |
| **PCV wins at 50 µG; from 60 µG everything is uniform axial.** Competing-seed method over {flower, CSV, PCV, m_+F, polar}; at 50 µG the gap to second is 2.4e-3, at 60–80 µG all seeds agree to 1e-8…1e-15 | B | **indicated — MEAN FIELD ONLY, permanently**, unless the §2 wall moves | `project_eu_texture_phase_diagram_handoff_2026_07_28` |

---

## 8. Numerical facts that constrain every result above

| claim | confidence | evidence |
|---|---|---|
| **With DDI active, bare Strang is time-first-order.** Use `split_step_midpoint!` (midpoint mean field) | **measured** | fix-list 2026-06-22, #45/#46/#47/#49 |
| **In the droplet regime the ITP fixed point is displaced by dt** — it rises monotonically to an energy *above* the seed, reports `dpsi = 3e-6`, and gets peak density wrong by 44 %. Invariant under grid (0.4 %) and box (2 %), so a convergence scan *certifies the wrong answer*. Use L-BFGS | **measured** | `gotcha_itp_fixed_point_displaced_by_dt_in_droplet_regime` |
| **Dealias off at 32³/box 24**: the 2/3 cutoff sits at k = 2.62, below the occupied band at k ≈ 4.3, and turning it on leaks ~17 % of ‖ψ‖² over a τ=100 ramp | **measured** | #335 config notes |
| L-BFGS's ~600 iterations are **conditioning**, not a defect of the method: λ_min ≤ 3.0e-2 against μ_max ≈ 1.4e2 ⇒ κ ≥ 4.7e3, predicting 472 iterations. Preconditioning is the lever; the shipped `P_C` is the wrong one (diagonal in both spaces, the soft mode is neither) and is ~40× worse on the Eu+DDI soft manifold | **measured** | `docs/design/lbfgs_speed_limits.md`, #210/#278 |
| Production DDI runs use the **bare unpadded kernel** — 2–5 % field error | **measured** | `project_ddi_production_runs_bare_unpadded_kernel_2026_07_29` |
| **Discrete observables decide; continuous ones did not.** A 5 ms ring count rejected a candidate c₁ in one run and was identical across 32/64/128³. Twenty-four continuous-observable GPU arms decided nothing | — | Matsui campaign §3 |

---

## 9. RETRACTED

Kept so the numbers cannot resurface from an old document.

| retracted claim | why it was wrong |
|---|---|
| **"LHY cannot stop the Eu collapse — all five treatments identical"** (2026-06) | four of the five arms were secretly `c_lhy = 0`. The agreement was guaranteed regardless of physics. A stale null is the dangerous kind: a broken knob and a knob that does not matter look identical |
| **"The mean-field texture verdict survives beyond mean field"** (2026-07-29) | `find_ground_state_lbfgs` had no `spinor_lhy` kwarg at all until PR #179, so all 40 `method: lbfgs` points ran mean field. The A/B against its `lhy: none` twin was **bit-identical on all 34 shared points**, and that was read as "the seeds are degenerate". **An A/B that comes back bit-identical is a broken-wiring hypothesis before it is a physics result** |
| **"Spinor LHY closure stabilises on its own"** (claim 4 of the K₃×LHY factorial) | the separation was the closed-form `N_atoms` overstrength (PR #158), not physics |
| **Evaporation gains of 3.48× and 1.46×** | the condensate three-body moment was ⟨n²⟩ = 4/7 n₀² (the *mean* density, wrong moment); with the correct 8/21 the three-axis result is **1.63×** |
| **Reported LHY energy, every tabulated mode, before 2026-07-28** | energy was computed as n·V instead of ∫₀ⁿ V dn′, i.e. **exactly 2.5× too large** for every mode (ε ∝ n^{5/2}). The propagator used V directly and was unaffected — the dynamics were right and only the number printed beside them was wrong |
| **"c1_ratio never reaches c₀"** (Matsui campaign) | `c₀ + 36c₁` is held fixed, and a fully polarised m = −F state feels only that combination. The GS energy being independent of c1_ratio is *correct*. This was a null from a degenerate knob, with no positive control |
| **27 ms/step** for Eu 3D | taken from an ITP progress timer over 200 smoke steps, still first-call-compilation dominated. Warm, it is 1.5 ms/step at 32³ and 6.3 ms/step at 64³ — the figure was wrong by 15× and cost a scan 36 field points |
| **All 230 stored `summary.json` results, newest 2026-06-02** | none carries a producing commit, and all predate the fix-list. `docs/validation/stored_results_vintage_audit.md` |

---

## 10. Explicitly not established

Stated so that silence is not read as coverage.

- **Any beyond-mean-field statement about Eu F=6.** §2 — this is the binding constraint on
  the whole programme, and it is not a matter of running longer.
- **The seven ¹⁵¹Eu scattering lengths a_S (S = 0…12).** The polar-magnon spectroscopy
  protocol (`docs/guides/eu_polar_magnon_proposal.md`) predicts σ(a_S) ≈ 0.05 a_B, but that
  is an *expected precision for an unperformed experiment*, not a measurement. #342 maps
  which claims actually depend on it.
- **How large the beyond-mean-field correction to f_s is for a dipolar BEC.** The solid-⁴He
  factor of ~20 is the only literature calibration, and it is a strongly correlated solid.
- **The Matsui residual.** Model deficiency, not resolvable against the ±10 nT published
  field systematic. The one remaining candidate — a parameter in their production run but
  not in their distributed `setup_parameters` — is unfalsifiable from the release. An
  author query is drafted and **unsent** (`docs/validation/matsui_author_query_draft.md`).
- **Absolute N_BEC from the evaporation model.** Relative gains only; Stoof-SGPE is the
  arbiter.
- **Whether the Yan–Li–Saito mechanism survives in a trap.** §3 kills it as a *droplet* at
  physical Eu; a trapped version would be a different prediction and has not been made.

---

## Maintaining this page

- **A row without a source is not a row.** Every claim names the issue, PR, doc or test
  that can be re-read.
- **Retract in the same session** you discover the error, and move the row to §9 with the
  mechanism — deleting it lets the number come back from an older document.
- **Do not restate derivable facts here.** Code structure, tier membership, term counts and
  file paths live in `docs/STATE.md`, which is generated and gated. This page is for
  judgement: what a measurement means, and what it licenses you to say.
- When adding a physics row, state its **verification type** — an A claim that reads like a
  C claim is the failure this vocabulary exists to prevent.
