# AdBuster Research Update — Exploring NEXT and AI Shadow

Independent technology research involves more than developing new features. It also requires understanding how system components interact, how information flows through an application, and whether historical data can provide new insights for future development.

My recent work has focused on reviewing the architecture of AdBuster 3.0, developing the isolated NEXT environment, and exploring a separate experimental AI research direction called AI Shadow.

## From AdBuster 3.0 to NEXT

AdBuster 3.0 is an experimental hybrid prototype combining several components:

- Audio signal analysis.
- Machine learning-based advertisement detection.
- CEPA Logic for contextual event analysis.
- Automatic volume decision-making.
- Broadlink IR communication for TV control.

AdBuster 3.0 NEXT represents a further stage of experimental development. Its main objective is to integrate important controls and monitoring functions into a single application window, including audio monitoring, calibration, control settings and Broadlink connection status.

NEXT reuses the existing trained advertisement model, CEPA logic and feature extraction components. It operates as an isolated development environment, leaving the original project files in place.

## Understanding the Data Flow

An important part of the NEXT architecture is system telemetry.

Operational information is recorded in a local SQLite database. This includes audio measurements, advertisement detection results, contextual states, decisions and selected system events.

This provides a historical record that can be used to examine system behaviour and support further research.

An important distinction must be maintained between a recorded decision, an issued command and a confirmed physical change in TV volume. These represent separate stages and should not be treated as equivalent evidence.

## Introducing AI Shadow

AI Shadow is a separate experimental research component within AdBuster 3.0 NEXT.

It investigates whether historical system telemetry and previously recorded decisions can be used to train a model that independently predicts possible system actions.

The initial implementation uses a Random Forest classification model, trained using historical observations and previously recorded CEPA/AUTO decisions as training references.

Its prediction categories include:

- HOLD
- WAIT
- VOLUME_DOWN
- VOLUME_UP

AI Shadow generates its own predictions based on its model and input data. These can be compared with decisions made by the main AdBuster application, making it possible to examine where the two approaches agree or differ.

The component operates in read-only observation mode. It does not control the television or send Broadlink commands. Its predictions remain separate from the active decision-making process.

## CEPA Logic and AI Shadow — Different Approaches

CEPA Logic and AI Shadow have distinct research roles.

CEPA Logic focuses on interpreting events and their context to support decisions within the main system.

AI Shadow uses historical system behaviour to develop and generate its own behavioural predictions.

In simple terms:

**CEPA interprets the current situation. AI Shadow learns from historical behaviour and predicts possible actions independently.**

Comparing their outputs provides an opportunity to investigate different approaches to decision-making without allowing the experimental model to interfere with the main application.

## Verification and Further Research

The architectural review has also identified areas requiring further technical verification:

- Telemetry reliability and data quality.
- Model input features and training labels.
- Training and validation methods.
- Consistency between individual system components.

These areas are important because a functioning prototype does not automatically mean that every component or prediction has been validated.

The next stage of research will focus on examining these aspects, evaluating experimental results and documenting the behaviour of the system more thoroughly.

## Continuing the Research

AdBuster 3.0 NEXT, CEPA Logic and AI Shadow represent related but distinct areas of ongoing independent technology research.

The objective is to continue developing, testing and analysing these components while documenting both their capabilities and limitations.

Rather than presenting experimental implementations as finished solutions, this work records the actual development process, the evidence gathered so far and the questions that still need to be investigated.

Independent research is a gradual process, and every verified step contributes to a better understanding of the technology.

---

© 2026 D.P-G. | AdBuster Research Labs, Dublin
