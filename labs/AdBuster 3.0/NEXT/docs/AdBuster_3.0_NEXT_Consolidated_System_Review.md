
# AdBuster 3.0 NEXT --- Consolidated System Architecture and Audit Notes

**Document status:** Consolidated research record\
**Last reviewed:** 18 December 2026\
**Project status:** Experimental prototype --- ongoing research and
verification\
**Purpose:** Preserve the implementation facts established during the
source-code review so the same files do not need to be re-examined
during the next development sessions.

------------------------------------------------------------------------

## 1. Scope and evidence rules

This document consolidates facts established from the files and
configuration values supplied for review. It is an engineering research
record, not a claim that the prototype is production-ready.

Three evidence categories are used:

-   **Confirmed in reviewed code/configuration:** directly visible in a
    supplied source file or configuration.
-   **Observed in supplied audit output/data:** present in the audit
    report, database inventory, or settings supplied during the review.
-   **Not yet verified:** requires additional source, runtime testing,
    representative data, or independent validation.

Do not turn an implementation detail into a performance claim. In
particular, a command accepted by the Broadlink device is not proof that
the television physically changed volume.

The review covered the main application, audio engine, telemetry, CEPA
plugin, VolMaster service, configuration, supporting analysis modules,
and the isolated AI Shadow workflow. It did not constitute a complete
line-by-line audit of every dependency or a controlled performance
evaluation.

## 2. System overview

AdBuster 3.0 NEXT is an experimental Windows prototype for
microphone-based TV loudness stabilisation.

At a high level, the system:

1.  Captures microphone audio.
2.  Calculates signal-level information.
3.  Runs an existing four-feature ML ad-like audio detector.
4.  evaluates context and candidate behaviour through CEPA and the
    configured decision mode.
5.  Compares the measured level with a time-of-day target.
6.  Applies safety limits and, when permitted, requests a Broadlink IR
    command.
7.  Records samples and events locally for later inspection.

The system does not inspect video frames, subtitles, programme metadata,
or the actual audio stream. The microphone provides an acoustic
measurement of the sound in the room. The detector identifies ad-like
audio patterns; it does not independently understand dialogue, music, or
programme meaning.

The prototype is local-first. The reviewed application uses a local
VolMaster HTTP service and a Broadlink device on the local network. The
reviewed code does not establish a cloud account or cloud processing
dependency.

## 3. Main architecture and data flow

### 3.1 Operational path

The source review established this broad path:

`Microphone → audio callback/queue → audio worker → signal processing → ad detector → CEPA/decision logic → safety checks → VolMaster HTTP endpoint → Broadlink IR → TV`

The telemetry path runs alongside the operational path:

`Audio/decision state → telemetry queue → Telemetry writer → data/session.sqlite3`

The application interface receives snapshots and events from the engine
and displays monitoring, model, CEPA, target, device, and command
status.

### 3.2 Important interpretation

An IR request and a physical TV response are different events:

-   `command_reserved` means the engine reserved a command slot and
    applied its own safeguards.
-   A successful HTTP/VolMaster response indicates that the local
    service and Broadlink send path reported success.
-   It does **not** prove that the television received, interpreted, or
    acted on the IR signal.

This distinction must be preserved in technical documentation and public
descriptions.

## 4. Main application --- `app.py`

**Role:** Tkinter desktop interface and application coordinator.

Confirmed from the reviewed source:

-   Creates `AdBusterEngine(ROOT)`.
-   Loads and saves `settings.json`.
-   Configures the engine in `HYBRID` mode with target profiles.
-   Starts the in-process `VolMasterService`.
-   Checks service status and starts asynchronous Broadlink connection.
-   Provides microphone selection and monitoring controls.
-   Starts/stops monitoring through `engine.start(device)` and
    `engine.stop()`.
-   Sends manual volume commands through
    `engine.send_manual_command(command)`.
-   Exports telemetry through `engine.telemetry.export_csv`.
-   Polls server status approximately every five seconds.
-   Processes engine events such as sample, server, device, status,
    command, model, error, audio warning, and calibration result.
-   Stops the engine, closes the service, and saves settings when the
    application closes.

The main application does not import `behavior_policy.py` or
`behavior_lab.py`. AI Shadow is therefore a separately launched research
tool, not a component of the main dashboard's live control path.

