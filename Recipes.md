The recipes below run single tasks from the command line or in Python. Commands assume `pip install "ambiscape[iso,ml]"`. Definitions and full flag lists live on the [documentation site](https://fourms.github.io/ambiscape/).

## Analyse an overnight home session end-to-end

```bash
ambiscape probe   NIGHT/                 # sanity: takes, clock, durations
ambiscape analyze NIGHT/ --notes "living room, window closed, HVAC on"
# read NIGHT/README.md, look at analysis/overview.png:
#   - steady lanes = machines; find the on/off transitions
#   - anglegram ridge = where the dominant source sits
ambiscape draft   NIGHT/                 # regimes + events + tag hints
# listen to the hinted moments, edit -> annotations.json
ambiscape taxonomy NIGHT/                # Schaeffer map + Schafer timeline
ambiscape iso     NIGHT/                 # loudness/sharpness/roughness
```

![Session overview: level timeline, spectrogram, anglegram, and diffuseness lane on one clock (documentation demo scene).](https://raw.githubusercontent.com/fourMs/ambiscape/main/docs/img/overview.png)

The taxonomy step renders the two annotation layers side by side:

![Schaeffer map of annotated sound objects on the mass–facture grid (documentation demo scene).](https://raw.githubusercontent.com/fourMs/ambiscape/main/docs/img/schaeffer_map.png)
![Schafer timeline: one lane per object, keynote bars, signal and soundmark markers (documentation demo scene).](https://raw.githubusercontent.com/fourMs/ambiscape/main/docs/img/schafer_timeline.png)

## One folder per recording

```bash
ambiscape init SESSION/          # session.json skeleton: place, lat/lon, notes, handling_s, listen
ambiscape run SESSION/           # analyze ... iso, tags, post, and REPORT.md from REPORT.template.md
ambiscape run SESSION/ --stage post --stage report     # after editing the template
```

Everything lands in the folder, so a recording is a unit to move, copy and deposit. Write the report as `REPORT.template.md` with `{{file.json:key.path}}` placeholders into `analysis/`: a missing value stops the build, so no number in it is typed. Set `handling_s` to at least 15 for a short handheld clip, since `resolve` drops a state under 30 s. A recorder abroad on its home clock needs `clock_offset_s` in `calibration.json` before the run, or every time in the report is out by the time difference. Run a night as a capped service, since it takes about an hour. Details: [one folder per recording](https://fourms.github.io/ambiscape/guide/run/).

## Verify a B-format file's channel convention

```python
import ambiscape as asc
sess = asc.open_session("FOLDER")
[t.order for t in sess.takes]      # 'ambix' | 'fuma', from the zTRK tags
```

Without tags, compute an azimuth histogram: a distribution hugging 0°/180° across varied content means the horizontal decode is getting a vertical channel, so the map is wrong.

That histogram catches a gross error and nothing subtler. A wrong convention produces a bearing series that is smooth, plausible and wrong, and nothing downstream will object to it. Two independent re-decodes of one year of the same recordings differed by a median of about 48 degrees per day and gave year-long directional concentrations of 0.815 and 0.393. The audio and the nominal convention were the same, both series were entirely presentable, and which of them was faithful to the field the microphone saw was never settled. A decode is not validated by producing a sensible-looking result. Validate it against something outside the file: a source at a known bearing, a pass-by with a known direction of travel, or an independent heading (below).

Orientation is a separate question from channel order and needs the same treatment. A recorder inverted, or set to its upside-down mode and then "corrected" a second time, mirrors the horizontal plane. A mirror is not a rotation, so no alignment search over offsets will find it. The search reports a poor fit, not a fault.

## Ask whether a bearing belongs to the room or to the recorder

Before interpreting any directional descriptor, and before worrying about the decode:

```python
from ambiscape import spatial

spatial.frame_reference_test(
    bearing_deg,           # one per session or window, as the recorder reported it
    heading_deg,           # where the recorder's nose pointed in the world
    control_deg=other_deg, # a positive control, in the same rig frame
)
# {'R_rig': 0.81, 'R_world': 0.27, 'ratio': 3.0, 'R_chance': 0.06, 'frame': 'rig'}
```

`'rig'` means the quantity is a property of the recorder and will read the same in every room it visits; `'world'` means a real direction out there and a recorder that happened to turn. `R_chance` is `1/sqrt(n)`, the resultant of that many random angles. Below it nothing has been shown. Pass the control: without one, `'rig'` cannot be told apart from a method that answers `'rig'` whatever it is given.

This applies to any recorder that travels, whether worn, carried or in a vehicle, and no correction to the decode changes the answer.

## T60 from a clap

```python
import ambiscape as asc
sess = asc.open_session("FOLDER")
x, fs = asc.read_span(sess, t0=CLAP_TIME - 2, dur=6)
print(asc.decay_time(x[:, 0], fs))   # {band: (T60, dynamic_range_dB)}
```

Trust bands with ≥ 30 dB dynamic range where T20/T30-style fits agree. The field rule is 5 s of stillness around the clap. For a deliberate measurement with far more dynamic range (plus STI, IACC, and auralisation), use the swept-sine chain: `ambiscape sweep`, play and record it, then `ambiscape impulse recording.wav`. With a binaural (ear-signal) IR, `impulse` also reports IACC_E3, the mean of the 500/1k/2k octave bands, which is what concert-hall studies publish. Compare rooms against that literature using IACC_E3, never the broadband IACC: they are different quantities.

## T60 from the music itself (no clap, no sweep)

```python
import ambiscape as asc, soundfile as sf
x, fs = sf.read("concert_from_the_stage.wav")
out = asc.decay_from_transients(x, fs)       # 0.49.0+
print(out["T60_mid"], out["n_mid"], out["T60_iqr"])
# 0.43  178  {'500-1000': 0.55, '1000-2000': 0.46, ...}
```

The sharpest onsets in the recording each get a 2 s excerpt through `decay_time`. The result is a
distribution per octave band, and the IQR says how far to trust the median. Dense, continuous
material biases it upward (few clean decays), so prefer the sparse passages (applause, the
announcements, the pauses) and treat the number as coarse. A measured sweep replaces it.

## T60 from a wind player's note releases

```bash
ambiscape releases practice.wav --json releases.json
#   1000-2000 Hz: T60 0.91 s (90% interval 0.84-0.94, n 64), shortest tenth 0.69 s   (the synthetic room of the tests, true 0.85 s)
```

```python
import ambiscape as asc, soundfile as sf
x, fs = sf.read("practice.wav", always_2d=True)
out = asc.decay_from_releases(x.mean(1), fs)
out["bands"]["1000-2000"]["T60_median"], out["refused"]["1000-2000"]
```

A trombone, a flute or a voice that stops is the interrupted source of ISO 3382: the room decays freely until the next note. The function finds releases after a sustained note, fits a 20 dB range of each band's decay below any taper, and reports the median with a bootstrap interval. Most releases are refused, by reason (next note too soon, bent decay, too little range), and a dry recording returns nothing. Phones process the quiet tail this method reads. Check a phone against a plain recorder on the same releases (`releases=`) before trusting it. Details: [Reverberation](https://fourms.github.io/ambiscape/guide/reverberation/#reverberation-from-note-releases-decay_from_releases).

## Tag a whole recording frame by frame (music / speech / applause)

```python
from ambiscape import ml
import soundfile as sf
x, fs = sf.read("concert.wav", dtype="float32")
t, P, names = ml.tag_frames(x[:, 0], fs, win_s=4.0, hop_s=2.0,
                            wanted=["Music", "Speech", "Applause", "Silence"],
                            device="auto")            # CUDA when torch sees one, else CPU
# t: window centres (s); P: (n_windows, 4) AudioSet posteriors; compare columns against each other, not against 0.5
```

`tag_window` answers for one event. `tag_frames` tiles the recording and batches the
windows into the array a segmenter needs. `ml.PANNS_DEVICE` sets the default device
for a session. On a laptop GPU a 90-minute concert takes about a minute; on CPU, half an
hour. `musiscape.tagging` turns this array into music / applause / talk spans.

## Analyse a contributed corpus (files ≠ sessions)

When a folder holds many independent one-off recordings (one per place/date, not the 2 GB splits of one session), analyse each as its own scene:

```bash
ambiscape scenes CONTRIB/Microphone_1/            # one summary per WAV
ambiscape catalog CONTRIB/Microphone_1/analysis/scenes/   # compare them
```

Each scene becomes a catalogue-ready mini-session keyed by its filename. `catalog` and `longitudinal` then work across them unchanged. In Python, `asc.open_recording(path)` opens a single file as a one-take session.

## Run an always-on room logger (edge capture)

Extract features continuously and keep only those (no long-term audio):

```bash
pip install "ambiscape[capture]"
ambiscape capture --list-devices
ambiscape capture /data/room --device 2 --block-seconds 3600
```

Each block is captured to a transient WAV and extracted, and the audio is deleted. At midnight the blocks roll up into a per-day `summary.json`. Point `longitudinal` at the root for the year view. A soundfield (A-format) microphone needs `aformat_matrix=<4x4>` (library call). Full Raspberry Pi hardware and setup (with an optional light sensor) is in the companion ambient-pi repo.

## Track a place across a year (longitudinal)

Run one short session per day (as in StillStanding), then:

```bash
ambiscape longitudinal CORPUS/ --key ndsi --key bird_active_minute_fraction
# per-descriptor trend/yr, seasonal amplitude, peak month + figures
```

`analyze` writes the recording date into `summary.json`, and the decomposition splits each descriptor into trend + monthly-seasonal + residual. A year is 365 tiny summary rows, so this is out-of-core however large the audio was. This is the supported path for year-scale study (segment a continuous capture into per-day sessions first).

![Longitudinal figure for one descriptor: daily NDSI values over two years with the 365-day rolling trend (left) and the monthly seasonal component, highest in summer (right), from seeded synthetic daily summaries.](https://raw.githubusercontent.com/fourMs/ambiscape/main/docs/img/longitudinal_ndsi.png)

## Compare many sessions

`analyze` writes `analysis/summary.json`. Aggregate the whole corpus with one command:

```bash
ambiscape catalog CORPUS/ --sort diffuseness_median
# -> CORPUS/analysis/catalog.csv (session-per-row) + catalog.md (transposed)
```

Or in Python, with ranking and outlier queries:

```python
from ambiscape import catalog
col = catalog.collect("CORPUS/")
catalog.rank(col, "ndsi")                    # sessions by any descriptor
catalog.outliers(col, "azimuth_R", z=1.5)    # what stands out, as z-scores
```

Re-run `analyze` after upgrading ambiscape so all sessions carry the same descriptor set before cataloguing. For two or more sessions of the *same place*, `ambiscape compare` renders clock-aligned timelines, per-state LTAS, and azimuth roses.

## Prepare excerpts for publication (e.g., Freesound)

1. `asc.pick_segments(F)` or choose by ear; cut with `asc.export_segment(sess, t0, dur, "seg.wav")` (bit-exact, keeps the source PCM subtype) and make listenable previews with `asc.stereo_preview` (ffmpeg `-c copy` works too).
2. `ambiscape speechgate SEGMENTS/`. Every file must PASS.
3. Convert to FLAC (`ffmpeg -i seg.wav -c:a flac seg.flac`), which is lossless, half the size, and keeps all channels.
4. Tag `ambisonic b-format ambix` (Freesound detects 4-channel B-format and provides the binaural spatial player); one pack per location; coarse geotags for home locations; CC licence chosen once for the series.
5. Choose a Broad Sound Taxonomy category. Freesound has required one on every upload since April 2025 and uses it as a search facet, so it decides whether anyone finds the file. `ambiscape background SESSION/ --excerpt 600 --bst ss-i --tags "ambisonic,room-tone"` writes `<excerpt>.wav.freesound.json` beside the excerpt, carrying the category, the licence, the tags and the excerpt's own provenance, so the choice is reproducible across a pack instead of retyped into a web form. A whole-room recording is a soundscape, so only the `ss-*` categories are accepted unless `--any-bst` is passed: `ss-i` indoors, `ss-u` for streets and transit halls, `ss-n` where an open window has handed the room over to the outside, `ss-s` for synthesised ambiences.

## Hand off to ambiviz

```bash
pip install "ambiscape[viz]"
```

Extract a short excerpt (above), then use ambiviz's `aem`, `anglegram`, or `directogram` on it directly, since the excerpt is exactly the "loadable file" ambiviz is built for.

## Strike-level rhythm of bells (or any periodic source)

```bash
ambiscape analyze SESSION/               # needed first (cached minspec)
ambiscape rhythm  SESSION/               # sources, periods, phase, variation
# read analysis/rhythm.json; look at analysis/rhythm_overview.png
```

Interpreting `rhythm.json`:

- one entry per source: its partials, cycle period, phase clusters (strike positions within the cycle), azimuth;
- `cycle`: per position, hit rate, timing SD, slow wander vs cycle-to-cycle jitter, lag-1 autocorrelation. Shared wander across positions = a common clock; independent scatter = free clapper/mechanism;
- `crosstalk_suspects`: phase clusters that coincide with another source's strikes. Verify with `rhythm.rise_spectrum`, where the artefact's rise spectrum shows the *other* source's partials.

Worked example: [[Case Study Haarlem Damiaatjes]].

![Rhythm overview from `ambiscape rhythm` for two synthetic swinging bells: each bell's strikes within its cycle and their timing variation (documentation demo data).](https://raw.githubusercontent.com/fourMs/ambiscape/main/docs/img/rhythm_overview.png)

## Ask whether a room's periods nest (metre or not)

Metre needs periods in small whole-number ratios. To ask whether a room's machines keep time with
each other, collect one period per source first, then compare them:

```python
from ambiscape import analysis
r = analysis.period_ratios([fridge_s, pump_s, ventilation_s])
r["n_commensurate"], r["n_pairs"], r["chance_per_pair"]
```

Each pair gets the nearest ratio built from 2 and 3 and a relative deviation from it. Compare the
share of commensurate pairs with `chance_per_pair` (about a quarter at the default 3 %), not with
zero. Take the periods from separate sources: each machine's on/off cycle (the recipe below), a
band-limited level or a direction. `dominant_cycles` alone will not do, because it keeps one period
per band and drops whole-number multiples as harmonics. A periodicity also needs about two and a
half repetitions in the recording before it is a period at all, so a twelve-hour night does not
measure a day.

## Segment a machine's on/off states and fingerprint it

Developed on the Haarlem-loft case study ([[Case Study Haarlem Loft]]):

```python
from ambiscape import background, states

lvl  = states.band_level(F, (250, 1000))          # the machine's band
                                                  # (fridges/hissers: try (2000, 8000);
                                                  #  compressor whine can be invisible below 1 kHz)

sep = states.bimodal_separation(lvl)              # are there two states at all?
if not sep["bimodal"]:                            # a faint machine one room away
    raise SystemExit(f"one mode only, {sep['separation_db']} dB apart")

segs = states.state_segments(lvl, thresh_db=sep["threshold_db"], min_dur_s=120)
states.switch_points(segs)                        # who pressed the button when
states.duty_cycle(segs)                           # fridge: ~24 min at ~50 %
states.cycle_series(segs)                         # on-time and period per cycle,
                                                  # which a duty fraction hides

on_min  = ...   # boolean minute masks from the segments
off_min = ...
fp = background.source_fingerprint(F, on_min, off_min)
# fp["rise_max_db"/"rise_max_hz"]: turbulence hump
# fp["peaks"], fp["comb"]: stable tonal lines, blade-comb f0 candidate
```

Then quantify what the machine hides with `background.masking_index`, and scan for schedule-bound soundmarks under/around it with `schedule.grid_scan` (e.g. a church clock at the 900 s grid).

## Read the grid frequency (ENF) from mains hum

Indoor recordings hum at 50 Hz and its harmonics. The grid's actual frequency wanders by ±tens of mHz, and the recording logs it:

```python
from ambiscape import enf

tr = enf.enf_track(sess, step_s=300, win_s=60, harmonics=(1, 2))
enf.enf_summary(tr)
# harmonic_agreement_mhz ~1 => genuinely the grid, not a machine
```

Do not read `coverage` as a location proxy. Mains hum means mains nearby, but more hum does not mean more indoors. Over 365 daily recordings in seven kinds of place the group medians ran 0.590 to 0.475, a range of 0.115 against a within-group interquartile width of 0.260, with Kruskal–Wallis at H = 3.7, p = 0.72. Outdoor and semi-open ranked sixth of seven, in among the indoor groups. The measurement itself was healthy over the same year (the grid recovered on 364 of 365 days at a median 49.9913 Hz), so the error is a good measurement of the wrong thing. Coverage tracks the recording (gain, wind, the recorder's own floor). It is a fraction of windows clearing a threshold, so two coverages compare only where `win_s`, `step_s` and `min_rise_db` all match.

A rotor just under synchronous speed puts a stable line at 49.7–49.9 Hz that looks like mains in coarse spectra. The grid line agrees across harmonics to ~1 mHz and stays inside ±50 mHz of 50.000; a mechanical line does neither. Matched against public grid-frequency archives, the trace also timestamps the recording to the second (a cross-check for `clock_offset_s`).

![The electric network frequency tracked by `ambiscape enf` over an hour of synthetic mains hum: the grid's wander of a few tens of millihertz around the nominal 50 Hz (documentation demo data).](https://raw.githubusercontent.com/fourMs/ambiscape/main/docs/img/enf.png)

## Tell power-supply pickup from hum in the air

```bash
ambiscape supply SESSION/ --bearing 100
# 261001_005.WAV: pickup (line 16.8 dB in W, direction ratio -15.1 dB vs surround)
```

A recorder on USB can take the mains in through the cable. That hum passes every ENF test, because it is the grid, so the frequency cannot tell cable from room. The channels can. Pickup reaches all capsules in phase and sits in W alone, while hum in the air fills X, Y and Z too. The verdict is `pickup` when the 50 Hz line stands at least 6 dB out and its direction ratio sits at or below −10 dB relative to the noise beside it. The threshold comes from one overnight session (−15.1 to −18.5 dB) against 45 files without pickup (−5.5 to +3.7 dB), so read the ratio, not only the verdict. `--bearing 100` points at a transformer humming at twice the mains frequency. In that night it was the USB adapter on the table, 14° below the capsules, which stayed in place all night. Keep the adapter away from the recorder and note where it stands.

## Report a multi-state session honestly

A pooled descriptor row averages states that never coexisted. Split them:

```bash
ambiscape resolve SESSION/ --by machine --band 250,1000   # on/off states
ambiscape resolve SESSION/ --by diel   --night 22,6       # day/night
```

`ambiscape analyze` does this automatically for two-state sessions (writing `states.json` + a README table). The explicit command is for a specific band or day/night. Aggregate the states across a corpus with `ambiscape catalog CORPUS/ --states`.

`resolve` writes `analysis/states.json` with the full descriptor set per state. In Python, states can be any intervals (from a switch-off time, a schedule, or taxonomy annotations):

```python
from ambiscape import resolve
res = resolve.resolve(F, {"night": [(t0, t_switchoff)],
                          "morning": [(t_switchoff, t_end)]})
```

Keep the pooled row for the cross-session catalogue, and use the states for interpretation.

## Check whether an energy average is driven by a few frames

Leq and LAeq are means of squared pressure, so the loudest frames of a span decide them. In a quiet room one slammed door can outweigh the hour of background it interrupts, and 0.02 % of the frames of a week-long recording can move its LAeq by several decibels while every percentile stays unchanged. Before quoting an energy average, find out which of the two it is describing.

The cheap check is three numbers already in `summary.json` (and in the session README table):

```bash
jq '{laeq: .laeq_dbfs, trimmed: .laeq_trim5_dbfs, L50, L90, dyn: .dynamics_L10_L90}' \
   SESSION/analysis/summary.json
```

`laeq_trim5_dbfs` is the same A-weighted energy mean with the loudest 5 % of frames discarded. A gap of a decibel or two is ordinary. A gap of many decibels—or an LAeq sitting 20 dB above L50—says the average is a report on a few moments, not on the span.

To see how few, weigh the frames against each other and locate the loudest:

```python
import numpy as np
from ambiscape import analysis

la = F["fast_dba"]                             # 125 ms A-weighted frames
p  = 10 ** (la / 10.0)
order = np.argsort(p)[::-1]
n_half = int(np.searchsorted(np.cumsum(p[order]) / p.sum(), 0.5)) + 1
print(n_half, "frames =", 100 * n_half / p.size, "% carry half the energy")

analysis.trimmed_leq(la, 5.0)                  # the average without the loudest 5 %
F["t_fast"][order[:20]]                        # when the loudest frames happened
la.max()                                       # a frame at 0 dBFS is clipped, not loud
```

A quiet room in which a fraction of a percent of frames carries half the energy is an event space, and its energy average describes its events. For such a room:

- **Report LAeq beside the trimmed level or a percentile**, never alone. Where they agree, one number will do; where they diverge, both belong in the table.
- **Make L50, L90 and the dynamic range L10−L90 the primary descriptors** of a quiet space, with LAeq as the supporting figure. Day/night, weekday/weekend and room-to-room contrasts are stable on percentiles and can swing several decibels on energy means for reasons unrelated to the contrast.
- **Listen to the loudest spans** returned above before interpreting them. Doors, dishes and handling noise are the room; frames pinned at full scale are the recorder running out of range and should be reported as clipping, with the trimmed level quoted in place of the raw one.
- **Split the session** (`ambiscape resolve --by machine|diel`, or `resolve.resolve` on any intervals) so each average covers material that belongs together.
- **Check `floor_suspect`** before leaning on L90, since a low percentile has the opposite failure mode: it can measure the recorder's self-noise rather than the room (see the [[Field Recording Protocol]]).

## Rate a ventilation system in the HVAC idiom

Segment the machine's states, then rate each state's background octave spectrum:

```python
from ambiscape import iso, states

segs = states.state_segments(states.band_level(F, (250, 1000)))
# build per-state second masks from segs, then e.g. for the on-state rows:
spec_on = iso.background_octaves_db({k: F[k][on_mask] for k in ("oct_pow",)},
                                    pct=50, offset_db=cal["dbfs_to_dbspl"])
iso.room_criteria(spec_on)   # -> NR / NC / RC + rumble/hiss class
```

Absolute ratings need `dbfs_to_dbspl` in `calibration.json`. Without it the numbers compare rooms recorded with one recorder+gain setup only.

## Find and identify birds (biophony)

First the cache-based structural measures (whole corpus, no ML):

```python
from ambiscape import biophony
biophony.summarize_biophony(F)   # narrowband/temporal/spatial descriptors
```

Read them as a *combination*: biophony is narrowband and bursty (low `bird_temporal_entropy`) and from many elevated bearings (high `bird_directional_entropy` + `bird_above_horizon_fraction`). A steady machine tone is narrowband but fails the temporal and spatial tests, so the peak count alone does not separate them.

Then species, only where birds are legible:

```bash
ambiscape birdnet SESSION/ --lat 52.38 --lon 4.64 --hifi-max-diffuse 0.75
```

`--hifi-max-diffuse` skips masked windows (a running drone), so BirdNET runs on the hi-fi periods a switch-off exposes. `--lat/--lon` enable its location/season species filter.

Then validate the list, since none of the above makes it a list of findings. Two checks take minutes:

- **Read the rate, not the entry.** A regionally unremarkable species becomes an artefact at an implausible rate. In one corpus a Long-eared Owl appeared in 24 of 37 sessions (65 per cent), in daylight, in a city, across spring and summer. Owls do live there, but they are not in 24 different places in the middle of the day.
- **Check the calendar against the range.** The same list held a Common Swift in October, and swifts leave Norway by the end of August. One detection out of season disqualifies itself on a fact nothing acoustic can rescue.

Run a control instead of raising the threshold: the same settings, the same recorder, over recordings that certainly contain no birds. Report what the control removed, not only the remainder. Include *quiet* controls. A classifier can manufacture low-frequency species out of machinery: a corridor returned eight Great Bitterns at up to 0.87 confidence, and bitterns boom where ventilation plant lives. That is one route, not the only one. In the owl corpus the association ran the other way: median mechanical index 0.066 where the owl appeared against 0.292 where it did not, a factor of 4.5 at Mann–Whitney p = 0.00039. Those false detections lived in the quiet, where a low noise floor lets faint and ambiguous material through.

## Fix a wrong recorder clock

Recorder clocks drift. Calibrate against any event of known wall-clock time captured in the recording, such as a scheduled bell, a radio time signal, or a phone alarm:

```json
// SESSION/calibration.json
{"clock_offset_s": 665.0,
 "method": "town bells end 21:30:00 sharp; last strike at file t=1266 s"}
```

A positive offset means the clock was slow. It is applied on `open_session`, so re-running `analyze`/`taxonomy`/`iso` re-labels every figure and report with corrected time. (Delete `analysis/features/*.npz` first, since cached features store the uncorrected start.)

## Extract a background bed (foreground removed)

```bash
ambiscape background SESSION/                 # keynote bed: ticking-type
                                              # keynotes survive (+12 dB)
ambiscape background SESSION/ --margin-db 3   # strict continuous bed
```

`background` caps every time-frequency cell at the recording's minimum-statistics background surface + margin, so chimes, speech, and doors flatten into the bed while the continuous floor passes untouched. Long recordings render in bounded memory (chunked). Read the margin as the Schafer layer boundary: ~3 dB keeps only the continuous background, ~12 dB also keeps quiet iterative keynotes like a clock's tick. Loud passages are capped, not reconstructed, since the true background masked beneath a chime is unrecoverable. Details: the [background bed & excerpt guide](https://fourms.github.io/ambiscape/guide/background-render/).

## Cut a one-minute soundscape thumbnail

```bash
ambiscape analyze SESSION/                    # once, for the features
ambiscape background SESSION/ --excerpt 60
```

The excerpt is the bit-exact original minute whose spectrum sits closest to the session's background profile with the fewest events, a compact, artefact-free summary of what the place sounds like. Batch a corpus:

```bash
for d in CORPUS/*/; do
  ambiscape analyze "$d" --no-resolve && ambiscape background "$d" --excerpt 60
done
```

The bed render processes the session's *first take*; the excerpt picker searches every take and names the excerpt after the take it is cut from. For multi-device folders, point at single-file folders per device. For a *loopable* prototype segment instead (installations, teaching), see `ambiscape loop` in the [loop guide](https://fourms.github.io/ambiscape/guide/loop/).

## Analyse a short handheld clip (a canteen minute, a teaching exercise)

```bash
mkdir session && ffmpeg -i clip.m4a -ar 48000 session/clip.wav
ambiscape analyze session --notes "where, when, what"
ambiscape anthrophony session && ambiscape mechanical session
ambiscape speechgate session/clip.wav   # babble scores 0% speech; only followable voices trip it
```

Verified on a 78 s stereo phone recording (2026-08-29): the session
pipeline runs end-to-end and the level/spectral/event/diffuseness
descriptors and figures are all usable. At this length, ACI is a *hard*
refusal: it needs a 300 s chunk, so it is undefined, not unreliable. NDSI,
BI, AEI, the fluctuation index and `mech_periodicity_*` come back with
*soft* flags. Their values exist but had not converged in the length study,
so report them only with the caveat, or not at all. The DIN 45681 tone pass is duration-honest and useful even
this short: a crowded room with ventilation can legitimately return zero
prominent tones (broadband rumble ≠ pitched whine). On stereo input,
azimuth/diffuseness are the lateral-cue reductions the README documents,
not full ambisonic bearings.

## Analyse a soundwalk (walk mode)

```bash
ambiscape analyze WALK/           # accepts .m4a directly (ffmpeg decode cache)
ambiscape walk WALK/              # zones, cadence, regimes, route profile
ambiscape walk WALK/ --gps track.gpx  # + distance/speed per zone, route map
ambiscape draft WALK/ --max-tags -1   # PANNs hints on every bed and event
# edit annotations.draft.json -> annotations.json, then:
ambiscape taxonomy WALK/          # Schafer timeline + Schaeffer map
```

Walk mode segments the recording into sub-soundscape zones from the cached
1 Hz features, describes each zone as a short stationary session, tracks
step cadence (steps/min is a walking-speed proxy, and salience says how much of
a zone's foreground is the walker's own feet), and labels each zone's figure–ground
regime (`own-steps` / `external-events` / `bed-only` / `mixed`). A
multi-regime session's README warns that session-level descriptors average
over different places. Between-zone comparisons within one walk and one rig
are the defensible use, and session-level ecoacoustic indices should be
ignored entirely on a walk. Zones with clear gait also report a gated level
(`leq_gated_dbfs`) with the walker's own footfalls and wind gusts masked
out. On the Blindern reference walk, gating lowered the level of the zones
with clear gait by 2–4 dB, the walking group's own footfalls and wind.

A wrong recorder clock is fixed with `calibration.json` →
`"clock_offset_s": <seconds>` (positive = clock was slow). Compressed input
(`.m4a` etc.) is decoded automatically via ffmpeg into `.ambiscape_decoded/`,
so there is no manual conversion step.

![Route profile from `ambiscape walk` for a five-minute synthetic walk past a road, through a park and into a courtyard: spectrogram, level, step cadence and diffuseness, with the two detected zone boundaries as vertical lines (documentation demo data).](https://raw.githubusercontent.com/fourMs/ambiscape/main/docs/img/route_profile.png)
