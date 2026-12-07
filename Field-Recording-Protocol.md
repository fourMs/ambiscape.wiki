A two-minute routine at each setup makes a session analysable without detective work. The items below support specific later analyses.

## Equipment & settings (keep constant)

- Zoom H3-VR (or comparable FOA recorder), AmbiX record mode, Upright position, correction filter off, 24-bit / 48 kHz.
- Note which B-format convention the recorder writes (AmbiX vs FuMa). ambiscape auto-detects it from the BWF `zTRK` tags, but downstream tools may not, and a convention mixup silently corrupts all directional analysis.
- Check the recorder clock against a phone monthly. Clock drift of tens of seconds is invisible until alignment with the outside world matters (train timetables, church clocks, other sensors).
- On USB power, put the adapter away from the recorder, not on the same table, and note its position. A mains adapter hums at 100 Hz into the room, and some supplies put the 50 Hz grid into the recording through the cable. `ambiscape supply` tells the two apart afterwards, but only the note says where the adapter was.
- Know where the recorder's self-noise sits. Inexpensive recorders put their noise floor in the high bands, where A-weighting listens, so in a quiet room L90 can measure the microphone and not the acoustics. After `analyze`, check `floor_suspect` in `summary.json` before trusting low-percentile levels. A flagged band range means the background floor there is the recorder, not the room. The flag's threshold was calibrated on the SINS corpus, so it is a sound default for new recordings but cannot serve as independent evidence about SINS itself.

## At every setup (~2 minutes)

