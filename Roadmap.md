This roadmap sits outside the README so that it can evolve without commits.
Roughly ordered.

## Near term

- [x] Spelling: `anthropophony` became `anthrophony` (v0.22.0), matching
  Pijanowski and most of the soundscape-ecology literature. The module, the
  CLI subcommand, the `anthrophony_index` key, the `source` annotation value
  and the docs page all moved. The old module name and CLI subcommand still
  resolve, and annotation files carrying the old `source` value still load,
  since that field is not validated against a list. Only code reading
  `anthrophony_index` out of a stored summary needs changing.
- [x] Schaeffer and Schafer separated in the documentation (v0.22.0). The two
  traditions had been run together, and the Krause and Pijanowski source
  taxonomy had been misattributed to Schafer.
- [x] State-resolved descriptors (v0.8.0). `ambiscape resolve` /
  `resolve.machine_states` / `diel_states` slice a multi-state session by
  machine band or wall clock and run the full summary on each state
  (`states.json`), so a drone night and a quiet morning stop averaging into
  one number.
- [x] Standard ratings & global indices (v0.5.0). NR/NC/RC room
  criteria, intermittency ratio + emergence, the ecoacoustic battery
  (ACI, ADI/AEI, NDSI, BI, entropy H), EDT/C50/C80/D50, and spatial
  descriptors (directional entropy, horizon fractions, fg/bg direction
  overlap) appended to every analyse summary.
- [x] Catalogue aggregation (v0.7.0). `ambiscape catalog` collects all
  `summary.json` files in a corpus into one CSV + transposed Markdown
  table, with `rank`/`outliers` helpers for cross-session statistics.
- [x] Tests + CI. 26 pytest tests over a synthetic AmbiX fixture
  (BWF writer, plane waves, diffuse noise, phase-locked synthetic
  swinging bells); GitHub Actions on Python 3.10/3.12 (v0.2.0).

## Analysis modules

- [x] Prototype loop (v0.21). `ambiscape loop`: seamlessly loopable
  prototype segment, typicality-scored (median spectrum/level/event
  density of the take) with a seam term and an equal-power tail-into-head
  crossfade. `load_features` now carries per-row take identity so
  overlapping takes (Zoom + phone on one clock) are never mixed.
  Field validation: the 2026-07-28 Belgian train corpus (seam residuals
  0.2--1.1 dB across five loops, incl. a 4-ch AmbiX station loop).
- [x] Resynthesis page (v0.21). `ambiscape resynth`: a session's
  analysis distilled into a recipe driving four basic synthesis layers
  (octave-filtered noise bed, detuned oscillator pairs with measured AM,
  Poisson event bursts, cross-fed delay diffusion) rendered as one
  self-contained Web Audio HTML page, which serves as teaching material for
  analysis-by-synthesis.

- [x] Cyclic-machine detector. Landed in v0.3.0 as the `states`
  module (`band_level`, `state_segments`, `switch_points`, `duty_cycle`)
  plus `background.source_fingerprint` for the on-state spectrum. Field
  validation: the Haarlem-loft case study (air-pump night states, fridge
  ~24 min duty cycle).
- [x] Tonal-event finder. Landed as the `rhythm` module (strike
  detection from partial envelopes, point-process periodicity, phase
  clusters, repetition-vs-variation stats). Civic-schedule matching landed
  in v0.3.0 as `schedule.grid_scan` (targeted per-tick scans) alongside
  `schedule.match_periods`.
- [x] Wind/handling detector (v0.15.0)—landed as the `geophony`
  module's wind index (low-frequency energy weighted by ambisonic
  diffuseness: wind on the capsules is incoherent between channels),
  alongside a rain/water index (flat high-band hiss).
- [x] Source-domain detectors (v0.15.0). First-class `mechanical`
  (low-freq fraction, rumble, envelope periodicity), `anthrophony`
  (voice-band, 3–8 Hz syllabic modulation, activity) and `geophony`
  modules, each merged into the analyse summary like biophony, which makes
  the Krause and Pijanowski source taxonomy (geophony/biophony/anthrophony/
  technophony) measurable. That taxonomy belongs to soundscape ecology and is
  not Schafer's: his categories are functional (keynote, signal, soundmark) and
  are annotated separately.
