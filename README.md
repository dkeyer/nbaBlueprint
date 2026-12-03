
# euro_sim

State-conditioned EuroLeague basketball simulation and data pipeline.

## First-time setup

Requirements:

- Git
- Python 3.11 or newer
- A ShotQuality API key with EuroLeague access
- Several GB of space outside the repository; player-location volume is provider-dependent

Clone the repository and create its Python environment:

```powershell
git clone <repository-url> euro_sim
cd euro_sim
cd state_conditioned_sim
uv sync --group dev
cd ..
```

If `uv` is unavailable, use Python directly:

```powershell
py -3.11 -m venv state_conditioned_sim\.venv
.\state_conditioned_sim\.venv\Scripts\python.exe -m pip install `
  -e .\state_conditioned_sim pytest ruff hypothesis
```

Copy the environment template:

```powershell
Copy-Item .env.example .env
```

Edit the new `.env` in the repository root:

```dotenv
SQ_API_KEY="YOUR_API_KEY"
EURO_SQ_PATH="D:/path/to/Euro Data"
```

`EURO_SQ_PATH` may contain spaces and should normally be outside the Git checkout. `.env`
is ignored by Git; never commit the real API key.

## Download EuroLeague history

From the repository root, make a small games-only request first:

```powershell
.\state_conditioned_sim\.venv\Scripts\python.exe -m data_download.download_historical `
  --seasons 2024 --games-only
```

Then download every raw endpoint for the approved corpus—2022-23 through 2025-26:

```powershell
.\state_conditioned_sim\.venv\Scripts\python.exe -m data_download.download_historical
```

The full command downloads:

- competition seasons and games;
- the global team catalog and season player catalogs;
- every Final game's PBP with `feature_store=true`;
- official player stats for every Final game;
- paginated player locations for every Final game.

Acquisition now runs 2022-23 through 2025-26. Phase 1 derivation stays on the verified
2022-24 corpus until the 2025-26 PBP passes official-score reconciliation; that snapshot is
retained as raw evidence and quarantined from derived tables. The downloader defaults to
60 uniformly spaced request starts per minute—including retries—to stay below the reported
100-request limit with room for account-level traffic. A 429 also honors SQ's `Retry-After`
cooldown when supplied. Override conservatively with `--requests-per-minute`. Every paginated API
page is retained separately, and raw responses are never overwritten.
If SQ returns 404 for a valid game's first player-location request, the manifest records that
game ID explicitly as provider data not available; the downloader does not invent an empty raw file.
At the time of this pull, SQ accepted `competition_season_id` on `/players` but returned byte-identical
catalog pages for the approved seasons. The season-separated raw responses are retained as received.

If individual requests fail, the command prints a snapshot ID. Resume only the missing files:

```powershell
.\state_conditioned_sim\.venv\Scripts\python.exe -m data_download.download_historical `
  --resume SNAPSHOT_ID
```

Repeat any non-default selection flags used by the original run when resuming. Advanced users
can reuse unchanged raw files from a completed snapshot without new API calls:

```powershell
.\state_conditioned_sim\.venv\Scripts\python.exe -m data_download.download_historical `
  --seed-snapshot EXISTING_SNAPSHOT_ID
```

## Output layout

The convenient view appears directly under `EURO_SQ_PATH`:

```text
Euro Data/
  competition_seasons.json
  games/
    2022.json
    2023.json
    2024.json
    2025.json
  play_by_play/
    2022/{game_id}.json
    2023/{game_id}.json
    2024/{game_id}.json
    2025/{game_id}.json
  teams/offset_{offset}.json
  players/{season}/offset_{offset}.json
  player_stats/{season}/{game_id}/offset_{offset}.json
  player_locations/{season}/{game_id}/offset_{offset}.json
  CURRENT_SNAPSHOT.json
  raw/shotquality/snapshots/{snapshot_id}/
  profiles/shotquality/{snapshot_id}/
  checks/shotquality/{snapshot_id}/
  derived/shotquality/{snapshot_id}/canonical-v1/
  derived/shotquality/{snapshot_id}/phase1-v7/
  raw/shotquality/competition_catalogs/{catalog_id}/
```

