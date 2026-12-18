# AdBuster 3.0 NEXT — System Architecture and Telemetry Research Notes

**Document Status:** Technical Research Working Document  
**Date:** 18 December 2026  
**Project:** AdBuster 3.0 NEXT  
**Scope:** System architecture, audio processing, CEPA Logic, telemetry recording, VolMaster integration and experimental AI research modules.  
**Purpose:** Preserve verified technical findings and establish a reference for further development and architectural analysis.

---

## 1. Project Overview

AdBuster 3.0 NEXT is an experimental development environment focused on audio analysis, contextual decision-making, system telemetry and automated volume control.

The purpose of this document is to describe the relationships between the main system components and preserve findings from the source code reviewed so far.

The main areas covered are:

- Audio processing and analysis.
- Advertisement detection.
- CEPA Logic and contextual decision-making.
- Telemetry and event recording.
- Communication with VolMaster and Broadlink.
- Experimental behavioural analysis through AI Shadow.

These components have different responsibilities and should not be treated as interchangeable.

AdBuster 3.0 NEXT remains an experimental research and development project.

## 2. Overall System Architecture

Based on the source code reviewed so far, the main operational data flow can be represented as:

`Microphone → Audio Processing → Signal Analysis → Advertisement Detection → CEPA Logic → Decision Processing → VolMaster → Broadlink IR → Television`

A parallel recording process collects information about the system:

`Audio Engine → Telemetry / Event Recorder → SQLite Database`

The recorded information can subsequently be used by separate research modules:

`SQLite Database → Historical Data Analysis → AI Shadow`

These are related but distinct processes.

The active AdBuster system performs operational tasks, while telemetry records its behaviour for later analysis.

AI Shadow uses historical information as a separate experimental research layer.

## 3. Main System Components

### 3.1. AdBuster 3.0 NEXT — Main Application

The main application coordinates the operational components of the system.

The reviewed `audio_engine.py` contains the `AdBusterEngine` implementation and handles:

- Audio input processing.
- Signal-level measurements.
- Audio smoothing and analysis.
- Advertisement detection.
- CEPA integration.
- Decision processing.
- Automatic and manual command handling.
- System-state monitoring.
- Telemetry collection.

The audio-processing workflow uses separate queues and worker threads to keep database operations outside the audio callback.

This separation helps prevent telemetry operations from unnecessarily blocking the audio-processing path.

### 3.2. Audio Processing and Advertisement Detection

The reviewed audio engine processes microphone input and extracts information about the current sound level.

The advertisement-detection component uses a trained model:

`ad_detector_4feat.pkl`

The reviewed implementation uses four input features and performs inference approximately every 0.20 seconds.

The detection logic includes:

- A probability threshold of 0.70.
- A requirement for four detection hits.
- Additional context conditions, including a minimum level of 16.

These parameters describe the reviewed implementation and should be checked against the version currently running in the development environment.

The microphone-based system measures audio characteristics. It does not directly analyse television video, subtitles or the underlying streaming content.

### 3.3. CEPA Logic

CEPA stands for:

**Contextual Event Pattern Analysis**

CEPA Logic is a separate contextual reasoning component within the AdBuster architecture.

Its purpose is to interpret observations, identify relevant event patterns and participate in decision-making.

The conceptual processing chain is:

`OBSERVATION → EVENT → CONTEXT → BEHAVIOUR → DECISION`

The reviewed `cepa_plugin.py` exposes:

`CepaLogicProEngine(level, ml_flags)`

The engine can return:

- `VOL_UP`
- `VOL_DOWN`
- `None`

The reviewed implementation includes a perception layer and internal logic for interpreting the supplied level and flags.

The complete CEPA architecture cannot be established from this plugin alone. Its integration with the main audio engine and other system components must also be considered.

CEPA Logic should not be described as an advertisement-detection model or as a conventional automatic gain-control system.

### 3.4. Telemetry and CEPA Event Recorder

Telemetry provides a local recording mechanism for system observations and events.

Its implementation is defined in:

`telemetry.py`

The main database used by the reviewed audio engine is:

`data/session.sqlite3`

The recorder creates two SQLite tables:

- `samples`
- `events`

The `samples` table stores periodic system-state observations.

The `events` table stores separate operational events and their details.

This distinction is important: periodic observations and individual events are different types of information.

## 4. Audio Engine and Telemetry Integration

The reviewed `audio_engine.py` initializes telemetry using:

`Telemetry(self.root / "data" / "session.sqlite3")`

It also creates:

- A telemetry queue with a maximum capacity of 1000 samples.
- A separate writer thread named `_write_telemetry_samples()`.

Samples are passed to:

`Telemetry.sample(**values)`

The reviewed implementation passes the following fields:

| Category | Recorded fields |
|---|---|
| Audio | `level`, `raw`, `rms_dbfs` |
| Volume target | `target`, `target_period` |
| Advertisement detection | `probability`, `ad`, `ad_hits` |
| Context | `context`, `candidate` |
| Decision information | `decision_source`, `decision_reason` |
| CEPA | `cepa_state`, `cepa_intent`, `cepa_confidence`, `cepa_diff`, `perception_kind` |
| System state | `armed`, `server_connected`, `cooldown` |

