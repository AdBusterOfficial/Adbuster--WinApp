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

The initial implementation uses a Random Forest classification model, trained using historical observations and previously recorded system decisions as training references.

Its prediction categories include:

- HOLD
- WAIT
- VOLUME_DOWN
- VOLUME_UP

AI Shadow generates its own predictions based on its model and input data. These can be examined alongside decisions made by the main AdBuster application, making it possible to investigate similarities and differences between the two approaches.

The component operates in read-only observation mode. It does not control the television or send Broadlink commands. Its predictions remain separate from the active decision-making process.

## CEPA Logic and AI Shadow — Different Approaches

CEPA Logic and AI Shadow have distinct research roles.

CEPA Logic focuses on interpreting events and their context to support decisions within the main system.

AI Shadow uses historical system behaviour to develop and generate its own behavioural predictions.

In simple terms:

**CEPA interprets the current situation. AI Shadow learns from historical behaviour and predicts possible actions independently.**

Comparing their outputs offers an opportunity to investigate different approaches to decision-making without allowing the experimental model to interfere with the main application.

## Future Development of AI Shadow

An important direction for future AI Shadow development is the systematic recording of its own predictions.

The current implementation generates independent behavioural predictions, but a dedicated mechanism for automatically preserving every prediction as a permanent historical record has not yet been established.

A future development stage could introduce a mechanism to save proposed actions together with relevant input data, timestamps and available prediction results.

Once sufficient historical data has been collected, this would make it possible to examine how AI Shadow predictions compare with decisions made by the main AdBuster system.

Potential research areas include:

- Identifying situations where AI Shadow proposes a different action from the main system.
- Examining recurring patterns in these differences.
- Evaluating the consistency and repeatability of predictions.
- Investigating the quality and limitations of the model's independent predictions.

Any future recording mechanism would remain separate from the main control process. AI Shadow would continue operating in read-only observation mode, without directly controlling the television or issuing Broadlink commands.

## Verification and Further Research

The architectural review has also identified areas requiring further technical verification:

- Telemetry reliability and data quality.
- Model input features and training labels.
- Training and validation methods.
- Consistency between individual system components.
- Existing prediction storage capabilities and the possibility of preserving AI Shadow's predictions in a separate history.

The first step will be to verify the current implementation and determine exactly what prediction information is already available and whether any of it is being stored.

A functioning prototype does not automatically mean that every component or prediction has been validated. Each area requires examination before stronger conclusions can be drawn.

## Continuing the Research

AdBuster 3.0 NEXT, CEPA Logic and AI Shadow represent related but distinct areas of ongoing independent technology research.

The objective is to continue developing, testing and analysing these components while documenting both their capabilities and limitations.

The research continues through experimentation, technical development and the exploration of new possibilities.

AdBuster 3.0 NEXT provides a foundation for further work on system integration, contextual decision-making and experimental AI behaviour analysis.

Each stage opens new opportunities to investigate how these technologies can work together and evolve.

Independent research is a gradual process, and every verified step contributes to a better understanding of the technology.

---

© 2026 D.P-G. | AdBuster Research Labs, Dublin
