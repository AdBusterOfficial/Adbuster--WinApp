# AdBuster 3.0 → AdBuster 3.0 NEXT
## Evolution and Development Comparison

**AdBuster Research Labs**

| Document information | Details |
|---|---|
| **Document status** | Project development comparison |
| **Date** | 18 December 2026 |
| **Project** | AdBuster Research Labs |
| **Author** | D.P-G. |

---

## 01 — Introduction

AdBuster 3.0 and AdBuster 3.0 NEXT represent two stages in the development of the AdBuster experimental system.

AdBuster 3.0 is an earlier hybrid prototype combining audio analysis, machine learning, CEPA Logic and Broadlink IR television control.

AdBuster 3.0 NEXT is an isolated experimental development build that continues this work with a more integrated application interface and additional research capabilities.

NEXT is not presented as a finished consumer product or a completely new system.

Its purpose is to provide a separate environment for further integration, testing, observation and development.

## 02 — Main Differences

| Area | AdBuster 3.0 | AdBuster 3.0 NEXT |
|---|---|---|
| **Project stage** | Hybrid experimental prototype | Isolated experimental development build |
| **Main purpose** | Demonstrating the combination of audio analysis, ML, CEPA and TV control | Further integration, testing and research |
| **Application interface** | Earlier prototype interface | Integrated single-window interface |
| **Audio monitoring** | Audio signal analysis | Integrated audio monitoring |
| **Calibration** | Existing prototype functionality | Calibration available in the integrated interface |
| **Broadlink** | IR-based television control | Broadlink connection and controls presented in the same application window |
| **Ad detection** | Existing trained machine learning model | Reuses the existing trained ad model |
| **Feature extraction** | Existing feature extraction component | Reuses the existing feature extractor |
| **CEPA Logic** | Integrated decision logic | Reuses the existing CEPA logic |
| **Telemetry** | System observations and event data | Continued telemetry analysis and research |
| **AI Shadow** | Not a central component of the earlier prototype | Separate experimental behaviour-analysis component |
| **Project files** | Original prototype files | Original project files are left in place |

## 03 — AdBuster 3.0
### Hybrid Prototype

AdBuster 3.0 explores the integration of several components into one experimental system.

**Its main elements include:**

- Audio signal analysis.
- Machine learning-based advertisement detection.
- CEPA Logic for contextual event interpretation.
- Automatic volume decision-making.
- Broadlink infrared communication with a television.

The prototype investigates how these components can work together in a real-time environment.

It provides the foundation for subsequent development in NEXT.

## 04 — AdBuster 3.0 NEXT
### Isolated Experimental Build

NEXT introduces a more integrated application environment.

**The main interface brings together:**

- Application controls.
- Broadlink connection status.
- Audio monitoring.
- Calibration.
- Existing system functionality.

NEXT reuses the existing trained advertisement model, CEPA logic and feature extractor.

The original project files are left in place, allowing NEXT to be developed and tested separately from the earlier project structure.

This approach provides an environment for further development without treating the earlier prototype as a finished or obsolete system.

## 05 — AI Shadow
### Additional Research Direction

One of the important research developments associated with NEXT is AI Shadow.

AI Shadow investigates whether historical system telemetry and previously observed decisions can help identify and predict behavioural patterns.

**Its experimental implementation explores:**

- Historical telemetry analysis.
- Machine learning-based behaviour modelling.
- Learning from previously recorded CEPA/AUTO decisions.
- Prediction of behavioural actions.
- Comparison between model predictions and recorded system behaviour.

**The experimental action categories include:**

| Action | Description |
|---|---|
| `HOLD` | Maintain the current state |
| `WAIT` | Wait before taking an action |
| `VOLUME_DOWN` | Predict a volume decrease |
| `VOLUME_UP` | Predict a volume increase |

### Separation from CEPA Logic

AI Shadow and CEPA Logic have different responsibilities.

| CEPA Logic | AI Shadow |
|---|---|
| Interprets events in context. | Observes historical behaviour. |
| Supports the system's decision-making process. | Learns patterns from recorded system data. |
| Participates in the live decision process. | Investigates possible future behaviour. |

> **AI Shadow operates in read-only observation mode.**
>
> It does not control the television, send Broadlink commands or replace the live CEPA decision process.

This separation allows behavioural research to continue independently of the live control system.

## 06 — Development Continuity

NEXT builds upon the work already present in AdBuster 3.0.

It does not require the project to be treated as a completely new implementation.

The existing trained model, CEPA logic and feature extraction components are reused.

The new development environment focuses on improving integration and providing additional opportunities for testing and research.

AI Shadow represents a separate research direction built around the observation of system behaviour.

## 07 — Current Experimental Scope

Both AdBuster 3.0 and NEXT should be understood as experimental development work.

The existence of an integrated interface does not mean that every component has reached final validation.

The system remains subject to testing, observation and further refinement.

AI Shadow is also an experimental research component. Its predictions and training results should not be interpreted as proof of autonomous or independently validated decision-making.

The comparison describes the development direction and architectural differences rather than claiming that NEXT is a finished product.

## 08 — Summary

The relationship between the two versions can be summarised as follows:

### AdBuster 3.0

An earlier hybrid prototype exploring the combination of audio analysis, machine learning, CEPA Logic and Broadlink television control.

### AdBuster 3.0 NEXT

An isolated experimental build that continues the existing work through a more integrated application interface and additional development and testing capabilities.

### AI Shadow

A separate experimental research direction within NEXT, investigating historical telemetry, behavioural patterns and prediction without controlling the live television system.

Together, these stages represent the ongoing evolution of AdBuster from an integrated hybrid prototype towards a more structured experimental development and research environment.

---

<p align="center">
  © 2026 <strong>D.P-G. | AdBuster Research Labs, Dublin</strong>
</p>
