# AI Shadow — Architecture and Research

**Research Status:** Experimental Implementation and Ongoing Research  
**Project:** AdBuster 3.0 NEXT  
**Research Environment:** AI Behavior Lab  
**Document Type:** Internal Research Working Draft  
**Author:** D.P-G  
**Date:** December 2026

---

## 1. Introduction

AI Shadow is an experimental research component implemented within the AdBuster 3.0 NEXT development environment.

Its purpose is to investigate, observe and analyse system behaviour over time, including how individual components operate, how their states change and how behavioural patterns develop.

The research focuses on understanding the relationship between recorded system activity, existing operational decisions and independently generated behavioural predictions.

An important distinction must be maintained between analysing system behaviour and interpreting the meaning of individual events within their context.

AI Shadow investigates system behaviour, while contextual event interpretation remains a separate research responsibility associated with CEPA Logic.

The current implementation includes a behaviour-policy model, a separate training process, a prediction mechanism and a dedicated visual monitoring interface.

The implemented system uses historical AdBuster telemetry and existing CEPA/AUTO decisions as reference data for model training. It generates its own predictions and presents them alongside the corresponding program decisions for comparison.

AI Shadow is an active experimental implementation. Its broader analytical capabilities, predictive reliability and potential future applications remain subjects of ongoing research.

This document describes the existing implementation, its architectural position and the wider research direction. It is not a specification of a completed or production-ready software component.

## 2. Research Objectives

The research focuses on the following objectives:

- Investigating methods for observing system and component behaviour.
- Reconstructing sequences of operational behaviour.
- Examining changes in system states over time.
- Identifying recurring patterns in system operation.
- Comparing expected and observed system behaviour.
- Identifying inconsistencies and unexpected behavioural changes.
- Establishing methods for documenting behavioural evidence.
- Investigating how behavioural analysis can remain independent of direct operational control.
- Defining architectural boundaries between AI Shadow and other research concepts.

The primary objective is to understand how a system behaves, how that behaviour changes and what can be established from available evidence.

The current implementation addresses an initial part of this research through historical telemetry analysis, behaviour-policy training, independent prediction and comparison of program decisions with AI Shadow predictions.

AI Shadow is not intended to duplicate CEPA Logic's contextual event interpretation or its examination of whether a particular response is justified.

These objectives describe the broader research direction and extend beyond the functionality currently implemented.

## 3. Conceptual Position Within AdBuster 3.0 NEXT

