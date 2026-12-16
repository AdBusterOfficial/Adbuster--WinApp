<img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/AdBuster_CEPA_logo.png" alt="AdBuster CEPA Logo" width="650">

# AdBuster 2.0
## Technical Project Monograph

**Architecture, Audio Analysis, CEPA, Machine Learning and Prototype Development**

Windows experimental prototype | Separate private PRO research version  
English edition | December 2026

Technical documentation and research overview.

**D.P-G / AdBuster Development Team**

---

# Introduction

## Scope of this publication

This monograph consolidates the project documentation supplied by the author. It describes the AdBuster 2.0 public experimental prototype and distinguishes it from the separate private AdBuster PRO research and development environment.

It also examines related research materials concerning CEPA Logic, Hybrid Engine v13 and the experimental AD Detector.

These development tracks are related but should not be treated as interchangeable versions of one released application.

This is an explanatory technical publication, not a user manual, independent benchmark, warranty, source-code audit or replacement for the applicable licenses.

# Aim, Questions and Method

This monograph examines how AdBuster connects acoustic observation of television audio to a decision about a possible volume correction. It also explains the intended role of CEPA between signal analysis, machine learning and infrared actuation.

It addresses three questions:

1. Which functional layers can turn an audio measurement into a constrained command to a television?
2. What role does CEPA perform beyond AD/NORMAL classification, and which architectural characteristics can reasonably be identified as potential differentiators?
3. What do the available documents, package information, logs and screenshots establish about development status, and what remains unverified?

The method is a critical analysis of project documents supplied by the author, including the README, package inventory, architecture descriptions, licenses, laboratory materials, reports, logs and screenshots.

Statements are distinguished by evidence status:

- Files and components listed in a package.
- Features described in project documentation.
- Observations visible in individual logs or screenshots.
- Experimental results reported in research materials.
- Concepts illustrated in diagrams but not independently verified in implementation.

This is documentary analysis, not a source-code audit, systematic literature review or independent experiment.

# Project Summary

AdBuster is an experimental Windows project investigating whether television volume fluctuations can be monitored acoustically and addressed through limited external infrared volume adjustments.

The public AdBuster 2.0 prototype explores this approach using a computer microphone to observe sound levels in the room.

When configured with a compatible Broadlink device, the system can use infrared commands to adjust television volume.

The wider project combines research into:

- Real-time audio analysis.
- Acoustic pattern detection.
- Contextual decision-making.
- CEPA Logic.
- Machine-learning components.
- Infrared device integration.
- Behavioural stability and reaction constraints.

These areas represent different stages of implementation and research.

AdBuster 2.0 is an experimental prototype, not a finished consumer product. AdBuster PRO is a separate private research and development version.

The project does not claim that its algorithms understand television content in the human sense. Terms such as AI and human-like behaviour describe design objectives rather than demonstrated consciousness or semantic understanding.

# Problem and Prototype Objective

Viewers may experience noticeable changes in perceived loudness between television programmes, dialogue, music and commercials.

AdBuster investigates whether a nearby Windows computer can monitor television sound through a microphone and make limited volume corrections through an external infrared transmitter.

The prototype does not analyse video, subtitles or a broadcaster's digital stream.

It observes the acoustic signal reaching the microphone.

Consequently, it does not identify advertisements through their meaning or visual content. Instead, it examines numerical audio measurements and patterns that may be associated with advertisement-like behaviour or unusual changes in loudness.

The objective is practical and exploratory:

To combine acoustic observation, pattern analysis and constrained decision-making in an experimental volume-control system.

Actual behaviour depends on microphone characteristics, room acoustics, television settings, software configuration and the compatible Broadlink device.

# Project Versions and Scope

The project documentation describes several development tracks. They must be distinguished to avoid attributing experimental or private functionality to the public prototype.

- **Early proof of concept** — the project README retrospectively describes an initial rough script developed on older hardware, without a graphical interface, machine learning, CEPA or visualisation. The available documentation does not establish a precise release date.

- **Public AdBuster 2.0** — an experimental Windows prototype intended for external evaluation. Its public distribution and documentation describe a limited implementation of the audio-monitoring and volume-control concept. It should not be confused with the complete private PRO research environment.

