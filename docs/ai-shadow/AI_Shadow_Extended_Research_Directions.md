# AI Shadow — Extended Research Directions

**Research Status:** Experimental Research and Ongoing Investigation  
**Project:** AdBuster 3.0 NEXT  
**Research Environment:** AI Behavior Lab  
**Document Type:** Internal Research Working Draft  
**Author:** D.P-G  
**Date:** December 2026

---

## 1. Purpose of This Document

This document extends the research framework presented in *AI Shadow — Architecture and Research*.

Its purpose is to examine the research context surrounding AI Shadow, identify possible areas for further investigation and distinguish documented information from assumptions that still require verification.

The document is based on available AdBuster project materials, technical documentation, research notes, LinkedIn publications, source-code examination and the results of an internal document search and synthesis process.

The available material provides evidence of an ongoing research environment involving AdBuster, CEPA Logic and AI Behavior Lab.

Importantly, an initial experimental software implementation of AI Shadow has also been identified in the AdBuster 3.0 NEXT research code.

However, this implementation represents a limited experimental starting point. It does not establish a complete behavioural analysis system or validate all the broader research directions discussed in this document.

For this reason, the following sections distinguish between:

- Information supported by available documentation and source code.
- Experimentally implemented mechanisms.
- Research interpretations derived from available evidence.
- Proposed directions requiring further investigation.

The objective is to develop the research understanding of AI Shadow without presenting unverified mechanisms as existing functionality.

## 2. Research Sources and Their Significance

The initial investigation identified 30 text fragments from 27 sources.

The available material included:

- Technical documentation.
- README files.
- Internal working drafts.
- PDF project documentation.
- LinkedIn research publications.
- AI Behavior Lab references.
- AdBuster technical overviews.
- Available experimental source code.

The source collection included the following particularly relevant materials.

### 2.1 AI Behavior Lab Documentation

The available document titled *AI Behavior Lab* contains a demonstration reference associated with AdBuster PRO.

It establishes a documented connection between the AI Behavior Lab name and the AdBuster research environment.

However, the available demonstration page does not provide sufficient technical detail to establish the complete internal architecture, analytical mechanisms or operational capabilities of AI Shadow.

The source-code investigation provides additional evidence of an initial experimental implementation, but further documentation is required to establish its broader architectural role.

### 2.2 AdBuster Technical Documentation

The AdBuster documentation provides the wider technical context in which the research takes place.

Relevant materials include:

- AdBuster Engine Technical Overview.
- AdBuster 2.0 PRO Technical Project Monograph.
- AdBuster project documentation.
- README and development materials.

These sources help establish the existing system architecture and distinguish implemented functionality from proposed research concepts.

They should not automatically be interpreted as documentation of AI Shadow itself.

### 2.3 CEPA Logic Working Materials

The working document *From Detection Flags to Decisions: Reading the AdBuster PRO Logs* examines experimental observations and the relationship between machine-learning detection and CEPA Logic.

It provides an important example of research into how information moves through different analytical and decision-related stages.

The document describes an experimental dataset containing 60,495 recorded observations across 22 data fields, collected between 25 and 27 October 2026.

Its subject is the examination of recorded information and the relationship between detection and subsequent processing.

This material is relevant to understanding the wider research environment, but its findings should not be attributed to AI Shadow.

The existence of a related telemetry dataset also does not establish that every previously documented dataset is used by the current AI Shadow training implementation.

### 2.4 Research Publications and Working Notes

The LinkedIn material titled *Behind the Research — What Happens Before Anything Gets Published* describes the existence of a wider collection of observations, questions, experiments, unsuccessful approaches, design decisions and technical notes.

This provides useful context for understanding the research process.

It also supports the need to preserve the distinction between unpublished working material, experimental results and established technical documentation.

### 2.5 Experimental Source-Code Evidence

The available AdBuster 3.0 NEXT source code provides additional evidence that AI Shadow has moved beyond the conceptual documentation stage.

The experimental module `behavior_policy.py` implements an initial behaviour-policy model using a RandomForest classifier.

The examined implementation:

- Reads historical telemetry from `data/session.sqlite3` in read-only mode.
- Uses previously recorded information for model training.
- Uses existing CEPA/AUTO decisions as teacher-derived labels.
- Keeps the resulting behaviour-policy model separate from the active advertisement detection model.
- Provides a `predict_shadow()` function returning a predicted action and associated probabilities.

This establishes the existence of an initial experimental prediction mechanism.

It does not establish independent decision-making, production readiness, validated prediction quality or integration into the active television-control process.

These limitations are important when interpreting the research significance of the implementation.

## 3. Research Interpretation of AI Behavior Lab