Samples are generated approximately every 0.5 seconds.

If the telemetry queue becomes full, a sample may be skipped rather than blocking the audio-analysis process.

The audio engine also records a `cepa_trace` event approximately every five seconds when `self.cepa.last_trace` is available.

### 4.1. Recorded Operational Events

The reviewed audio engine explicitly records events related to:

- Model readiness and errors.
- Monitoring start and stop.
- Automatic-control activation and deactivation.
- Manual command requests and results.
- Calibration operations.
- Audio errors.
- Command reservations.
- Command results and timeouts.

The event names identified in the reviewed code include:

`model_ready`, `model_error`, `monitor_started`, `monitor_stopped`, `control_armed`, `control_disarmed`, `manual_command_requested`, `manual_command_result`, `manual_command_timeout`, `calibration_started`, `calibration_completed`, `calibration_result`, `audio_error`, `command_reserved`, `command_result`, `command_timeout`.

This provides a record of important operational activities in addition to periodic system observations.

## 5. SQLite Database Structure

### 5.1. Samples Table

The initial table contains:

- `id`
- `ts_utc`
- `level`
- `raw`
- `target`
- `ad_probability`
- `ad_detected`
- `context`
- `candidate`

The telemetry implementation also supports database migrations.

It checks the existing table structure using:

`PRAGMA table_info(samples)`

Missing columns are added using `ALTER TABLE`, without deleting the existing history.

Additional fields include:

- `ad_hits`
- `decision_source`
- `decision_reason`
- `cepa_state`
- `cepa_intent`
- `cepa_confidence`
- `perception_kind`
- `cepa_diff`
- `armed`
- `server_connected`
- `cooldown`
- `meter_version`
- `rms_dbfs`
- `target_period`

The default `meter_version` value is:

`rms-v3`

### 5.2. Events Table

The events table contains:

- `id`
- `ts_utc`
- `kind`
- `detail`

Event details are limited to 1000 characters before insertion.

### 5.3. Timestamps and Database Access

Timestamps use UTC and ISO format with millisecond precision.

The telemetry implementation uses:

- `threading.Lock`
- SQLite connection timeout of 3 seconds.
- `PRAGMA busy_timeout=3000`.

These mechanisms help coordinate access to the local database.

### 5.4. Error Handling

The `event()` and `sample()` methods catch exceptions and silently ignore them using:

`except Exception: pass`

Consequently, a failed database write is not reported through these methods.

This is an important diagnostic limitation because the absence of an application-level error does not guarantee that every observation or event has been recorded.

Any future change to error reporting should be evaluated carefully to avoid affecting audio-processing stability.

### 5.5. CSV Export

The `export_csv()` method exports the recorded information into two files:

1. A CSV file containing samples.
2. A separate events file named `<filename>-events.csv`.

This provides a way to inspect and analyse historical system activity outside SQLite.

## 6. Relationship Between Samples and Events

Both tables are stored in the same SQLite database.

However, the reviewed schema does not define:

- A foreign key connecting samples and events.
- A shared identifier linking a specific sample to a specific event.

Each table has its own record identifier and timestamp.

Records can therefore be compared using their timestamps, but the current implementation does not establish a direct one-to-one relationship between individual samples and events.

This distinction should be preserved in future documentation.

## 7. VolMaster and Broadlink Integration

VolMaster provides the communication layer between AdBuster and the Broadlink IR device.

The reviewed VolMaster 1.1.7 PRO implementation includes:

- A local Flask server.
- A `/status` endpoint.
- A `/send` endpoint.
- Broadlink device discovery and authentication.
- IR command transmission.
- Connection monitoring and reconnection handling.
- IR code learning.
- Local configuration and logging.

The `send_ir(cmd)` function calls:

`device.send_data(IR_CODES[cmd])`

The application also maintains command counters and logs.

This confirms that the software attempts to transmit IR data through the Broadlink device.

It does not independently confirm that the television physically received or executed the command.

An important distinction must therefore be maintained:

`Decision → Command Request → IR Transmission → Television Response`

These are separate stages.

An HTTP response or a recorded command is not proof of a confirmed television volume change.

## 8. Integration Discrepancy Requiring Verification

The reviewed VolMaster implementation uses port:

`5000`

The reviewed `audio_engine.py` uses:

`http://127.0.0.1:5001`

The two code excerpts therefore show different default ports.

This may be caused by different versions, configuration settings or separate development copies.

It should not automatically be classified as a fault in the working installation.

The following points require comparison against the currently running environment:

- The actual VolMaster port.
- Configuration overrides.
- The versions of both components.
- The expected `/send` response format.
- The handling of `BLOCKED` and `ERROR` responses.

The reviewed VolMaster endpoint returns `OK` after calling `send_ir()`, but the function does not return a transmission-success status.

This means the HTTP response alone cannot establish successful IR execution.

