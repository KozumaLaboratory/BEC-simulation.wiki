# BEC-simulation wiki

Arbitrary-F spinor Gross–Pitaevskii simulator. Production target: ¹⁵¹Eu at F = 6.

This wiki holds the **curated** layer — what the simulations mean. Anything checkable
by machine (code structure, tier membership, term counts, file paths) lives in the
repository and is generated there, not restated here.

## Pages

- **[Established results](Established-Results)** — every fact this simulator has
  established, with its confidence tier, its verification type (code correctness /
  physics agreement / experimental fidelity), and the source that can be re-read.
  Includes the retracted claims and an explicit list of what is *not* established.

## In the repository instead

| Looking for | Read |
|---|---|
| What the system IS, right now (derived, gated) | `docs/STATE.md` |
| Documentation map | `docs/index.md` |
| Design rules that survive across incidents | `CLAUDE.md` |
| Which corrections disqualify an old run | `docs/campaign/fix_list.toml` |
| Whether a stored `runs/` result can still be quoted | `docs/validation/stored_results_vintage_audit.md` |
