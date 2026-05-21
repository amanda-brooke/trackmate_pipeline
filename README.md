# TrackMate Analysis Pipeline

Loads TrackMate CSV output (spots / edges / tracks), combines it across imaging
offsets, splits branched trajectories at cell divisions, optionally computes
radial migration metrics, and saves dataset-prefixed pickle files for analysis.

## Repository layout

```
Trackmate Pipeline/
├── run.py              # single entry point (manifest-driven)
├── datasets.yml        # dataset manifest
├── requirements.txt
├── tracking/           # the pipeline package
│   ├── data_loader.py      # BaseDataLoader + offset/group discovery
│   ├── pipeline.py         # TrackingPipeline (orchestration) + save_pickle
│   ├── radial_analyzer.py  # RadialAnalyzer (center fit, radial velocity)
│   ├── split_tracks.py     # division-aware track splitting
│   └── plotting/           # Plotter + PlotTheme
└── notebooks/          # exploratory / figure notebooks
```

## Expected data layout

Each dataset root contains `offset_*` folders, where the number is the time
offset in hours. Two layouts are supported:

`flat` — one group per dataset:

```
<data_root>/
├── offset_24/
│   ├── spots/   *_spots.csv
│   ├── edges/   *_edges.csv
│   └── tracks/  *_tracks.csv
└── offset_27/ ...
```

`tc` — treatment/control split inside each offset:

```
<data_root>/
├── offset_24/
│   ├── control/   { spots/, edges/, tracks/ }
│   └── treatment/ { spots/, edges/, tracks/ }
└── offset_27/ ...
```

File names must be consistent across `spots`/`edges`/`tracks` so they pair
correctly (e.g. `c1_spots.csv`, `c1_edges.csv`, `c1_tracks.csv`).

## The manifest (`datasets.yml`)

Each dataset is one entry:

```yaml
datasets:
  sox2_live:
    data_root: "Y:/Amanda/SOX2 Live"
    layout: "flat"        # "flat" or "tc"
    radial: true          # compute radial metrics (circle datasets only)
    group_label: "WT"     # Group column value; flat layout only (ignored for tc)
    # clean: true         # optional; split divisions (defaults to true)
```

## Running

Run from the repository root:

```
python run.py --dataset sox2_live --out ./pickles
```

`--manifest` defaults to `datasets.yml`; pass it explicitly to use another file.

Outputs written to `--out`, prefixed with the dataset key:

- `<dataset>_spots_raw.pkl`, `<dataset>_edges_raw.pkl`, `<dataset>_tracks_raw.pkl`
- `<dataset>_edges_cleaned.pkl` (division-split edges)
- `<dataset>_radial_edges.pkl` (only when `radial: true`)

## Components

- **BaseDataLoader** — reads one CSV type from one folder: coerces columns to
  numeric, builds a unique `File_ID`, adds a `Group` column, and converts
  seconds to hours / applies the time offset.
- **TrackingPipeline** — discovers `offset_*` folders, loads and combines all
  replicates for a dataset, cleans edges, optionally runs radial analysis, and
  saves pickles.
- **split_radial_tracks_on_division** — walks the source/target graph and
  assigns a new `CLEAN_TRACK_ID` at each division so branched lineages become
  separate tracks.
- **RadialAnalyzer** — per `File_ID`, fits a colony center (boundary-only fit),
  determines a diameter, and computes radial distance, radial velocity, and
  directional bias for each edge. Sign convention: **negative = toward center**.
- **Plotter / PlotTheme** — trajectory, speed, and radial-velocity figures.

## Setup

```
pip install -r requirements.txt
```

## Notes

The pipeline code here is a reorganized copy of the original `Trackmate Analysis`
project. The CSV loading, center calculation, and velocity math are unchanged —
only the file/package structure was cleaned up. The original project remains as
a backup.
