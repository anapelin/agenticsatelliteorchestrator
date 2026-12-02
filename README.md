# Agentic Satellite Orchestrator for Wildfires

A multi-agent system that looks at orchestrates active wildfire confirmation between different satellites. It gets a trigger, looks at a satellite image of a suspected wildfire,
decides what the image does and does not prove, and plans which satellite should observe the area next. At the end, it provides a ground alert or drops the investigation if the evidence was insufficient to confirm the fire.

![Wildfire orchestration: orchestrator agent, VLM agent, satellite capability matrix and TLE agent](figs/wildfire_orchestration.png)

The orchestrator receives an **image with its acquisition time and
latitude/longitude** and works in four steps:

1. **Inspect image.** The VLM agent reads the image and reports five wildfire
   features: active fire, smoke/plume, burn scar, flame fronts and clouds.
2. **Look up capability scores.** For each information class the image leaves
   weak or unanswered, the orchestrator checks the satellite capability matrix
   for the instruments best able to fill the gap.
3. **Get the next overpass per satellite.** The TLE agent propagates orbits to
   find when each candidate satellite next sees the target (fixed position for
   GEO, SGP4 passes for LEO).
4. **Features analysis, data acquisition plan and tasking order.** The
   orchestrator combines the evidence into a structured answer and a
   recommendation for the next acquisition.

## Components

| Component | Role | Code |
|---|---|---|
| Orchestrator agent | Coordinates analysis, reasoning and tasking | `src/agenticeoecosystem/agents/multi_agent_coordination.py` |
| VLM agent | Image understanding and feature extraction (Qwen3-VL by default) | `agents/subagents/sub_agent_vlm.py` |
| VLM tools (MCP) | `resolve_images` / `load_images` | `servers/vlm_tools/server.py` |
| Wildfire domain knowledge | Reading guide for daytime, smoke-hazed, nighttime and thermal/IR imagery | `agents/subagents/vlm_domains/wildfire.py` |
| Satellite capability matrix | 0–100 scores per satellite for each information class, transcribed from `knowledge.tex` | `SATELLITE_CAPABILITY_MATRIX` in `multi_agent_coordination.py` |
| TLE agent | Orbit propagation and overpass planning | `agents/subagents/sub_agent_tle.py` |
| TLE helper | CelesTrak / Space-Track TLE fetch, skyfield and pyorbital SGP4 propagation | `agents/subagents/tle_helper.py` |
| Bayesian fire-belief updater | Fuses per-image verdicts into one fire probability (prior, per-sensor likelihoods, hourly decay) | `agents/binary_confidence_update.py` |
| eventcube | Rebuilds a Copernicus EMS wildfire event as co-registered GeoTIFFs from S1, S2, S3 and MSG/MTG | `eventcube/` |

Paths without a prefix are relative to `src/agenticeoecosystem/`.

### Information classes

The capability matrix scores each satellite on five wildfire information
classes:

| Code | Class |
|---|---|
| AF | Active fire |
| FRP | Fire radiative power |
| SMK | Smoke / plume |
| BA | Burned area |
| REC | Post-fire recovery |

For example, MTG/FCI scores high on AF and FRP but low on BA, while
Sentinel-2 scores high on BA and REC. The orchestrator uses these scores to
choose which sensor closes a given evidence gap.

### Talking to the VLM

The VLM agent applies wildfire-specific criteria only when the orchestrator's
handoff message starts with the line `VLM_DOMAIN: wildfire`. Without that
marker it does generic image analysis. Domains live in
`agents/subagents/vlm_domains/`, and adding a new one means adding one file
there.

## Setup

Requires **Python 3.12** and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/anapelin/agenticsatelliteorchestrator.git
cd agenticsatelliteorchestrator
uv sync
cp .env.example .env
```

Set these in `.env`:

| Variable | Used for |
|---|---|
| `MULTI_AGENT_PROVIDER`, `MULTI_AGENT_MODEL` | Orchestrator and TLE agent LLM (`eve` by default; also `vllm`, `openai`, `openrouter`, `mistral`) |
| `EVE_ENDPOINT`, `EVE_USERNAME`, `EVE_PASSWORD` | EVE backend, when the provider is `eve` |
| `VLM_ENDPOINT`, `VLM_MODEL` | OpenAI-compatible VLM server (default `http://localhost:18001/v1`, `Qwen3-VL`) |
| `SPACETRACK_USER`, `SPACETRACK_PASSWORD` | Space-Track TLEs (CelesTrak is used without credentials) |
| `CDSE_CLIENT_ID`, `CDSE_CLIENT_SECRET` | Sentinel Hub catalogue and imagery (eventcube, CDSE sub-agent) |
| `EUMETSAT_CONSUMER_KEY`, `EUMETSAT_CONSUMER_SECRET` | MSG SEVIRI / MTG FCI / Sentinel-3 data (eventcube, EUMETSAT sub-agent) |

`AGENTICEO_SUBAGENTS` limits which sub-agents are loaded, as a comma-separated
list (for example `vlm,tle`). Loading fewer sub-agents skips their MCP tool
discovery at startup.

## Running

### Orchestration on one image or a timeline

```bash
uv run python src/agenticeoecosystem/agents/multi_agent_coordination.py
```

This walks a timeline of image panels in acquisition order. For each panel,
the VLM reads the image in its own session, and the orchestrator updates a
running fire confidence in one shared session. Every step is appended to a
JSONL log.

### Alert-or-confirm over an event cube

The alert pipelines walk an eventcube one image at a time. After each image
they either raise a ground alert or pick the next sensor to confirm with,
using the TLE agent's contact windows.

