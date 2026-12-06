## Soundwalk mode: the design record

*Walk mode as designed from the first soundwalk analysed
with ambiscape (a 12.8-minute walk across Blindern campus, MUS2640 week 2)
and a verified literature sweep. The docs' "Soundwalks (walk mode)" guide
page is the user-facing reference. Everything proposed below is implemented
except distance-indexed resampling of the route profile and ASC-model
segmentation, which remain future options.*

![Route profile from `ambiscape walk` for a five-minute synthetic walk past a road, through a park and into a courtyard: spectrogram, level, step cadence and diffuseness, with the two detected zone boundaries as vertical lines (documentation demo data).](https://raw.githubusercontent.com/fourMs/ambiscape/main/docs/img/route_profile.png)

## Why the current pipeline is the wrong shape for a walk

ambiscape assumes one microphone, one place, one soundscape whose
statistics converge with time. A walking recording violates all three.
The non-stationarity *is* the signal, self-noise (footsteps, wind,
handling) is continuous, and the session-level descriptor column
averages over several distinct sub-soundscapes. The Blindern walk ran
end-to-end through `analyze`/`draft`/`taxonomy` and produced usable
results, but everything session-level (Leq, ψ median, NDSI, ADI, ACI)
was an average over nine acoustically distinct zones, and segmentation
had to be done by hand outside the toolbox.

## What worked already

- The 1 Hz feature matrix in `analysis/features/*.npz` is the
  input a segmenter needs: checkerboard novelty on smoothed log-octave
  powers + centroid + flatness + diffuseness found 13 boundaries in a
  765 s walk with ~30 lines of numpy.
- `draft`'s PANNs event tags label zones well
  (footsteps/"clip-clop", speech, "Outside, rural or natural",
  Vehicle/Train).
- The Schafer timeline is already the right *sequence* visualisation
  for a walk, and the Schaeffer map works unchanged.

## Proposed design (grounded in the literature)

1. **Two-layer data model.** Continuous ~1 s descriptor trajectory
   (NoiseTube / NoiseCapture convention: Maisonneuve et al. 2010;
   Picaut et al. 2019) plus a sequence of zones. Segment first, then
   run the existing stationary battery per zone. Each zone is a short
   session, mirroring how ISO/TS 12913-2 soundwalks treat stop points
   (Aletta et al. 2019; Jeon, Hong & Lee 2013, *JASA* 134).
2. **Segmentation.** Default: unsupervised novelty/change-point
   detection on the smoothed feature trajectory (Foote 2000;
   changepoint prefilters à la Juodakis et al. 2021, *JASA* 150),
   optionally cross-checked by clustering windows in feature space.
   A pretrained ASC/embedding model with HMM smoothing (DCASE; Jati et
   al. 2019, arXiv:1911.03843, body-worn audio) as an opt-in.
   Boundaries carry uncertainty, since transitions are gradients.
3. **Robust statistics per zone.** Percentiles, not means, since footstep
   transients skew means. Ecoacoustic indices per zone only,
   RMS-normalised, and always with the caveat that their fixed-sensor
   assumptions are violated (Bradfer-Lawrence et al. 2019/2023, *MEE*;
   Farina et al. 2025, *Oikos*, on ACI's broadband-transient
   sensitivity). Between-zone comparison within one walk and one rig is
   the defensible use; cross-walk absolute values are not.
4. **Self-noise as a first-class layer.** Footsteps are quasi-periodic
   impulses at ~1.5–2 Hz. Detect them via envelope periodicity, then either
   gate those frames out of the descriptors or report step rate as a
   walking-speed proxy. Wind: high-pass + wind-robust denoising
   (Juodakis & Marsland 2022, *MEE* 13). Rig-handling detection has a
   precedent in Ear-Phone's sensing-context classifier (Rana et al.
   2010, IPSN).
5. **GPS.** Accept a time-synchronised track. Offer both time-indexed
   and distance-indexed resampling, since a pause at a fountain inflates the
   zone in time but not in distance. Export geotagged per-window
   descriptors for GIS.
6. **Visualisation.** (a) colour-coded route map; (b) a "route
   profile": spectrogram + descriptor strips vs time/distance with zone
   boundaries (Semidor 2006, *Acta Acustica* 92); (c) per-zone summary
   panels reusing the stationary plots; (d) the existing Schafer
   timeline as the sequence view; (e) if perceptual ratings are
   collected per zone, Soundscapy's ISO circumplex (Mitchell, Aletta &
   Kang 2022, *JASA-EL* 2).

## Two gaps a paper could claim

The sweep found **no published adaptation of ecoacoustic indices to
moving recorders** and **no "acoustic scene transition detection"
method for soundwalks** (the concept lives in patents and wearables
engineering). A `walk` mode that segments first and refuses
fixed-sensor indices at session level would occupy both.

## Reference case

A soundwalk on the Blindern campus, recorded for the course MUS2640, with a report of its
9-zone segmentation, a verified reference list, hand-curated annotations and the prototype
segmenter. The material is not public.