The reviewed `app.py` uses the current `VolMasterService` implementation
in the NEXT project directory, not the separate older VolMaster PRO
implementation.

## 5. Audio and decision engine --- `audio_engine.py`

**Role:** Main audio processing, detection, decision, control
coordination, and telemetry production.

Confirmed from the reviewed source:

-   Imports and uses `CepaLogicProEngine`, `Telemetry`,
    `SuggestionsEngine`, and `extract_features_4feat`.
-   Creates the main telemetry database at `data/session.sqlite3`.
-   Uses a telemetry sample queue with a maximum size of 1,000 and a
    background writer.
-   The audio callback queues audio blocks; database writes are not
    performed directly in the callback.
-   The worker drains queued audio and processes it through the audio
    pipeline.
-   The processing path includes RMS/smoothing, ML ad detection, CEPA,
    candidate/decision selection, snapshots, and telemetry.
-   A full telemetry queue causes a sample to be skipped rather than
    blocking audio analysis.
-   A CEPA trace is recorded as an event approximately every five
    seconds when `self.cepa.last_trace` is available.
-   The engine records operational events including model
    readiness/errors, monitor start/stop, control armed/disarmed, manual
    command requests/results/timeouts, calibration events, audio errors,
    command reservations/results/timeouts.
-   The reviewed ML detector loads `ad_detector_4feat.pkl`, uses four
    extracted features, runs inference approximately every 0.20 seconds,
    uses a 0.70 threshold and a four-hit condition.
-   The reviewed ad-context gate additionally requires a level of at
    least 16 on the 0--60 scale.
-   The reviewed decision safeguards include a 20-second volume cooldown
    and a maximum of three volume steps within 120 seconds.
-   The reviewed hold durations are two seconds for `VOL_DOWN` and six
    seconds for `VOL_UP`.
-   The engine sends requests to the local service at
    `http://127.0.0.1:5001`, using `/send?cmd=...` and `/status`.
-   A command slot and cooldown are reserved before the HTTP request.
    The engine records `command_reserved` before the result or timeout.
-   Manual commands are marked with `source=manual`.
-   Server status uses the service's `connected` field to update the
    engine's TV/controller connection state.

**Telemetry limitation:** The reviewed engine/telemetry path can skip
samples when its queue is full. The telemetry implementation also
suppresses database write exceptions. Consequently, it is not justified
to claim that every sample or event is guaranteed to be stored.

## 6. Signal feature extraction --- `extract_features_4feat.py`

**Role:** Convert an audio block into the four numeric inputs used by
the reviewed ad detector.

Confirmed feature order:

1.  `RMS` --- root mean square amplitude.
2.  `STD` --- standard deviation.
3.  `DELTA` --- mean absolute difference between adjacent samples.
4.  `RANGE` --- maximum minus minimum amplitude.

The function converts input to a one-dimensional `float64` array,
handles empty input by returning four zero values, sanitises non-finite
values, and sanitises the final feature vector.

**Not yet verified:** The supplied source confirms the current
extraction order, but the original training pipeline and metadata for
`ad_detector_4feat.pkl` were not reviewed. Exact agreement between
training-time and runtime feature extraction therefore remains to be
demonstrated.

## 7. CEPA Logic --- `cepa_plugin.py`

**Role:** Contextual decision component integrated into the main engine.

The reviewed plugin exposes `CepaLogicProEngine(level, ml_flags)` and
can return `VOL_UP`, `VOL_DOWN`, or `None`. The supplied code includes a
perception layer and event-oriented structures.

Project terminology:

**CEPA = Contextual Event Pattern Analysis.**

The documented conceptual chain is:

`OBSERVATION → EVENT → CONTEXT → BEHAVIOUR → DECISION → ACT → BROADLINK IR → TV`

CEPA is the user's own concept. It should not be described as simply
another ML model, automatic gain control, dynamic range compression, or
noise reduction.

The plugin alone does not establish the behaviour of the entire CEPA
integration. Its actual interaction with the full engine must be
understood together with the reviewed `audio_engine.py` and telemetry
fields.

The engine records CEPA-related state such as `cepa_state`,
`cepa_intent`, `cepa_confidence`, `perception_kind`, and `cepa_diff`,
and periodically records an available CEPA trace.