- **AdBuster PRO** — a separate private laboratory and research version used for more extensive development, experimentation and investigation of additional architecture and control mechanisms. It is not the public AdBuster 2.0 release.

- **CEPA Core** — the limited CEPA-related architecture described for the public prototype. Its presence does not establish that the full CEPA Logic concept is implemented.

- **Full CEPA Logic v2** — a more extensive conceptual and research architecture described in separate project documentation. It should not automatically be attributed to the public 2.0 prototype.

- **Hybrid Engine v13** — a separate laboratory development track documented in the research materials. Its architecture, settings and experimental results belong to that track.

- **Experimental AD Detector** — a separate machine-learning research component documented outside the public AdBuster 2.0 package.

This distinction is important because the repository contains public documentation, historical material, private research descriptions and experimental development records.

A feature described in a laboratory report is not necessarily included in the public prototype.

Likewise, a diagram describing full CEPA Logic does not prove that every illustrated mechanism is present in AdBuster 2.0.

The project history is therefore best understood as a collection of related development milestones rather than a simple sequence in which every named research track replaces the previous one.

# System Architecture

At a functional level, AdBuster can be described through four cooperating areas.

These are architectural responsibilities rather than necessarily individual executable files.

1. **Audio input and analysis** — a microphone supplies audio samples. The application calculates numerical measurements and observes how they change over time.

2. **Classification and contextual interpretation** — machine-learning components may provide labels or cues about audio behaviour. CEPA-related logic is intended to interpret these observations in relation to context, history and reaction constraints.

3. **Application logic and safety** — determines whether the system should remain idle, wait, permit a correction or block an action because of operational limits.

4. **Infrared control** — the VolMaster service, documented as a local Flask server, forwards commands to a compatible Broadlink device, which transmits infrared signals to the television.

The number of executable files should not be confused with the number of logical architecture layers.

The functional process can be described as follows:

1. The microphone captures television sound in the room.
2. The audio engine calculates current levels and relevant measurements.
3. Machine-learning components, where enabled, provide classification results or supporting signals.
4. CEPA-related decision logic interprets changes in context and over time.
5. Application-level safeguards apply relevant limits.
6. VolMaster receives a local HTTP request and forwards the command to Broadlink.
7. Broadlink transmits an infrared signal to the television.
8. The microphone observes the resulting acoustic environment again.

This creates an acoustic observation loop.

It is important to distinguish this from direct television telemetry: the described architecture does not provide a digital readback of the television's actual volume setting.

The exact division of responsibilities varies between the public prototype and the separate research implementations.

# Audio Analysis and Loudness Patterns

Project documents describe numerical audio measurements including RMS, short-term changes, deviation, range, trends, spikes and stability.

These measurements describe characteristics of the acoustic signal. They do not transcribe speech or determine the semantic meaning of television content.

They can help identify whether the observed signal is:

- Increasing.
- Decreasing.
- Remaining relatively stable.
- Changing abruptly.
- Returning towards an earlier measurement range.

Different project documents describe different feature sets.

The acoustic research report discusses 29 features, including MFCC, Chroma, spectral centroid, bandwidth, RMS and ZCR.

Other Hybrid Engine materials describe a reduced four-feature set:

- RMS.
- STD.
- DELTA.
- RANGE.

These descriptions refer to different research stages and must not be combined into one universal model specification.

Project materials also use working categories such as AD, NORMAL, MUSIC and DIALOG, alongside concepts including drift, spike, stable zone and transition.

These labels describe intended signal-analysis categories. They do not guarantee correct identification of every type of television content.

# CEPA: Context and Decisions

CEPA stands for **Contextual Event Pattern Analysis**.

It is an original project concept developed to investigate how a system can interpret sequences of events and their context instead of reacting independently to every change in signal level.

A high audio measurement may represent a short sound effect, music, dialogue or a sustained change in loudness.

The numerical value alone does not determine the appropriate response.

CEPA is intended to consider additional information, including:

- Recent observation history.
- Changes over time.
- Stability and transitions.
- Repeated patterns.
- Available machine-learning results.
- Previous system actions.
- Reaction constraints and safety rules.

