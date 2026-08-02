ambiscape is a research instrument first. We built it within the
[AMBIENT project](https://www.uio.no/ritmo/english/projects/ambient/index.html)
(fourMs / RITMO, University of Oslo) to answer questions about how rooms
sound over long durations. The project studies how indoor environments sound
and look, and how they affect the people in them, and ambiscape's feature set
mirrors that programme.

## The corpora it grew on

- StillStanding365—I recorded 365 daily ~8-minute standstill sessions
  through 2023, each in a different room, in five modalities (FOA audio,
  360 video, chest IMU, heart rate, daily log). Its Zenodo deposit publishes
  non-identifying 1 Hz acoustic features, which is the schema
  `ambiscape deposit` now exports, plus directional energy arrays. Depth:
  one year, one person, one region.
- An intercontinental database of indoor environments—long-form
  opportunistic sessions (hotel rooms, airport halls, a train, domestic
  interiors, a performance) that I collected while travelling, including
  full overnight recordings. Breadth: many building cultures, climates, and
  mains frequencies, one protocol. This corpus drove most of ambiscape's
  design: streaming extraction, state-transition analysis, taxonomy
  figures, the ISO layer.

## Findings that shaped the tool

- Diffuseness stratifies indoor life. Median ψ separates transit halls
  (0.84–0.90) from lived interiors (0.6–0.8) from machine-dominated rooms
  (≈ 0.2). The machine-dominated condition turned out to be the most common
  indoor state we observed, so we made ψ and R first-class descriptors.
- State transitions carry the information. A ventilation unit switched
  off releases, within seconds, everything it masked (birds, bells, water,
  footsteps), which is a direct lo-fi → hi-fi traversal in Schafer's terms.
  That is why we built transition detection and transition segments, and why
  the protocol asks you to *stage* transitions.
- Rooms have rhythms at every scale: refrigerator duty cycles
  (~24 min), the city's diurnal low-frequency envelope (nightly minimum in
  the small hours), day/night machine states. Long-duration descriptors such
  as duty cycles, diurnal envelopes and state-alternation periods are
  candidate ingredients for a still-missing standard metric of *environmental
  rhythm*.
- A-weighted single numbers understate LF-dominated scenes (vehicle
  interiors, HVAC rooms) by up to ~15 dB relative to unweighted levels,
  which is why we report both.

## Standards positioning

Descriptor conventions follow ISO 1996; psychoacoustic indicators follow
ISO/TS 12913-3 (via MoSQITo); the perceptual layer of ISO 12913-2 (Method-A
affective ratings) is supported by protocol rather than by software, since no
instrument can supply it. See [[Design Decisions]].

## Related tooling and lineage

- [ambiviz](https://github.com/fisheggg/ambiviz)—spatial visualisation
  (AEM, anglegram, directogram); ambiscape follows its plot naming.
- [Musical Gestures Toolbox](https://github.com/fourMs/MGT-python)—the
  fourMs motion-analysis lineage ambiscape's reporting style descends from.
- MoSQITo, PANNs, silero-vad—the optional metric/ML dependencies.

## Citing

Until a paper is out, cite the software: fourMs (2026), *ambiscape*
(version as installed), https://github.com/fourMs/ambiscape, and cite this
wiki's pages for method rationale.
