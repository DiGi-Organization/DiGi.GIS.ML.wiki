# Training the Year Built Model

Step by step, from an empty `building_data` to a retrained `OrtoBuildingDetectionModel.mlnet`.

Read [[Year-Built-Prediction]] first — in particular the section on what the label actually is, because it decides what a good result looks like.

---

## Requirements

| | |
|---|---|
| SDK | .NET 10 |
| Trainer | **`mlnet` CLI** — `dotnet tool install -g mlnet-win-x64` |
| Data | Feature columns populated in `building_data` for every county being trained on |
| Labels | `year_built_data` rows for those counties |

> [!IMPORTANT]
> **Model Builder in Visual Studio 2026 cannot train this.** Its `Microsoft.ML.AutoML.dll` binds `Microsoft.CodeAnalysis.CSharp` **4.9.0.0** and ships no copy of it; VS 2026 ships Roslyn **5.900**. Hitting *Train* fails with `Could not load file or assembly 'Microsoft.CodeAnalysis.CSharp, Version=4.9.0.0'`. This is not fixable from the `.mbconfig` — `Entity.FromExpression` sits in the sweepable-pipeline core, not in the tuner, so changing `Tuner` does not avoid it. Use the CLI, which carries its own dependency closure.

---

## Step 1 — Confirm the features exist

The regressor reads 172 feature columns. Ninety of them (the detection columns) and eighteen (the population columns) are created by *runs*, not by code, so a database that has never had those runs looks complete and yields a training table of defaults.

```powershell
PowerShell -ExecutionPolicy Bypass -File "DiGi.Maintenance/Scripts/CheckBuildingDataColumns.ps1" -CountyId <id> -Group
```

Expect `TOTAL 172 / 172`. If detection or population read `0 / 90` or `0 / 18`, stop and do Step 2.

> [!NOTE]
> `buildingdata/coveragebycountyid` cannot answer this. It returns row counts only — `Building2DCount`, `MissingReferenceCount` and so on — and says nothing about which columns exist or how full they are.

## Step 2 — Populate the features

Per county, two independent runs in either order.

**Detections** — run the pipeline with the scoring and year-built writes off, so the model being replaced never scores anything and its answer is not written next to its own training features:

```json
{ "CountyIds": [<id>], "ScratchDirectory": "scratch",
  "ExportImages": true, "RunPrediction": true, "UpdateDetections": true,
  "Score": false, "UpdateYearBuiltData": false, "UpdatePredictedYearBuilt": false }
```

See [[Year-Built-Prediction]] for how to invoke the runner.

**Population** — in the `DiGi.GIS.PostgreSQL.UI` tray application, **on the database machine**, start *Update building data*, select update type **`Statistical`** and the counties. It reads `statistical_data_collection`, which has no controller, so the task log is the only evidence the `Population` data is present.

Re-run Step 1 before continuing.

## Step 3 — Assemble the training table

```powershell
cd <repo>\DiGi.GIS.ML
dotnet bin\YearBuiltPredictionTrainingTableConsoleApp.dll `
  --output "..\DiGi.Test\user files\reports\training_all.tsv" `
  --counties 104106,75125,80328,5
```

It reads labels through `yearbuiltdata/referencesbycountyid` + `itemsbyreferences`, projects features through `DiGi.GIS.IO.Query.YearBuiltPredictionInputColumns` — the same allow-list the inference path uses, so training and scoring cannot drift — and writes a fixed **174-column** schema: `Reference`, 172 features, `Year built`.

Two guards built into it:

- **Labels come from a non-prediction entry only.** Every stored `YearBuiltData` on these counties also carries the *previous model's* answer, stamped 2025-05-29, disagreeing with the user-supplied year on 26–28 % of records. Taking whichever year a record lists first would train the model on its own predecessor.
- **Every allow-list column is materialised**, defaulted when the source omitted it, because detection columns exist per county only for the years that county's imagery covers. Counties would not otherwise concatenate.

Read the warning it prints. `N of 174 columns never vary` is the check that Step 2 actually landed — after a good run only a handful should be constant (single-county administrative values, and the two dead population years).

## Step 4 — Train

```powershell
mlnet regression `
  --dataset "<repo>\DiGi.Test\user files\reports\training_all.tsv" `
  --label-col "Year built" `
  --ignore-cols "Reference" `
  --has-header true `
  --split-ratio 0.2 `
  --train-time 3600 `
  --name YearBuiltPrediction -o <output folder>
```

`--split-ratio 0.2` matches the incumbent's `TrainValidateSplitValidationOption`. The CLI writes a `.mlnet`, a `.mbconfig` and the generated `consumption` / `evaluate` / `training` C# files.

Observed on 20 241 rows: LightGbm leads throughout and the search **plateaus early** — the best R² moved from 0.8858 at 18 models to 0.8892 at 323. The tuner spends most of its budget on FastForest (166 of 186 trials in one sample) while every leading result is LightGbm, so a longer `--train-time` buys little.

The generated `ModelInput` binds by display name, so the members come out as `Floor_area`, `Municipality_population_2019`, `Year_built`. The legacy `Polpulation` misspelling disappears on its own, because the column names in the new table are correct.

## Step 5 — Evaluate against the baselines

**This is the step that decides whether the retrain was worth it, and the CLI cannot do it.** AutoML reports R² on its own internal random split; it cannot score the incumbent on the same rows and it knows nothing about a grouped split.

Score both models on the same holdouts, and report `Create.YearBuiltPredictionAccuracyResult` for each against:

* constant 2008
* constant train mean
* first detection year

on two splits:

* **random 20 %** — comparable with the incumbent's methodology
* **grouped by `Subdivision Id`**, no subdivision spanning train and holdout — the control for memorised neighbourhoods. The heuristic drops from R² 0.783 to 0.506 between the two, so a model that holds up on the random split and collapses on the grouped one is reading the map, not the imagery

**The bar is MAE ≤ 0.449 / R² ≥ 0.783**, not "beat 0.9010".

## Step 6 — Record provenance

Beside the `.mlnet`, record: the feature list and its hash, the county identifiers and names, the row count, both split definitions, the metric table from Step 5, the categorical encoding decisions, the date, and the source commit. Without it the next person cannot tell which data a model came from.

Keep the previous `.mlnet` — it is needed to measure the next retrain against something real. It is committed, so git is a sufficient backup.

---

## Related

* [[Year-Built-Prediction]] — what the model does, requirements, running the pipeline
* [DiGi.GIS.IO](https://github.com/ZiolkowskiJakub/DiGi.GIS.IO) — `YearBuiltPredictionInputColumns`, the feature allow-list