**Not yet verified:** The semantic correctness of every CEPA
state/intent, the quality of contextual interpretation, and the
effectiveness of CEPA decisions have not been independently evaluated.

## 8. Telemetry --- `telemetry.py`

**Role:** Local SQLite storage and CSV export for samples and events.

Confirmed from the reviewed source:

-   Creates the database directory and SQLite tables.
-   Uses `events` and `samples` tables.
-   Uses a lock around database operations.
-   Uses SQLite connection timeout and `busy_timeout`.
-   Stores UTC ISO timestamps with millisecond precision.
-   Uses schema migrations based on `PRAGMA table_info(samples)` and
    `ALTER TABLE`, preserving existing history.
-   `sample()` stores signal, target, detector, context, candidate,
    decision, CEPA, control, meter, and target-period fields.
-   `event()` stores a timestamp, event kind, and detail.
-   `export_csv()` exports samples and a paired events CSV.
-   Exceptions during `event()` and `sample()` writes are caught and
    silently ignored.

The reviewed schema does not contain a direct foreign-key or shared
event/sample identifier that links each individual sample to a specific
event. Correlation is therefore primarily temporal.

**Important limitation:** A successful call to the telemetry API is not
proof that a database write completed, because write errors are
suppressed. Queue drops and silent write failures must be considered
when interpreting record counts.

## 9. VolMaster / Broadlink service --- `volmaster_service.py`

**Role:** Local HTTP bridge between the main engine and Broadlink IR
hardware.

Confirmed from the reviewed source:

-   Runs a Flask application through a local WSGI server on
    `127.0.0.1:5001`.
-   Provides `/status` and `/send` endpoints.
-   Loads device settings from `config.json` and IR codes from
    `ir_codes.json`.
-   Converts configured IR hexadecimal strings into bytes.
-   Uses Broadlink discovery, device matching, authentication, and a
    watchdog/reconnect process.
-   The watchdog checks device authentication approximately every three
    seconds and uses reconnect backoff up to 30 seconds.
-   Applies a two-second command guard after reconnect.
-   Supports `VOL_UP`, `VOL_DOWN`, `MUTE`, and `POWER` where the
    corresponding IR code exists.
-   Applies a 20-second interval to automatic volume commands and a
    0.5-second interval to manual volume commands.
-   Writes the automatic volume-command timestamp to
    `data/last_volume_command.txt` before attempting the IR send.
-   Calls `device.send_data(code)` and reports success or error to the
    local HTTP caller.
-   The status response includes connection and volume-command status
    information.
-   Does not write to `data/session.sqlite3` or
    `pro_data/cepa_behavior.sqlite3`; its diagnostic log is
    `server.log`.

The service and audio engine both implement volume safeguards. These are
separate layers and should be considered together during future safety
analysis.

**Important interpretation:** The service's success response means the
Broadlink send operation reported success. It does not confirm the TV's
physical response.

**Potential behaviour to review later:** Because the service records the
automatic cooldown timestamp before attempting the IR send, a failed
send may still consume the cooldown interval. This may be intentional
protection; it has not been changed.

The `port` value exists in `config.json`, but the reviewed service uses
the fixed `PORT = 5001` constant rather than dynamically reading the
configured port.

## 10. Configuration and runtime settings

### `settings.json`

The supplied settings showed:

-   Selected microphone: GXTrust Auron.
-   Signal meter version: `rms-v3`.
-   Calibration marked complete.
-   Four time-of-day target profiles present: morning, afternoon,
    evening, and night.
-   The supplied profile values were morning `14.23`, afternoon `19.86`,
    evening `15.39`, and night `5.83`.
-   The supplied calibration text recorded an afternoon
    measurement/target statement that does not numerically match the
    current afternoon profile.

The application has default target values, but the loaded settings can
override them.

**Not yet verified:** Why the saved calibration description and current
afternoon target differ. This is a configuration/history question, not
proof of a runtime defect.

### `config.json`

The supplied configuration contains Broadlink IP, MAC, and port
settings. These are private local-network details and must not be copied
into public documentation, screenshots, or repository examples.

The reviewed service uses the fixed port 5001 constant. The configured
port field is not a dynamic server-port setting in the reviewed
implementation.

