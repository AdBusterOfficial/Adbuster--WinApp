<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/newsletter/AdBuster%20Research%20Notes%20Cover.png" alt="AdBuster Research Notes" width="100%">
</p>

# AdBuster 3.0 NEXT — From Telemetry to Intelligent Diagnostics

### Building a Data-Driven Research Infrastructure for Context-Aware Audio Systems

**Independent Research & Development · AdBuster Research Labs · Dublin, Ireland**

---

## 1. Introduction: Beyond Real-Time Audio Processing

The development of AdBuster 3.0 NEXT represents an important step in the evolution of the AdBuster research environment.

Earlier development focused primarily on real-time audio measurements, advertisement detection, contextual evaluation and automated volume control. As the system became more complex, another engineering challenge emerged:

**How can we understand what the system is doing, why it behaves in a particular way, and whether its decisions are consistent with the conditions it observes?**

Answering this question requires more than a working detection algorithm. It requires a reliable infrastructure for collecting, preserving, inspecting and interpreting operational data.

AdBuster 3.0 NEXT therefore introduces a broader research approach built around several complementary components:

- Local telemetry and structured event recording.
- SQLite database inspection and auditing.
- CSV data export for external analysis.
- SuggestionsEngine for operational diagnostics.
- CEPA Logic for contextual evaluation.
- AI Shadow as an independent experimental environment for behavioural research.

These components serve different purposes. Together, they provide a foundation for investigating not only what the system detects, but also how its behaviour develops over time.

The objective is not simply to collect more data. It is to make the development process more measurable, traceable and technically accountable.

---

## 2. Telemetry: Establishing a Reliable Data Foundation

A real-time system produces information continuously. Without structured recording, much of that information disappears as soon as the application session ends.

The Telemetry module addresses this problem by storing selected measurements and operational events in a local SQLite database.

The implementation uses two principal tables.

### The events table

The `events` table records individual system events:

- `id` — unique event identifier.
- `ts_utc` — UTC timestamp.
- `kind` — event category.
- `detail` — additional event information.

This structure provides a chronological record of selected operational activities.

### The samples table

The `samples` table stores measurement snapshots and contextual information.

Its fields include:

- `ts_utc` — timestamp.
- `level` — measured audio level.
- `raw` — raw measurement value.
- `target` — current target level.
- `ad_probability` — ML advertisement probability.
- `ad_detected` — advertisement detection flag.
- `context` — current context classification.
- `candidate` — candidate event or classification.

The schema has also been extended with additional diagnostic fields:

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

The cooldown field records whether the system is currently operating within a temporary post-action waiting period. In practical terms, cooldown helps prevent repeated reactions to closely spaced events by introducing a short interval during which additional actions may be limited or suppressed. Recording this state provides useful context when investigating why a particular event resulted in action, delay or no response.

These fields make it possible to investigate relationships between measurements, ML outputs, contextual states and system decisions.

For example, an advertisement detection flag can be examined alongside the ML probability, CEPA state and decision reason. This provides a more informative picture than examining the detection result in isolation.

### Why this matters

A detection result tells us that a condition was identified.

Telemetry helps us investigate what happened around that detection, what the system was observing and how its internal state was represented.

This distinction is essential when analysing complex real-time behaviour.

---

## 3. Database Evolution Without Losing Historical Data

Research software evolves. New diagnostic requirements appear, additional measurements become useful and existing database structures need to accommodate new information.

However, changing a database schema introduces an important responsibility:

**New functionality should not require unnecessary destruction of historical data.**

The Telemetry implementation addresses this through incremental schema migration.

When the database is opened, the module checks the existing structure and identifies columns that are missing. It then adds the required columns using SQLite's `ALTER TABLE` functionality.

This approach allows an existing database to evolve without recreating the entire table.

It is particularly valuable in a research environment where historical observations may be more useful than the latest software version.

Preserving older records makes it possible to:

- Compare behaviour across development stages.
- Investigate changes in detection patterns.
- Examine historical ML confidence values.
- Review earlier contextual classifications.
- Identify possible regressions.
- Evaluate whether an engineering change improved system stability.

Database migration is therefore not merely a technical convenience. It is part of maintaining continuity in the research process.

A further improvement would be to introduce explicit schema versioning and migration logs. This would make it easier to establish exactly which database structure was used during a particular experiment.

---

## 4. Local Data Storage and Privacy-Conscious Architecture

The Telemetry module uses SQLite for local data persistence.

