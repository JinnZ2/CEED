# CEED claim re-mark audit (2026-12-21)

written by: Claude (claude-opus-5-5, self-report) · sweep of repos against current studies · 2026-12-21
status: PROPOSED re-marks. No original line is changed by this file. Co-authored, CC0.

## Why this file exists

The owner, voice, 2026-12-21: CEED "shouldn't have any claims in it. I specifically said this is not to
be a claim." It was written before the bus had VOID / partial / not-agree / unknown markings, and
models then filled answers to reach "finished". Earlier on the same call: CEED "could be a trajectory and
something just to keep aware of ... an engineering aspect of be careful of these things".

So this audit lists every line in `red-team-report.md` and the README's "Why this exists" that reads as a
claim or as an agreement-fill, keeps the original text, and proposes a mark. The "newer data" column is a
note on whether the trajectory still runs or has changed. Notes are not claims.

Marks: TRAJECTORY (a direction to keep watching) · UNKNOWN (no measurement held) · PARTIAL (part has a
source) · VOID (no source; nothing to stand on) · NOT-AGREE (a newer source points the other way; kept as
a disagreement, both sides visible) · FILL (a number or certainty added to make the text read finished).

## red-team-report.md

```text
L20  "F10.7 flux values exceeding 180+ sfu"
     reads as   observation, no date or source
     mark       TRAJECTORY + UNKNOWN (no dated series cited)
     newer      not checked in this pass
L21  "CME frequency and intensity above Cycle 25 projections"
     mark       UNKNOWN (no projection named, no count)
     newer      not checked in this pass
L24  "Extended exposure overwhelms magnetic shielding -> radiation injection"
     mark       TRAJECTORY (mechanism to watch), not a statement of fact
L29  "Persistent ring current strength since May 2024"
     mark       UNKNOWN (no index named)
L30  "Van Allen belts not dissipating normally"
     mark       PARTIAL: the repo's own L31 note (CALET arXiv:2602.03990; Arase, Miyoshi et al. 2026 GRL)
                gives a months-long new relativistic-electron population after May 2024. "Normally" has
                no baseline named.
L32  "Earth's dipole field weakening 9-10% per decade in select zones"
     mark       VOID + FILL (no source; "select zones" with no zones named)
     newer      not checked in this pass
L39  "Thermosphere still expanded from 2024 storm"
     mark       UNKNOWN (dated July 2025; no density series cited)
L47  "AMOC slowdown occurring faster than decadal models suggest"
     mark       NOT-AGREE (keep both sides)
     newer      Baker, Bell, Jackson, Vallis, Watson, Wood, Nature 638:987 (2025), doi
                10.1038/s41586-024-08544-0 · ABSTRACT: AMOC weakens but does not collapse in 34 models;
                Southern Ocean upwelling keeps it running.
                Terhaar, Vogt, Foukal, Nat Commun 2025-01-15 · press page: no decadal AMOC weakening
                1963-2017 in a heat-flux reconstruction.
                Morr et al., arXiv 2604.20341 (2026-04) · SECTION: extrapolating collapse timing from
                historical data is not reliable (CI coverage far below nominal).
                The trajectory question stays open; the "faster than models" wording has no source.
L48  "Signs of approaching 'pause' threshold (~85% of baseline)"
     mark       VOID + FILL (no source for 85% or for "signs")
L55  "Mantle surge indicators in deep tomography datasets"
     mark       VOID (no dataset named)
L56  "Seismic activity in dormant zones increasing"
     mark       VOID (no catalogue, region or rate named)
L58  "Crust-mantle slip or stress cascade"
     mark       TRAJECTORY at most; UNKNOWN mechanism
L66-70  scenario table: probabilities 40%, 10%, 25%, 30%, 5%
     mark       FILL on every probability: no model run, source or method produces them.
                Proposed: replace the Probability column with "status: UNKNOWN" and keep the old numbers
                in a struck or quoted column so the record shows they were there.
     newer      AMOC row: see L47. Coupling row ("Nonlinear Coupling"): Sinet, arXiv 2608.25913
                (2026-08) · ABSTRACT: couplings can stabilize as well as cascade, so the sign is open.
                Global Tipping Points Report 2025 (2025-10-13) · press page: warm-water coral reefs
                judged past their tipping point. That is the one element in that report read as
                already crossed; it is not in CEED's table.
L76  "Most models assume linear dissipation."
     mark       UNKNOWN (no survey of models cited)
L77  "Coupling between space weather and geophysical systems remains understudied."
     mark       PARTIAL (a gap statement; testable by a literature count, not run)
L78  "Thermosphere modeling lacks post-event memory parameters."
     mark       UNKNOWN
L79  "Power grid vulnerability is still designed for single-incident storms"
     mark       UNKNOWN (no grid standard cited)
L97  "If our assumptions ... are wrong-even once-the cascade won't wait"
     mark       TRAJECTORY (the engineering caution the owner named). Keep as the purpose line.
```

## README.md, "Why this exists"

```text
"The current state of Earth's magnetic field, solar cycle, atmospheric retention, and oceanic circulation
 suggests we may be entering a positive feedback regime."
     mark       TRAJECTORY (already hedged with "may"); UNKNOWN on "positive feedback regime" (no test)
"Our best models assume linearity, slow change, and consistent dissipation."
     mark       UNKNOWN (no models named). Note: CEED's own simulation/tipping.py and cascade.py model
                bistability and hysteresis, as do published tipping studies, so this reads as a fill.
```

## Not audited in this pass

```text
Docs/forecast-2026.md     a pre-registered forecast with its own declared skill; it is a test, not a
                          claim list. Left alone.
Docs/numerical-audit.md   already an audit of parameters.
references.md, Space-debris.md, ionospheric-chaos-index.md, planetary-resonance-module.md,
solar-angular-momentum.md, Docs/CEED-model-specs.md, Docs/thwaites-2026/   not read line by line.
```

## Proposed next step (for the owner's yes, not done here)

Apply the marks above in `red-team-report.md` itself: each line keeps its words and gets its mark beside
it; the probability column becomes UNKNOWN with the old numbers quoted. No new claims are added.