AI Behavior Lab should be understood as a research and development environment rather than as the name of a single completed software component.

Within this environment, different research concepts may be investigated independently.

AI Shadow is one of these concepts and already has an initial experimental implementation requiring further architectural and technical evaluation.

The available source material establishes a thematic connection between AI Behavior Lab and AdBuster PRO, while the source-code investigation provides additional evidence of experimental development.

However, the available information does not yet establish every relationship between the laboratory, AI Shadow and the wider project.

The following distinction is therefore maintained:

| Element | Research Position |
|---|---|
| AdBuster | The wider software development project |
| AdBuster PRO | Private experimental and research development environment |
| AI Behavior Lab | Research and development environment |
| AI Shadow | Independent experimental research component with an initial behaviour-policy implementation |
| CEPA Logic | Separate research concept focused on contextual event analysis |

These descriptions define the current research framework. They do not establish undocumented technical dependencies or formal integration.

## 4. Potential Research Significance of AI Shadow

The available materials and initial source-code implementation justify further investigation into how AI Shadow could contribute to understanding system behaviour.

At this stage, its potential value should be examined through research questions rather than assumed capabilities.

The distinction between existing implementation and future research is particularly important.

### 4.1 System Behaviour Observation

Investigate what information is necessary to understand the behaviour of individual system components.

The current implementation uses previously recorded telemetry rather than directly controlling or modifying the active system.

Questions include:

- What operational information is available?
- Which component activities can be observed through existing telemetry?
- Which information is missing?
- How can observations be distinguished from assumptions?
- What additional instrumentation would be necessary?

The purpose is to establish a reliable basis for subsequent behavioural analysis.

### 4.2 Behavioural Sequence Reconstruction

Investigate whether recorded observations can be organised into meaningful operational sequences.

Questions include:

- Can the order of component activities be reconstructed?
- Can changes in operational states be identified?
- How should incomplete sequences be represented?
- What evidence is necessary to establish relationships between activities?

This direction concerns the reconstruction of system operation rather than contextual interpretation of external events.

It remains a proposed research direction and should not be confused with functionality already established by the current prediction model.

### 4.3 Behavioural Change Investigation

Examine how system behaviour may change during repeated operation or under different experimental conditions.

Questions include:

- Does a component behave consistently across repeated tests?
- Are changes temporary or persistent?
- Can recurring variations be identified?
- What evidence is necessary to distinguish a meaningful change from normal variation?

The current implementation provides a starting point for investigating relationships in historical telemetry, but does not independently establish a complete behavioural change detection mechanism.

### 4.4 Evidence-Based Behavioural Analysis

Investigate how conclusions about system behaviour can be supported by traceable observations.

Questions include:

- Which conclusions are directly supported by recorded information?
- Which conclusions depend on interpretation?
- How should incomplete evidence be documented?
- How can research results be reproduced?
- How can predictions be evaluated against observations not used during training?

This direction is particularly important for preventing experimental assumptions from becoming undocumented technical claims.

## 5. Relationship Between AI Shadow and Existing AdBuster Research

AI Shadow should be investigated in the context of existing AdBuster research without automatically inheriting the responsibilities of existing components.

The AdBuster materials provide information about audio analysis, detection mechanisms, system behaviour and experimental decision processes.

The existing telemetry also provides a source of historical information that can be used for separate behavioural-policy experiments.

The current AI Shadow implementation demonstrates one such approach: learning from historical telemetry using existing CEPA/AUTO decisions as teacher-derived labels.

However, the existence of a particular function in AdBuster does not prove that AI Shadow implements or controls that function.

Further investigation should establish:

- Which existing AdBuster components produce information potentially relevant to AI Shadow.
- Which information can be observed without changing existing system behaviour.
- Whether behavioural analysis requires additional instrumentation.
- How experimental predictions can be compared with existing program decisions.
- Whether a separate analytical component would provide measurable benefits.
- How the model can be evaluated using data not included in its training process.

The current implementation should remain separate from the active detection model and operational control mechanisms.

Any proposed connection must be supported by technical evidence.

## 6. Relationship With CEPA Logic

AI Shadow and CEPA Logic should retain separate research responsibilities.

Their relationship should be understood through the distinction between system behaviour analysis and contextual event analysis.

### 6.1 AI Shadow

The research focus of AI Shadow is:

- System and component behaviour.
- Historical operational information.
- Behaviour-policy prediction.
- Relationships between recorded system states and actions.
- Behavioural consistency and variation.
- Evidence supporting observations about system operation.

Its current experimental implementation investigates whether a separate model can learn patterns from historical telemetry and reproduce action classifications derived from existing CEPA/AUTO decisions.