The database is stored at a path supplied to the module, and the required parent directory is created automatically when necessary.

The implementation also includes several practical safeguards:

- A threading lock around database operations.
- A configurable SQLite busy timeout.
- Parameterised SQL statements.
- UTC timestamps with millisecond precision.
- Explicit database connection closure.
- Exception handling around telemetry operations.

These measures help make data recording more predictable.

### Local persistence

The supplied Telemetry implementation writes records to a local SQLite database. It does not contain a mechanism for uploading telemetry to a remote service.

This is an important architectural distinction: the data collection described here is based on local persistence rather than a cloud telemetry pipeline.

The schema stores measurements, classifications and operational metadata. It does not define a system for storing raw audio recordings.

However, the privacy characteristics of the complete AdBuster 3.0 NEXT application must be assessed across all its components, not inferred from the Telemetry module alone.

### An important engineering trade-off

The current implementation catches exceptions during event and sample recording.

This helps prevent a telemetry failure from interrupting the main application. However, silently ignoring every exception also creates a diagnostic weakness.

If database writing fails, the application may continue operating without making the recording failure visible.

A future improvement would be to introduce a separate telemetry error counter or a lightweight diagnostic log.

This would preserve the principle of keeping the main application operational while making data collection failures observable.

---

## 5. SuggestionsEngine: Turning Measurements into Diagnostic Clues

Recording information is only the first step.

The next challenge is to identify patterns that may indicate an operational problem.

The SuggestionsEngine is designed as a lightweight diagnostic component. It examines recent operational events and selected measurement histories to identify conditions that may deserve attention.

It does not directly control the television, issue Broadlink commands or change the application's configuration.

Its purpose is to provide diagnostic clues.

### Rolling event analysis

The engine uses a rolling event window of approximately 180 seconds.

Within this window, it monitors selected operational indicators, including:

- Volume increase commands.
- Volume decrease commands.
- Fallback corrections.
- Drift-related events.
- Ignored voice-related events.

This makes it possible to identify repeated behaviour within a limited period rather than relying exclusively on cumulative totals.

### Example diagnostic conditions

The supplied implementation includes several rule-based checks.

**Repeated downward drift**

If downward drift events reach at least 12 and significantly exceed upward drift events, the engine can suggest checking the input signal or calibration.

**Repeated upward drift**

A corresponding condition exists for upward drift.

**Repeated fallback corrections**

Three or more fallback corrections can generate a warning that the system may be relying on fallback behaviour too frequently.

**Frequent volume commands**

Six or more combined volume increase and decrease events within the rolling window can indicate that the system is making several adjustments in a short period.

**Weak input measurements**

Very low raw measurement values can generate a suggestion to inspect the microphone, its position, gain or television volume.

**Low measured level**

A low level measurement can indicate that the advertisement volume response filter is active.

These are not definitive diagnoses. They are signals that help identify where further investigation may be useful.

### Diagnostic recommendations, not automatic corrections

This distinction is important.

SuggestionsEngine does not establish the underlying cause of every irregularity. It identifies conditions that may be consistent with a particular operational issue.

For example, repeated volume corrections could be associated with calibration, input variability or changing audio conditions.

The engine can recommend investigation, but the available measurements alone may not establish which explanation is correct.

This makes SuggestionsEngine a diagnostic assistant rather than an autonomous control mechanism.

---

## 6. ML Confidence Variation: Understanding Probability Behaviour

One of the more interesting diagnostic features concerns the variation of ML advertisement probabilities.

The SuggestionsEngine maintains a bounded history of probability samples.

The implementation includes:

| Parameter | Value |
|---|---:|
| Maximum stored ML samples | 200 |
| Minimum interval between samples | 0.08 seconds |
| Minimum samples for variation analysis | 20 |
| High standard deviation threshold | 0.30 |

Once enough observations have been collected, the engine calculates the population standard deviation of the stored probability values.

If the standard deviation reaches or exceeds 0.30, the engine can report that ML confidence values are varying considerably.

### Why confidence variation matters

An ML model may produce different probability values under different acoustic conditions.

A sequence such as:

- 0.82
- 0.79
- 0.31
- 0.74
- 0.28
- 0.86

shows considerably more variation than a sequence in which values remain consistently close together.

This does not automatically mean that the model is inaccurate.

Probability variation may reflect:

- Changing audio characteristics.
- Transitions between programme content and advertisements.
- Background noise.
- Differences in signal level.
- Ambiguous acoustic patterns.
- Limitations in the training data.