The root-level files are hard-linked to the immutable snapshot when the data path is on the
same filesystem, so the convenient layout does not use a second full copy. The current view
advances only after an entire snapshot completes without request failures.

## Profile a completed snapshot

Use the ID in `CURRENT_SNAPSHOT.json`:

```powershell
$dataPath = "D:\path\to\Euro Data"
$snapshot = (Get-Content "$dataPath\CURRENT_SNAPSHOT.json" | ConvertFrom-Json).snapshot_id
.\state_conditioned_sim\.venv\Scripts\python.exe -m data_processing.profile_raw `
  "$dataPath\raw\shotquality\snapshots\$snapshot"
```

The profiler verifies every raw file against the snapshot manifest before reporting schema,
coverage, ordering, overtime, and official-score reconciliation.

## Run data-quality and drift checks

Use the current snapshot for season-to-season label, schema, coverage, and EV-calibration checks:

```powershell
$dataPath = "D:\path\to\Euro Data"
$snapshot = (Get-Content "$dataPath\CURRENT_SNAPSHOT.json" | ConvertFrom-Json).snapshot_id
.\state_conditioned_sim\.venv\Scripts\python.exe -m data_checks.check_raw `
  "$dataPath\raw\shotquality\snapshots\$snapshot"
```

When a later SQ refetch exists, compare the same play lineage against the older snapshot:

```powershell
.\state_conditioned_sim\.venv\Scripts\python.exe -m data_checks.check_raw `
  "$dataPath\raw\shotquality\snapshots\$snapshot" `
  --baseline-snapshot "$dataPath\raw\shotquality\snapshots\OLDER_SNAPSHOT_ID"
```

The checker writes machine-readable `report.json` and reviewer-friendly `summary.md` under
`$dataPath\checks\shotquality\$snapshot`. It does not modify raw data. See
[data_checks/README.md](data_checks/README.md) for metric definitions, thresholds, and CI behavior.

## Build the canonical and reconciled Phase 1 artifacts

After the raw checks pass, build the accepted 2022-24 corpus:

```powershell
.\state_conditioned_sim\.venv\Scripts\python.exe -m data_processing.canonicalize `
  "$dataPath\raw\shotquality\snapshots\$snapshot"
```

The build verifies consumed raw fingerprints, orders PBP by integer
`(parent_play_id, play_id)` lineage, gates clocks, excludes unaccepted seasons, and writes
teacher-masked shot targets with acquisition/revision lineage. See
[data_processing/README.md](data_processing/README.md) for the artifact contract.

Then derive possessions, chances, lineup stints, official boxes, players, teams, and
as-of game rosters from the verified snapshot and canonical artifact:

```powershell
$canonical = "$dataPath\derived\shotquality\$snapshot\canonical-v1"
.\state_conditioned_sim\.venv\Scripts\python.exe -m data_processing.derive_phase1 `
  "$dataPath\raw\shotquality\snapshots\$snapshot" "$canonical" `
  --output "$dataPath\derived\shotquality\$snapshot\phase1-v7"
```

The Phase 1 manifest fingerprints every table and records exact reconciliation and quarantine
counts. Irreconcilable lineup or event-box cases remain explicit quarantine rows; official boxes,
plays, possessions, and chances are not silently discarded. SQ EV, contest, coordinates, spacing,
and descriptors remain training-only teacher fields.

Validate every emitted row against its contract, verify table fingerprints, and enforce the
fit-readiness gates:

```powershell
.\state_conditioned_sim\.venv\Scripts\python.exe -m data_checks.check_phase1 `
  "$dataPath\derived\shotquality\$snapshot\phase1-v7"
```

### Temporary 2025-26 duplicate-drop bypass