Its central research question is:

**How does the system behave, and what can be established or predicted from its observed behaviour?**

### 6.2 CEPA Logic

CEPA Logic (Contextual Event Pattern Analysis) investigates:

- Events and event patterns.
- Contextual information.
- The significance of events.
- Relationships between events and their context.
- Whether a possible system response is justified.

Its central research question is:

**What does an event mean in its context, and is a response justified?**

### 6.3 Maintaining the Boundary

The distinction is important because system behaviour and event meaning are different analytical subjects.

AI Shadow should not duplicate CEPA Logic's contextual interpretation or response justification.

CEPA Logic should not automatically be assigned responsibility for reconstructing system-wide operational behaviour.

The current AI Shadow model uses existing CEPA/AUTO decisions as training labels. This is a learning relationship, not evidence that AI Shadow performs CEPA's contextual analysis independently.

Some recorded information may be relevant to both research directions, but this does not establish a shared analytical mechanism or formal integration.

AI Shadow should remain an experimental analytical component rather than becoming another active decision-making authority within AdBuster.

## 7. Research Opportunities Emerging From the Existing Material

The current documentation and experimental implementation suggest several opportunities for further investigation.

These are proposed research opportunities, not confirmed AI Shadow capabilities.

### 7.1 Connecting Observations With System Behaviour

Investigate whether existing AdBuster observations can provide sufficient information to reconstruct component behaviour.

The research should identify which information is already available and which additional observations would be necessary.

### 7.2 Distinguishing Detection From Interpretation

Examine how a recorded detection signal differs from a conclusion about system behaviour.

A detection result, an observed operational change, a model prediction and an interpretation of an event should not be treated as interchangeable.

This distinction is important when examining the relationship between AdBuster, AI Shadow and CEPA Logic.

### 7.3 Establishing Behavioural Evidence

Investigate how recorded information can support claims about operational behaviour.

Potential requirements include:

- Identifiable observation sources.
- Consistent timestamps.
- Clear separation between measured and inferred information.
- Reproducible experiments.
- Documented limitations.
- Independent evaluation of model predictions.

### 7.4 Understanding Relationships Between Components

Examine whether information about multiple components can be compared to identify operational relationships.

Any apparent relationship should be treated as an observation requiring verification rather than immediate proof of causation.

### 7.5 Evaluating Behaviour-Policy Predictions

The existing RandomForest implementation provides an initial opportunity to investigate how historical operational decisions can be reproduced by a separate model.

Further research should examine:

- Prediction consistency.
- Differences between predicted and recorded actions.
- Performance on previously unseen data.
- The influence of training-data composition.
- The limitations of using CEPA/AUTO decisions as teacher-derived labels.

An important question is whether the model learns generalisable behavioural patterns or primarily reproduces the decision patterns contained in its training data.

Training-set accuracy alone cannot answer this question.

### 7.6 Preserving the Research History

The existing collection of working drafts, technical notes and experimental materials provides an opportunity to document how the concept develops.

Future research should preserve:

- Original research questions.
- Experimental assumptions.
- Changes in architectural thinking.
- Successful and unsuccessful approaches.
- Evidence supporting revised conclusions.
- Changes between experimental implementations.

This can help maintain continuity between early research and later technical implementation.

## 8. Proposed Research and Validation Process

Further investigation should follow a controlled and evidence-based process.

A proposed sequence is:

1. Identify a specific question concerning system behaviour.
2. Locate relevant existing AdBuster documentation or experimental data.
3. Establish what information is actually available.
4. Identify missing observations or technical requirements.
5. Define an isolated experiment where appropriate.
6. Record the observed results.
7. Compare observations with the original hypothesis.
8. Separate training results from independent evaluation results.
9. Document uncertainty and alternative explanations.
10. Determine whether the research question has been answered.
11. Update the documentation according to the evidence.

For the existing behaviour-policy model, validation should distinguish between:

- Training-set performance.
- Performance on data excluded from training.
- Agreement with existing CEPA/AUTO decisions.
- Actual system behaviour observed during experiments.

These are different measurements and should not be treated as equivalent.

Research conclusions should be classified as:

| Classification | Meaning |
|---|---|
| Documented | Present in an identifiable project source |
| Implemented | Present in the examined source code |
| Observed | Recorded during an experiment |
| Supported | Consistent with available evidence |
| Proposed | Suggested for future investigation |
| Unverified | Requires additional evidence |
| Rejected | Not supported by the investigation |

This classification should be used consistently in future AI Shadow research.

## 9. Limitations of the Current Research Synthesis

The initial document search and synthesis identified relevant material, but its methodology has important limitations.

