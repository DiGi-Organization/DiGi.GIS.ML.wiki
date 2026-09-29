# Year Built Prediction

Predicts the construction year of a building from how it appears in the orthophoto record, combined with what is stored about it in `building_data`.

The chain is: **orthophoto imagery → a frozen YOLO detector → per-year detection columns → an ML.NET regressor → a predicted year**. This repository owns the last two steps; [DiGi.GIS.YOLO.UI](https://github.com/ZiolkowskiJakub/DiGi.GIS.YOLO.UI) owns the orchestration.

To retrain the regressor, see [[Training-the-Year-Built-Model]].

### How the stored year is chosen

A building can carry **several predictions** — one per run that scored it. `building_data."Predicted year built"` holds the **most frequent** of them, not the latest. `User year built` is the same rule over user entries: the most frequent value when several users gave a year. And `Calculated year built` — the column operators use — is the **user entry when one exists, otherwise the predicted year**: a fallback, not a third prediction.

---

## What the model actually learns

Worth understanding before trusting a number from it.

The label is **not** a historical construction year. It is *the first year the building appears in the orthophoto series*, floored at the earliest imagery year. Since 2026-09 the training label is read from the stored `User year built` column of `building_data` — the most frequent exact user year, written by the national Year Built building-data update and never re-derived on the client. Across the five labelled counties (24 047 rows as of 2026-09-29), **84.2 % of rows carry `2008`**, the earliest year available, and there are 18 distinct values.

That has a consequence the metrics make plain. A rule with no machine learning in it — *"predict the first year the detector fires"* — reproduces the label exactly on **88.8 %** of rows:

| Predictor | MAE (years) | RMSE | R² |
|---|---|---|---|
| constant 2008 | 1.465 | 4.033 | −0.152 |
| constant mean | 2.533 | 3.758 | −0.000 |
| **first detection year** | **0.449** | **1.750** | **0.783** |

Measured on a seeded random 20 % holdout of 20 241 rows, 2026-09-02.

So an R² near 0.9 is not the achievement it looks like: constant-2008 scores *negative*, and the trivial heuristic already reaches 0.783. **Any retrain has to be compared against these baselines**, not against zero and not against the incumbent's historical figure alone.

The bar a retrain must clear is the heuristic's figure on the FNV-1a holdout — MAE 0.434, RMSE 1.730 and R² 0.786, all three at once ([DiGi.GIS.ML#4](https://github.com/ZiolkowskiJakub/DiGi.GIS.ML/issues/4)). The 2026-09-29 retrain on the stored-column labels (adding the newly labelled county 204) was measured against it and **held** — the shipped model is still the 2026-09-02 one, and the repository's provenance records the full measurement.

---

## Requirements

### To run predictions

| | |
|---|---|
| Runtime | .NET 10 |
| Python | 3.9+ with `ultralytics` and `torch`. A CUDA build is strongly recommended — inference runs at roughly **75–90 images/second** on GPU |
| YOLO weights | `model.pt`, in `user files/YOLO/models/` of the runner |
| WebAPI key | `GIS_WebAPI_Client.conf` with `Key="…"`, required only when a write flag is on |
| Disk | ~10 images per building at ~13 KB each. A 5 500-building county is ~0.9 GB; a 45 000-building county is ~5 GB |

The runner checks the Python environment before exporting anything (`DiGi.YOLO.Query.YOLOEnvironmentResult`), so a machine without `ultralytics` fails in seconds rather than after half an hour of image export.

### Server side, for the write steps

The write endpoints are guarded twice, and both gates return a bare `401` that looks identical on the wire. In `GIS_WebAPI.conf` on the host:

```
Enabled=true
Key="<the same value the client sends>"
AllowUpdateBuildingData=true
AllowUpdateYearBuiltData=true
```

> [!WARNING]
> `AllowUpdateBuildingData` reads `GetValue<bool>` with **no default**, so an absent flag means `false`. A conf that predates the flag rejects every write with `401` and **no key will fix it**. This is the single most likely cause of a write failure on a host whose conf was written before the `building_data` write endpoint shipped.

The watcher polls the file every 5 seconds, so a corrected conf takes effect without restarting the service.

---

## Running the pipeline — `DiGi.GIS.YOLO.UI.ConsoleApp.exe`

### Command

```powershell
Set-Location "<repo>\DiGi.GIS.YOLO.UI\bin"
.\DiGi.GIS.YOLO.UI.ConsoleApp.exe YearBuiltPredictionPipelineOptions.json
```

Two things about that invocation matter more than they look:

- **Run from `bin`.** `ScratchDirectory` and `ModelPath` resolve against the current directory, so launching from elsewhere puts the scratch tree somewhere unexpected or fails to find the weights.
- **The argument is optional but rarely should be omitted.** With no argument the runner loads `YearBuiltPredictionPipelineOptions.json` from its output directory — whatever county that file happens to name. Pass the file you mean.

### Options

Deployed as `user files/YearBuiltPredictionPipelineOptions.json`, copied to `bin` by `CopyUserFiles`. The committed `files/YearBuiltPredictionPipelineOptions.json` sits beside it and is the authority on spelling: **a key the class does not declare is dropped in silence**, so a misspelt flag reads as an unchanged one.

| Option | Default | Notes |
|---|---|---|
| `CountyIds` | `null` | County **identifiers**, never the four-character code. A code matches no stored building, so the run would report legitimate zeroes everywhere — it is refused up front instead |
| `ScratchDirectory` | `null` | Images and `results.bbrf` land in `<scratch>/<countyId>/` |
| `ModelPath` | `null` | Resolved against the output directory and `user files/` |
| `PythonPath` / `WorkingDirectory` | `null` | Auto-detected when omitted |
| `Confidence` | `0.1` | Detector threshold |
| `Years` | `null` | Defaults to 2008..2025 |
| `MaxConcurrentRequests` | `8` | Image export concurrency |
| `BatchSize` | `5000` | Rows per bulk write |
| `ReferenceBatchSize` | `10000` | The endpoint's hard cap; a larger page fails the whole page |
| `Resume` | `true` | Skips images already exported |
| `ExportImages` | `true` | Step 1 |
| `RunPrediction` | `true` | Step 2 — off reuses the existing `results.bbrf` |
| `Score` | `true` | Step 5, the regressor |
| `UpdateDetections` | `true` | Writes the 90 detection columns |
| `UpdateYearBuiltData` | `true` | Writes the dated history |
| `UpdatePredictedYearBuilt` | `true` | Writes the latest value to `building_data` |

### Exit codes

| | |
|---|---|
| 0 | Completed |
| 1 | Configuration or argument validation |
| 2 | Preflight environment check failed |
| 3 | WebAPI key or client configuration missing |
| 4 | Pipeline execution failure |
| 5 | Cancelled |

A county that fails is logged and stepped over so one unreachable county does not cost the run the counties behind it — check `FailedStepNames` in the result, not just the exit code.

### Resuming

Every step is idempotent and the scratch paths derive from the county identifier, so a failed run is cheap to retry. Turn `ExportImages` and `RunPrediction` off and the run reuses what is on disk and goes straight to the write:

```json
{ "CountyIds": [104106], "ScratchDirectory": "scratch",
  "ExportImages": false, "RunPrediction": false,
  "Score": false, "UpdateDetections": true,
  "UpdateYearBuiltData": false, "UpdatePredictedYearBuilt": false }
```

Measured: a Świnoujście run that failed at the write finished in **seconds** on retry instead of the original 13 minutes. The frozen detector is deterministic over the same imagery — two full passes over słupski produced a byte-identical `results.bbrf`.

### A first pass over a county

Turn the three write flags off. The run then reports what it *would* do without touching stored data, which is the safe way to size a county before committing to it.

---

## Known behaviour worth expecting

**Only buildings the detector fired on are scored.** A building it never detected has no per-year confidence series — the feature the regressor is built around — so it is skipped rather than scored on absent features. In practice this is a small minority: 4 of 20 241 across the four labelled counties.

**Orthophoto year coverage is county-specific, and thinner than 18 years suggests.** Świnoujście has ten genuine coverage years; the other eight carry between one and six stray images each. Słupski's sparse years were a different set. So detection columns exist for years that carry almost no data, and which years those are varies by county.

**`Municipality population 2024` and `2025` are zero everywhere.** The BDL series does not reach them yet. They are constant rather than missing, so nothing downstream reports them as absent.

---

## Related

* [[Training-the-Year-Built-Model]] — retraining the regressor
* [DiGi.GIS.YOLO.UI](https://github.com/ZiolkowskiJakub/DiGi.GIS.YOLO.UI) — the pipeline orchestrator and console runner
* [DiGi.YOLO](https://github.com/ZiolkowskiJakub/DiGi.YOLO/wiki) — the detector and its Python scripts
* [DiGi.GIS.IO](https://github.com/ZiolkowskiJakub/DiGi.GIS.IO) — `Query.YearBuiltPredictionInputColumns`, the feature allow-list
