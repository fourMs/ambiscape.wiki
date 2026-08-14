One recorder in each of several rooms, on a common clock, makes the building itself the object of analysis. Ambisonics is the concentrated case—several capsules at one point, asking *from which direction*; the acoustic network is its inverse—many points, one clock, asking *through which fabric*: how strongly, and with what delay, does activity in one room appear in the others? Rooms become nodes; walls, doors, corridors, and shared ventilation runs become edges; the room everything couples to is the acoustic hub. The [network guide](https://fourms.github.io/ambiscape/guide/network/) defines the measures; this page covers when and how to use them.

## A worked sketch: instrumenting a home

The deployment style comes from sensor-network corpora such as SINS, which placed a node in every room of a lived-in home for weeks. A weekend version with three recorders:

1. **Place** one recorder per room—say kitchen, hall, bedroom—following the [[Field Recording Protocol]] in each room (orientation matters less here; the clock matters more).
2. **Synchronise** the clocks: start all recorders against one phone clock and photograph each screen next to it. Offsets up to a few seconds are absorbed into the lag estimate; anything larger corrupts the lag readings, so treat it as a capture problem, not an analysis problem.
3. **Analyse** each node as its own session, then read the folder as a graph:

```bash
ambiscape analyze house/kitchen
ambiscape analyze house/hall
ambiscape analyze house/bedroom
ambiscape network house
```

![Acoustic network of a three-room test house: kitchen and hall coupled with a 0.5 s lag, the bedroom separate; below, edge density falling to zero when activity stops (documentation demo data).](img/network.png)

Reading the result:

- a **strong edge with a stable lag** is a propagation or causation path—the kitchen heard in the hall half a second later, morning after morning;
- a **strong edge with near-zero lag** usually means a shared source (ventilation plant, street noise at two windows) rather than room-to-room transmission;
- the **hub** is the room acoustically closest to everything, often the circulation space; a hub that changes by hour means the building has different acoustic centres by day and night;
- **edge density over the day** is a one-line occupancy signature: empty buildings decouple, activity couples.

The `net_` keys land in the folder's `summary.json`, so a whole instrumented building joins the corpus catalogue as one row beside single-room sessions.

## network, compare, or spatial?

| Question | Command | Recordings |
|---|---|---|
| How did *this room* differ between visits? | `compare` | one room, several occasions, any format |
| How do the *rooms of one building* couple right now? | `network` | several rooms, one occasion, simultaneous |
| Where does the sound in *this room* come from? | `spatial` | one point, one occasion, ambisonic (or lateral stereo) |

The three compose: `spatial` on the hub session shows which direction the coupling arrives from, and `compare` on one node across two deployment weekends shows whether the building's graph is stable.

## Practicalities

- **Nodes can be cheap.** The coupling analysis reads only each node's cached level stream, so plain mono recorders serve as nodes; ambisonic nodes add their spatial views on top.
- **Cheap nodes need the floor check.** Inexpensive recorders put their self-noise exactly where A-weighting listens; check `floor_suspect` in each node's summary before trusting its background levels (see the [[Field Recording Protocol]]).
- **Coupling rides on activity envelopes,** not wavefronts: events audible in several rooms, at the seconds scale. A silent building yields an honest empty graph, so record across periods with activity.

## Every level is the room plus the recorder

Across a network this is the error that keeps recurring, because it never
looks like an error. Each node reports `P = S + N`, and the nodes have
different `N`. Comparing their levels compares their electronics as much as
their rooms — which is how this project produced a loudest-room rule that
ranked floor depth, a speech comparison that ranked sensitivity, a dead-channel
verdict on a quiet bedroom, and a daily rhythm that was a converter warming up.
Four separate findings, one cause.

Since 0.31.0:

```python
sig_db, floor_db, ok = analysis.floor_corrected_level(fast_dba, dt=0.125)
analysis.summarize_floor_corrected(sig_db, ok)
# {'level_db': -37.8, 'coverage': 0.32, ...}   a level you can use
# {'level_db': None, 'coverage': 0.05, ...}    a node that cannot be measured
```

The floor is tracked over time, not fixed per node; the subtraction happens in
power; and frames with nothing above the floor are censored and counted rather
than clamped. **`coverage` is the part that matters for a network.** A node
reading a plausible 6.6 dB below the living room, which anyone would happily
write a sentence about, cleared its own floor on 5 % of frames — the raw
number invited a comparison the data could not support and said nothing about
it. Now the aggregate declines instead.

Two things to carry into any deployment:

- **Do not clamp sub-floor frames to zero and average the rest.** That turns a
  bias in level into a bias in *sampling*: the survivors are the loud ones, so
  a quiet span reports as loud. It made a living room's midday read quieter
  than its night.
- **Coverage per hour tells you when a node is usable at all.** A live living
  room runs 85–90 % through the evening; a floor-dominated node never exceeds
  18 % at any hour. That is a far better health check than any single level,
  and it needs no calibration.

**A fridge is not noise.** The floor correction alone will subtract any source
that is steady for longer than its window, which for a ventilation plant or a
fridge is exactly backwards — those are usually what the network was deployed
to study. `analysis.steady_sources` separates them by the property that
matters: **machinery turns off, self-noise does not.** Tracking the floor over
minutes absorbs a running machine; tracking it over hours does not, because the
off-phase falls inside the window, and the difference is the machine with its
duty cycle. On the SINS network this splits cleanly — the living-room and
kitchen nodes carry a cycling source 6.3 and 7.7 dB above their floor, and the
floor-dominated nodes carry none.

Run it before trusting a floor in any room with machinery in it. Where it finds
no cycling it reports `steady_source_unresolved`, which is not a claim that a
constant source exists but a statement that one cannot be ruled out by level
alone — and would be sitting inside the reported self-noise.

## A node with no rhythm has nothing in it

The sharpest health check for a network needs no calibration at all: **ask
what ever changes.** Self-noise is stationary; every real source turns over
eventually — a fridge in tens of minutes, a plant in hours, a household in a
day, heating across a season.

```python
analysis.dominant_cycles(level_db, dt=10.0, min_period_s=120, max_period_s=4*3600)
```

On the SINS network this split the deployment in one pass: on the day measured,
the living room and the kitchen independently show a **62-minute cycle**, and
the floor-dominated nodes are stationary at every scale asked about. Two rooms
agreeing on the same period is good evidence — for that day.

**Check persistence before you generalise.** That cycle did not hold across the
week: of six 24-hour windows only one carried it, and six-hour windows gave
periods scattered from 30 to 60 minutes. A period found in one window is a
finding about that window, which is the same scale confusion this whole page is
about.

Three cautions. **This is validated for machinery, not yet for daily cycles** —
on six days of real data it returned a 48-hour harmonic rather than the 24-hour
fundamental, so use a by-hour test for anything circadian. **The instrument has a rhythm too**: a converter warms and cools with the
building, so a node that spends its week at its own floor varies across the
day, peaking at **midday** where a household peaks in the **evening**. That
midday/evening split is the most legible way to tell a room from a sensor in an
uncalibrated array, and it needs no calibration to read. The support for it: node 9 in this deployment is the least sensitive
instrument in the flat, in a bedroom nobody enters by day, and sits on its own
noise floor for the great majority of the week; its hourly profile still swings
10.7 dB, peaking at 14:00, and node 10's correlates with it at r = 0.97. Read
that as an inference, not a proof --- node 9 is *not* a dead channel, a call
this project made and retracted, since it separates activity classes by 31.6 dB
--- so the thermal explanation rests on the at-floor fraction and the phase
rather than on the node hearing nothing.

**But do not read that split off `cycle_profile`.** Run over the whole week at
10 s across all twelve nodes (2026-08-13), it returns *stationary at every
scale* for the four floor-dominated nodes --- including the two just described,
which demonstrably swing 7.8 to 10.7 dB daily --- and returns a circadian cycle
with nothing faster underneath for all seven **living-room** nodes. It misses
the cycles that are there and reports the supposed instrument signature on the
busiest rooms in the flat. Use the by-hour test for this, as the caution above
already says for periods; `diurnal_only` describes a shape and does not
attribute it.

And **anomaly is the complement
of rhythm, not a substitute for it** — an outlier detector run on a kitchen
flags the fridge thirty times a day, because every start is a step change. Find
the cycle first, subtract what the room usually does at that phase, and treat
what survives as the anomaly (`cycle_residual`).

## The one measure that needs no calibration

Everything else on this page works around uncalibrated nodes. `near_source_index`
sidesteps them: it is inter-channel coherence, a ratio between two channels of
one device, so that device's gain divides out. It takes no geometry, so it works
on arrays whose capsule spacing was never documented — average over every pair
and assume nothing about which channel is where.

On the SINS corpus a single fixed threshold, with no per-node tuning, separates
loud activity from an empty room at 95.5 % across twelve uncalibrated nodes. No
level statistic on that deployment comes close.

**It is not occupancy.** Over 749 labelled minutes, a television playing to an
empty room scores higher than any class with a person in it (0.717 against
0.678 for a vacuum cleaner), and a person working quietly scores 0.365 against
0.247 for an empty room. What it detects is a near *sound source*: a
loudspeaker is one and a silent person is not. Build a presence detector on it
and it will report an empty room with the radio on.

Keep the band below the array's spatial aliasing limit, `c / 2d`. Under about
2 kHz is safe for capsules a few centimetres apart; a band that is too high
collapses towards zero for every input alike.

## Uncalibrated nodes: which room is loudest?

A network of cheap recorders answers *how strongly rooms couple* without
any calibration, because coupling is a correlation and a correlation does
not care about gain. Asking **which room is loudest** is a different
question, and it is the one that gain ruins.

`xnode_day_matrix`, `xnode_floor`, `xnode_gain_offsets`, `xnode_loudest`
and `xnode_figure` build a day heatmap plus a loudest-room strip from each
node's full-day level stream. Two rules keep the strip honest: a node is
marked only where it beats every other node by a real margin (3 dB by
default) and where its own level clears its own noise floor. Bins meeting
neither stay blank, which is the correct rendering of a quiet night in
which no room is meaningfully the loudest.

**The trap, and it is worth stating plainly because we fell into it.** The
heatmap shows each node as dB above *that node's own day median*, which is
right for display: uncalibrated rows are unreadable side by side otherwise.
It is wrong for ranking. The largest such value belongs to the node whose
day departs furthest from its own baseline — the *peakiest* node, which can
be the quietest one in the building. On a four-node domestic day, one node
took 110 of 113 marked bins while having the lowest noise floor of the four
and the lowest daily median on six of seven days. It won by construction.
Rank on level; keep the normalisation for the picture.

**A calibration the deployment supplies itself.** Nodes in one building
hear the same diffuse field when nobody is home, so their measured noise
floors should agree, and the spread between them estimates per-node gain.
`xnode_gain_offsets` returns those offsets from the floors; subtract them
and absolute levels become comparable. The hours when the building is
empty are what make the occupied hours comparable, which is a good reason
not to trim the vacant nights out of a deployment.

Two cautions. Measure the floors *without* the `floor_suspect` adjustment,
which is a deliberate handicap for the floor rule and would charge a
suspect node 3 dB of gain it does not have. And the estimate conflates
gain with position: a node in a genuinely quieter corner also shows a
lower floor, and will be credited with gain it does not have. Separating
the two needs a source every node hears — a hand clap in the hall at the
start of the deployment costs nothing and settles it — or the assumption
that an empty building is diffuse enough for position not to matter.

## Validating direction estimates against annotated data

The `doavalidate` command compares ambiscape's energy-based direction
estimates with human-labelled ground truth in DCASE STARSS-format
datasets (first-order ambisonic clips with frame-wise event and
direction-of-arrival annotations). It reports circular angular-error
statistics with a per-class breakdown and an error-rose figure, excluding
multi-source frames since an energy estimate points at the mixture. This
is the bridge between the toolbox's interpretable direction measures and
externally annotated corpora: run it before trusting azimuth-based
figures from any new recording rig. See the `starss` guide page in the
documentation for the file formats.