Conceptual materials describe possible outcomes such as VOL_DOWN, VOL_UP, PASS, delaying an action or blocking a response.

The exact capabilities depend on the implementation and development stage.

The public prototype and the more extensive private research architecture must remain separate when describing these functions.

The expression human-like behaviour is used in the project documentation as shorthand for design objectives such as ignoring insignificant fluctuations, avoiding excessive corrections and considering recent history.

It does not mean that CEPA is conscious or understands advertisements as a human viewer would.

## CEPA decision flow

<img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/docs/CEPA_diagram.png" alt="CEPA Diagram" width="650">

The diagram separates a No Event branch, which ends in PASS, from an event considered meaningful enough for further analysis.

The illustrated process includes ML confirmation, decision-making and possible infrared action.

Its central principle is that an acoustic change should not automatically become a volume command.

The diagram represents the intended conceptual architecture. It does not establish that every illustrated stage is implemented in the public AdBuster 2.0 prototype.

The following sections discuss the wider CEPA concept and its research architecture.

## 6.1 A classifier and CEPA answer different questions

A conventional classifier primarily answers:

Which class best matches the analysed feature window?

For example, AD or NORMAL.

Its output may be a classification label or probability.

However, this result alone does not determine whether the system should send a command to the television, how long it should wait or whether an earlier correction was sufficient.

CEPA addresses a different architectural question:

Which response should be permitted for an event in the current context?

It is intended to combine available observations with temporal information, system state and reaction constraints.

The conceptual separation is:

- **Machine Learning:** recognises patterns from features and training data.
- **CEPA:** interprets events and context over time and determines an appropriate response.
- **Application logic:** manages execution, cooldowns, anti-spam mechanisms and command limits.

This separation provides a clearer basis for investigating errors.

A classification error, an incorrect contextual decision and a failed infrared transmission are different problems and should be evaluated separately.

The architecture itself does not prove higher classification accuracy or guarantee that CEPA will prevent false reactions.

## 6.2 Context and events over time

A single audio measurement cannot describe an entire television passage.

The same numerical value may occur during stable dialogue, a short sound effect, gradual loudness growth or a sustained loud segment.

CEPA materials therefore propose interpreting temporal relationships, including:

- Direction and rate of change.
- Repetition.
- Stability.
- Transitions.
- Return to an earlier range.
- Previous system responses.

The full CEPA documentation describes additional context categories, including machine-learning, perceptual, behavioural, time-of-day, manual-override, spike, drift, silence and safety contexts.

These belong to the wider research architecture and should not all be attributed to every implementation.

A context window can be understood as a bounded period during which the system observes whether a change is temporary or develops into a more consistent pattern.

This approach may reduce reactions to brief disturbances, but it can also introduce decision latency.

The appropriate observation period and confirmation conditions require experimental evaluation.

## 6.3 Decision layers

The wider CEPA architecture can be organised into six conceptual stages:

1. **Perception:** processes input measurements and estimates changes relative to a reference level.

2. **Event interpretation:** identifies candidate behaviours such as stability, rising levels, falling levels or sudden spikes.

3. **Context update:** considers recent history, active operating mode and available classification signals.

4. **Intent and comfort assessment:** evaluates whether a change may justify a response.

5. **Temporal and safety filters:** applies concepts such as dead zone, stable zone, hysteresis, anti-drift, cooldown, anti-spam and command limits.

6. **Decision and execution:** permits an action, returns PASS, delays a response or blocks it according to the available implementation.

This model organises the concepts described across the project documents.

It is not a complete source-code specification or proof that all six stages exist in the public build.

## 6.4 Zones, dead zone and anti-drift

The behaviour-zone graphic distinguishes stable, transition, unstable and high-risk regions.

It provides a conceptual vocabulary for describing different operating conditions.

The intended interpretation is:

- Stable conditions favour PASS.
- Transition conditions encourage further observation.
- Unstable conditions may require additional confirmation.
- High-risk conditions favour cautious decisions and stronger constraints.

The zone names should not automatically be interpreted as numerical thresholds.

The supplied materials do not establish a complete set of calibrated boundaries for every version.

The dead zone represents a range of changes that should not trigger a correction.