### `requirements.txt`

The supplied dependencies were:

-   `numpy`
-   `scikit-learn`
-   `sounddevice`
-   `requests`
-   `Flask`
-   `Werkzeug`
-   `broadlink`

Their roles align with the reviewed architecture: numeric/audio
processing, ML, microphone access, HTTP, local service, and Broadlink
control.

**Not yet verified:** Exact dependency versions, reproducible
environment setup, and whether the list covers every import used by the
complete project.

### `Start.bat`

The supplied launcher checks for the Python launcher `py` and then runs
`py -3 app.py`. Its message asks for Python 3.10 or newer, but the batch
file does not itself verify the actual interpreter version.

## 11. Suggestions and operational diagnostics --- `suggestions_engine.py`

**Role:** Generate diagnostic suggestions from recent engine
observations.

Confirmed from the reviewed source:

-   Maintains a rolling observation window of approximately 180 seconds.
-   Tracks volume actions, fallback behaviour, drift, and voice-ignore
    counts.
-   Retains a bounded set of recent ad-probability values.
-   Applies diagnostic thresholds to produce textual warnings or
    suggestions.
-   Does not send IR commands.
-   Does not change targets.
-   Does not train the ML model.
-   Does not write to the reviewed SQLite telemetry database.

Its thresholds are diagnostic heuristics. They must not be confused with
the ML ad-detection threshold, CEPA rules, or the engine's
volume-control safety limits.

## 12. Audit and prototype documentation

### `audit_adbuster.py`

The supplied audit script is a read-only inventory tool. It inspects
selected SQLite databases, tables, row counts, columns, CSV files,
sizes, and headers, and writes `AdBuster_Audit_Report.txt`.

It does not modify the inspected databases.

It does not assess the correctness of decisions, model quality, CEPA
effectiveness, telemetry completeness, or the quality of the underlying
data. It also does not analyse `data/behavior_feedback.sqlite3` in the
reviewed version.

It should be described as a database/export inventory audit, not a
complete system or model audit.

### Supplied audit output

The supplied report showed:

-   `data/session.sqlite3` as the populated main telemetry database,
    with 33.66 MB, 14,281 events, and 110,475 samples at the time of
    that report.
-   A separate root-level `session.sqlite3` reported as empty.
-   `pro_data/cepa_behavior.sqlite3` with two observations in its
    `observations` table at the time of the report.
-   Historical sample/event CSV exports under `EXPORT CSV`.

These are point-in-time counts from the supplied report, not guaranteed
current totals. The small number of records in the separate CEPA
database does not prove that CEPA is inactive; the main telemetry
database also contains CEPA-related fields and traces.

### `AdBuster_3.0_Prototype_Notes.md` and `README.md`

The supplied documents describe the project as an experimental prototype
and broadly align with the reviewed implementation: microphone-based RMS
measurement, existing ML ad-like detection, CEPA, target profiles,
Broadlink IR, local telemetry, and safety limits.

They also state that raw microphone audio is not stored. This matches
the reviewed telemetry design, which stores derived measurements and
metadata rather than raw audio samples.

The documentation should continue to distinguish measured signal level
from access to the underlying programme content.

## 13. AI Shadow --- isolated research subsystem

AI Shadow is a separate, read-only research module. It observes
historical AdBuster telemetry and compares its own model predictions
with the decisions already recorded by the main program.

It is not the core of AdBuster NEXT and is not connected to the live
TV-control path in the reviewed files.

### 13.1 `behavior_policy.py`

Confirmed from the reviewed source:

-   Reads from `data/session.sqlite3` using SQLite read-only mode.
-   Uses the fields `level`, `target`, `ad_probability`, `ad_hits`,
    `context`, `candidate`, `decision_reason`, `cepa_confidence`,
    `perception_kind`, and `cepa_diff`.
-   Builds 11 model features: `level`, `target`, `target_gap`,
    `ad_probability`, `ad_hits`, `cepa_confidence`, `cepa_diff`,
    `is_ad`, `is_music`, `is_drift_up`, and `is_drift_down`.
-   Defines four possible action labels: `HOLD`, `VOLUME_DOWN`,
    `VOLUME_UP`, and `WAIT`.
-   Derives training labels from the main program's recorded candidate
    and decision reason.
