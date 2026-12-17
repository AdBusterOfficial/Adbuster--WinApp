
![AdBuster AI Shadow](./AdBuster%20AI%20Shadow.png)

# AI Shadow

### Architecture and Research

**Research Status:** Experimental Implementation and Ongoing Research  
**Project:** AdBuster 3.0 NEXT  
**Research Environment:** AI Behavior Lab  
**Document Type:** Internal Research Documentation  
**Author:** D.P-G  
**Date:** December 2026

---

## Overview

AI Shadow is an experimental research component being developed within the AdBuster 3.0 NEXT project.

The research investigates whether a separate behaviour-policy model can learn patterns from previously recorded system telemetry and predict behaviour based on historical operational decisions.

An initial experimental implementation already exists in the AdBuster NEXT research code.

The current implementation uses a RandomForest model trained on historical telemetry, with existing CEPA/AUTO decisions serving as teacher-derived labels.

AI Shadow operates as a separate experimental analytical mechanism. It does not replace the active advertisement detection model, assume CEPA Logic responsibilities or directly control television operations.

Its architecture, prediction quality and potential future applications remain under investigation.

## Research Objectives

The current research focuses on:

- System behaviour observation.
- Analysis of historical operational telemetry.
- Experimental behaviour-policy modelling.
- Identification of recurring behavioural patterns.
- Prediction of actions based on previously recorded information.
- Comparison between model predictions and existing program decisions.
- Separation of behavioural analysis from operational control.
- Evidence-based evaluation of proposed mechanisms.

These objectives include both existing experimental implementation and areas requiring further investigation.

## Research Environment

AI Shadow research is associated with **AI Behavior Lab**, the research and development environment used to investigate behavioural analysis and experimental AI mechanisms.

The distinction is:

- **AI Behavior Lab** — research and development environment.
- **AI Shadow** — experimental behaviour-policy research component.
- **AdBuster 3.0 NEXT** — broader software development and experimental research project.
- **CEPA Logic** — separate research concept focused on contextual event analysis.

These elements have distinct responsibilities. Their association does not imply that they share the same analytical mechanisms.

## Experimental Implementation

The current AI Shadow implementation includes an initial behaviour-policy model.

The examined implementation:

- Uses a RandomForest classifier.
- Reads historical telemetry from `data/session.sqlite3` in read-only mode.
- Uses existing CEPA/AUTO decisions as teacher-derived training labels.
- Produces experimental action predictions through `predict_shadow()`.
- Returns predicted actions and associated probabilities.
- Maintains a separate model file rather than replacing the active advertisement detection model.

The current implementation provides a starting point for investigating whether historical system behaviour can be modelled independently.

It does not establish independently validated prediction accuracy, autonomous decision-making or operational control.

User-feedback storage is also treated as a separate mechanism until its direct relationship with model training is technically demonstrated.

## Relationship with CEPA Logic

AI Shadow and CEPA Logic address different research questions.

**AI Shadow investigates system behaviour:**

- What behaviour has been recorded?
- What patterns can be learned from historical telemetry?
- What action might the separate model predict?

**CEPA Logic investigates contextual event analysis:**

- What does an event mean in its context?
- How should event patterns be interpreted?
- Is a possible system response justified?

AI Shadow uses existing CEPA/AUTO decisions as training labels in its current experimental implementation.

This does not mean that AI Shadow independently performs CEPA contextual analysis or replaces its decision-making responsibilities.

## Documentation

| Document | Description |
|---|---|
| [Architecture and Research](AI_Shadow_Architecture.md) | Main architectural research document describing the AI Shadow concept, its position within AdBuster 3.0 NEXT and its architectural boundaries. |
| [Extended Research Directions](AI_Shadow_Extended_Research_Directions.md) | Extended research document covering the experimental implementation, behavioural analysis, prediction evaluation, research limitations and proposed future investigations. |

## Research Principles

The project follows several principles:

1. Experimental concepts must remain distinguishable from implemented functionality.
2. Architectural proposals must not be presented as verified capabilities.
3. Model predictions must be distinguished from actual system behaviour.
4. Existing CEPA Logic responsibilities must remain separate.
5. Research conclusions should be supported by traceable evidence.
6. Training results must not be treated as independent validation.
7. Limitations and unresolved questions must be documented.
8. Further development should follow experimental findings.

## Current Status

AI Shadow has progressed beyond the initial conceptual research stage.

An initial experimental behaviour-policy implementation exists and provides a basis for further investigation using historical AdBuster telemetry.

However, its prediction quality, generalisation to previously unseen data and potential practical applications still require systematic evaluation.

AI Shadow is not a finished or production-ready software system. It does not currently replace existing AdBuster decision mechanisms or directly issue operational television-control commands.

Its further development remains dependent on experimental evidence and architectural evaluation.

---

**Document Version:** 0.2  
**Status:** Internal Research Documentation  
**Last Updated:** December 2026

*This repository section documents an evolving experimental research component. It distinguishes existing implementation from proposed mechanisms and does not claim that unverified capabilities have been implemented or validated.*
