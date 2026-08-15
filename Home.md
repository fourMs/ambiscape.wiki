ambiscape is a toolbox for analysing soundscapes—sonic ambiences—from any recording: mono, stereo, binaural, or first-order ambisonic. The [README](https://github.com/fourMs/ambiscape#readme) covers installation and a first session; the [documentation site](https://fourms.github.io/ambiscape/) defines every method and command. This wiki holds the material around the tool: how to record, worked examples, and the reasoning and research behind the design.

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

ambiscape is developed in the [AMBIENT project](https://www.uio.no/ritmo/english/projects/ambient/index.html) at [fourMs / RITMO](https://www.uio.no/ritmo/english/) (University of Oslo), as the streaming companion to [ambiviz](https://github.com/fisheggg/ambiviz). ambiviz renders rich spatial visuals (AEM, anglegram, directogram) from audio it can load whole; ambiscape summarises sessions of hours to nights and selects the excerpts worth rendering. ambiviz needs first-order AmbiX B-format; ambiscape analyses that richest case but also mono, stereo, and binaural recordings, using whatever spatial information each carries.

## The other fourMs toolboxes

Separate packages with separate release cycles, built to be used together and sharing several implementations, so that the same measure computed in two of them agrees.

| Toolbox | What it is for | Docs |
|---|---|---|
| [Musical Gestures Toolbox](https://github.com/fourMs/MGT-python) (`musicalgestures`) | video and audio: motiongrams, videograms, motion analysis from ordinary video | [wiki](https://github.com/fourMs/MGT-python/wiki) |
| [musiscape](https://github.com/fourMs/musiscape) | music collections: comparing many tracks and albums | [wiki](https://github.com/fourMs/musiscape/wiki) |
| [micromotion](https://github.com/fourMs/micromotion) | human micromotion: quantity of motion from markers, accelerometers, belts and force plates | [wiki](https://github.com/fourMs/micromotion/wiki) |


## Citing ambiscape

The package is archived on Zenodo. Cite the CONCEPT DOI, which always resolves to the newest
version: [10.5281/zenodo.21948997](https://doi.org/10.5281/zenodo.21948997).

Where the exact behaviour matters, name the version you ran as well — version 0.42.0 is
[10.5281/zenodo.21948998](https://doi.org/10.5281/zenodo.21948998). `CITATION.cff` in the
repository carries the same information in machine-readable form.