-   Requires at least 20 eligible rows before training.
-   Caps the training set at 20,000 evenly selected rows when more are
    available.
-   Trains a `RandomForestClassifier` with 80 estimators,
    `min_samples_leaf=2`, balanced-sub-sample class weights, and a fixed
    random seed.
-   Saves a separate model bundle to `ML/behavior_policy_shadow.pkl`.
-   Stores feature names, action labels, sample counts, training
    fidelity, and a purpose string identifying the model as Shadow-only.
-   Provides model loading and prediction functions.

The Shadow model learns to imitate historical program labels. It does
not learn objective correctness or user preferences from those labels.

The reported `training_fidelity` is calculated on the same samples used
to train the model. It is not a held-out test score and does not
establish generalisation to unseen sessions.

There is no train/test split or time-based validation in the reviewed
implementation. Time-correlated samples may therefore make training
fidelity appear stronger than independent performance would be.

The model is separate from `ML/ad_detector_4feat.pkl`.

### 13.2 `behavior_lab.py`

Confirmed from the reviewed source:

-   Opens a separate Tkinter visual monitor.
-   Reads the latest row from `data/session.sqlite3` in read-only mode.
-   Loads the Shadow model when the model file exists.
-   Refreshes approximately once per second.
-   Displays live telemetry, the program's interpreted action, the
    Shadow prediction, and agreement/difference.
-   Displays the maximum class score as a confidence-style value.
-   Provides local feedback buttons: `GOOD`, `BAD`, `WANT_DOWN`, and
    `WANT_UP`.
-   Does not open an audio device.
-   Does not make a network request.
-   Has no reviewed code path to the VolMaster service.
-   Closing the lab does not stop or change the main AdBuster
    application.

The displayed maximum class score is a model probability output, not
proof of calibrated confidence or correctness.

The lab reads the latest sample. If a user submits feedback repeatedly
before a new sample arrives, multiple feedback records may refer to the
same situation.

### 13.3 `feedback_store.py`

Confirmed from the reviewed source:

-   Stores feedback in `data/behavior_feedback.sqlite3`.
-   Records the feedback category and contextual information from the
    selected sample.
-   Can report the number of saved feedback records.
-   Does not train a model.

The reviewed `behavior_policy.py` does not read this feedback database.
Therefore, the current feedback mechanism collects human assessments but
does not incorporate them into Shadow training.

### 13.4 `train_behavior_shadow.py`

This is a small command-line wrapper. It imports and calls
`train_shadow_model()` and prints the sample count, training imitation
fidelity, action-label counts, and saved model path.

The training implementation itself resides in `behavior_policy.py`.

The reviewed script does not open audio, communicate with the TV, or
send IR commands.

### 13.5 Shadow data flow

Training and prediction:

`data/session.sqlite3 → behavior_policy.py → Random Forest → ML/behavior_policy_shadow.pkl → behavior_lab.py`

Feedback collection:

`behavior_lab.py → feedback_store.py → data/behavior_feedback.sqlite3`

The feedback database is currently separate from the training path.

## 14. Database and file roles

  -----------------------------------------------------------------------
  File/database                       Established role
  ----------------------------------- -----------------------------------
  `data/session.sqlite3`              Main operational samples and events

  `pro_data/cepa_behavior.sqlite3`    Separate CEPA behaviour/observation
                                      store

  `data/behavior_feedback.sqlite3`    Human feedback collected by
                                      Behavior Lab

  `ML/ad_detector_4feat.pkl`          Existing live ad-like audio
                                      detector model

  `ML/behavior_policy_shadow.pkl`     Separate Shadow behaviour imitation
                                      model

  `data/last_volume_command.txt`      VolMaster automatic volume-command
                                      timing guard

  `server.log`                        VolMaster service diagnostics

  `EXPORT CSV/`                       Historical samples/events exports

  root `session.sqlite3`              Reported empty in the supplied
                                      audit snapshot; references were not
                                      exhaustively traced
  -----------------------------------------------------------------------

Do not delete or merge databases based only on their names or on a
single audit snapshot.

## 15. Confirmed safeguards and limitations

### Safeguards visible in reviewed code

