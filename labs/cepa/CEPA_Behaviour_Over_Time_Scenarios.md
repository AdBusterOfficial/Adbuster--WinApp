# CEPA Behaviour Over Time

### 10 Scenarios — Compatibility Analysis with CEPA Logic and AdBuster

## 01. REPEAT — Repeated Events

**Real-life situation:** While watching a film, noticeable increases in audio level occur several times. Similar changes appear in different parts of the programme.

**What AdBuster observes:**
- Changes in the measured audio level.
- The level relative to the adaptive baseline.
- Repeated deviations.
- Signals from the advertisement classifier, when available.

**CEPA interpretation:**

Repetition may indicate a pattern, but it does not prove that the sound is an advertisement or that the volume should be reduced.

CEPA considers the type of event, the AD/DIALOG/MUSIC/NORMAL context, the deviation from the baseline and the resulting intent.

**Important:** Repeated similar events must not automatically trigger successive `VOL_DOWN` commands.

---

## 02. ROUTINE — Recognisable Programme Routine

**Real-life situation:** A viewer regularly watches the same programme. Characteristic sound signals, music and recurring segments appear.

**What AdBuster observes:**
- Audio level stability.
- Changes relative to the baseline.
- Context classification.
- Possible changes classified as DRIFT or SPIKE.

**CEPA interpretation:**

Repetition does not automatically indicate an undesirable event. An increase in audio level during music may be interpreted differently from an increase in an AD context.

The Intent layer distinguishes between GOOD_LOUDNESS, BAD_LOUDNESS and NEUTRAL, among other states.

**Important:** We do not present this routine as a function that remembers a specific television programme. The supplied code does not confirm such a capability.

---

## 03. CONFLICT — Conflicting Signals

**Real-life situation:** The audio level increases, but the available information does not clearly indicate whether the sound comes from an advertisement, music or a programme segment.

**What AdBuster observes:**
- Audio level and baseline.
- ML classification.
- Context supplied to CEPA.
- The type of detected change.

**CEPA interpretation:**

The available signals do not always lead to an unambiguous interpretation. CEPA may receive contextual information that influences intent and the subsequent decision.

However, we should not present this as a separate conflict-detection module within the engine. No such module exists in the supplied code.

---

## 04. FALSE — False Signal

**Real-life situation:** A short sound effect in a film resembles a sudden increase in loudness typically associated with an advertisement.

**What AdBuster observes:**
- A brief increase in audio level.
- A change relative to the baseline.
- The ML classifier result.
- The history of consecutive readings.

**CEPA interpretation:**

A single brief increase may be classified as SPIKE_SHORT. With this type of event, intent in a NORMAL or DIALOG context may remain NEUTRAL.

Therefore, not every sudden increase should be treated as a reason to adjust the volume.

**Important:** The advertisement classifier has its own thresholds and requires several sufficiently high results. A single spike must not be confused with advertisement detection.

---

## 05. DRIFT — Gradual Level Change

**Real-life situation:** During a programme, the audio level gradually increases instead of changing suddenly.

**What AdBuster observes:**
- Changes in audio level.
- The difference relative to the baseline.
- The trend calculated from observation history.
- Classification as DRIFT_UP or DRIFT_DOWN.

**CEPA interpretation:**

A gradual change may influence the CEPA behavioural state, for example, TRANSITION_UP or TRANSITION_DOWN.

However, the trend alone does not determine whether the change is undesirable. Context and intent also matter.

---

## 06. CHANGE — Change of Context

**Real-life situation:** A programme moves into an advertising break and then returns to normal broadcasting.

**What AdBuster observes:**
- Changes in audio level.
- The current context supplied to CEPA.
- Changes between AD, DIALOG, MUSIC and NORMAL.

**CEPA interpretation:**

A change of context can directly influence the behavioural state.

If the previous state was AD and the context is no longer AD, CEPA may transition to RETURN. This state is important because the Action layer does not issue a command while it is active.

**This is one of the most important scenarios**, because it demonstrates that interpretation does not end with detecting an increase in loudness.

---

## 07. GAP — Irregular Time Gaps

**Real-life situation:** Increases in audio level occur at different time intervals. They do not form a regular rhythm.

**What AdBuster observes:**
- Consecutive audio levels.
- Observation history.
- The trend within a five-second window.
- The current context.

**CEPA interpretation:**

Irregular timing does not automatically mean that events are random. Nor does it mean that they form a confirmed pattern.

CEPA interprets the available data, but the supplied code does not contain a separate mechanism for classifying irregular time intervals as a specific type of behaviour.

---

## 08. MISSING — Insufficient Data

**Real-life situation:** A change in audio level occurs, but the available observations are insufficient for a reliable interpretation.

**What AdBuster observes:**
- The available audio level.
- The current baseline.
- Measurement history.
- The available context.

**CEPA interpretation:**

Insufficient evidence should not be presented as confirmation that an advertisement is present, nor as proof that no advertisement is present.

It is important to demonstrate the difference between missing data and a neutral interpretation.

---

## 09. RECOVERY — Return to a Stable Level

**Real-life situation:** After an increase in loudness, the audio level returns towards its previous level.

**What AdBuster observes:**
- The level relative to the baseline.
- The direction of change.
- The context.
- The CEPA behavioural state.

**CEPA interpretation:**

Following a previous AD state, CEPA may transition to RETURN. This state remains active until the difference relative to the baseline falls below a defined threshold.

In the supplied code, RETURN means that the Action layer issues no command.

**Important:** This does not mean that the television automatically restores its previous volume setting.

---

## 10. AMBIGUOUS — Ambiguous Situation

**Real-life situation:** An increase in loudness occurs at the same time as a change in the type of programme content. Several explanations are possible.

**What AdBuster observes:**
- Audio level.
- Change relative to the baseline.
- Trend.
- Context.
- ML classifier result.

**CEPA interpretation:**

A single event may have several possible explanations. The value of the interpretation depends on what information is available and how that information changes over time.
