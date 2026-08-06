ambiscape is a research instrument first, built within the [AMBIENT project](https://www.uio.no/ritmo/english/projects/ambient/index.html) (fourMs / RITMO, University of Oslo) to answer questions about how rooms sound over long durations. The project studies how indoor environments sound and look, and how they affect the people in them; ambiscape's feature set mirrors that programme.

## The corpora

- **StillStanding365**—365 daily ~8-minute standstill sessions, each in a different room, in five modalities (FOA audio, 360 video, chest IMU, heart rate, daily log). Its Zenodo deposit publishes non-identifying 1 Hz acoustic features—the schema `ambiscape deposit` exports—plus directional energy arrays. Depth: one year, one person, one region.
- **An intercontinental database of indoor environments**—long-form opportunistic sessions (hotel rooms, airport halls, a train, domestic interiors, a performance), including full overnight recordings. Breadth: many building cultures, climates, and mains frequencies, one protocol.

## Findings behind the design

- **Diffuseness stratifies indoor life.** Median ψ separates transit halls (0.84–0.90) from lived interiors (0.6–0.8) from machine-dominated rooms (≈ 0.2). The machine-dominated condition is the most common indoor state in the corpus, which is why ψ and R are first-class descriptors.
- **State transitions carry the information.** A ventilation unit switched off releases, within seconds, everything it masked (birds, bells, water, footsteps)—a direct lo-fi to hi-fi traversal in Schafer's terms. Hence the transition detection, the transition segments, and the protocol's request to *stage* transitions.
- **Rooms have rhythms at every scale**: refrigerator duty cycles (~24 min), the city's diurnal low-frequency envelope (nightly minimum in the small hours), day/night machine states. Long-duration descriptors such as duty cycles, diurnal envelopes and state-alternation periods are candidate ingredients for a still-missing standard metric of *environmental rhythm* (see the open directions in [[Design Decisions]]).
- **A-weighted single numbers understate LF-dominated scenes** (vehicle interiors, HVAC rooms) by up to ~15 dB relative to unweighted levels, which is why both are reported.

## What a fixed microphone cannot hear

Everything above measures a place from one point, with instruments, and the tool's whole design assumes that is worth doing. Steven Feld's work is the strongest argument that it is not sufficient, and it belongs here because what he offers is a critique of measurement-based description rather than another set of labels.

Feld's term is *acoustemology*, from acoustic epistemology: knowing a place through sound, as a way of being in it rather than a property of it. His objection to *soundscape* as a concept is that the word imports a visual metaphor. A landscape is something seen from outside by an observer who is not in it, and Schafer's soundscape inherits that stance, which makes a place into a scene and the listener into a spectator. Acoustemology is relational: sound is how people know where they are, who is around, what season it is, and that knowledge is not recoverable from a spectrum. See *Sound and Sentiment* (1982) and the Bosavi recordings collected as *Voices of the Rainforest* (1991).

Two consequences for how the tool's output should be read.

Every descriptor is a property of a microphone position, not of a place. Diffuseness, azimuthal concentration, the octave spectrum and the ecoacoustic indices all describe what arrived at one point in one orientation. That is a real measurement and it supports real comparisons, but it is not what anyone living in the room hears, and the gap is not noise to be reduced. It is the difference between a place and a recording of it.

The taxonomies classify sounds; they do not classify relationships. `keynote` says a sound is constant background *for someone*, and the annotation asks the annotator to decide for whom without giving anywhere to record the answer. That is a genuine limit of the schema rather than a bug.

One idea of Feld's may be directly useful. Bosavi musical practice is built on what he translates as lift-up-over sounding, *dulugu ganalan*: layers that overlap without ever synchronising, where the aesthetic value lies precisely in things being in relation but not in unison. That is an unusually good description of what a working ambient field recording sounds like, and it is close to what the diffuseness and azimuth measures are reaching for. If the tool ever grows a descriptor for how *independent* the simultaneous layers of a scene are—rather than how loud or how directional—that is the tradition it should cite.

## Standards positioning

Descriptor conventions follow ISO 1996; psychoacoustic indicators follow ISO/TS 12913-3; the questionnaire layer of ISO 12913-2 (Method-A affective ratings) is ingested by `ambiscape survey` and projected onto the 12913-3 circumplex, while the collection itself—soundwalk design, instruction wording—remains a protocol matter. See [[Design Decisions]] and the [survey guide](https://fourms.github.io/ambiscape/guide/survey/).

## Related tooling and lineage

- [ambiviz](https://github.com/fisheggg/ambiviz)—spatial visualisation (AEM, anglegram, directogram); ambiscape follows its plot naming.
- [Musical Gestures Toolbox](https://github.com/fourMs/MGT-python)—the fourMs motion-analysis lineage ambiscape's reporting style descends from.
- MoSQITo, PANNs, silero-vad—the optional metric/ML dependencies.

## Citing

Until a paper is out, cite the software: fourMs (2026), *ambiscape* (version as installed), https://github.com/fourMs/ambiscape, and cite this wiki's pages for method rationale.