-   Local service bound to loopback (`127.0.0.1`).
-   Broadlink reconnect guard.
-   Automatic volume-command interval.
-   Separate manual command interval.
-   Engine-level cooldown and rolling command limit.
-   Command reservation before HTTP dispatch.
-   Audio callback separated from database writing.
-   Main telemetry database read-only when used by AI Shadow.
-   AI Shadow has no reviewed path to audio capture or VolMaster
    control.

### Limitations that must remain explicit

-   The microphone measures room sound level, not the original digital
    programme audio.
-   ML detection is ad-like pattern detection, not semantic programme
    understanding.
-   CEPA's conceptual structure does not itself prove decision quality.
-   A successful IR send does not prove a physical TV response.
-   Telemetry samples may be dropped when the queue is full.
-   Telemetry write exceptions are silently suppressed.
-   The current Shadow fidelity is measured on its training data.
-   Shadow feedback is collected but not used for training.
-   The original ad-detector training pipeline has not been verified
    against the current feature extractor.
-   Dependency versions and full environment reproducibility have not
    been verified.

## 16. Open verification items --- do not re-check already reviewed files without a reason

The following are outstanding questions, not established defects:

1.  **Ad detector provenance:** Confirm the original training feature
    pipeline and feature order used for `ad_detector_4feat.pkl`.
2.  **Data quality:** Assess timestamp continuity, missing intervals,
    duplicate samples, and the representativeness of historical
    telemetry.
3.  **Telemetry reliability:** Consider whether silent write failures
    and queue drops need visible counters or diagnostics.
4.  **CEPA evaluation:** Define a reproducible way to evaluate CEPA
    state/intent interpretation and decision outcomes.
5.  **IR outcome verification:** Determine whether any independent
    feedback can establish that the TV actually responded.
6.  **Shadow validation:** Add a held-out or time-based evaluation
    before making claims about generalisation.
7.  **Feedback use:** Decide whether user feedback should remain a
    research log or later become a separately validated training signal.
8.  **Repeated feedback:** Consider preventing multiple ratings of the
    same latest sample, or explicitly treating them as separate human
    annotations.
9.  **Class coverage:** Ensure the Behavior Lab handles models trained
    without every possible action class.
10. **Configuration consistency:** Explain the difference between the
    supplied calibration description and current afternoon target.
11. **Runtime environment:** Verify supported Python and dependency
    versions in a reproducible setup.
12. **Unused/legacy database references:** Trace references before
    removing the empty root-level database or changing storage layout.

## 17. Recommended system boundaries

Keep these responsibilities separate:

-   **Main AdBuster engine:** audio capture, signal processing,
    detection, CEPA integration, decision-making, safeguards, and
    command dispatch.
-   **VolMaster service:** local HTTP interface, Broadlink
    discovery/authentication, IR transmission, reconnect handling, and
    service-level command safeguards.
-   **Telemetry:** local operational records and export.
-   **Suggestions engine:** non-authoritative operational diagnostics.
-   **AI Shadow:** offline/history-based behaviour imitation and
    read-only observation.
-   **Feedback store:** human annotations for later research.

AI Shadow should remain clearly identified as experimental and
observational unless a separately reviewed architecture change
explicitly authorises a different role.

## 18. Public documentation wording

Recommended concise description:

> AdBuster 3.0 NEXT is an experimental microphone-based TV
> loudness-stabilisation prototype. It combines room-level audio
> measurement, an existing ML detector for ad-like audio patterns, CEPA
> contextual decision logic, time-of-day target profiles, local
> telemetry, and Broadlink IR control. AI Shadow is a separate read-only
> research module that learns to imitate historical program decisions
> and compares its predictions with the main system. It does not control
> the TV. The prototype's current implementation and evaluation limits
> are documented separately; successful IR transmission is not proof of
> a physical TV response.

Avoid claims that the prototype: - understands the content of a TV
programme; - detects every advertisement reliably; - guarantees a stable
perceived loudness; - proves CEPA is correct or superior; - uses Shadow
to improve live control; - confirms TV volume changes from an IR send
response.

------------------------------------------------------------------------

**End of consolidated review record.**

This document is intended to be the working reference for future
AdBuster 3.0 NEXT analysis. Revisit an already reviewed source file only
when new evidence, a code change, a runtime failure, or a specific
unresolved question makes that necessary.
