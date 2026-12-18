

![AdBuster 3.0 NEXT](https://github.com/AdBusterOfficial/Adbuster--WinApp/blob/main/labs/AdBuster%203.0/NEXT/AdBuster%203.0%20NEXT.png)

# AdBuster 3.0 NEXT

An isolated trial build. All controls, Broadlink connection status, calibration, and audio monitoring are presented in one window. It reuses the existing trained ad model, CEPA logic, and feature extractor. The original project files are left in place.

See [AdBuster 3.0 Prototype Notes](https://adbusterofficial.github.io/Adbuster--WinApp/labs/AdBuster%203.0/AdBuster_3.0_Prototype_Notes) for the integrated prototype scope, first log observations, current test settings, and follow-up items.

### Technical Documentation & Research

For a deeper look at the current AdBuster 3.0 NEXT implementation and ongoing research, visit the documentation portal:

**[Browse NEXT Documentation](https://adbusterofficial.github.io/Adbuster--WinApp/labs/AdBuster%203.0/NEXT/docs/)**

The documentation portal includes:

- **Consolidated System Review** — technical review of the NEXT architecture, implementation, components and current system status.
- **Telemetry and AI Shadow Research Notes** — research notes covering telemetry, CEPA integration, AI Shadow and behavioural analysis.

## Quick start

### 1. Installation
Install Python 3.10+ and the packages listed in `requirements.txt`.

### 2. Start AdBuster
Open `Start.bat`.

The local TV-control service starts automatically inside the AdBuster app. There is no separate VolMaster window.

- Click **STOP TV CONTROL SERVICE** in the TV card to stop the service without closing AdBuster.
- Close AdBuster to stop all services.

### 3. Connect the TV controller
Wait for **TV CONTROLLER CONNECTED**.

The IP and MAC fields are prefilled from the copied configuration. Change them only if the controller uses a different address.

Click **CONNECT TV CONTROLLER**.

### 4. Start automatic listening
Click **START LISTENING**.

Once the controller is connected, AdBuster automatically analyzes the TV sound and sends volume corrections when its rules call for them.

Click **STOP LISTENING** to pause automatic control.

### 5. Manual IR controls
Use the following buttons to send manual IR commands:

- **VOL +** — Increase volume.
- **VOL −** — Decrease volume.
- **MUTE** — Mute the TV.
- **POWER** — Send the power command.

Manual volume commands bypass the automatic pause and rate cap, with a 0.5-second repeat guard.

Mute and power commands are sent immediately.

## Signal Analysis and Automatic Volume Control

### Signal Analysis

Signal analysis uses CEPA together with the ad model and target-level rules (**HYBRID mode**).

- Signal level is based on block RMS.
- The RMS value is mapped from −80 to −30 dBFS onto a 0–60 scale.
- Smoothing is applied to reduce sudden jumps.

### Time-Based Target Levels

Targets are stored separately for four daily periods:

| Period | Time |
|---|---|
| Night | 23:00–06:00 |
| Morning | 06:00–12:00 |
| Afternoon | 12:00–18:00 |
| Evening | 18:00–23:00 |

The active target switches automatically according to local time.

Each period has a default target until you calibrate it or adjust it using the slider.

**Important:** The slider changes the target setpoint, not the TV volume immediately.

### Calibration and Arming

AdBuster does not calibrate itself from live program audio.

After updating the meter, you must calibrate or set a target before automatic control can be armed.

Manual controls remain available during this process.

### Automatic Volume Correction Rules

Automatic corrections use the following thresholds:

| Condition | Required duration | Action |
|---|---:|---|
| Level more than 2 points above target | 2 seconds | Volume down |
| Level more than 2 points below target | 6 seconds | Volume up |

CEPA volume suggestions are subject to these target-level rules.

### Safety Limits

Automatic volume commands are restricted by two limits:

- Maximum of **3 volume steps per 2 minutes**.
- A **20-second safety pause** between automatic volume steps.

### Controller Disconnection and Recovery

If the controller disconnects while listening, the Broadlink watchdog:

1. Checks authentication every 3 seconds.
2. Retries discovery and authentication using a capped backoff.
3. Keeps volume commands paused while disconnected.
4. Maintains a 2-second pause after reconnection.

Automatic corrections resume after the next healthy status poll.

### Calibration Pause

During calibration, automatic corrections are paused for 20 seconds.

After this period, automatic corrections resume.
## Calibration

Start listening during the time period you want to set, play ordinary TV audio at your usual setting, and click **CALIBRATE ACTIVE PERIOD · 20 SEC** in the Volume Target card. The app measures for twenty seconds and saves the median level plus two points for that period only. The median is less affected by brief loud or quiet moments than an average. Calibration does not send a volume command. The slider edits the active period's target directly. Other periods use their saved targets or defaults until you set them. AdBuster switches the active target automatically at 06:00, 12:00, 18:00, and 23:00; it does not recalibrate from live content.

## Safety and data

Ad-like audio uses the existing 4-feature ML model over 1,024 samples. A possible-signal hint appears at score 0.55; a confirmed model detection requires at least four of the last twelve scores to reach 0.70. The detection is shown even when the audio level is low, while CEPA receives ad context only at level 16 or above. A possible-signal hint alone does not cause a volume command. The model does not detect dialogue. Music is not automatically identified in this simplified trial.

Automatic control starts with listening when the Broadlink controller is connected. The AdBuster enforces at least 20 seconds between automatic volume steps and caps automatic corrections at three steps in two minutes. The local Broadlink service persists the automatic 20-second limit through restarts. Manual volume commands bypass that automatic pause and have a 0.5-second repeat guard. Requests are not retried after a timeout.

Audio analysis and the interface run separately. A live analysis log in the Signal Monitor shows one detailed sample per second and command events. Session levels, decisions, CEPA state, and command events are stored locally in `data/session.sqlite3`; raw audio is not saved. Use **EXPORT CSV** to create a detailed samples CSV and a companion `-events.csv` file. The samples file records levels and decision context twice per second; the events file records command requests/results, connection changes, calibration, and CEPA traces.

## AI Behavior Lab (shadow mode)

`Start_Behavior_Lab.bat` is a separate, optional viewer. First choose **1** to train a local `ML/behavior_policy_shadow.pkl` from existing telemetry decisions; then choose **2** to open the visual monitor. The model learns to imitate historic CEPA/AUTO outcomes (`HOLD`, `WAIT`, `VOLUME_DOWN`, `VOLUME_UP`) from level, target, current ad-model score, and CEPA state.

The lab is strictly read-only: it does not open an audio device, start the TV controller, send IR commands, modify \audio_engine.py\, modify the live ad model, or modify CEPA. Its prediction is a visible experiment only; live volume control remains entirely under the existing CEPA and safety rules.

<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/labs/AdBuster%203.0/NEXT/AI_shadow.png" alt="AI Shadow Agreement" width="900">
</p>

*Example of agreement between the live AdBuster 3.0 (NEXT) engine and AI Shadow.*

The Lab also has four optional feedback buttons: **GOOD DECISION**, **BAD DECISION**, **SHOULD BE QUIETER**, and **SHOULD BE LOUDER**. Each click records the visible decision context (level, target, ad score, CEPA state, and model suggestion) in the separate local file \data/behavior_feedback.sqlite3\. It records no raw audio and does not alter \data/session.sqlite3\, the existing model, or live TV control. These human ratings are the data for a later personalised behaviour model.

<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/labs/AdBuster%203.0/NEXT/AI_shadow_2.png" alt="AI Shadow Difference" width="900">
</p>

*Example of disagreement, where AI Shadow suggests a different action while remaining in observation-only mode.*

## Device settings

This trial uses a copy of the Broadlink IP/MAC configuration and IR codes from the source project. It can run alongside the existing app. Logs and runtime data are kept in this folder.

---

## Experimental Status

AdBuster 3.0 (NEXT) is an experimental research prototype currently focused on behavioural evaluation, AI Shadow validation, and real-time decision analysis. Features and decision models described in this document are subject to ongoing testing and refinement.

<br>

← [Go to Newsletter](https://adbusterofficial.github.io/Adbuster--WinApp/newsletter/)

← [Go to CEPA Logic Wiki](https://adbusterofficial.github.io/Adbuster--WinApp/wiki/)

← [Go to AdBuster PRO Repository](https://github.com/AdBusterOfficial/Adbuster--WinApp)

← [Go to AdBuster Main Page](https://adbusterofficial.github.io/Adbuster--WinApp/)

---

© 2026 **D.P-G. | AdBuster Research Labs, Dublin**

<br>

<p align="center">
 <img src="https://raw.githubusercontent.com/AdBusterOfficial

 <br>

<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/footer.png" alt="Footer" width="100%">
</p>