The standard deviation is therefore a diagnostic measurement, not an accuracy score.

A high value does not, by itself, justify retraining the model.

Before changing the model, the underlying observations should be inspected to determine whether the variation reflects genuine acoustic complexity, inconsistent input conditions or a limitation in the classifier.

This is an example of why diagnostic measurements should guide engineering investigation rather than trigger automatic modifications.

---

## 7. Database Auditing: Knowing What the System Has Recorded

As the research environment grows, it becomes increasingly important to understand the structure and contents of its databases.

The database audit script provides a practical way to inspect the available research data.

It examines three principal SQLite database locations:

- `session.sqlite3`
- `data/session.sqlite3`
- `pro_data/cepa_behavior.sqlite3`

For each database, the script attempts to:

1. Open the database in read-only mode.
2. Identify the available tables.
3. Count records in each table.
4. Inspect column names.
5. Identify declared column types.

It also examines CSV files located in the `EXPORT CSV` directory.

For these files, it records information such as:

- File name.
- File size.
- Available column headers.

The results are written to:

`AdBuster_Audit_Report.txt`

### Why auditing is important

A database may exist without containing the expected information.

A CSV export may be present but have an unexpected structure. A table may contain fewer records than anticipated, or an older database may use a different schema.

The audit script helps identify these situations without modifying the inspected databases.

It is important to distinguish between auditing and analysis.

The script inspects database structure and record counts. It does not train ML models, evaluate detection accuracy or establish whether recorded decisions were correct.

Likewise, reading a CSV header does not constitute a complete analysis of its contents.

The audit report is therefore an inventory and structural inspection tool.

Its value lies in providing a clearer understanding of the available data before more advanced analysis begins.

---

## 8. AI Shadow: An Experimental Environment for Behavioural Research

### What is AI Shadow?

**AI Shadow is an independent experimental research component designed to analyse historical AdBuster telemetry and investigate alternative behavioural and decision-making policies without participating in the live control process.**

This definition describes its architectural role within the AdBuster 3.0 NEXT research environment.

AI Shadow is not another name for CEPA Logic, and it should not be confused with the active decision-making component.

It represents a separate research environment in which historical system behaviour can be examined without directly influencing the operation of the application.

### Why introduce AI Shadow?

In a real-time control system, the active decision engine must operate under practical constraints.

It receives information, evaluates conditions and may initiate an action.

However, investigating alternative decision policies directly inside a live control process introduces unnecessary risks.

An experimental component should be able to examine alternative approaches without changing the behaviour of the operational system.

AI Shadow provides a conceptual separation between:

- The system that makes operational decisions.
- The research environment that investigates how different decisions might behave.

This separation is particularly useful when examining historical telemetry.

### What information can AI Shadow investigate?

Based on the telemetry structure, historical research may include:

- Measured audio levels.
- Raw measurement values.
- ML advertisement probabilities.
- Advertisement detection flags.
- Detection hit counts.
- Context classifications.
- Candidate events.
- CEPA states and intentions.
- CEPA confidence values.
- Decision sources.
- Decision reasons.
- Operational conditions such as cooldown and connection state.

These observations can help reconstruct the information available to the system at different points in time.

The objective is to investigate relationships between observed conditions, system states and recorded decisions.

### Historical analysis versus live control

This distinction is fundamental.

AI Shadow is intended to work with historical telemetry rather than directly processing the live microphone stream as part of the active control loop.

It does not:

- Control the television.
- Send Broadlink IR commands.
- Replace the active Decision Engine.
- Replace CEPA Logic.
- Modify active AdBuster parameters.
- Automatically change the behaviour of the running application.

Its role is experimental and analytical.

A research component that examines possible decisions should not automatically become the component responsible for executing them.

### Alternative behavioural policies

An important research direction is the investigation of alternative decision policies.

For example, a component such as `behavior_policy_shadow` can be used as part of an experimental approach to examining how different behavioural rules might respond to historical conditions.

Questions may include:

- Would a different policy have reacted to the same event?
- Would it have waited for additional observations?
- Would it have interpreted a sequence differently?
- Would it have avoided a potentially unnecessary volume adjustment?
- Would its decisions have been more consistent across similar situations?

These questions are valuable because they move the investigation beyond individual detection events.

They focus on the behaviour of the complete decision process.

However, the existence of a shadow-policy component should not be interpreted as proof that a complete autonomous learning or evaluation system has already been implemented.

The research environment must be validated against actual implementation and test results.

