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
