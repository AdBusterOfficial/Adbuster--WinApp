![AdBuster Hardware Concept](https://github.com/AdBusterOfficial/Adbuster--WinApp/blob/main/labs/Banner_NEW_Blue_labs.png)

<p align="center" style="padding-left: 1.5cm; padding-right: 1.5cm;">
  <img src="https://github.com/AdBusterOfficial/Adbuster--WinApp/blob/main/header.png" width="1010">
</p>

---

<br>

# AdBuster Research Labs — R&D Branch

This directory contains research‑only materials used during development and prototyping of the offline AdBuster machine learning pipeline.  
Nothing in this folder is part of the main AdBuster PRO application.

The image above is a **fictional hardware concept** — a futuristic vision of how AdBuster could look as a dedicated CEPA‑powered device.

---

## 🎧 CEPA Behaviour Examples
The AdBuster lab also contains behaviour previews showing how CEPA PRO reacts in real time:

### 📘 CEPA Logic PRO — Three Core Components

| Component           | Description                                      | Logic Level     |
|---------------------|--------------------------------------------------|------------------|
| Pattern Analysis    | Recognizes signal behaviour patterns             | Interpretation   |
| Signal Flow (v13)   | Processes signal through CEPA layers             | Architecture     |
| Behaviour Flow      | Executes real-time CEPA decisions                | Operations       |

<br>

- [CEPA_ads_behaviour](./CEPA_ads_behaviour.md)
- [AD_mode_logic](./AD_mode_logic.md)
- [fallback_logic](./fallback_logic.md)
- [mode_ML-Auto_on](./mode_ML-Auto_on.md)
- [CEPA_music_behaviour](./CEPA_music_behaviour.md)
- [CEPA_dialog_behaviour](./CEPA_dialog_behaviour.md)
- [music_mode_logic](./music_mode_logic.md)
- [CEPA_normal_behaviour](./CEPA_normal_behaviour.md)
- [human_volume_logic](./cepa/human_volume_logic.md)
- [CEPA_Foundations](./cepa/CEPA_Foundations.md)
- [CEPA_Reaction_Margin_Evolution](./cepa/CEPA_Reaction_Margin_Evolution.md)
- [CEPA_Truth_Validation](./cepa/CEPA_Truth_Validation.md)
- [CEPA_Behaviour_Scenarios](./cepa/CEPA_Behaviour_Scenarios.md)
- [CEPA vs DSP — Fundamental Difference](./cepa/CEPA_vs_DSP.md)
- [CEPA Logic — Signal Flow (v13 Hybrid)](./hybrid/CEPA%20Logic-Signal%20Flow_v13%20Hybrid.md)
- [CEPA_Pattern_Analysis](./hybrid/CEPA_Pattern_Analysis.md)
- [CEPA Event Recorder](./cepa/CEPA_EVENT_RECORDER.md)
  
### 🔵 Core Research Files
The core research files contain the main DSP/ML prototypes used during development of the offline AdBuster pipeline, 
including training workflows, feature extraction logic, model evaluation, and CEPA PRO decision‑flow experiments.

- [training_pipeline](./training_pipeline.md)
- [model](./model.md)
- [ad_detection_upgrade](./ad_detection_upgrade.md)
- [CEPA_PRO_Overview](./CEPA_PRO_Overview.md)
- [Behaviour_Zones](./Behaviour_Zones.md)
- [CEPA_RealTimeDecision_v2](./CEPA_RealTimeDecision_v2.md)
- [real-time-flow](./real-time-flow.md)
- [model_feature_reduction](./model_feature_reduction.md)
- [ML_CEPA_Synchronization](./ML_CEPA_Synchronization.md)
- [AdBuster_PRO_Overview](./AdBuster_PRO_Overview.md)
- [AdBuster_Hybrid_Engine_v13](./hybrid/AdBuster_Hybrid_Engine_v13.md)
- [System_Report_13-09-2026](./hybrid/System_Report_13-09-2026.md)
- [CEPA_Context_Aware_Engine](./hybrid/CEPA_Context_Aware_Engine.md)
- [AdBuster_Engine_Technical_Overview](./hybrid/AdBuster_Engine_Technical_Overview.md)
- [From_DSP_To_CEPA](./From_DSP_To_CEPA.md)
  
### 📦 Other Markdown Files
- [README](./README.md)

---

## 📘 CEPA Behaviour Flow (v13 Hybrid)

The table below summarizes the internal behaviour pipeline used by CEPA Logic PRO.
It describes how each stage contributes to stable, human‑like loudness control.

| Stage               | Function                                                                 |
|---------------------|---------------------------------------------------------------------------|
| Audio Input         | Captures real-time amplitude and converts it into a normalized GUI level. |
| Context Detection   | Identifies playback type (AD / Music / Normal) and sets behavioural flags.|
| CEPA FIRST          | Primary decision layer; executes immediate corrections when triggers fire.|
| Anti-Drift          | Prevents slow upward loudness drift; maintains long-term stability.        |
| Threshold Correction| Adjusts sensitivity based on long-term averages; disabled during ADS/music.|
| Fallback            | Secondary safety layer; reacts when other modules are idle.               |

---

## 📄 Research Dataset — `data.csv`

`data.csv` is a MFCC‑based feature dataset generated from a small, controlled set of audio samples (AD vs NORMAL).

**Download:**  
[📦 data.csv](https://github.com/AdBusterOfficial/Adbuster--WinApp/blob/main/labs/data.csv)

It exists solely for:

- validating MFCC feature stability,
- testing RandomForest behavior,
- demonstrating the offline DSP → ML workflow,
- serving as a baseline for future dataset expansion.

This is **not** production data.

---

## 🧠 Research Model — `ad_detector.pkl`

`ad_detector.pkl` is a research-only RandomForest model trained inside the offline AdusterML pipeline.

It was generated using:

- 29 MFCC‑based audio features  
- a 300‑tree RandomForest (depth‑limited, bootstrap‑stable)  
- a controlled AD/NORMAL dataset  

**Download:**  
[📦 ad_detector.pkl](https://github.com/AdBusterOfficial/Adbuster--WinApp/blob/main/labs/ad_detector.pkl)

This model is **not** used in AdBuster PRO.  
It serves only as a prototype for testing binary audio classification and future multi‑class logic.

---

## ⚙️ How `data.csv` Was Generated

The dataset was created entirely offline inside AdusterML using the following workflow:

1. Recording short audio samples (AD and NORMAL conditions)  
2. Extracting 29 MFCC‑based features from each sample  
3. Normalizing and structuring the feature vectors  
4. Exporting all processed samples into a single `data.csv` file  

This CSV serves as the input for training the research RandomForest model (`ad_detector.pkl`).

---

## ⚠️ Limitations

- The dataset is small and controlled (AD vs NORMAL only)  
- The model is not optimized for real‑world audio variability  
- It is not intended for production use inside AdBuster PRO  
- It serves only as a baseline for future multi‑class audio logic  

---

## 🔭 Future Research Directions

- Expanding the dataset with more diverse audio conditions  
- Adding multi‑class classification (music, speech, noise, AD types)  
- Testing alternative feature spaces (spectral contrast, chroma, tonnetz)  
- Evaluating lightweight models for real‑time inference  

---

### 🧩 CEPA Logic Roadmap
Future development of CEPA focuses on expanding the behaviour engine with richer decision rules, adaptive stability thresholds, extended behaviour zones and improved context interpretation. Additional research will explore dynamic stability evaluation, trend‑based signal movement analysis, context‑aware decision pathways and more granular fallback intelligence. CEPA does not learn from data, but its behaviour engine grows through refined logic and tighter integration with future multi‑class classifiers.

---

## 🧪 Research Summary

An offline ML pipeline was developed for AdBuster PRO — covering the full workflow from raw audio samples to a fully trained RandomForest model.

The workflow includes:

- audio recording  
- MFCC feature extraction  
- CSV dataset generation  
- RandomForest model training  
- model export (`ad_detector.pkl`)  

Initial evaluation shows:

- **87% accuracy**  
- **0.87 weighted F1-score**  
- **perfect recall for AD detection**  

These results confirm that the MFCC feature space and RandomForest decision paths form a stable baseline for future research.

---

## 📷 Research Screenshot

![AdusterML Data Builder](https://github.com/AdBusterOfficial/Adbuster--WinApp/blob/main/labs/AdusterML_data_builder.png)

---

## 🔍 Why Metrics Differ Between Runs

This section explains why evaluation results may differ from the metrics shown in the upgrade analysis:  
- [ AD Detection Upgrade](./ad_detection_upgrade.md)

Small research datasets naturally produce fluctuating accuracy and F1‑scores between runs, especially when AD and NORMAL classes are imbalanced or highly variable.

### 🔹 1. Small Dataset Sensitivity
With limited samples, even minor changes in train/test splits can significantly affect metrics.  
Small datasets do **not** represent full real‑world variability, so results fluctuate more than in large‑scale ML pipelines.

### 🔹 2. Random Train/Test Splits
Each evaluation uses a different random split unless explicitly fixed.  
This changes:

- how many AD samples land in training vs testing  
- how many NORMAL samples land in training vs testing  
- the balance between classes  

Different splits → different metrics.

### 🔹 3. Class Difficulty Differences
The AD class is more uniform and has stronger MFCC signatures.  
The NORMAL class is more diverse and harder to model.

This naturally leads to:

- **higher AD precision/recall**  
- **lower NORMAL precision/recall**  
- overall accuracy shifting depending on class distribution in the test set

### 🔹 4. RandomForest Variability
RandomForest uses:

- bootstrap sampling  
- random feature selection  
- tree‑level randomness  

Even with the same dataset, the ensemble can produce slightly different decision boundaries between runs.

### 🔹 5. MFCC Feature Variability
MFCC features are stable but still sensitive to:

- sample length  
- noise floor  
- slight differences in preprocessing  

This can shift decision paths in the RandomForest.

---

## 🔹 Summary
Differences such as:

- **87% → 80% accuracy**  
- **0.87 → 0.80 weighted F1‑score**  
- class‑level changes (AD 0.83 vs NORMAL 0.74)

are **normal and expected** for a small research dataset.  
They do **not** indicate a problem with the model — they simply reflect the statistical nature of ML evaluation at early R&D stages.

---

## 📌 Purpose of this folder

The `labs/` directory is a sandbox for experimentation, used to:

- test offline DSP/ML workflows,  
- validate feature extraction logic,  
- prototype future multi‑class audio detection,  
- store temporary research artifacts.  

This folder contains research artifacts only and is not part of the AdBuster PRO WinApp release.

---

## 📦 Prototype Download — AdBuster v2.0

The standalone AdBuster prototype (v2.0) is available as a public release containing the early build and open technical documentation:

**➡️ [AdBuster v2.0 Prototype Release](https://github.com/AdBusterOfficial/Adbuster--WinApp/releases/tag/v2.0)**

This version includes the prototype application and non‑proprietary documentation used during early development.

---

## 🚀 CEPA v3.0 Product Roadmap

*The following roadmap outlines long‑term, future‑facing directions for CEPA development beyond the current AdBuster PRO architecture.*

### 1. Behaviour Engine 2.0
CEPA evolves from simple rule‑based logic into a fully adaptive behaviour engine. It introduces micro‑zones, dynamic stability thresholds and context‑aware interpretation of signal conditions, enabling precise real‑time behaviour control.

### 2. Adaptive Behaviour Zones
CEPA dynamically adjusts the boundaries between behaviour zones based on signal trends, temporal history, classification context and intensity of changes. Adaptive micro‑zones reduce false triggers and improve decision accuracy in stable, chaotic and borderline scenarios.

### 3. Multi‑Class Behaviour Intelligence
CEPA v3.0 responds to multiple audio classes beyond AD/NORMAL, including speech, music, noise and AD‑types. Each class receives its own behaviour pathway, allowing more intelligent and context‑specific reactions.

### 4. Temporal Memory Window
CEPA incorporates a short temporal memory window (1–2 seconds), enabling decisions based on signal trends rather than single frames. This significantly improves stability and reduces false activations.

### 5. Trend‑Based Stability System
CEPA evaluates the direction of signal movement—rising, falling or chaotic—to refine stability assessment. Trend‑based logic allows more adaptive and responsive behaviour in dynamic audio environments.

### 6. Signal‑Movement Analysis
CEPA v3.0 understands signal dynamics such as jumps, fluctuations and micro‑changes. This deeper movement analysis enhances precision in real‑time behaviour control, especially under challenging acoustic conditions.

### 7. Context‑Aware Decision Pathways
CEPA adapts its behaviour based on contextual scenarios: long AD segments, short bursts, speech presence, music background, noise interference or borderline AD. Each scenario triggers a dedicated decision pathway.

### 8. Fallback Intelligence
When classification is uncertain or the signal becomes chaotic, CEPA activates intelligent fallback behaviours. This increases robustness and ensures predictable system responses under difficult conditions.

### 9. Full Integration with AdBuster PRO
CEPA v3.0 becomes the central behaviour engine of AdBuster PRO, orchestrating stability, reactions, filtering and logic in real time. It transforms CEPA from a standalone module into a fully integrated decision system.

---

## 🔊 AdBuster PRO — Technical Podcast Series

**YouTube Playlist**  
[AdBuster PRO — YouTube](https://tinyurl.com/45m4uwdf)

**Spotify**  
[AdBuster PRO — Spotify](https://open.spotify.com/show/51ElzhLJe01hzCwZXciK8w)

This podcast covers the full AdBuster 2.0 PRO process, including ML audio understanding, CEPA decision logic, real-time loudness stabilization, and more.

---

# Research Labs

This section brings together the experimental research areas and technical documentation developed within the AdBuster project.

## Research Areas

- [AdBuster 3.0](./AdBuster%203.0/) — Experimental development and technical analysis.
- [Agent AI](./agent-ai/) — Local research assistant for engineering knowledge retrieval and analysis.
- [CEPA Logic](./cepa/) — Research into context-aware event analysis and decision-making.
- [Hybrid Prototype](./hybrid/) — Experimental hybrid analysis and system development.
- [PDF Documentation](./pdf/) — Supporting technical documents and research materials.

---

**Project:** AdBuster Research  
**Author:** D.P-G.  
**Location:** Dublin, Ireland  

**© 2026 D.P-G. | AdBuster Research Labs**

---

[← Go to Website](https://adbusterofficial.github.io/Adbuster--WinApp/)

[← Go to Newsletter](https://github.com/AdBusterOfficial/Adbuster--WinApp/tree/main/newsletter)

[← Go to CEPA Logic Wiki](https://github.com/AdBusterOfficial/Adbuster--WinApp/wiki)

[← Go to AdBuster PRO Repository](https://github.com/AdBusterOfficial/Adbuster--WinApp)


<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/footer.png" alt="Footer" width="100%">
</p>