## 9. Experimental AI Research — AI Shadow

AI Shadow is a separate experimental research module within the AdBuster 3.0 NEXT environment.

It is not the foundation of the main AdBuster system and does not replace its operational logic.

Its purpose is to observe historical system behaviour, learn patterns and generate predictions.

The previously reviewed `behavior_policy.py` indicates that the module:

- Reads historical samples from `data/session.sqlite3`.
- Uses existing CEPA/AUTO decisions as training labels.
- Trains a separate `RandomForestClassifier`.
- Saves the model as `ML/behavior_policy_shadow.pkl`.

The decisions identified so far include:

- `HOLD`
- `WAIT`
- `VOLUME_DOWN`
- `VOLUME_UP`

The previously reviewed implementation describes a read-only operating mode.

In this mode, Shadow does not control the audio device or send television commands.

The active AdBuster decision-making system and AI Shadow must therefore remain conceptually separate.

### 9.1. Current Research Questions

Further examination is required to establish:

- Which SQLite columns are actually used as model features.
- How training labels are generated.
- How missing values are handled.
- How the training dataset is prepared.
- Whether independent validation is performed.
- How predictions are generated and displayed.
- Whether user feedback is incorporated into training.

The existence of a telemetry field does not prove that the Shadow model uses it.

AI Shadow is an experimental implementation with demonstrated operation, but its predictive quality and generalisation capabilities require separate evaluation.

## 10. Confirmed Findings So Far

Based on the source code reviewed:

1. AdBuster 3.0 NEXT contains an audio-processing engine with integrated telemetry.
2. The audio engine records system-state observations and operational events.
3. Telemetry stores information locally in SQLite.
4. The database supports schema migrations without deleting existing sample history.
5. The recorded information includes audio measurements, advertisement detection, context and CEPA-related fields.
6. Telemetry writing is separated from the audio callback through a queue and writer thread.
7. CEPA Logic is integrated into the main processing architecture.
8. VolMaster provides a communication interface for Broadlink IR operations.
9. An IR transmission attempt does not establish that the television executed the command.
10. AI Shadow reads historical telemetry and trains a separate behavioural model.
11. The reviewed telemetry schema does not contain an explicit sample-to-event relationship.

These findings describe the reviewed source code and should be compared with the current working installation before being treated as a complete description of the deployed system.

## 11. Further Development and Verification Plan

The following stages establish a practical order for continuing work on AdBuster 3.0 NEXT.

### Stage A — Main System Architecture

Review the complete project structure and establish:

- The responsibilities of the main modules.
- Their dependencies and interfaces.
- The actual operational data flow.
- The relationship between audio processing, CEPA and command handling.

The objective is to build a reliable architectural overview of AdBuster 3.0 NEXT.

### Stage B — CEPA Integration

Examine the complete CEPA integration in the main system.

Verify:

- How observations enter CEPA.
- How events and contexts are interpreted.
- How CEPA decisions are generated.
- How internal CEPA information is passed to telemetry.
- How CEPA decisions interact with the active decision pipeline.

### Stage C — Event Recorder and Telemetry

Evaluate the recording mechanism.

Check:

- Sample completeness.
- Event recording.
- Timestamp consistency.
- Database reliability.
- Queue behaviour.
- Data quality and historical continuity.

Any proposed changes must preserve the stability of the main audio-processing path.

### Stage D — VolMaster Communication

Compare the actual running versions of the audio engine and VolMaster.

Verify:

- Port configuration.
- Endpoint compatibility.
- Response handling.
- Connection monitoring.
- Command reporting.

Maintain a clear distinction between command transmission and confirmed television response.

### Stage E — Experimental Research Modules

After the main architecture and data flow are sufficiently documented, continue examining AI Shadow and other experimental modules.

For AI Shadow, verify:

- Training inputs.
- Training labels.
- Model validation.
- Prediction behaviour.
- Comparison with active AdBuster decisions.

These modules should be evaluated in the context of the main AdBuster architecture, not treated as replacements for it.

### Stage F — Data Quality and System Evaluation

Use actual historical telemetry to examine:

- Total sample count.
- Recording time ranges.
- Missing values.
- Event distribution.
- Decision distribution.
- Consistency between database contents and model expectations.

The results should be documented before making architectural changes.

## 12. Architectural Principles

Future development and documentation should preserve the following distinctions:

- Observation is not the same as an event.
- An event is not the same as context.
- Context is not the same as a decision.
- A decision is not the same as a command request.
- A command request is not proof of successful IR transmission.
- IR transmission is not proof of a confirmed television response.
- A database column is not automatically a machine-learning feature.
- An experimental research module is not automatically part of the operational control system.

The main development priority remains AdBuster 3.0 NEXT as a complete system.

CEPA Logic, telemetry, VolMaster and experimental AI modules should be evaluated according to their actual responsibilities and their contribution to the overall architecture.

---

**End of research notes.**

This document is intended to evolve as additional source files are reviewed, system interactions are verified and further development work is completed.
