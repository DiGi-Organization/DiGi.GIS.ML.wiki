Machine learning utilities for GIS operations, including automated building footprint extraction and object classification from orthophoto imagery.

* **Target Framework:** `net10.0`

## 📖 Guides

* **[[Year-Built-Prediction]]** — what the model predicts and what it actually learns, the requirements for running it, and how to drive `DiGi.GIS.YOLO.UI.ConsoleApp.exe`.
* **[[Training-the-Year-Built-Model]]** — retraining step by step, from populating `building_data` through to recording provenance. Note that Model Builder cannot train this on Visual Studio 2026; the `mlnet` CLI can.

> The year-built label is *the first year a building appears in the orthophoto record*, not a historical construction year — 84 % of labelled rows carry `2008`. A trivial "first detection year" rule already scores R² 0.783, so read the baselines before trusting any headline metric.

### 🔗 Dependencies
*   [DiGi.Core](https://github.com/DiGi-Organization/DiGi.Core/wiki)

---

## 🌐 DiGi Ecosystem
* **Foundational:** [DiGi.Core](https://github.com/DiGi-Organization/DiGi.Core/wiki) | [DiGi.Math](https://github.com/DiGi-Organization/DiGi.Math/wiki) | [DiGi.Unit](https://github.com/DiGi-Organization/DiGi.Unit/wiki) | [DiGi.Log](https://github.com/DiGi-Organization/DiGi.Log/wiki)
* **Geometry & Graphics:** [DiGi.Geometry](https://github.com/DiGi-Organization/DiGi.Geometry/wiki) | [DiGi.GLTF](https://github.com/DiGi-Organization/DiGi.GLTF/wiki) | [DiGi.Rhino](https://github.com/DiGi-Organization/DiGi.Rhino/wiki)
* **GIS & Data:** [DiGi.GIS](https://github.com/DiGi-Organization/DiGi.GIS/wiki) | [DiGi.OSM](https://github.com/DiGi-Organization/DiGi.OSM/wiki) | [DiGi.BDOT10k](https://github.com/DiGi-Organization/DiGi.BDOT10k/wiki)
* **Simulation:** [DiGi.Analytical](https://github.com/DiGi-Organization/DiGi.Analytical/wiki) | [DiGi.Solar](https://github.com/DiGi-Organization/DiGi.Solar/wiki) | [DiGi.Tas](https://github.com/DiGi-Organization/DiGi.Tas/wiki)

*Part of the DiGi software suite for BIM and CAD integrations.*

