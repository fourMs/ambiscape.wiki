Why the toolbox works the way it does, and the reasoning behind choices that would otherwise look arbitrary. The page ends with the directions that remain open.

## Streaming, not loading

The unit of interest is the *session*, and a night is 20+ GB of 4-channel PCM. Everything is therefore computed in 60-second blocks with constant memory, and cached per take as `.npz`, so analysis iterations after the first pass are near-instant. This is the complementary regime to ambiviz, which deliberately loads whole (short) files to render dense spatial visuals.

## Pseudo-intensity vector for DOA

Two estimator families exist for FOA direction: virtual-speaker decodes with per-frame argmax (ambiviz's directogram; good at resolving discrete reflections) and the pseudo-intensity vector `Re{W*·[X,Y,Z]}` (the DirAC tradition). ambiscape uses intensity because it additionally yields elevation and diffuseness ψ from the same computation, and because an energy-weighted vector integrates gracefully over the long time frames streaming analysis works with. ψ = 1 − 2‖⟨Re W*·v⟩‖/⟨|W|²+‖v‖²⟩ is normalised so a plane wave gives 0 and an ideal diffuse field 1 under SN3D.

Empirically, ψ is one of the most discriminative descriptors in the corpus work: transit halls and open fields sit at 0.84–0.90, lived domestic interiors at 0.6–0.8, and rooms dominated by one running machine collapse to ≈ 0.2. Reading ψ together with azimuthal concentration R distinguishes *anisotropic envelopment* (high ψ, high R) from *point-source rooms* (low ψ, high R)—two situations a mono recording cannot tell apart.

## The event criterion

Events = 125 ms fast level ≥ 8 dB above a running background (10th percentile in a sliding 60 s window) for ≥ 0.25 s. The criterion is chosen once and frozen across all corpus reports, so event rates stay comparable between studies. Changing it would change every historical number. A study that needs a different criterion should add a second one rather than edit this one.

## Channel-convention auto-detection

Recorders write B-format in either AmbiX (W,Y,Z,X) or FuMa (W,X,Y,Z). The difference is catastrophic for spatial analysis while being *invisible* in casual listening. A FuMa map applied to AmbiX data feeds the near-empty Z channel into the horizontal decode, which collapses every azimuth onto a 0°/180° axis. Exactly this signature has turned up in a real deposited dataset—hundreds of different rooms lined up on an identical axis, physically implausible and diagnosable from derived data alone. This is why `io.channel_order` reads the recorder's `zTRK` tags per file rather than taking the convention on trust, and why the docs describe what the artefact looks like.

## Human-in-the-loop taxonomy

Detection is mechanical; classification into Schaeffer's typo-morphology or Schafer's functional categories is a listening judgement. The `draft → listen/edit → taxonomy` workflow enforces that split: the machine proposes regimes, events, and hints (including AudioSet tags, explicitly framed as suggestions), and a human confirms or corrects. Final annotations are never auto-generated.

One consequence: because `draft` writes `TODO` for facture and mass rather than guessing them, a half-annotated object is the normal state of a file between drafting and listening, not a broken one. `schaeffer_map` leaves such objects off the grid and counts them in the title. Leaving them off is the honest treatment rather than a convenience: placing them anywhere would mean inventing the very coordinates the annotator has deliberately withheld, and the count in the title keeps a partly-annotated map from being mistaken for a complete one.

## Ethics-driven deposit format

The 1 Hz level/centroid/band-fraction TSV (the StillStanding365 deposit schema) is below speech timescales and hence publishable where raw audio from private spaces is not: one number per second cannot carry a word, let alone a sentence. Adopting it as an export target means every corpus using ambiscape has an open-data layer by default—a good outcome to get out of a privacy constraint. The `speechgate` command (silero-vad) mechanises the check for the excerpts that *are* published as audio.

## ISO positioning

Descriptors follow ISO 1996 conventions (Leq, LAeq, percentile levels); psychoacoustic indicators follow ISO 12913-3; Method-A questionnaire responses (ISO 12913-2) project onto the 12913-3 circumplex via `ambiscape survey`; calibration is a single documented offset. Consumer recorders are not Class-1 chains, so the honest claim is *"ISO 12913-informed"*. The standards serve as a shared vocabulary rather than as a conformance badge.

## Open directions

- **An environmental-rhythm metric.** A defensible single figure (or small vector) built from envelope power spectra at minute-to-hour scales, duty cycles, and state-alternation periods. The ingredients exist (the `modulation` profile, mechanical envelope periodicity, the source decomposition); a way of combining them into one honest figure does not yet. As much a research question as a feature.
- **A multi-band auto-state scan.** `analyze`'s automatic state resolution watches one band (250–1000 Hz by default), which catches pumps and dishwashers but can miss a fridge whose energy sits at 2–8 kHz. Scanning a small bank of bands for two-state structure, and emitting one named state per band that passes the gate, would remove that blind spot.
- **Duty-cycle descriptors in the summary.** `states.duty_cycle` already computes period, on-time, duty, and period jitter for a cyclic machine, but nothing surfaces them in `summary.json` or the session README when a cyclic state is detected. Cheap and highly interpretable.
- **Guarding ecoacoustic indices against machine hiss.** Fridge or dishwasher hiss in the 2–8 kHz band can score as "biophony band activity" while narrowband bird peaks sit at zero. When the mechanical index is high or a machine state is active, the NDSI/ADI/bird-band figures should be flagged or masked in the README—the numbers are honest, the reading is not.
- **An AEM export adapter**—ambiviz-compatible AEM `.npz` for a selected excerpt, so the hand-off needs no glue code.
- **CLAP zero-shot search**—free-text queries ("compressor hum", "door slam") across a corpus's cached features and excerpts.