The search used deterministic rule-based synthesis without an additional language model.

It identified 30 fragments from 27 sources.

The results provide a useful starting point for locating relevant material, but they do not constitute a complete technical analysis.

In particular:

- Shared terminology does not prove that two documents describe the same mechanism.
- Similar document names do not establish that their contents are identical.
- A thematic relationship does not establish an architectural dependency.
- The search did not automatically resolve contradictions.
- The presence of a topic in a source does not establish that the corresponding functionality exists in software.
- Results depend on the documents imported into the research environment and their current versions.
- Document synthesis does not replace direct source-code examination.
- The existence of an experimental implementation does not establish its reliability or general applicability.

The identified relationships therefore require examination of the original documents and relevant source code.

The current synthesis should be treated as a research navigation aid rather than final technical verification.

## 10. Outstanding Research Questions

The following questions remain open:

1. What is the precise intended technical role of AI Shadow within AdBuster 3.0 NEXT?
2. Which AI Shadow mechanisms have already been experimentally implemented?
3. Which existing AdBuster data sources could support further research?
4. What information is necessary to reconstruct system behaviour?
5. Does AI Shadow require separate observation or recording mechanisms?
6. How should observed behaviour be distinguished from inferred behaviour?
7. How well does the current behaviour-policy model generalise to previously unseen data?
8. How should prediction differences between AI Shadow and existing CEPA/AUTO decisions be interpreted?
9. What technical boundaries should separate AI Shadow from existing AdBuster components?
10. What information, if any, could be exchanged with CEPA Logic without duplicating responsibilities?
11. Which experiments would provide the strongest evidence for the concept?
12. What would justify developing AI Shadow further as an independent software component?

These questions require examination of source documentation, actual implementations and experimental results.

## 11. Proposed Next Research Steps

The next stage should concentrate on improving the evidence base and evaluating the existing experimental implementation.

**Step 1 — Source Verification**

Examine the original AI Behavior Lab materials and identify any additional documentation specifically describing AI Shadow.

**Step 2 — Technical Mapping**

Compare relevant AdBuster documentation with the actual available implementation to establish which mechanisms exist and which remain conceptual.

**Step 3 — Implementation Review**

Examine the behaviour-policy training process, historical telemetry inputs, teacher-derived labels, prediction outputs and separation from the active AdBuster detection model.

**Step 4 — Research Gap Identification**

Identify the information and technical mechanisms that are still missing.

**Step 5 — Controlled Experiments**

Define experiments that can test specific AI Shadow research hypotheses, particularly prediction quality on data excluded from training.

**Step 6 — Documentation Update**

Record verified findings separately from proposed mechanisms and unresolved questions.

Progress should depend on evidence rather than assumptions or predetermined completion dates.

## 12. Conclusion

The research materials provide the conceptual background for AI Shadow, while the reviewed AdBuster 3.0 NEXT source code confirms that an initial experimental implementation already exists.

The examined implementation includes a separate RandomForest-based behaviour-policy model that reads historical telemetry from `data/session.sqlite3` in read-only mode and uses existing CEPA/AUTO decisions as teacher-derived training labels.

The model provides an experimental prediction mechanism through `predict_shadow()`, returning a predicted action and associated probabilities.

This establishes a practical starting point for investigating whether a separate model can learn behavioural patterns from previously recorded system information.

However, several important limitations remain.

The current implementation does not establish:

- Independently validated prediction accuracy.
- Generalisation to previously unseen data.
- An autonomous decision-making mechanism.
- Direct control of television volume or Broadlink IR commands.
- Modification of the active advertisement detection model.
- An established feedback-driven retraining process.
- A complete system-wide behavioural analysis architecture.

The available feedback-storage mechanism should also be treated separately from model training until a technical connection is demonstrated.

The next research stage should focus on evaluating prediction quality using data not included in training, examining differences between predicted and existing program decisions, and documenting the relationship between recorded observations and actual system behaviour.

AI Shadow therefore occupies a distinct position within AdBuster 3.0 NEXT: it is an experimental research component investigating behaviour-policy prediction from historical telemetry, rather than an alternative operational decision engine.

Its development should preserve the distinction between behavioural observation and prediction on one side, and contextual interpretation and decision-making by CEPA Logic on the other.

The broader research directions presented in this document remain open areas of investigation and should be considered established capabilities only when supported by implementation and experimental evidence.

---

**Document Status:** Internal Research Working Draft  
**Version:** 0.2  
**Last Updated:** December 2026

*This document presents research interpretations, experimentally implemented mechanisms and proposed directions based on currently available project materials and source-code examination. It does not claim that unverified AI Shadow mechanisms have been implemented or validated.*