### What AI Shadow does not prove

Historical telemetry has limitations.

It represents what the system recorded under particular operating conditions. It does not necessarily contain every factor that influenced the real-world situation.

A policy evaluated against historical data may reproduce existing biases, incomplete observations or limitations in the original system.

It may also appear successful when evaluated on data that is too similar to the data used during its development.

For this reason, future evaluation should include:

- Clear separation between development and evaluation datasets.
- Testing on observations not used during policy development.
- Comparison against the original operational behaviour.
- Identification of false positives and unnecessary actions.
- Analysis of missed events.
- Reproducible evaluation procedures.
- Explicit criteria for determining whether a policy represents an improvement.

These are validation requirements and research directions, not claims that every capability is already operational.

**AI Shadow should be understood as a controlled research environment for investigating alternative behaviour, not as a finished autonomous AI system.**

---

## 9. From Telemetry to Behavioural Research

The components described above form a broader research workflow.

Each component has a separate responsibility.

| Component | Primary responsibility |
|---|---|
| Telemetry | Records measurements and operational events |
| SuggestionsEngine | Identifies possible operational irregularities |
| Database Audit | Inspects database and export structures |
| CEPA Logic | Evaluates context and behavioural patterns |
| Active Decision Engine | Handles operational decisions |
| AI Shadow | Investigates historical behaviour and alternative decision policies |

This separation is important because collecting data, interpreting data and taking action are different engineering tasks.

A simplified view of the AdBuster 3.0 NEXT research architecture is:

**LIVE AUDIO MEASUREMENTS**  
↓  
**ML DETECTION**  
↓  
**CEPA CONTEXTUAL EVALUATION**  
↓  
**ACTIVE DECISION AND CONTROL**  
↓  
**LOCAL TELEMETRY**

The recorded data can then support separate research activities:

**LOCAL TELEMETRY**  
↓  
**DATABASE AUDIT AND CSV EXPORT**  
↓  
**HISTORICAL DATA ANALYSIS**  
↓  
**AI SHADOW EXPERIMENTS**  
↓  
**ALTERNATIVE BEHAVIOURAL POLICY RESEARCH**

SuggestionsEngine provides an additional diagnostic perspective on recent operational behaviour.

This architecture should not be interpreted as a requirement for every component to execute in one linear sequence. The diagram illustrates their functional relationships and responsibilities.

### CEPA Logic and AI Shadow: Different roles

It is particularly important not to confuse these two concepts.

CEPA Logic is concerned with contextual evaluation: understanding the surrounding conditions, behavioural patterns and whether a system should respond.

Its central principle is:

**Detection is easy. Understanding whether a system should react is much harder.**

AI Shadow has a different purpose.

It provides an experimental environment for examining historical behaviour and investigating alternative decision policies without participating in live control.

In simple terms:

- **CEPA Logic evaluates context within the system's decision architecture.**
- **AI Shadow investigates how alternative behavioural approaches might perform using historical data.**

They are complementary research concepts, not interchangeable components.

---

## 10. Engineering Review: Opportunities for Improvement

The current implementation provides a useful foundation, but several areas deserve further engineering attention.

### 10.1 Telemetry error visibility

The current exception handling prevents telemetry failures from interrupting normal application execution.

However, silently ignoring exceptions makes it difficult to identify missing records.

A separate error counter or diagnostic reporting mechanism would improve observability.

### 10.2 Database write performance

The current implementation opens and closes database connections around individual operations.

This is straightforward and helps isolate database transactions.

However, as the volume of recorded samples increases, the overhead of repeated connection and transaction handling may become significant.

A background writer or batched insertion mechanism could be investigated.

Such a change should be based on measured performance rather than assumption.

### 10.3 Database integrity

Future development could include:

- Explicit schema versioning.
- Migration history.
- Database integrity checks.
- Validation of expected tables and columns.
- Detection of incomplete or inconsistent exports.

These improvements would make historical data easier to maintain and interpret.

### 10.4 SuggestionsEngine diagnostics

The current engine uses understandable rule-based conditions.

Future work could investigate whether its diagnostic suggestions are consistently useful across different operating conditions.

The relationship between its warnings and actual operational problems should be measured before introducing more complex logic.

### 10.5 AI Shadow evaluation

AI Shadow would benefit from a clearly defined experimental framework.

This should specify:

- Which historical records are eligible for analysis.
- How alternative policies are represented.
- How decisions are compared.
- Which performance indicators are used.
- How evaluation data is kept separate from development data.
- How results are reproduced.

