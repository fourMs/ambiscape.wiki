Why the toolbox works the way it does, and the reasoning behind choices that would otherwise look arbitrary. The page ends with the directions that remain open.

## Streaming, not loading

The unit of interest is the *session*, and a night is 20+ GB of 4-channel PCM. Everything is therefore computed in 60-second blocks with constant memory, and cached per take as `.npz`, so analysis iterations after the first pass are near-instant. This is the complementary regime to ambiviz, which deliberately loads whole (short) files to render dense spatial visuals.

## Pseudo-intensity vector for DOA

Two estimator families exist for FOA direction: virtual-speaker decodes with per-frame argmax (ambiviz's directogram; good at resolving discrete reflections) and the pseudo-intensity vector `Re{W*·[X,Y,Z]}` (the DirAC tradition). ambiscape uses intensity because it additionally yields elevation and diffuseness ψ from the same computation, and because an energy-weighted vector integrates gracefully over the long time frames streaming analysis works with. ψ = 1 − 2‖⟨Re W*·v⟩‖/⟨|W|²+‖v‖²⟩ is normalised so a plane wave gives 0 and an ideal diffuse field 1 under SN3D.

Empirically, ψ is one of the most discriminative descriptors in the corpus work: transit halls and open fields sit at 0.84–0.90, lived domestic interiors at 0.6–0.8, and rooms dominated by one running machine collapse to ≈ 0.2. ψ alone separates *anisotropic envelopment* (high ψ) from *point-source rooms* (low ψ) — two situations a mono recording cannot tell apart. Azimuthal concentration R does not help there, and it is worth being explicit about why: R is high in BOTH. What R adds is the third case, *isotropic envelopment*, which ψ cannot separate from the anisotropic one. Measured on synthetic first-order fields through this library's own pipeline: a single plane wave reads ψ = 0.00 and R = 1.00; a diffuse field with plane waves over one 60-degree arc reads ψ = 0.78 and R = 1.00; the same diffuse field with plane waves every 45 degrees all round reads ψ = 0.98 and R = 0.78. So ψ says how coherent the field is within a second and R says how consistent its direction is across seconds, which is why the pair separates three cases where either alone separates two.

## The event criterion

Events = 125 ms fast level ≥ 8 dB above a running background (10th percentile in a sliding 60 s window) for ≥ 0.25 s. The criterion is chosen once and frozen across all corpus reports, so event rates stay comparable between studies. Changing it would change every historical number. A study that needs a different criterion should add a second one rather than edit this one.

## Channel-convention auto-detection

Recorders write B-format in either AmbiX (W,Y,Z,X) or FuMa (W,X,Y,Z). The difference is catastrophic for spatial analysis while being *invisible* in casual listening. A FuMa map applied to AmbiX data feeds the near-empty Z channel into the horizontal decode, which collapses every azimuth onto a 0°/180° axis. Exactly this signature has turned up in a real deposited dataset—hundreds of different rooms lined up on an identical axis, physically implausible and diagnosable from derived data alone. This is why `io.channel_order` reads the recorder's `zTRK` tags per file rather than taking the convention on trust, and why the docs describe what the artefact looks like.

## Human-in-the-loop taxonomy

Detection is mechanical; classification into Schaeffer's typo-morphology or Schafer's functional categories is a listening judgement. The `draft → listen/edit → taxonomy` workflow enforces that split: the machine proposes regimes, events, and hints (including AudioSet tags, explicitly framed as suggestions), and a human confirms or corrects. Final annotations are never auto-generated.

One consequence: a half-annotated object is the normal state of a file between drafting and listening, not a broken one. `schaeffer_map` leaves an object that lacks either coordinate off the grid and counts it in the title. Leaving it off is the honest treatment rather than a convenience: placing it anywhere would mean inventing the very coordinate the annotator has withheld, and the count in the title keeps a partly-annotated map from being mistaken for a complete one.

## Keynotes and sound objects are different sizes of sound

The two taxonomies do not merely ask different questions. They ask them of different lengths of sound, and a figure that ignores this produces a category error while looking perfectly well formed.

Schafer's **keynote** is a level that persists: the ventilation bed, the refrigerator, the motorway a valley away. Minutes to hours of ground, heard as the condition of a place rather than as an event in it. Schaeffer's **objet sonore** is what attention holds whole in one act — in the *Traité* roughly half a second to five seconds. Below that there is a mark but no shape; above it, attention stops holding the whole and starts following a texture. Reduced listening is something done to one object at a time, which is why the horizon is where it is: it is the span of a single listening.

So the typo-morphology grid — mass against facture — is a grid for objects. Asking it of a keynote asks of an eight-hour ventilation bed the question Schaeffer asks of a closing door, and the answer will be well formed and empty. The `facture` axis makes this plainest: an eight-hour bed is `unlimited` by arithmetic, not by hearing, and every long regime piles into one column for a reason that has nothing to do with how it sounds.

ambiscape therefore builds the two figures from two different units. The Schafer timeline takes regimes and spans on the session clock. The Schaeffer map takes detected events — the 125 ms fast level rising 8 dB above its running background — filtered to the object window of 0.2–8 s and typed on both axes from each object's own spectral and temporal signature. Neither figure borrows the other's unit, and the map shows no regimes at all.

### A worked example

One day from node 2 of the SINS domestic corpus, a single living room recorded continuously:

| | count |
|---|---|
| steady-state level regimes (keynote candidates) | 62 |
| detected events | 15 863 |
| events longer than 8 s — not sound objects | 81 |
| sound objects placed on the plane | 15 782 |

Under the old arrangement the map showed the 62. It was a legible figure, and it was answering the wrong question: those 62 rows are the day's *grounds*, and their proper home is the timeline, where a bed's extent and its relation to the household's day can actually be read. What the map now shows is the day's 15 782 objects, and all sixteen cells of the grid are occupied. The facture axis is dominated by held sound — about 84% sustained against 12% impulse, 4% iteration and 1% excentric — which is a finding about a living room rather than an artefact of the unit, since impulses and iterations are now separately counted instead of being absent by construction. The mass axis spreads: 37% tonic, 32% tonic-complex, 22% noise, 9% complex. Colouring the same figure by the household's activity log then shows which regions of the plane an activity fills — in this room, dishwashing in the noise row and television across the sustained column at every mass — which is a statement about how a domestic day sounds, and one the regime map could not make.

Seven days of that room give about 115 000 objects. At that density the scatter is subsampled, stratified so no occupied cell disappears, and the count printed in each cell always comes from the full census.

### No ground truth, and saying so

The object typings are machine-drafted proposals and the caption says so. This is not modesty. Neither the public domestic corpora nor, as far as we know, any other open collection carries object-level annotation to score them against: SINS ships activity labels, which run for minutes and describe what the household was doing, not what any one sound *is*. An activity label is an order of magnitude coarser than an object, so it can say what was going on around a sound object but never confirm its mass or its facture.

Every threshold in the two rules is a named module constant and every object carries the numbers behind both readings, so a proposal can always be traced to what produced it and disagreed with specifically. That is what the toolbox can offer in place of a validation score: a legible proposal, and the material to overrule it by listening.

## A descriptor states the window it needs

Every descriptor has an observation window below which it is unstable or
undefined, and the toolbox now refuses to pretend otherwise. The acoustic
complexity index averages over 300-second chunks, so on a 30-second clip it
had no chunk to average and returned `0.0` — a confident-looking number no
measurement produced, and the number every clip corpus in the field
yields. It now returns nothing at all.

The windows live in one place, `ambiscape.timescales`, and everything reads
from there: the guard inside `analyze`, the `ambiscape timescales` command
and its figure, and the validity section of a deposit report. Writing the
numbers twice is how they drift.

Each window records whether it was **measured** or **asserted**. Some were
established on real material; others are honest judgement — machine
periodicity "needs hours" rests on its not having converged by six minutes,
which is weaker than a measurement. Ten of the windows are asserted, and
the figure hatches them so a reader can see which parts of the picture are
evidence. An asserted bound should not harden into a measured one by
repetition.

## Measure the crossing, not only the states

State segmentation finds the steady conditions a room passes through. For a
long time nothing described the boundary between them, and the boundary is
what anyone in the room notices: a refrigerator does not fade in, it
strikes and subsides into a hum that is then ignored for eleven minutes.

Two consequences followed. Event detection looks for level *rising* above a
background, which is a good definition of an arrival and no definition of a
departure — so every machine that stopped was invisible, even though
indoors the ending is often the louder event. And a fridge and a slow fade
can reach the same level while being nothing alike; only the crossing time
tells them apart.

So `detect_cessations` finds departures and `transition_profile` describes
each boundary's step, abruptness and settling. Attention is captured by
change rather than by level, and roughly half the changes in an occupied
room are departures.

## Keep the numbers behind the label

Typing a sound object as impulsive, sustained or iterative throws away the
measurements that produced the type. `object_profile` keeps them — attack,
decay, temporal centroid, crest, iteration rate and strength — because two
objects can share a facture and differ audibly, and any comparison needs
the numbers rather than the label.

The temporal centroid earns its place by putting impulsive and sustained on
a continuous axis instead of in categories: an impulse lands near 0.04 and
a held sound near 0.49.

These are also the descriptors that let the toolbox say anything at all
about a short clip. Before them, every windowed descriptor was invalid on a
six-second recording, which is exactly the length most corpus material
arrives in.

## Ethics-driven deposit format

The 1 Hz level/centroid/band-fraction TSV (the StillStanding365 deposit schema) is below speech timescales and hence publishable where raw audio from private spaces is not: one number per second cannot carry a word, let alone a sentence. Adopting it as an export target means every corpus using ambiscape has an open-data layer by default—a good outcome to get out of a privacy constraint. The `speechgate` command (silero-vad) mechanises the check for the excerpts that *are* published as audio.

## ISO positioning

Descriptors follow ISO 1996 conventions (Leq, LAeq, percentile levels); psychoacoustic indicators follow ISO 12913-3; Method-A questionnaire responses (ISO 12913-2) project onto the 12913-3 circumplex via `ambiscape survey`; calibration is a single documented offset. Consumer recorders are not Class-1 chains, so the honest claim is *"ISO 12913-informed"*. The standards serve as a shared vocabulary rather than as a conformance badge.

## Camera audio substitutes for a recorder on T60, and on nothing else

A practical result with wide reach, because in most of our deployments the
camera is the device with full coverage and the dedicated recorder is the
one with gaps.

A full year in which a GoPro MAX and a Zoom H3-VR recorded the same room and
the same clap — 408 paired events, aligned and verified before comparison, at
1 kHz, reading the camera's **4-channel PCM ambisonic** track:

| | camera − recorder | 95 % limits of agreement |
|---|---|---|
| **T60** | **+0.03 s** | −0.39 to +0.40 s |
| EDT | **+0.31 s** | |
| C50 | **−4.0 dB** | |

Reverberation time survives the substitution in the median almost exactly. The
early field does not: the camera reports a slower early decay and a room about
4 dB less clear than it is.

**But read the limits, not the median.** The camera is unbiased and
*imprecise*: 0.8 s of spread against a median room of half a second, so a
distribution of T60 from camera audio lands where the recorder's would while
any single measurement may be far out. Use it to populate a distribution, not
to certify a room.

*(Superseded twice: first the seven-day figures here, which came from windows
cut at an alignment rather than at the transient; then the numbers themselves,
recomputed under 0.33.0 after the decay estimator was found to integrate past
the noise knee.)*

**Read the right track, or you will overstate the difference.** A `.360`
carries both a processed stereo AAC mix and a 4-channel PCM ambisonic stream,
and ffmpeg hands you the stereo one by default. The first version of this
entry reported EDT +0.24 s and C50 −5.5 dB, measured on the stereo mix
without noticing the other stream existed — so about half the apparent
clarity deficit was the convenience track rather than the camera. The small
`.LRV` proxy carries only the stereo mix, which also kills the tempting
shortcut of running ambisonic analysis off the 162 MB proxy instead of the
3.8 GB original.

**What follows for our other studies.** Where coverage is the constraint, a
camera-derived T60 is sound and worth having. A camera-derived C50, D50, EDT
or STI is not, and should not be pooled with recorder-derived values in one
distribution. This was measured on one camera model whose processing is
undocumented and can change with firmware, so it is a licence to use T60
from *this* camera after checking, not a general result about cameras.

**Two method points, both learned the hard way.**

*Do not pair recordings by timestamp.* The two recorders here are
unsynchronised — that is what the claps are for — and the measured offsets
ran from −51 s to +14 s. Timestamp pairing compares different events on most
days and yields a comparison of two rooms rather than of two instruments.

*Do not verify a pair by waveform correlation.* The camera's coding and gain
processing change the waveform of the same clap: correlation peaks of
0.03–0.14 on every day tried, which reads as "these are different events"
and is wrong. The **level envelope** survives the processing and aligns
cleanly — peak 0.41 standing 34× above the median on a test day. Align on
the envelope, then verify the peak is sharp before comparing anything.

## A fix validated only against a synthetic is not validated

Written down because it nearly shipped. A node in the SINS network was
reported to be sweeping the loudest-room award on quiet nights, its
stationary self-noise reading as permanent activity. A third rule was added
to `xnode_loudest` to disqualify a node whose levels never depart from its
own median; a synthetic was built to reproduce the described failure; the
rule passed, the existing tests caught two design errors along the way, and
it was committed.

Run against the corpus that motivated it, it changed **nothing**: 135
awarded bins before and after, identically distributed. The premise was
wrong. The node does not win at night — it wins mornings and afternoons,
with a real 6.2 dB median clearance above its own floor, and its wins
correlate weakly (r = 0.37) with the annotated hours when that room is
actually in use. Whether those awards are wrong at all is an open question.

The rule was withdrawn before release. Two habits follow:

- **A synthetic built from a description tests the description, not the
  world.** It will pass whenever the description is self-consistent,
  including when it is false.
- **Run the fix against the data that motivated it, and compare the output
  before and after.** "The tests pass" and "the behaviour changed" are
  different claims, and only the second one is evidence that a fix does
  anything.

The corollary for a toolbox: a rule whose stated justification turns out to
be wrong should be removed even if it is harmless, because its docstring is
now a false claim about the world, and someone will believe it.

## An indicator that normalises a node against itself is blind in one direction

Four times in one corpus, the same failure: a property of the recorder
read as a property of the room.

1. **L90** — the top octaves of a quiet room are the recorder's own hiss, so
   an A-weighted L90 measures the microphone. Caught by `floor_suspicion`.
2. **The speech gate** — silero applies a fixed threshold to whatever level
   arrives, so seven uncalibrated nodes returned a factor of 2.4 difference
   on the same conversations, and it read as two acoustic zones in one room.
   Fixed in 0.29.0 by normalising the detector's input.
3. **The loudest-room strip** — a node whose self-noise sits above its own
   estimated floor reads as permanently in activity, and takes the award
   whenever the real rooms fall quiet.
4. **A quiet bedroom** — stationary self-noise for most of a week looks
   exactly like a dead channel, and was diagnosed as one. It was a working
   microphone in a room that is empty or asleep.

The pattern is not that self-normalisation is wrong; it is the only thing
available when instruments are uncalibrated. The pattern is that it cannot
distinguish *quiet room*, *insensitive microphone*, *broken microphone* and
*empty room* — four different things that all present as "little above this
node's own floor".

What breaks the tie is a second measure of a different kind. `floor_suspicion`
uses time (a real floor breathes, self-noise does not). `floor_occupancy`
uses proportion (how much of the session sits at that floor). Neither is a
calibration, and neither pretends to be; together they say which of the four
you are looking at. When adding an indicator that normalises per recorder,
add the companion that says what the normalisation is hiding.

**Where `floor_suspicion`'s threshold comes from, and what it therefore cannot
be used for.** The 1.5 dB default was chosen from the SINS corpus. That makes
it a reasonable default and an invalid witness about SINS: flagging that corpus
with a threshold derived from it is a check that cannot fail. Anyone concluding
something about SINS needs evidence that does not pass through this function.

The justification was also originally written from one living room and
generalised too far. Re-measured across all 84 node-sessions on 2026-08-13, the
median spread per octave band is 5.17, 4.54, 2.76, 2.96, 1.85, 1.54, 0.51,
0.34, 0.29 dB from 32 Hz to 8 kHz. The claim that "every band below 1 kHz
varies by 2.4--5.3 dB" holds for that room and not for the corpus, where 500 Hz
and 1 kHz sit at 1.85 and 1.54. What the corpus does support is the separation
above `hf_min_hz`, where the flaggable bands sit at 0.29--0.51 dB against the
1.5 dB threshold. The check is correspondingly conservative at 2 kHz, whose
95th percentile of 1.67 dB escapes flagging in a minority of sessions.

## A noise floor must be measured, never manufactured

`ir_metrics` prepends half a second of digital silence when an IR's peak
sits near the start of the buffer, because the decay estimator needs samples
before the peak to find a floor in. Until 0.28.1 it then measured the floor
*on that padding*, which is exactly zero — so a trimmed archive IR with a
real 45 dB noise floor reported **173 dB** of dynamic range.

The damage was not the wrong number but what it unlocked. Dynamic range is
the guard that decides whether T20 and T30 may be fitted at all; at 173 dB
every guard passes, so the fixed-range extrapolations ran happily over
noise. A safeguard fed a fabricated input is worse than no safeguard,
because it reports confidence.

`decay_metrics` now takes `pre_roll`, and where the pre-roll is
manufactured it reads the floor from the quietest part of the decay itself.
That is a measurement of something that exists. Trimmed IRs measured before
0.28.1 should be regenerated; IRs with genuine pre-roll were never affected.

The general rule this leaves: when a function pads, resamples or otherwise
invents input so an estimator can run, nothing downstream may treat the
invented part as data. Say so in the signature, as `pre_roll` does.

## IACC: the modulus is the standard, the sign is the diagnostic

ISO 3382-1 defines IACC as the maximum of the *modulus* of the interaural cross-correlation over ±1 ms, so `iacc_early` taking the absolute value is conformance, not deviation.

Two consequences shaped `iacc_e3` (0.28.0):

- **Bands, not broadband.** The concert-hall literature reports IACC_E3, the mean of the 500, 1000 and 2000 Hz octave bands. A broadband figure is a different quantity that low-frequency content moves around, so any comparison against published hall values has to use `iacc_e3`. `iacc_early` stays for continuity, but it is the wrong number to put next to a hall.
- **The sign is kept anyway.** The modulus discards exactly one thing: ears receiving anti-phase sound score near 1, indistinguishable from ears hearing the same signal. `iacc_signed` records the signed correlation at the reported lag so that case is recoverable. It is a diagnostic, not an ISO quantity, and the CLI only mentions it above a 0.5 floor — the sign of a near-zero peak is noise, and decorrelated ears would otherwise be flagged anti-phase on every band.

## A bearing is fixed to something, and the audio cannot say to what

Added 2026-08-13, from a year of daily recordings made on a recorder that travelled with its owner.

An ambisonic decode gives a direction of arrival in the recorder's own frame. That is the only frame the audio knows about. Where the recorder sits on a shelf, its frame and the room's frame are the same thing and the direction describes the room. Where the recorder is worn, carried, or bolted into a vehicle, the two frames come apart, and every directional descriptor in the toolbox quietly changes what it is about.

The case that made this concrete: a body-worn first-order recorder used once a day for a year, across seven kinds of place — corridors, living rooms, an auditorium, a train. Its loudest bearing had a circular concentration of 0.813 in the recorder's own frame against 0.268 in compass coordinates, chance for that many days being 0.058. The seven kinds of place had mean bearings only 18 degrees apart. A corridor, a lecture hall and a moving train do not share an acoustic geometry, so a measurement that returns one bearing in all of them is measuring the rig.

Three things make this usable rather than anecdotal.

- **The positive control.** The wearer's own sway axis, put through the same test, gave 0.490 against 0.194. Without a control, a test that answers "the rig" cannot be told apart from a method that answers "the rig" whatever it is fed, and that difference is the whole result.
- **The decode does not rescue it.** These recordings had also been decoded with the wrong channel convention. Re-decoding correctly softened the numbers to 0.393 against 0.144 and widened the group spread to 45 degrees, in a physically sensible order. So a wrong decode makes this worse and is not the cause of it. Ask the frame question before interpreting any bearing; no decode answers it.
- **The chance floor is worth quoting.** The resultant of n uniformly random angles is about `1/sqrt(n)`. Any R below that means nothing, and R values from short records look impressive until they are put beside it.

`spatial.frame_reference_test` (0.42.0) is this test: bearings, headings, an optional control, and back come the two concentrations, their ratio, the chance floor, and a label. `azimuth_organization` and `directional_entropy` now name the limit in their own docstrings, because "how many directions does this place sound from" is the claim that fails first.

## A reflection is not a rotation, and a rotation search cannot see one

Added 2026-08-13.

Invert an ambisonic microphone and it writes Y inverted; the horizontal bearing `atan2(Y, X)` becomes `atan2(-Y, X)`, which is the mirror image of the plane, not a rotation of it. Two consequences, and the second is the dangerous one.

- **Rotation-invariant statistics are not reflection-invariant, and the standard advice hides that.** The Jammalamadaka–SenGupta circular correlation is invariant under rotations of either variable, which is why `entrain.directional_correlation` can compare a microphone frame with a sensor frame without aligning them. Mirroring one series flips the coefficient's sign and leaves its magnitude untouched, exactly and to machine precision. The usual advice to judge coupling by |rho| therefore puts the blind spot precisely where a handedness error lands.
- **A search over rotations reports nothing rather than reporting a problem.** Where a method aligns two angular quantities by trying offsets, a reflection is not in the set being searched. The search returns a poor best fit, indistinguishable from no relationship at all, and three hypotheses about the apparatus can be tested before anyone asks whether the geometry has a handedness.

This generalises past ambisonics: whenever a method searches rotations or lags to align two angular quantities, ask whether the geometry could have introduced a handedness change, and settle it from the rig — how the microphone was mounted, what the recorder already compensated for — rather than from the statistic.

In the case above the mirror turned out not to apply: the recorder had been set to its upside-down mode, so what it wrote to disk was already orientation-corrected, and flipping it again would have inverted a field that was upright. Tested over 90 days, the mirrored profile was worse on every measure (median r −0.058 against −0.023). A strong hypothesis, a cheap test, a clean refutation. The test cost an afternoon, and believing either answer without it would have cost the result.

## The maximum over an alignment search is positive by construction

Added 2026-08-13.

A correlation reported as "the best over all shifts" is not a correlation. It is the largest of however many draws the search took, so it grows with the number of alignments tried and with how smooth the two series are, and it comes out positive whether or not anything is there.

Measured: the best of 72 circular shifts, comparing one day's sound-direction profile against the same day's movement profile, had a median of 0.494 across a year. Run on deliberately mismatched pairs — one day's sound against another day's movement — the same statistic scored higher, 0.599. It was measuring how smooth the curves were. Three separate hypotheses about the apparatus were tested before the statistic itself was questioned, and all three were wrong.

Two rules:

- **A best-over-alignments figure means nothing until the same search has been run on pairs known not to belong together.** What is quotable is the difference between the two, never the maximum on its own.
- **Prefer the statistic that needs no such caveat.** The unshifted correlation on the same data had a median of +0.003 and was positive on 50 per cent of 353 days: no effect, stated plainly, with nothing to correct for.

In ambiscape the circular shifts in `entrain._shift_p` are a null distribution and never an answer, and the docstring now says so, because the distance between the two uses is a single line of code.

## Open directions

- **An environmental-rhythm metric.** A defensible single figure (or small vector) built from envelope power spectra at minute-to-hour scales, duty cycles, and state-alternation periods. The ingredients exist (the `modulation` profile, mechanical envelope periodicity, the source decomposition); a way of combining them into one honest figure does not yet. As much a research question as a feature.
- **A multi-band auto-state scan.** `analyze`'s automatic state resolution watches one band (250–1000 Hz by default), which catches pumps and dishwashers but can miss a fridge whose energy sits at 2–8 kHz. Scanning a small bank of bands for two-state structure, and emitting one named state per band that passes the gate, would remove that blind spot.
- **Duty-cycle descriptors in the summary.** `states.duty_cycle` already computes period, on-time, duty, and period jitter for a cyclic machine, but nothing surfaces them in `summary.json` or the session README when a cyclic state is detected. Cheap and highly interpretable.
- **Guarding ecoacoustic indices against machine hiss.** Fridge or dishwasher hiss in the 2–8 kHz band can score as "biophony band activity" while narrowband bird peaks sit at zero. When the mechanical index is high or a machine state is active, the NDSI/ADI/bird-band figures should be flagged or masked in the README—the numbers are honest, the reading is not.
- **An AEM export adapter**—ambiviz-compatible AEM `.npz` for a selected excerpt, so the hand-off needs no glue code.
- **CLAP zero-shot search**—free-text queries ("compressor hum", "door slam") across a corpus's cached features and excerpts.
