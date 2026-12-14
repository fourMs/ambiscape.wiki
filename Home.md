![Header collage of ambiscape outputs made from synthetic and public example sound: a long-term log-frequency spectrogram, an anglegram of source azimuth, the level curve with its running background, percentile long-term spectra, a synthetic two-year longitudinal trend, and a modulation spectrum.](https://raw.githubusercontent.com/fourMs/ambiscape/main/docs/img/ambiscape_readme.png)

ambiscape is a toolbox for analysing soundscapes, the sonic ambiences of places, from any recording: mono, stereo, binaural, or first-order ambisonic. The [README](https://github.com/fourMs/ambiscape#readme) covers installation and a first session; the [documentation site](https://fourms.github.io/ambiscape/) defines every method and command. This wiki holds the material around the tool: how to record, worked examples, and the reasoning and research behind the design.

## Where to find what

| Looking for… | Go to |
|---|---|
| Install and a one-page overview | [README](https://github.com/fourMs/ambiscape#readme) |
| User guide, command overview, API reference | [Documentation site](https://fourms.github.io/ambiscape/) |
| How to record in the field | [[Field Recording Protocol]] |
| Step-by-step task walkthroughs | [[Recipes]] |
| Reading a whole building with several recorders | [[Multi Recorder Networks]] |
| Why the toolbox works the way it does, and open directions | [[Design Decisions]] |
| A worked field validation (bells, rhythm) | [[Case Study Haarlem Damiaatjes]] |
| A worked long-form case study (machine states, executable report) | [[Case Study Haarlem Loft]] |
| The research programme and corpora around the tool | [[Research Context]] |
| Combining audio and video analysis (MGT, 360 cameras, device sync) | [[Working with MGT-python]] |

## The ecosystem in one paragraph

ambiscape is developed in the [AMBIENT project](https://www.uio.no/ritmo/english/projects/ambient/index.html) at [fourMs / RITMO](https://www.uio.no/ritmo/english/) (University of Oslo), as the streaming companion to [ambiviz](https://github.com/fisheggg/ambiviz). ambiviz renders rich spatial visuals (AEM, anglegram, directogram) from audio it can load whole; ambiscape summarises sessions of hours to nights and selects the excerpts worth rendering. ambiviz needs first-order AmbiX B-format. ambiscape analyses that case and also mono, stereo, and binaural recordings, using the spatial information each carries.

## The other fourMs toolboxes

Separate packages with separate release cycles. Each runs on its own, and ambiscape imports none of them. Where a measure appears in more than one it has a single owner, so the same measure computed in two of them agrees. Circular statistics belong to `micromotion`.

Where they hand audio to one another they do it as files, named with a leading `YYYYMMDD_HHMMSS` wall-clock stamp so the receiving toolbox can place the material on a real clock. `io.export_segment` writes that stamp, and `open_session` reads it.

| Toolbox | What it is for | Docs |
|---|---|---|
| [Musical Gestures Toolbox](https://github.com/fourMs/MGT-python) (`musicalgestures`) | video and audio: motiongrams, videograms, motion analysis from ordinary video | [wiki](https://github.com/fourMs/MGT-python/wiki) |
| [musiscape](https://github.com/fourMs/musiscape) | music collections and long music recordings: comparing many tracks, and finding the songs inside a concert | [wiki](https://github.com/fourMs/musiscape/wiki) |
| [micromotion](https://github.com/fourMs/micromotion) | human micromotion: quantity of motion from markers, accelerometers, belts and force plates | [wiki](https://github.com/fourMs/micromotion/wiki) |


## Citing ambiscape

The package is archived on Zenodo. Cite the concept DOI, which always resolves to the newest
version: [10.5281/zenodo.21965234](https://doi.org/10.5281/zenodo.21965234).

Where the exact behaviour matters, add the version used. Every release has its own DOI, listed
on the Zenodo record. `CITATION.cff` in the repository carries the same information in
machine-readable form.

## Reuse and boundaries

The README lists the parts of this toolbox that work on their own, under "Reusable parts", and states what the toolbox does not do, with the packages that do it. To combine it with a toolbox outside the fourMs family, convert at the boundary. A pandas DataFrame is the common currency, and Kinetics Toolkit's `TimeSeries` and MNE's `Raw` both convert to and from one.