Without these controls, an experimental policy may appear better simply because it was evaluated under favourable or incomplete conditions.

---

## 11. Suggested Validation and Testing Strategy

A reliable research environment requires repeatable testing.

The following areas provide a practical starting point.

### Telemetry validation

Verify that:

- Events are written with valid timestamps.
- Sample records contain the expected fields.
- Missing optional values are handled correctly.
- Existing databases migrate without losing historical records.
- Database failures are observable.
- CSV exports contain the expected headers and records.

### SuggestionsEngine validation

Test:

- Repeated upward and downward drift.
- Frequent fallback corrections.
- High volume-command frequency.
- Low raw measurement values.
- Low measured levels.
- Insufficient ML probability samples.
- High ML probability variation.

The objective is to establish whether the generated suggestions correspond to the conditions being tested.

### Database audit validation

Confirm that:

- All expected database paths are inspected.
- Missing databases are reported clearly.
- Table names and column definitions are identified correctly.
- Record counts match direct database queries.
- CSV files are identified.
- The audit report is generated without modifying the inspected databases.

### AI Shadow validation

Before drawing conclusions from alternative policies, establish:

- Which telemetry records are being analysed.
- Whether the historical information is sufficient for the intended experiment.
- Whether the original decisions can be reconstructed.
- Whether alternative policies use equivalent input information.
- Whether comparisons are reproducible.
- Whether the evaluation avoids using the same observations for both development and final assessment.

The purpose of this process is not to demonstrate that a new policy is automatically superior.

It is to establish whether an alternative approach produces measurable and repeatable improvements.

---

## 12. Observe Before Changing

One of the most important principles emerging from AdBuster 3.0 NEXT is the value of observation before modification.

When a system behaves unexpectedly, the immediate temptation is often to change a threshold, adjust a parameter or retrain a model.

However, without reliable historical information, it may be difficult to establish whether the change addresses the actual cause.

Telemetry provides evidence of what the system recorded.

SuggestionsEngine identifies conditions that may deserve investigation.

Database auditing establishes what information is available.

CEPA Logic provides contextual evaluation.

AI Shadow creates an opportunity to investigate alternative behavioural approaches without changing the live control process.

Together, these capabilities support a more disciplined development cycle:

**OBSERVE → RECORD → INSPECT → ANALYSE → EXPERIMENT → VALIDATE**

This approach reduces reliance on assumptions and makes it easier to distinguish between a genuine improvement and a change that merely produces a different result.

It also reinforces an important engineering principle:

A system should not be modified simply because an unexpected result has occurred. The conditions surrounding that result should first be understood.

---

## 13. Conclusion: Building a Research Infrastructure, Not Just Another Feature

AdBuster 3.0 NEXT represents a broader approach to developing and investigating context-aware audio systems.

Its significance is not limited to advertisement detection or automated volume adjustment.

The work described here focuses on building the infrastructure needed to understand system behaviour over time.

Local telemetry creates a structured record of measurements and events.

Database auditing improves visibility into the available research data.

SuggestionsEngine identifies possible operational irregularities.

CEPA Logic provides a framework for contextual evaluation.

AI Shadow introduces a separate experimental environment for investigating historical behaviour and alternative decision policies.

These components address different engineering questions, but they share one objective:

**To make system behaviour more observable, more explainable and more suitable for systematic research.**

The next stage is not necessarily to introduce more complexity.

It is to validate the existing components, improve the reliability of the data pipeline and establish repeatable methods for evaluating alternative approaches.

A system that can detect an event is useful.

A system whose behaviour can be inspected, understood and evaluated provides a much stronger foundation for further research.

---

## Project and Technical Documentation

Explore the AdBuster research project, the CEPA Logic framework and related technical documentation.

- **AdBuster 2.0 Prototype Website:** [AdBuster — Experimental Prototype](https://sites.google.com/view/adbuster-winapp)
- **GitHub Repository:** [AdBuster — Project Documentation and Development](https://github.com/AdBusterOfficial/Adbuster--WinApp)
- **LinkedIn Newsletter:** [AdBuster Research Notes](https://www.linkedin.com/newsletters/adbuster-research-notes-7515027727326916608/)

I welcome conversations with engineers and researchers interested in reliable real-time systems, complex signal analysis, contextual decision-making and turning observations into evidence.

---

© 2026 D.P-G. | AdBuster Research Labs, Dublin

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/footer.png" alt="Footer" width="100%">
</p>