Hysteresis uses different conditions for entering and leaving a state, helping reduce repeated switching near a boundary.

Anti-drift is intended to limit unwanted cumulative reactions to gradual changes over time.

These mechanisms address different problems:

- Dead zone: insignificant differences.
- Hysteresis: unstable transitions.
- Anti-drift: cumulative long-term changes.

The graphic illustrates intended behaviour. It is not a validated quantitative risk scale.

## 6.5 Worked decision example

The following conceptual example illustrates why a classification result should not automatically issue a volume command.

1. During dialogue, the measured level remains within a typical range. The system observes and returns PASS.
2. A short spike occurs. A suitable filter may ignore it if it is too brief or falls within the dead zone.
3. The level then rises gradually. The decision architecture may begin observing the change over a context window.
4. If the change persists and the active model identifies an AD-like pattern, a limited VOL_DOWN correction may be permitted.
5. Cooldown and anti-spam constraints prevent unnecessarily rapid repeated commands.
6. Subsequent acoustic measurements help establish whether the environment is returning towards a stable condition.

This is an illustration of the intended decision process, not a measured result or guarantee of public prototype behaviour.

## 6.6 Originality: what the evidence supports

The strongest architectural differentiator described in the project documentation is the separation of signal perception, event interpretation, contextual decision-making and command execution.

The concept emphasises:

- Context before action.
- Explicit PASS states.
- Temporal observation.
- Reaction constraints.
- Separation of classification from control.

If implemented consistently, this architecture goes beyond a simple AD label followed immediately by a volume command.

However, the individual techniques involved are not necessarily new.

Classification, spike detection, thresholds, hysteresis, time windows, state machines and cooldown mechanisms are established technical approaches.

Potential originality lies in their particular organisation and integration for television volume-control applications.

The supplied documentation does not contain a systematic literature review, independent market comparison or patent novelty assessment.

Accordingly, CEPA originality in this monograph refers to a distinctive project concept and architectural approach, not verified global scientific or patent novelty.

The distinction between the public CEPA Core and the wider full CEPA Logic research concept is essential when assessing implementation scope.

# Machine Learning and Data

The project documentation describes machine-learning components used to identify patterns in numerical audio features.

The public and private development tracks must be considered separately.

The public package documentation lists model files, while separate laboratory materials describe additional experimental models and datasets.

In particular, the experimental AD Detector and its associated data are part of the research track, not automatically part of the public AdBuster 2.0 package.

Project materials describe model development as an offline process involving collected or prepared training data.

This is different from online learning while the application monitors television audio.

The documentation also distinguishes derived numerical audio measurements from raw microphone recordings.

According to the project description, the running application does not save raw microphone recordings as WAV files. Derived measurements may be collected locally for research and model development.

Separate laboratory workflows may use WAV samples as training inputs.

These are different processes and should not be confused.

## ML training pipeline

<img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/docs/AdBuster_CEPA_ML_Training-pipeline.jpg" alt="ML Training Pipeline" width="650">

The pipeline illustrates the preparation of labelled audio examples, feature extraction, dataset construction, model training and validation.

It represents an offline model-development process rather than continuous online learning during normal application operation.

The Data Builder screenshot shows a tool for preparing and training datasets.

It should not be interpreted as evidence that the running application automatically retrains its models.

# Broadlink, VolMaster and IR Control

The computer and Broadlink device must communicate over the same local network.

The computer may use Wi-Fi or Ethernet, while the Broadlink device connects through Wi-Fi.

VolMaster is documented as a local Flask server that receives application commands and forwards them to Broadlink.

The documented automatic control path primarily uses:

- VOL_UP.
- VOL_DOWN.

Other commands, such as MUTE or POWER, are described separately in the IR policy materials as manual controls.

Operation depends on device compatibility, correct configuration, IR codes, network connectivity and transmitter placement.

An HTTP response from the local service confirms that a request was handled by the service.

It does not independently prove that the television physically received or executed the infrared command.

Likewise, successful transmission does not establish that the resulting volume change was acoustically correct.

The VolMaster interface and command controls are shown in the screenshot section.

The separate CEPA Setup window concerns viewing preferences and should not be confused with Broadlink network or infrared configuration.

