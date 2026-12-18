# AdBuster NEXT --- Telemetry and AI Shadow Data Flow

**Document status:** Working notes for further development\
**Date:** 18 December 2026\
**Scope:** Review of `audio_engine.py`, `telemetry.py`,
`cepa_plugin.py`, VolMaster, and the previously reviewed
`behavior_policy.py`\
**Purpose:** Preserve the technical findings, distinguish facts
confirmed by the reviewed code from points that still require
verification.

------------------------------------------------------------------------

## 1. Purpose and scope

This document consolidates the findings so far about data flow in
AdBuster 3.0 NEXT, local telemetry recording, and the way AI Shadow uses
recorded data.

AI Shadow is a separate experimental research layer. It observes and
analyses historical data. In the described read-only mode, it does not
control the audio device or television and does not send IR commands.

CEPA Logic and AI Shadow have different roles:

-   **CEPA Logic** interprets events and their context and participates
    in decision-making.
-   **AI Shadow** learns behavioural patterns from historical telemetry
    and can predict decisions.
-   **Telemetry / Event Recorder** stores samples and events locally in
    an SQLite database.

An experimental research prototype should not be presented as a
completed consumer product.

## 2. Overall data flow

Based on the code reviewed so far, the data flow is:

`microphone → audio_engine.py → audio analysis / ad detection / CEPA → decisions and system state → Telemetry → data/session.sqlite3 → behavior_policy.py → AI Shadow`

Important distinctions:

-   `audio_engine.py` performs live analysis and passes data to the
    recorder.
-   `telemetry.py` stores samples and events.
-   `behavior_policy.py` reads historical data and trains a separate
    behavioural model.
-   AI Shadow is not the same component as the active ad-detection
    model.

## 3. `audio_engine.py` --- source of telemetry

In the reviewed code, `AdBusterEngine` initializes the recorder at:

`data/session.sqlite3`

The code includes:

-   `Telemetry(self.root / "data" / "session.sqlite3")`
-   a `_telemetry_samples` queue with a maximum capacity of 1000 items,
-   a separate writer thread, `_write_telemetry_samples()`.

Samples are passed to `Telemetry.sample(**values)`. The reviewed code
passes the following fields:

-   `level`
-   `raw`
-   `target`
-   `probability`
-   `ad`
-   `context`
-   `candidate`
-   `ad_hits`
-   `decision_source`
-   `decision_reason`
-   `cepa_state`
-   `cepa_intent`
-   `cepa_confidence`
-   `perception_kind`
-   `cepa_diff`
-   `armed`
-   `server_connected`
-   `cooldown`
-   `rms_dbfs`
-   `target_period`

In the reviewed code, samples are generated approximately every 0.5
seconds. If the telemetry queue is full, a sample may be skipped so that
the audio-analysis path is not blocked.

Approximately every 5 seconds, `audio_engine.py` also records a
`cepa_trace` event if `self.cepa.last_trace` is available.

The reviewed code also explicitly records events related to:

-   model readiness or errors,
-   monitoring start and stop,
-   automatic-control arming and disarming,
-   manual command requests and results,
-   calibration start and completion,
-   audio errors,
-   command reservation,
-   command results and timeouts.

The event names visible in the reviewed code include: `model_ready`,
`model_error`, `monitor_started`, `monitor_stopped`, `control_armed`,
`control_disarmed`, `manual_command_requested`, `manual_command_result`,
`manual_command_timeout`, `calibration_started`,
`calibration_completed`, `calibration_result`, `audio_error`,
`command_reserved`, `command_result`, `command_timeout`.

## 4. `telemetry.py` --- local database

The file defines the `Telemetry` class, which stores data locally in
SQLite.

### 4.1. Database and table creation

The constructor accepts a `Path`, creates its parent directory, and
creates two tables if they do not already exist:

-   `samples`
-   `events`

The default location used by the reviewed `audio_engine.py` is:

`data/session.sqlite3`

### 4.2. The `samples` table

The table stores samples describing the system state. Its initial
columns are:

-   `id`
-   `ts_utc`
-   `level`
-   `raw`
-   `target`
-   `ad_probability`
-   `ad_detected`
-   `context`
-   `candidate`

The code migrates an existing table by checking
`PRAGMA table_info(samples)` and adding any missing columns without
deleting the existing history.

Additional columns added by the migration:

-   `ad_hits`
-   `decision_source`
-   `decision_reason`
-   `cepa_state`
-   `cepa_intent`
-   `cepa_confidence`
-   `perception_kind`
-   `cepa_diff`
-   `armed`
-   `server_connected`
-   `cooldown`
-   `meter_version`
-   `rms_dbfs`
-   `target_period`

The default value of the `meter_version` argument in `sample()` is
`rms-v3`.

### 4.3. The `events` table

The events table contains:

-   `id`
-   `ts_utc`
-   `kind`
-   `detail`

Before insertion, `detail` is limited to 1000 characters.

### 4.4. Timestamps and concurrency

Timestamps are stored in UTC using ISO format with millisecond
precision.

Both write methods use a `threading.Lock`. SQLite connections use
`timeout=3.0` and `PRAGMA busy_timeout=3000`.

### 4.5. Error handling

The `event()` and `sample()` methods catch all exceptions and execute
`pass`. This means that a write error is neither propagated nor visibly
reported by these methods.

This is an important diagnostic limitation: the absence of an exception
in the main application flow does not prove that every sample or event
was successfully stored.

### 4.6. CSV export

`export_csv(destination)` creates two files:

1.  the specified CSV file containing samples,
2.  an events file named `<filename>-events.csv`.

The sample export includes level, target, ad detection, context,
decisions, CEPA fields, arming state, server connection, cooldown, and
target period.

## 5. Relationship between `samples` and `events`

Both tables are stored in the same database, but the reviewed schema
does not define a direct foreign key or identifier connecting a specific
sample to a specific event.

Each table has its own `id` and `ts_utc`. The records can be analysed in
relation to their timestamps, but the code does not establish a
one-to-one relationship between a sample record and an event record.

The current schema should therefore not be described as having an
explicit sample-to-event link.

## 6. AI Shadow --- use of recorded data

The earlier review of `behavior_policy.py` indicates that the module:

-   reads samples from `data/session.sqlite3`,
-   uses historical data,
-   uses the existing CEPA/AUTO decision as a teacher label,
-   trains a `RandomForestClassifier`,
-   saves a separate model at `ML/behavior_policy_shadow.pkl`.

The previously reviewed module description states that it does not
import the audio engine and does not send commands to the television.

The AI Shadow decisions identified so far include: `HOLD`, `WAIT`,
`VOLUME_DOWN`, `VOLUME_UP`.

The Shadow model is separate from the active ad-detection model. Do not
claim that Shadow replaces the live ad model or controls it unless the
code confirms that behaviour.

### 6.1. Items still requiring verification

To document the model training precisely, the full `behavior_policy.py`
should be checked against the actual `samples` schema. In particular,
verify:

-   the exact list of columns used as input features,
-   the exact method used to create labels,
-   how empty or missing values are handled,
-   which records are skipped and under what conditions,
-   how the training data is split and whether validation is performed,
-   how the model is saved and subsequently loaded.

The existence of a database column does not, by itself, mean that AI
Shadow uses it during training.

## 7. CEPA Logic PRO --- findings from the reviewed `cepa_plugin.py`

The reviewed module exposes the `CepaLogicProEngine(level, ml_flags)`
engine, which can return:

-   `VOL_UP`
-   `VOL_DOWN`
-   `None`

The code contains a perception layer and logic that interprets the level
and flags passed to the engine.

However, conclusions about the entire CEPA system should not be drawn
from this file alone. The following must be treated as separate stages:

-   an internal CEPA trace or state,
-   a decision generated by CEPA,
-   recording that information through `audio_engine.py`,
-   sending a command to VolMaster,
-   the television actually changing its volume.

These are distinct stages.

## 8. VolMaster --- the boundary between a command and TV response

In the reviewed VolMaster 1.1.7 PRO code:

-   a local Flask server is provided,
-   the `/status` endpoint is available,
-   the `/send` endpoint is available,
-   programmed IR codes are sent through Broadlink,
-   the application maintains its own log and command counters,
-   configuration and IR codes are stored separately.

The `send_ir(cmd)` function calls `device.send_data(IR_CODES[cmd])`. The
code records the command and updates counters.

This confirms an attempt to send IR data through the Broadlink device.
It does not confirm that the television physically executed the command
or changed its volume.

In the reviewed version, the `/send` endpoint returns the text `OK`
after calling `send_ir()`. Since `send_ir()` does not return a success
status, the `OK` response alone is not reliable confirmation that the
command was successfully executed.

## 9. Port mismatch requiring clarification

In the reviewed VolMaster code, the default server port is **5000**.

In the reviewed `audio_engine.py`, the VolMaster address is:

`http://127.0.0.1:5001`

This is a discrepancy between the two code excerpts provided. It may
result from different versions, configuration settings, or copies of the
files. It should not automatically be treated as a fault in the working
installation.

Verify in the current environment:

-   which port the current VolMaster instance actually uses,
-   whether the port is overridden by configuration,
-   whether `audio_engine.py` and the running VolMaster belong to the
    same version.

Also note that the reviewed VolMaster code did not explicitly implement
the `BLOCKED` / `ERROR` responses handled by `audio_engine.py`. This is
another point to compare across versions, not standalone proof of a
failure.

## 10. What can currently be stated with confidence

Based on the code reviewed so far:

1.  AdBuster NEXT has a local telemetry mechanism that writes to SQLite.
2.  Both system-state samples and separate events are recorded.
3.  Samples contain more than audio level data: they also include
    context, ad-detection information, decisions, and CEPA fields.
4.  The existing database is extended through column migrations without
    deleting its previous history.
5.  `audio_engine.py` passes samples to a separate writing mechanism
    instead of writing to the database directly from the audio callback.
6.  AI Shadow reads historical data from `data/session.sqlite3` and
    trains a separate behavioural model.
7.  The previously reviewed `behavior_policy.py` describes a read-only
    mode and does not send commands to the TV.
8.  VolMaster sends IR codes through Broadlink, but a log entry or HTTP
    response does not prove that the television executed the command.
9.  The current `samples` and `events` schema has no explicit key
    linking records in the two tables.

## 11. Open items for further work

Recommended order for the next verification steps:

### Stage A --- detailed AI Shadow analysis

Review the complete `behavior_policy.py` again and prepare a map:

`SQLite columns → model features → labels → training → prediction → decision displayed in AI Behavior Lab`

### Stage B --- remaining AI Shadow files

Compare the responsibilities and behaviour of:

-   `behavior_policy.py`
-   `behavior_lab.py`
-   `telemetry.py`
-   `train_behavior_shadow.py`

Also verify the location of `ML/behavior_policy_shadow.pkl` and the
`data/behavior_feedback.sqlite3` database. Do not assume that feedback
is used during training until the code confirms it.

### Stage C --- VolMaster connection consistency

Compare the versions of `audio_engine.py` and VolMaster that are
actually running, especially the port, endpoints, and response format.

### Stage D --- recorder reliability

Consider whether telemetry write errors should be reported in a log
instead of being silently ignored. Do not change this automatically
without assessing the impact on audio stability.

### Stage E --- data quality

Check the number of samples, time ranges, missing data, label
distribution, and consistency between historical data and the schema
expected by the current Shadow model.

## 12. Principles for accurate project documentation

Future documentation should preserve these distinctions:

-   **Observation** is not the same as an **event**.
-   An **event** is not the same as **context**.
-   **Context** is not the same as a **decision**.
-   A **decision** is not the same as a **command being sent**.
-   A **sent IR command** is not proof of a **confirmed television
    response**.
-   The presence of a database column does not prove that a model uses
    it as a feature.
-   A working AI Shadow prototype is an experimental implementation, not
    automatically a completed product.

------------------------------------------------------------------------

**End of working notes.** Update this document as additional files are
reviewed and compared with the code actually running in the AdBuster
NEXT environment.