Until ShotQuality republishes a corrected 2025-26 PBP, an explicitly labelled bypass can
include the acquired seasons so training is not blocked. It drops plays repeating
`(action_type, period, clock, team, player, made)`, caps free throws to the official box,
and excludes any game whose score still disagrees. Only games whose raw score disagrees are
repaired, so the accepted 2022-24 rows are byte-for-byte untouched. Evidence is in
[reports/shotquality_2025_pbp_duplicates](reports/shotquality_2025_pbp_duplicates).
The bypass also excludes a game whose official box names a player missing from SQ's player
catalog (a debut SQ has not catalogued yet; 2026 round 1 had one, whose PBP rows carried no
player id) from the canonical and Phase 1 tables alike, instead of failing the derivation.
Both manifests record every exclusion and its reason, and the game returns once SQ repairs it.

```powershell
$snapshot = (Get-Content "$dataPath\CURRENT_SNAPSHOT.json" | ConvertFrom-Json).snapshot_id
.\state_conditioned_sim\.venv\Scripts\python.exe -m data_processing.canonicalize `
  "$dataPath\raw\shotquality\snapshots\$snapshot" --temp-drop-duplicates `
  --output "$dataPath\derived\shotquality\$snapshot\canonical-v1-tempdupes"
.\state_conditioned_sim\.venv\Scripts\python.exe -m data_processing.derive_phase1 `
  "$dataPath\raw\shotquality\snapshots\$snapshot" `
  "$dataPath\derived\shotquality\$snapshot\canonical-v1-tempdupes" `
  --temp-drop-duplicates `
  --output "$dataPath\derived\shotquality\$snapshot\phase1-v7-tempdupes"
```

Both artifacts carry a `temporary_bypass` manifest block and a `summary.md` warning. The
flag can also be set with `EURO_SIM_TEMP_DROP_DUPLICATES=1`. Point training at the variant
with `EURO_SIM_ARTIFACT_VARIANT=tempdupes` (every consumer, `run_walk`, `sim.season` and
`sim.forecast` included, reads the corpus through it; `train_state_hazard --chances` also
takes an explicit path):

```powershell
$env:EURO_SIM_ARTIFACT_VARIANT = "tempdupes"
.\state_conditioned_sim\.venv\Scripts\python.exe -m state_conditioned_sim.models.minutes_prior
```

Remove the variant, the `*-tempdupes` artifacts, and the bypass once the corrected feed is
acquired and reconciled.


Historical market odds are intentionally a separate licensed input. Once a JSONL export is
available, validate and publish it without mixing it into provider-derived tables. Matched rows
must carry game tipoff so observations after tipoff can be rejected:

```powershell
.\state_conditioned_sim\.venv\Scripts\python.exe -m data_processing.market_odds `
  "D:\path\to\licensed-market-export.jsonl" `
  "$dataPath\derived\market\{artifact-id}"
```

More detail: [data acquisition](data_download/README.md), [data checks](data_checks/README.md),
[data processing](data_processing/README.md), and the [simulation package](state_conditioned_sim/README.md).

## Build the minutes prior

The preseason minutes prior projects every rostered player's playing time and style using
strictly prior-season Phase 1 data. With no target season it uses the expanding-window
default: the next unplayed season, trained on all prior seasons up to a five-season cap
(2022 is the burn-in season). When the upcoming season has no observed roster yet, the
prior carries the most recent observed roster forward. The run also writes
`minutes_prior_default.parquet` and a `minutes_prior_default.json` pointer under
`state_conditioned_sim\src\state_conditioned_sim\.cache\minutes_prior\`.

```powershell
# Expanding-window default (latest derived season + 1)
.\state_conditioned_sim\.venv\Scripts\python.exe -m state_conditioned_sim.models.minutes_prior

# Historical backtest for a specific target season
.\state_conditioned_sim\.venv\Scripts\python.exe -m state_conditioned_sim.models.minutes_prior --fit 2024
```

Because the 2025-26 Phase 1 layer is quarantined, the default currently trains on 2022-24 for a
2025 target and will include 2025 automatically once its PBP passes reconciliation.

## Verify the checkout

```powershell
.\state_conditioned_sim\.venv\Scripts\python.exe -m pytest state_conditioned_sim\tests
.\state_conditioned_sim\.venv\Scripts\ruff.exe check data_download data_processing `
  data_checks state_conditioned_sim\tests state_conditioned_sim\src
```
# nbaBlueprint