# Privacy and Local Operation

According to the project documentation, ordinary application operation does not require an external cloud service.

The application uses a local network connection to communicate with Broadlink.

This is different from claiming that the system uses no network communication.

The project description distinguishes between:

- Raw microphone recordings.
- Numerical audio measurements.
- Local application configuration.
- Local communication with the IR transmitter.

The running application is documented as not saving raw microphone recordings as WAV files or uploading audio to a cloud service.

Derived numerical measurements may be collected locally for research and model development.

Initial Broadlink provisioning may require the manufacturer's mobile application.

The privacy description should therefore be understood in the context of the documented architecture and the specific build.

# Testing, Results and Evidence Limits

The project materials contain laboratory screenshots, behaviour reports, example logs and experimental detector results.

One experimental detector graphic reports accuracy and F1 values around 0.80.

Its accompanying description identifies the model as an early experiment based on a limited sample.

These figures should not be interpreted as guaranteed performance for AdBuster 2.0 or as evidence of general effectiveness across different televisions, microphones and room conditions.

The Hybrid Engine v13 report dated 13 September 2026 shows local /status responses and /send requests returning HTTP 200.

This provides evidence that the documented local service responded to requests.

It does not measure advertisement-detection accuracy, CEPA decision quality or the acoustic result of every television volume command.

Reliable model evaluation would require:

- A larger and documented dataset.
- Sample counts for each class.
- Per-class performance measurements.
- Clearly defined recording conditions.
- Repeatable testing.
- Evaluation on different hardware configurations.

This publication does not invent missing experimental results.

## 10.1 Evidence basis

This monograph distinguishes four evidence categories.

**Package inventory**

Confirms which files are listed for distribution.

**Project documentation**

Describes intended architecture, functionality and development objectives.

**Logs and screenshots**

Show particular application states, interface elements or service responses at the time of capture.

**Conceptual diagrams**

Explain intended architecture and decision processes but do not independently establish implementation.

None of these categories alone substitutes for a controlled effectiveness test.

An HTTP 200 response is a communication result, not proof of correct CEPA decisions or successful television volume adjustment.

A plotted screenshot illustrates selected observations but cannot establish reliable sensitivity, precision or recall without underlying data, labels and a documented evaluation protocol.

## 10.2 Proposed validation protocol

The following is a proposed research plan, not a report of completed testing.

1. Define event labels, evaluation units and criteria for advertisement start and end. Document recording conditions and equipment.

2. Separate complete recording sessions or sources into training, validation and test datasets. Avoid placing adjacent fragments of the same recording in different datasets.

3. Compare at least three approaches:
   - A simple threshold with smoothing.
   - A standalone ML classifier.
   - ML combined with CEPA and safety constraints.

4. Report precision, recall and F1 for each class, balanced accuracy, false suppressions per hour, missed events, reaction latency and IR command frequency.

5. Evaluate the physical control process separately:
   - Whether the request reached Broadlink.
   - Whether the IR transmission was successful.
   - Whether the television volume changed.
   - Whether the resulting acoustic level moved towards the intended range.

6. Conduct ablation experiments by disabling individual components such as context, hysteresis, dead zone, cooldown and ML.

The protocol should cover different televisions, microphones, distances and room conditions.

Repeated trials and uncertainty intervals would help establish how consistently the system behaves.

Such research would provide a stronger basis for determining the contribution of CEPA compared with classification alone.

# Prototype Limitations

The current project concept and documentation identify several limitations:

- The microphone may capture room sounds as well as television audio.
- The system evaluates acoustic measurements rather than understanding programme semantics.
- Loud music, sound effects and dialogue may resemble unusual audio patterns.
- Behaviour depends on microphone characteristics, settings, room acoustics, television configuration and Broadlink compatibility.
- Infrared control requires correct setup, LAN connectivity and a suitable signal path.
- Testing in one environment does not establish universal compatibility.
- Experimental results do not constitute independent certification.
- The documented architecture does not guarantee production-level reliability.

AdBuster is a volume-control system, not a digital audio compressor connected directly to the television's audio path.

It changes the television's volume through external infrared commands rather than modifying the television's output audio signal.