- [x] Schaeffer typo-morphology from features (v0.15.0). `draft` now
  proposes mass (from spectral flatness) and facture (from continuity) with
  the evidence surfaced under `_schaeffer`, instead of leaving them "TODO".
- [ ] Environmental-rhythm metric. A defensible single figure (or
  small vector) built from envelope power spectra at minute-to-hour
  scales, duty cycles, and state-alternation periods. The ingredients are
  now in place (the `modulation` profile, mechanical envelope-periodicity,
  the source decomposition), but we have not yet found a way to combine them
  into one honest figure. Research question as much as feature.
- [ ] Multi-band auto-state scan. From the Ghent house study
  (2026-07): `analyze`'s automatic `resolve` pass caught the dishwasher
  (188–428 Hz pump comb, inside the default 250–1000 Hz band) but missed
  the fridge entirely, whose energy sits at 2–8 kHz (9.2 kHz line).
  Scan a small bank of bands (e.g. 63–250, 250–1000, 1000–4000,
  2000–8000 Hz) for two-state structure and emit one named state per band
  that passes the gate, instead of trusting one band.
- [ ] Duty-cycle descriptors in the summary. The Ghent fridge
  (8.2 min on / 35.9 min period / 23 % duty, ±4 min period wander across
  the night) was quantified by hand from the feature caches; `states.
  duty_cycle` already computes this, but nothing surfaces period / on-time /
  duty / period-jitter in `summary.json` or the README when a cyclic state
  is detected. Cheap and highly interpretable.
- [ ] Guard ecoacoustic indices against machine hiss. The Ghent
  kitchen scored 17 % "biophony band activity" (30 % during machine-on,
  97 % of machine-on minutes bird-active) that was fridge/dishwasher hiss
  in the 2–8 kHz band; narrowband bird peaks were 0.0/min. When the
  mechanical index is high or a machine state is active, flag or mask
  NDSI/ADI/bird-band figures in the README (the numbers are honest, the
  reading isn't).
- [x] Longitudinal / seasonal analysis (v0.10.0)—`longitudinal`
  module: trend + seasonal decomposition of dated session summaries across
  weeks/months/a year (the year-in-one-room path is many daily sessions →
  365 tiny rows → inherently out-of-core).
- [x] Per-file scene mode (v0.10.0)—`io.open_recording` and
  `ambiscape scenes <folder>` for contributed corpora organised as
  independent recordings rather than folder-sessions (validated on the
  41-scene Transcontinental set: all descriptors physically sensible).

## Inputs & multimodal

- [x] Mono / stereo / binaural inputs (v0.13–v0.14). Non-ambisonic
  recordings analysed too: a lateral left/right cue recovered from stereo,
  first-class binaural ear-signal handling (opt-in via `calibration.json`),
  and a FuMa/AmbiX channel-order fix in the ISO binaural path (FuMa takes
  were decoded as AmbiX, giving wrong ears and wrong
  loudness/sharpness/roughness).
- [x] Visual / multimodal features (v0.12, wired v0.14)—the `vision`
  module (per-frame brightness / colour / light-direction / motion) and an
  `ambiscape vision` command that timestamps the visual stream onto the
  audio clock and folds `vis_` keys into an existing `summary.json`.

## Interop

- [ ] AEM export adapter—write ambiviz-compatible AEM `.npz` for a
  selected excerpt so the hand-off needs no glue code.
- [x] BirdNET hook (v0.6.0)—species-level biophony on hi-fi windows
  (`ml.birdnet_session`, gated by diffuseness), optional `[ml]` companion
  to PANNs, plus a cache-based `biophony` module (narrowband activity,
  temporal entropy, band activity, spatial dispersion) for corpus-wide
  structural biophony without ML.
- [ ] CLAP zero-shot search—free-text queries ("compressor hum",
  "door slam") across a corpus's cached features/excerpts.

## Publishing

- [x] PyPI (trusted publishing)—currently v0.15.0
- [x] Documentation site (MkDocs → GitHub Pages)
- [ ] Zenodo DOI per release (GitHub–Zenodo integration)
- [ ] JOSS or similar software paper once tests + state-resolution land