```bash
# Python decides ALERT_GROUND vs CONFIRM_WITH_SENSOR from a confidence threshold
uv run python src/agenticeoecosystem/agents/multi_agent_alert.py

# Three logged steps per image: UNDERSTANDING, FUSION, DECISION
uv run python src/agenticeoecosystem/agents/multi_agent_alert_steps.py
```

| Variable | Effect |
|---|---|
| `FIRE_ALERT_EVENT` | Cube folder in `output/eventcube/` (default `EMSR527_6`, Evia 2021) |
| `FIRE_ALERT_THRESHOLD_PCT` | Alert threshold (default `80`; `none` lets the orchestrator decide) |
| `FIRE_ALERT_DROP_PCT` | Drop threshold for the steps pipeline (`none` disables it) |
| `FIRE_ALERT_LOG_DIR` | Where to write the log, instead of the cube folder |

### Experiments

| Experiment | Question | Entry point |
|---|---|---|
| E0 | Open versus structured prompts for the orchestrator and the VLM (2 × 2 prompt sets P1–P4) | `multi_agent_alert_e0.py`, `FIRE_ALERT_PROMPT_SET=P1..P4` |
| E1 | Ablation on P2: remove the TLE agent, the reading guides, or the capability matrix | `multi_agent_alert_e1.py`, `FIRE_ALERT_E1_SCENARIO=full\|no_tle\|no_reading\|no_matrix` |

```bash
FIRE_ALERT_EVENT=EMSR527_6 FIRE_ALERT_PROMPT_SET=P2 FIRE_ALERT_LOG_DIR=experiments/E0/EMSR527_6/P2 \
    uv run python src/agenticeoecosystem/agents/multi_agent_alert_e0.py

FIRE_ALERT_EVENT=EMSR527_6 FIRE_ALERT_E1_SCENARIO=no_tle FIRE_ALERT_LOG_DIR=experiments/E1/EMSR527_6/no_tle \
    uv run python src/agenticeoecosystem/agents/multi_agent_alert_e1.py
```

In both experiments the orchestrator runs the whole investigation in a single
session. It ends with `ALERT_GROUND` or `DROP_INVESTIGATION`. Every VLM
reading, belief update, contact-window lookup and tool call is logged.
Sentinel-1 SAR is currently out of scope.

## Event cubes

`eventcube` rebuilds a Copernicus EMS wildfire event from its ImpactMesh ID as
co-registered GeoTIFFs. Sentinel-2 and Sentinel-1 are on a 10 m AOI grid; OLCI,
SLSTR, SEVIRI and FCI are on a 150 km regional grid. Overpasses come from
historical Space-Track TLEs.

```bash
uv run python -m eventcube EMSR527_6                      # everything
uv run python -m eventcube EMSR527_6 --satellites S2,S3   # subset: S1, S2, S3, GEO
uv run python -m eventcube EMSR527_6 --stage check        # re-run the self-check
```

Output goes to `output/eventcube/<event>/`. See [`eventcube/README.md`](eventcube/README.md)
for the file layout, grids, units and checks.

### Data: ImpactMesh-Fire (only needed to build event cubes)

`eventcube` takes each event's AOI, UTM zone, timestamps and its
Sentinel-1/2, burn-mask and DEM reference layers from
[ImpactMesh-Fire](https://huggingface.co/datasets/ibm-esa-geospatial/ImpactMesh-Fire) (IBM / DLR / ESA Φ-lab,
CC-BY 4.0). It expects the extracted samples in `data/ImpactMesh-Fire/data/{S2L2A,S1RTC,MASK,DEM}/`
(`IMPACTMESH_DIR` in `eventcube/config.py`). The dataset is not in git. Running the experiments on cubes that
already exist in `output/eventcube/` does **not** need it.

Download it from the repo root. That's ~45 GB once extracted; the tars need the same
space again until step 3. All three splits are needed because events are spread across them. `S2RGB` is skipped
because eventcube doesn't use it:

```bash
# 1. Download the four modalities eventcube uses, pinned to the revision the cubes were checked against
hf download ibm-esa-geospatial/ImpactMesh-Fire --repo-type dataset \
    --revision 00c6719952d591a7dcf6a8bfc1a245f2694c5e29 \
    --include "*/S2L2A.tar" "*/S1RTC.tar" "*/MASK.tar" "*/DEM.tar" "split/*" "README.md" \
    --local-dir data/ImpactMesh-Fire

# 2. Extract every split into the shared per-modality folders
mkdir -p data/ImpactMesh-Fire/data
for f in data/ImpactMesh-Fire/*/*.tar; do
  echo "Extracting $f"
  tar -xf "$f" -C data/ImpactMesh-Fire/data
done

# 3. Remove the tars
rm -r data/ImpactMesh-Fire/train data/ImpactMesh-Fire/val data/ImpactMesh-Fire/test
```

Check: `ls data/ImpactMesh-Fire/data/S2L2A | wc -l` should give 16512 (`*_S2L2A.zarr.zip` samples).
`hf` comes with `huggingface_hub` (installed by `uv sync`; use `uv run hf ...` if it's not on your PATH).

## Supporting scripts

| Script | Purpose |
|---|---|
| `scripts/build_fire_labels_coco.py`, `scripts/eval_wildfire_labels.py` | Build and evaluate wildfire image labels (`data/visual_tasks/labels/`) |
| `scripts/run_visual_decision_wildfire.py` | Visual wildfire decisions over labelled images |
| `scripts/run_modality_experiment.py`, `scripts/emsr527_timeline/` | Modality comparison on the EMSR527 (Evia) timeline |
| `scripts/plot_belief_evolution.py`, `scripts/plot_confidence_evolution.py`, `scripts/plot_fire_confidence.py` | Plot fire belief and confidence over time |
| `scripts/build_negative_cubes.sh` | Build fire-free control cubes |

## License

[Apache License 2.0](LICENSE).