# Startup and Requirements

The public AdBuster 2.0 prototype is documented as a Windows application package.

The user documentation describes extracting the distributed package and launching it through the supplied startup procedure.

Audio monitoring requires a suitable microphone.

Automatic infrared control requires a compatible Broadlink transmitter.

The computer and IR device must be connected to the same local network.

Initial device configuration includes checking the Broadlink address, configuring infrared codes and positioning the transmitter within range of the television.

Exact compatibility depends on the device model and configuration.

Packaged components should remain together where the startup procedure depends on multiple cooperating files.

This section concerns the public prototype and should not be interpreted as a complete installation guide for the separate private PRO environment.

# Development Status

AdBuster is an ongoing research and experimental development project.

The public AdBuster 2.0 prototype demonstrates a limited implementation of the underlying audio-monitoring and external volume-control concept.

The separate AdBuster PRO environment supports more extensive laboratory development and research.

Related research materials include:

- CEPA Logic development.
- Hybrid Engine v13.
- Experimental AD Detector.
- Audio feature analysis.
- Dataset preparation and model training.
- Behavioural observation.
- IR integration and control experiments.

These materials document development activities and research directions.

They should not automatically be treated as functionality included in the public 2.0 prototype.

The project roadmap identifies further work in stability, behavioural data collection, evaluation, CEPA development and device integration.

Planned improvements are not presented as completed features.

# Licensing, Feedback and Documentation

AdBuster and CEPA Logic have separate licensing arrangements.

AdBuster PRO is a proprietary private research and development project.

The public AdBuster 2.0 experimental prototype is distributed under its applicable project license.

CEPA Logic is an independently documented project concept with its own licensing conditions.

The applicable repository license files take precedence over summaries in this monograph.

This publication does not replace the licenses or grant additional rights.

Feedback from experimental evaluation may include:

- Microphone model.
- Television model.
- Broadlink model.
- Network configuration.
- Selected operating mode.
- Observed behaviour.
- Relevant application logs.

Private configuration values and activation keys should not be included in public feedback.

# Project Graphics and Screenshots

The following screenshots and diagrams illustrate the interfaces, architecture and research concepts documented in the project materials.

They are presented as visual evidence of particular development states, not as independent proof of effectiveness or complete implementation.

## AdBuster — Monitor and Audio Graph

### 1. Main Interface (A)

