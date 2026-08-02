A holistic toolbox for analysing soundscapes (sonic ambiences) from any
recording, whether mono, stereo, binaural, or ambisonic. We built it to be
useful to researchers, artists, and students alike. This wiki holds the
living, research-facing material, which evolves independently of code
releases.

## Where to find what

| You want… | Go to |
|---|---|
| Install + one-page overview | [README](https://github.com/fourMs/ambiscape#readme) |
| User guide, method definitions, API reference | [Documentation site](https://fourms.github.io/ambiscape/) |
| How to record in the field | [[Field Recording Protocol]] |
| Why the toolbox works the way it does | [[Design Decisions]] |
| Step-by-step task walkthroughs | [[Recipes]] |
| A worked field validation (bells, rhythm) | [[Case Study Haarlem Damiaatjes]] |
| A worked long-form case study (machine states, executable report) | [[Case Study Haarlem Loft]] |
| The research programme around the tool | [[Research Context]] |
| Combining audio + video analysis (MGT, 360 cameras, device sync) | [[Working with MGT-python]] |
| What's planned | [[Roadmap]] |

## The ecosystem in one paragraph

We develop ambiscape in the [AMBIENT project](https://www.uio.no/ritmo/english/projects/ambient/index.html)
at [fourMs / RITMO](https://www.uio.no/ritmo/english/) (University of Oslo),
as the streaming companion to
[ambiviz](https://github.com/fisheggg/ambiviz). ambiviz renders rich spatial
visuals (AEM, anglegram, directogram) on audio it can load whole, while
ambiscape summarises sessions of hours-to-nights and selects the excerpts
worth rendering. Both grew out of work on capturing rooms as *subjects* rather
than containers, in year-long standstill recordings and an international
corpus of indoor environments. ambiviz needs first-order AmbiX B-format for its
spatial visuals; ambiscape analyses that richest case but also mono, stereo,
and binaural recordings, using whatever spatial information each carries.

## The other fourMs toolboxes

We keep these as separate packages with separate release cycles, built to be used
together and sharing several implementations, so that the same measure computed in
two of them agrees.

| Toolbox | What it is for | Docs |
|---|---|---|
| [Musical Gestures Toolbox](https://github.com/fourMs/MGT-python) (`musicalgestures`) | video and audio: motiongrams, videograms, motion analysis from ordinary video | [wiki](https://github.com/fourMs/MGT-python/wiki) |
| [musiscape](https://github.com/fourMs/musiscape) | music collections: comparing many tracks and albums | [wiki](https://github.com/fourMs/musiscape/wiki) |
| [micromotion](https://github.com/fourMs/micromotion) | human micromotion: quantity of motion from markers, accelerometers, belts and force plates | [wiki](https://github.com/fourMs/micromotion/wiki) |