1. **Orient the recorder.** A tape arrow on it marks X+ (front). Note its compass bearing (phone flat, aligned with the arrow).
2. **Photograph the setup from above.** The photograph doubles as a position record.
3. **Sync the clock.** Photograph the recorder screen next to the phone clock, or speak the phone time into the first seconds.
4. **Calibration claps.** Snap or clap once from 2–3 known positions (window, door, dominant machine) in a noted order. This gives direction ground truth *inside* the recording, immune to lost notes.
5. **Room impulse.** One balloon pop (or loud clap) ≥ 2 m from the mic with 5 s of stillness before and after gives a clean T60 via `ambiscape.analysis.decay_time`. Movement immediately after a clap truncates the usable decay to a fraction of a second. For a deliberate measurement, play a swept sine instead (`ambiscape sweep` / `ambiscape impulse`, see the [impulse guide](https://fourms.github.io/ambiscape/guide/impulse/)).

## Session notes (6 lines, in the session folder)

```
place:    <city, building, room>
position: <mic location; height; X+ bearing ° magnetic>
time:     <timezone; recorder-vs-phone offset s>
state:    <windows; HVAC/machines on-off + any toggles made>
power:    <batteries | power bank | USB adapter, and where it stands>
context:  <weather; who is present; expected sources>
```

## Cable or air: a power-supply study

A recorder on mains power can take the 50 Hz grid in through its cable, and the power adapter can hum at 100 Hz into the room. Both look like a building's electrical keynote, but only the first passes every ENF test while saying nothing about the room. One hour in one quiet room separates the two, and the result decides how much a night recorded on mains power can say about the room's hum.

Keep everything else constant: one recorder, the same position, height and orientation (tape arrow, compass bearing noted), the same gain, other machines in the room switched off where possible. Record 3 to 5 minutes per condition, and say the condition aloud in the first seconds ("battery, adapter in the wall at half a metre, not connected"). Measure each distance with a tape from the recorder's centre to the adapter, and photograph each setup.

| # | Recorder powered by | Adapter | Distances | What it isolates |
|---|---|---|---|---|
| 1 | internal batteries | not in the room | – | the baseline: no supply at all |
| 2 | internal batteries | in the wall socket, cable not connected | 0.1, 0.5, 1, 2 m | the adapter's hum in the air alone |
| 3 | wall adapter | connected | 0.1, 0.5, 1, 2 m | cable and air together |
| 4 | power bank | connected | 0.1, 0.5, 1, 2 m | a DC supply: no grid in the cable |
| 5 | wall adapter | connected, 1 m | another socket; another adapter if available | whether the socket or the adapter decides |

Then put each condition in its own session folder and run `ambiscape run`, or `ambiscape supply --bearing 100` on its own. For each condition, read the 50 Hz line's prominence in W and its direction ratio, and the 100 Hz line's prominence and bearing.

What the two explanations predict:

- Hum in the air comes from the adapter's direction and falls with distance, by about 6 dB per doubling in a room that is not too reverberant. Condition 2 should show it with no cable at all.
- Pickup through the cable sits in W, with a direction ratio far below its surround. It should not change with distance, and it may change with the socket or the adapter. It should be absent in conditions 1, 2 and 4.

Write down which adapter, cable and socket each condition used. If pickup turns out to depend on the socket, the house's wiring belongs in the session notes of every night recorded on mains power.

### Second session: what the building does

One charger gave no detectable pickup in one building, pickup at about -11.5 dB direction ratio in a second and -14 to -19 dB in a third, so the socket and the wiring decide as much as the charger. The likely route has not been measured. A two-pin switch-mode charger bridges its mains side and its USB side with a small capacitor, which lets a small 50 Hz current through and leaves the recorder's circuit floating at a fraction of the mains voltage. The preamps pass that into every capsule alike, so it lands in W. How much flows depends on which way round the plug sits, how the building is earthed, and what else touches the recorder.

Keep the same room, recorder position and gain, with the charger connected throughout unless the condition says otherwise. Record 3 minutes each, with the condition spoken in the first seconds:

| # | Condition | What it isolates |
|---|---|---|
| 6 | plug in the wall socket one way round | the reference for this session |
| 7 | the same plug turned 180° in the same socket | live and neutral swapped against the charger's capacitor |
| 8 | a socket with an earth contact, and one without, if the house has both | the building's earth |
| 9 | the charger through an extension lead or power strip | the wiring between socket and charger |
| 10 | a hand resting on the recorder, then hands off | a path to earth through the body |
| 11 | a USB isolator between charger and recorder, if available | the mechanism itself: pickup that disappears here came through the USB ground |

Note the country, the building and its age, the socket type (Schuko F, French E, or other) and whether it has an earth contact, the plug orientation (mark one side of the plug), and the charger's model. If turning the plug alone switches the pickup on and off, the fix for every night on mains power is that turn, checked by listening at 50 Hz before leaving the recorder.

## Stage transitions deliberately

Toggling a machine (ventilation off for ten minutes, fridge unplugged for an hour, window opened) is the cheapest acoustic experiment available. The transition separates source from room, reveals what the steady state masks, and gives the analysis a labelled event. Note the exact time of every toggle.

## If absolute SPL matters

One SPL-meter reading of a steady source (running HVAC works well) next to the mic converts the whole session from dBFS to dB SPL. Note the reading and when it was taken, then:

```bash
ambiscape calibrate SESSION/ --spl 62.5 --t0 0 --dur 60 --method "SPL app on bench"
```

Multi-device sessions get per-take offsets with `--take <filename>`. See the [calibration guide](https://fourms.github.io/ambiscape/guide/calibration/#deriving-the-offset-in-the-field-ambiscape-calibrate).

## The ISO 12913 self-report (structured)

One minute per session gives it an ISO/TS 12913-2 Method-A perceptual data point, a layer no recorder can supply.

**When.** Immediately after the session, or after each state if a transition was staged. A drone-on and a drone-off rating from the same night is a measured-vs-perceived experiment in itself. Note the timing either way, since perception drifts within minutes of leaving a room.

**How.** Two capture routes, both ending in the same file:

1. *Spoken, in-band*. In the recording's final 30 seconds, read the ratings aloud ("pleasant four, chaotic one, …"). This is self-timestamping and loss-proof, like the calibration claps. Transcribe it when analysing. Keep it in the last 30 s so published excerpts trim it (the speech gate will flag it otherwise, by design).
2. *Phone template*. Fill in a saved note skeleton and paste it later.

**Storage:** one `selfreport.json` per session folder (same pattern as `calibration.json` and `annotations.json`):

```json
{
  "instrument": "ISO/TS 12913-2 Method A, self-report",
  "reports": [
    {
      "when": "2026-07-16T08:30:00+02:00",
      "timing": "post-session",
      "state": "after pump switch-off",
      "paq": {
        "pleasant": 4, "chaotic": 1, "vibrant": 2, "uneventful": 4,
        "calm": 5, "annoying": 2, "eventful": 1, "monotonous": 3
      },
      "source_dominance": {
        "traffic_noise": 2, "other_noise": 3,
        "human_sounds": 1, "natural_sounds": 2
      },
      "overall_quality": 4,
      "appropriateness": 4,
      "note": "air pump dominant until 07:54; doves after"
    }
  ]
}
```

All scales 1–5 (PAQ: 1 = strongly disagree … 5 = strongly agree; dominance: 1 = not at all … 5 = dominates completely; quality: 1 = very bad … 5 = very good).

For analysis, put the eight PAQ values (one CSV row per report) through `ambiscape survey SESSION/ --responses responses.csv`, which projects them onto the ISO 12913-3 circumplex and folds `srv_` keys into the session summary. The two perceptual numbers then sit next to Leq, ψ, and R in the corpus catalogue, where measured-vs-perceived analysis starts. See the [survey guide](https://fourms.github.io/ambiscape/guide/survey/).

![The survey circumplex rendered by ambiscape survey: one point per respondent, mean, and 95% ellipse (documentation demo data).](https://raw.githubusercontent.com/fourMs/ambiscape/main/docs/img/survey.png)

Record this caveat once, not per session. A single-rater self-report is not the multi-participant survey the standard envisions, so *"12913-informed self-report"* is the accurate label. Consistent rater identity is itself a longitudinal asset, with one perceiver across many rooms, as in the StillStanding model.