![AdBuster Main UI A](https://github.com/user-attachments/assets/ed7a78b9-ce35-45b2-8649-b8c81b22ce54)

### 2. Main Interface (B)

![AdBuster Main UI B](https://github.com/user-attachments/assets/7759397f-512e-4bb3-aa04-ad17a88b15ca)

These screenshots show application views containing audio monitoring, configuration and operating modes.

The first view displays current and raw audio levels, time-of-day threshold profiles and AUTO, ML, MUSIC and CEPA switches.

The second shows a monitoring panel with an approximately ten-second graph, series legend and a message indicating that the VOL_UP limit has been reached.

The displayed values represent the application state at the time of capture.

They do not constitute a comparative detection test.

The panel distinguishes user-facing measurements from raw observations and shows average and reference threshold values.

The graph labels THR, DAY THR, AVG, AUDIO and RAW identify different measurement and threshold series.

Their precise calculations depend on the implementation.

The screenshots show different switch configurations and should not be interpreted as one simultaneous application state.

The VOL_UP limit message illustrates an operational constraint. It does not prove that an advertisement was correctly detected or that a volume adjustment was acoustically appropriate.

## VolMaster

### 3. Broadlink Server

![VolMaster Server](https://github.com/user-attachments/assets/91e95bbd-05d1-4c6a-84a6-dcb276ccf96e)

The screenshot shows the VolMaster server and infrared control interface.

The panel separates Broadlink configuration, server control, connection status, IR-code learning, manual controls and command logs.

The visible connected status and command counters illustrate the state reported by the interface at capture time.

They do not independently confirm that the television received every transmission.

The log shows the service loading configuration, identifying a device and recording VOL_UP and VOL_DOWN commands.

This illustrates the intended transport layer between application decisions and infrared transmission.

The screenshot does not provide an independent measurement of the television's resulting volume.

## Applications Running Together

### 4. Full Application View

![Full App View](https://github.com/user-attachments/assets/5de05bd7-acf5-4345-872b-0c55b403f451)

The composition shows several separate application windows:

- AdBuster monitoring interface.
- ML controller.
- CEPA Setup.
- VolMaster server.

It illustrates the separation of responsibilities across different tools.

It is not one unified application screen or proof that every displayed function was active in the same execution.

The ML panel presents training-related functions and model state, VolMaster focuses on infrared control, and the main application focuses on audio monitoring and operating modes.

This supports the architectural distinction between classification, decision-making and execution.

The window arrangement alone does not establish process isolation or the exact API boundaries between components.

## CEPA Behaviour Zones

<img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/Behaviour%20Zones.png" alt="Behaviour Zones" width="650">

The infographic illustrates four qualitative operating regions:

- Stable.
- Transition.
- Unstable.
- High risk.

It also includes examples involving loud advertisements and short bursts.

Its purpose is to explain the behaviour vocabulary used in the wider CEPA concept.

It contains no calibration data, numerical boundaries or experimental results validating the zones as a quantitative risk scale.

The intended interpretation is that stable conditions favour normal observation, transitions require additional context, unstable conditions may require confirmation, and high-risk situations call for cautious control.

These descriptions represent the conceptual design rather than verified runtime rules.

## CEPA Behaviour Flow

![AdBuster CEPA Behaviour Flow](https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/docs/AdBuster_CEPA_Behaviour_Flow.png)

The diagram summarises an intended process involving audio input, AD/MUSIC/TALK/NORMAL context detection, CEPA priority, anti-drift, threshold correction and fallback behaviour.

It illustrates the principle that a response should consider context and constraints rather than relying exclusively on a model classification.

This is a conceptual diagram, not a complete algorithm specification or execution trace.

The graphic does not define exact transition conditions or numerical parameters.

## Real-Time Decision Process

<img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/docs/CEPA_real_time_decision.jpg" alt="CEPA Real-Time Decision" width="650">

This diagram expands the decision process through input features, AD/NORMAL classification, reaction history and trigger/hold/ignore choices, followed by infrared control and further observation.

It presents machine learning as one source of information and control as a separate responsibility.

The continuous adaptation concept illustrates an observation loop in which the system continues monitoring acoustic behaviour after a command.

In the documented arrangement, feedback comes from the microphone rather than direct digital readback of the television's volume setting.

If the television does not execute a command, or changes the volume differently than expected, the application can only observe the resulting acoustic environment, subject to delay and room effects.

The diagram represents the research architecture and should not be interpreted as proof that the entire illustrated process is present in the public prototype.

# Glossary

- **RMS** — numerical measure of signal energy or level over a defined window.
- **STD** — measure of the spread of observed values.
- **DELTA** — change relative to an earlier observation.
- **RANGE** — span of values within an analysis window.
- **CEPA** — Contextual Event Pattern Analysis; the project's contextual event and decision concept.
- **IR** — infrared, used for remote-control-like commands.
- **VolMaster** — local service documented as forwarding commands to Broadlink.
- **AD Detector** — experimental advertisement-detection model documented in the research materials.
- **Broadlink** — external infrared-control hardware used to transmit commands to compatible devices.
- **Hybrid Engine v13** — separate experimental development track.

# Project Source Materials

The complete collection of AdBuster project documentation, technical reports, research materials, architecture descriptions, development notes and licensing information is available in the main project repository.

**Main Project Documentation:**

[AdBuster — Project README](https://github.com/AdBusterOfficial/Adbuster--WinApp/blob/main/README.md)

The repository provides access to:

- Project documentation and architecture.
- Public AdBuster 2.0 prototype information.
- AdBuster PRO research and development materials.
- CEPA Logic technical documentation.
- Machine-learning and training materials.
- Audio analysis and signal-processing reports.
- Hybrid Engine v13 documentation.
- Experimental research and development.
- Roadmaps and technical notes.
- AdBuster and CEPA Logic licensing information.

---

**End of Monograph**

© 2026 — D.P-G & AdBuster Development Team. All rights reserved.