![AI Shadow 2](https://github.com/AdBusterOfficial/Adbuster--WinApp/raw/refs/heads/main/docs/ai-shadow/AI_shadow_2.png)

AI Shadow is developed and investigated as part of the broader AdBuster 3.0 NEXT research environment.

Its current implementation learns from historical AdBuster telemetry and existing CEPA/AUTO decisions, generates behavioural predictions and compares those predictions with decisions recorded by the active program.

Its broader research role concerns the observation and analysis of system behaviour, including operational sequences, component states and changes occurring over time.

The concept operates independently of the contextual event analysis performed by CEPA Logic.

The use of existing CEPA/AUTO decisions as reference labels for model training does not establish a formal architectural integration or make AI Shadow part of CEPA Logic.

The research maintains a distinction between:

- Existing and implemented software functionality.
- Experimental implementations and their observed results.
- Proposed architectural mechanisms.
- Research hypotheses requiring further validation.

AI Shadow has an operational experimental software implementation. Its broader architectural and analytical objectives continue to evolve through research.

## 4. Architecture and Research Areas

The following areas describe the existing implementation and the broader architectural research associated with AI Shadow.

### 4.1 Behaviour Observation

AI Shadow uses recorded AdBuster telemetry as its source of information.

The observation process provides historical information about system operation that can be used for model training, prediction and behavioural comparison.

Further research examines:

- Which system activities should be observed.
- What information is necessary to reconstruct behaviour.
- Which observations are technically reliable.
- How observations can be recorded without interfering with normal system operation.

The focus is on collecting evidence about system operation rather than interpreting the contextual meaning of individual events.

### 4.2 Behavioural Sequence Analysis

AI Shadow investigates approaches to understanding sequences of system behaviour.

Relevant areas include:

- The order of operational activities.
- Changes in component states.
- Relationships between successive system operations.
- Behaviour developing across multiple stages.
- Differences between expected and observed sequences.

The current implementation processes historical telemetry samples and compares recorded program decisions with model predictions.

More extensive reconstruction of operational sequences remains a subject for further research.

The objective is to understand how system behaviour develops over time.

This is different from determining what an individual event means or whether a particular response should occur.

### 4.3 Temporal and Behavioural Pattern Analysis

AI Shadow investigates methods for identifying recurring patterns in system operation.

Potential areas of examination include:

- Repeated state transitions.
- Recurring operational sequences.
- Changes in response timing.
- Repeated inconsistencies.
- Differences between established and newly observed behaviour.

The current Random Forest implementation uses selected telemetry features to predict historical decision categories.

This provides an initial machine-learning approach to behavioural prediction, rather than a complete temporal or behavioural sequence analysis mechanism.

The research should distinguish meaningful operational patterns from coincidental similarities.

### 4.4 Behavioural Deviation Analysis

AI Shadow investigates whether observed system behaviour can be compared with previously established or expected behaviour.

Potential research questions include:

- What constitutes a behavioural deviation?
- How can unexpected changes be identified?
- Can repeated deviations be distinguished from isolated variations?
- What evidence is necessary before a deviation can be considered significant?

The current monitoring interface identifies differences between the active program decision and the AI Shadow prediction.

Such differences are comparison results, not automatically verified system errors or behavioural failures.

A detected deviation should not automatically be classified as an error or failure. Its significance must be established through evidence and further investigation.

### 4.5 Decision Independence

AI Shadow implements an observational model that generates predictions without directly issuing TV control commands.

Its purpose is to analyse and compare system behaviour independently of the operational decision-making process.

AI Shadow does not assume responsibility for:

- Deciding whether an event requires a response.
- Determining whether an operational action is justified.
- Issuing commands to the primary system.
- Modifying the operational state of the system.

This separation maintains a clear distinction between analytical observation and operational control.

### 4.6 Research Isolation

AI Shadow operates as an experimental research component without taking over existing AdBuster operational responsibilities.

The reviewed Shadow modules do not import the audio engine or contain a direct path to the VolMaster service.

The monitoring interface reads recorded telemetry and presents predictions separately from the active program decision.

Research isolation, traceability and reproducibility remain important architectural principles.

### 4.7 Implementation Files and Data Sources

The current AI Shadow implementation is supported by a group of Python modules, a machine-learning resources directory and a historical telemetry database within the AdBuster 3.0 NEXT project.

The following files and resources form part of the implementation:

| File or Directory | Role in the Implementation |
|---|---|
| `behavior_policy.py` | Contains the experimental behaviour-policy implementation, including the RandomForest model and the `predict_shadow()` prediction mechanism. |
| `train_behavior_shadow.py` | Provides the separate training process used to train the experimental behaviour model. |
| `behavior_lab.py` | Provides the AI Behavior Lab monitoring interface used to observe and compare program decisions and AI Shadow predictions. |
| `telemetry.py` | Contains telemetry-related functionality within the AdBuster environment. |
| `ML/` | Directory containing machine-learning-related resources used by the project. |
| `data/session.sqlite3` | Historical session database used as a telemetry data source for AI Shadow research and model training. |

These components have different responsibilities and should not be treated as interchangeable.

The main implementation relationships can be described as follows:

**Historical telemetry — `data/session.sqlite3`**

Provides recorded information about previous AdBuster sessions and system behaviour. This information supplies the historical data used in the AI Shadow research process.

**Model training — `train_behavior_shadow.py`**

Provides the separate training process. Historical telemetry and existing CEPA/AUTO decisions are used to prepare and train the experimental behaviour model.

**Behaviour policy and prediction — `behavior_policy.py`**

Contains the behaviour-policy implementation and the mechanism responsible for generating AI Shadow predictions.

**Research monitoring — `behavior_lab.py`**

Provides the visual environment for observing the active program decision alongside the AI Shadow prediction and examining their differences.

**Telemetry functionality — `telemetry.py`**

Forms part of the wider telemetry infrastructure associated with the AdBuster environment.

**Machine-learning resources — `ML/`**

Provides the project directory for machine-learning-related resources.

Together, these files and resources form the technical basis of the current experimental AI Shadow implementation.

The distinction between the historical telemetry database and other project databases is important. The presence of separate CEPA-related databases within AdBuster does not, by itself, establish that AI Shadow uses them as data sources.

The implementation described here should be understood in terms of the specific files and data resources identified above, rather than as an assumption that every AdBuster research component shares the same data pipeline.

## 5. Relationship With AI Behavior Lab

![AI Behavior Lab](https://github.com/AdBusterOfficial/Adbuster--WinApp/raw/refs/heads/main/docs/ai-shadow/AI_Behavior_Lab.png)

AI Behavior Lab is the research and development environment associated with this work.

It provides the working environment in which AI Shadow functionality, behavioural observations and experimental approaches are investigated.

The current laboratory implementation includes a visual monitoring interface that presents:

- The active program decision.
- The AI Shadow prediction.
- A comparison between both results.
- Prediction confidence values.
- Locally stored user feedback.

The distinction between the research environment and the research concept is important:

- **AI Behavior Lab** — the research program and development environment.
- **AI Shadow** — the experimental concept and implementation focused on system behaviour observation, learning and prediction.
- **AdBuster 3.0 NEXT** — the broader project within which this research takes place.

These names describe different levels of the research structure and should not be used interchangeably.

AI Behavior Lab may support experiments involving AI Shadow without implying that every laboratory activity belongs to the AI Shadow concept.

## 6. Research Methodology

The development of AI Shadow follows an evidence-based research process.

The current implementation provides an experimental basis for this process through telemetry collection, model training, prediction and comparison.

The broader research methodology includes:

1. Defining the research question.
2. Identifying the relevant system or component behaviour.
3. Collecting or examining available operational observations.
4. Reconstructing relevant behavioural sequences.
5. Identifying possible recurring patterns or deviations.
6. Formulating an architectural hypothesis.
7. Developing isolated experimental implementations where appropriate.
8. Comparing expected and observed behaviour.
9. Documenting evidence, uncertainty and limitations.
10. Revising architectural assumptions according to experimental findings.

An important principle is that an experimental result should not automatically be interpreted as proof of a general system capability.

Each conclusion should be supported by identifiable evidence.

The research should also distinguish between an observed correlation and an established relationship between system behaviours.

Model training fidelity should not be treated as independent evidence of predictive reliability. Evaluation on data not used during training is necessary to establish how well the model generalises.

## 7. Evidence and Implementation Classification

To maintain technical accuracy, documentation distinguishes between the following categories:

| Classification | Meaning |
|---|---|
| Research Hypothesis | An idea requiring investigation |
| Proposed Architecture | A suggested structural approach |
| Experimental Implementation | A mechanism being tested |
| Observed Behaviour | Behaviour recorded during an experiment |
| Verified Behaviour | Behaviour confirmed through reproducible testing |
| Implemented Component | Functionality confirmed in the actual source code |

The current AI Shadow implementation contains experimental functionality including:

- Historical telemetry reading.
- Feature preparation for model training and prediction.
- Random Forest behaviour-policy training.
- Separate storage of the trained Shadow model.
- Prediction of historical decision categories.
- Visual comparison between program decisions and Shadow predictions.
- Local storage of user feedback.

These capabilities establish the existence of an implemented experimental research component.

They do not establish that all broader research objectives have been implemented or validated.

A documented observation does not, by itself, establish that a proposed analytical mechanism has been implemented or validated.

## 8. Relationship With CEPA Logic

CEPA Logic (Contextual Event Pattern Analysis) is a separate research concept within the broader AdBuster development work.

Although both concepts may work with information originating from the same system, their analytical objectives and responsibilities remain distinct.

The purpose of this separation is to avoid developing two overlapping concepts that attempt to perform the same analytical function.

### 8.1 CEPA Logic — Event and Context Analysis

CEPA Logic focuses on the analysis of events and their surrounding context.

Its research direction includes:

- Identifying and analysing events and event patterns.
- Examining contextual information associated with events.
- Investigating the significance of events within a particular context.
- Evaluating whether a system response is justified.
- Examining conditions that influence the interpretation of an event.

The central research question of CEPA Logic is:

**"What does an event mean in its context, and is a response justified?"**

CEPA Logic investigates the relationship between an event, its context and the appropriateness of a possible response.

### 8.2 AI Shadow — System Behaviour Analysis

AI Shadow focuses on observing and analysing how a system and its components behave over time.

Its research direction includes:

- Observing system and component behaviour.
- Reconstructing operational sequences.
- Examining changes in system states.
- Identifying recurring behavioural patterns.
- Comparing expected and observed system behaviour.
- Investigating unexpected behavioural changes.
- Documenting behavioural evidence and uncertainty.

Its current experimental implementation adds behaviour-policy learning and prediction based on historical AdBuster telemetry and existing program decisions.

The central research question of AI Shadow is:

**"How is the system behaving, how does that behaviour change, and what can be established from the available evidence?"**

AI Shadow investigates system operation rather than determining the contextual meaning of an event or deciding whether a response is justified.

### 8.3 Separation of Responsibilities

The distinction between these concepts is maintained at the architectural level.

| Area | CEPA Logic | AI Shadow |
|---|---|---|
| Primary focus | Events and their context | System and component behaviour |
| Main subject | Events and event patterns | Operational sequences and state changes |
| Analytical objective | Contextual interpretation | Behavioural observation, learning and prediction |
| Main question | What does an event mean? | How is the system behaving? |
| Response justification | Within its research scope | Not its primary responsibility |
| Behaviour over time | In relation to event context | In relation to system operation |
| Evidence | Contextual event information | Operational and behavioural observations |

AI Shadow does not duplicate CEPA Logic's contextual interpretation or evaluation of response justification.

Similarly, CEPA Logic should not automatically be assumed to perform the system-wide behavioural observation and reconstruction investigated by AI Shadow.

### 8.4 Potential Information Exchange

The two research directions may use some of the same recorded information.

For example:

- AI Shadow analyses recorded system behaviour and compares predictions with existing program decisions.
- CEPA Logic independently examines the meaning of relevant events and their surrounding context.

The current Shadow model uses historical CEPA/AUTO decisions as reference labels during training.

This represents a data relationship: existing program decisions provide examples from which the Shadow model learns.

It does not establish that CEPA Logic and AI Shadow share a decision mechanism or that one controls the other.

Further information exchange between the two research directions remains a possible research consideration, not an established technical integration.

No formal communication interface or permanent architectural dependency is currently defined.

The existence of shared information does not mean that the two concepts must become one system.

### 8.5 Architectural Independence

AI Shadow and CEPA Logic are treated as independent research concepts with separate analytical responsibilities.

Any future integration should be considered only when research demonstrates a clear technical benefit.

Such integration would require:

- A defined purpose.
- Clearly separated responsibilities.
- Identifiable information exchanged between the concepts.
- Evidence that integration improves the overall architecture.
- No unnecessary duplication of analytical functions.

Until such evidence exists, architectural independence remains the appropriate research position.

## 9. Current Limitations

The current AdBuster 3.0 NEXT codebase contains an implemented experimental version of AI Shadow.

The following limitations define the current scope of the implementation:

- The behaviour-policy model learns from historical telemetry and existing CEPA/AUTO decision labels.
- The current model uses Random Forest to predict one of four decision categories: HOLD, VOLUME_DOWN, VOLUME_UP or WAIT.
- The reported training fidelity is calculated on the same samples used during training. It does not establish predictive performance on unseen data.
- The visual monitoring interface compares the active program decision with the AI Shadow prediction for the latest available telemetry sample.
- The comparison indicates agreement or difference; it does not independently establish which decision is correct.
- User feedback is stored locally in a separate database but is not currently used by the demonstrated training process.
- The broader research objectives, including detailed behavioural sequence reconstruction, comprehensive temporal pattern analysis and systematic deviation analysis, extend beyond the current implementation.
- The model is stored separately from the live ad detection model.
- The reviewed Shadow modules do not contain a direct path for issuing TV control commands.
- The broader architecture and analytical capabilities have not been independently validated.
- No formal architectural integration with CEPA Logic has been established, although historical CEPA/AUTO decisions are used as training reference labels.
- No production-readiness claim is made.

These limitations define the boundaries of the current experimental implementation and the areas requiring further research.

## 10. Open Research Questions

The following questions should guide subsequent work:

1. What specific system behaviours should AI Shadow observe?
2. What information is necessary to reconstruct operational sequences?
3. How can meaningful behavioural patterns be distinguished from coincidental similarities?
4. How should changes in system states be represented and analysed?
5. How should expected and observed behaviour be compared?
6. What evidence is necessary to establish a meaningful behavioural deviation?
7. How should uncertainty in behavioural observations be documented?
8. How can behavioural analysis remain independent of operational control?
9. How should AI Shadow maintain its separation from CEPA Logic's contextual event analysis?
10. Could information exchange between the two concepts provide a measurable technical benefit?
11. How well does the behaviour-policy model perform on telemetry samples not used during training?
12. Can locally collected user feedback provide a reliable basis for a future evaluation or training process?
13. What evidence would justify developing AI Shadow as a separate, more extensive software component?

These questions should be addressed progressively rather than resolved through assumptions.

## 11. Proposed Development Direction

The next stage should concentrate on evaluating the existing experimental implementation and establishing its broader research boundaries.

**Stage 1 — Implementation Review**

Review the existing behaviour-policy model, training process, prediction mechanism, monitoring interface and feedback storage.

**Stage 2 — Evaluation**

Examine prediction quality using data not included in the training process. Investigate agreement and disagreement between program decisions and Shadow predictions.

**Stage 3 — Architectural Investigation**

Identify which additional observation, sequence reconstruction and behavioural analysis capabilities would provide a meaningful research benefit.

**Stage 4 — Evidence Collection**

Document operational observations, behavioural comparisons, limitations and reproducible results.

**Stage 5 — Architectural Revision**

Update the proposed architecture according to experimental findings and establish whether further development is justified.

Progression between stages should depend on research results rather than predetermined completion dates.

## 12. Documentation Principles

All future AI Shadow documentation should follow these principles:

- Do not present hypotheses as established facts.
- Do not describe proposed functionality as implemented.
- Keep experimental results separate from architectural assumptions.
- Identify dependencies only when technically established.
- Document unsuccessful experiments as well as successful ones.
- Distinguish between observed behaviour and verified behaviour.
- Document uncertainty and limitations.
- Preserve the distinction between AI Behavior Lab, AI Shadow and the wider AdBuster project.
- Maintain a clear separation between AI Shadow's system behaviour analysis and CEPA Logic's contextual event analysis.
- Do not introduce overlapping responsibilities without a documented technical justification.
- Distinguish training results from independent model evaluation.
- Do not interpret prediction agreement as proof that a decision is correct.

The documentation should evolve alongside the research and reflect the actual state of the implementation.

## 13. Conclusion

AI Shadow has progressed beyond an architectural concept and exists as an implemented experimental research component within AdBuster 3.0 NEXT.

The current implementation includes a Random Forest behaviour-policy model, a separate training process, a prediction mechanism and a dedicated visual monitoring interface.

It uses historical AdBuster telemetry and existing CEPA/AUTO decisions as reference data for learning and behavioural comparison.

The implementation is supported by identifiable project components, including `behavior_policy.py`, `train_behavior_shadow.py`, `behavior_lab.py`, `telemetry.py`, the `ML/` directory and the historical telemetry database `data/session.sqlite3`.

The AI Behavior Lab interface presents the active program decision alongside the Shadow prediction, allowing agreement and differences to be examined. User feedback can also be recorded locally for subsequent research.

The reviewed Shadow modules do not contain a direct path for issuing TV control commands. Their predictions remain separate from the active program's operational decisions.

The implementation provides a working experimental foundation for further research into system behaviour, behavioural prediction and the relationship between observed and expected operation.

Further research is required to evaluate prediction quality on unseen data, examine the usefulness of collected user feedback and establish the reliability and scope of broader behavioural analysis.

The architectural distinction between AI Shadow and CEPA Logic remains fundamental: AI Shadow investigates system behaviour through observation, learning and prediction, while CEPA Logic focuses on contextual event interpretation and whether a response is justified.

---

**Document Status:** Internal Research Working Draft  
**Version:** 0.5  
**Last Updated:** December 2026

*This document records an evolving research direction and an implemented experimental component. It is not an official specification of a completed or production-ready software component.*
