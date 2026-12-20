# CEPA Behaviour Over Time
## 10 Interactive Research Scenarios

These ten scenarios demonstrate how CEPA Logic can interpret sequences of audio events, evaluate behavioural patterns and make context-aware decisions over time.

Each scenario contains five successive observations. The interpretation develops as new information becomes available, allowing CEPA to evaluate not only individual events but also their relationships, timing and surrounding conditions.

The final decision depends on the complete sequence and the selected context. The same scenario can therefore lead to different decisions when the available contextual information changes.

### The Five Stages of Interpretation

**OBSERVATION → EVENT → CONTEXT → BEHAVIOUR → DECISION**

### Four Context Conditions

- **UNKNOWN** — No sufficiently reliable contextual explanation has been established.
- **ROUTINE** — The observations can be compared with an established programme routine.
- **CHANGED** — The surrounding conditions have changed and require reassessment.
- **SUPPORT** — Additional independent evidence is available to support the interpretation.

### Three Possible Decisions

- **ACT** — Take a justified corrective action.
- **IGNORE** — Recognise that no corrective action is necessary.
- **WAIT** — Continue observing because the available evidence is insufficient or uncertain.

---

## 01. REPEAT — Repeated Loudness Events

### Real-life situation

During a television programme, several advertising breaks introduce noticeable increases in audio loudness. Similar changes occur repeatedly, followed by returns towards the previous listening level.

### Sequence of observations

1. A sudden increase in audio level is detected.
2. The level returns towards its previous range.
3. Another similar increase occurs.
4. The pattern appears again during a subsequent programme segment.
5. CEPA evaluates the accumulated events, their magnitude, timing and relationship to the surrounding context.

### CEPA interpretation

CEPA considers whether separate loudness events form a recurring behavioural pattern. Repetition alone does not establish that corrective action is necessary.

The system also evaluates whether the observed changes are consistent with the normal programme routine or represent a meaningful departure from expected conditions.

### Context-dependent decision

- **UNKNOWN — ACT:** The accumulated pattern indicates a sufficiently significant undesirable change.
- **ROUTINE — WAIT:** The available information does not establish whether the repeated increases are normal for this programme.
- **CHANGED — WAIT:** The changed conditions require further evaluation before applying the previous interpretation.
- **SUPPORT — ACT:** Additional independent evidence confirms the significant repeated loudness pattern.

### What this demonstrates

The ability to recognise recurring patterns while considering whether their repetition has genuine significance.

---

## 02. ROUTINE — Recognising Programme Routines

### Real-life situation

A viewer regularly watches a television programme containing recurring musical introductions, dialogue, transitions and characteristic sound sequences.

### Sequence of observations

1. The programme begins with its characteristic music.
2. The audio level changes during dialogue.
3. A familiar transition occurs.
4. Music returns in its usual programme context.
5. CEPA evaluates whether the observed sequence is consistent with the established programme routine.

### CEPA interpretation

CEPA considers the relationship between recurring audio events and their context.

It distinguishes expected programme variations from changes that may negatively affect listening comfort.

A familiar sequence should not automatically be treated as an undesirable loudness event.

### Context-dependent decision

- **UNKNOWN — WAIT:** The available observations are not sufficient to establish a reliable routine.
- **ROUTINE — IGNORE:** The sequence matches the established programme behaviour and requires no correction.
- **CHANGED — WAIT:** The changed conditions make the previous routine an unreliable reference.
- **SUPPORT — IGNORE:** Additional evidence confirms that the observed changes are consistent with the normal routine.

### What this demonstrates

The ability to recognise expected behavioural structures and avoid unnecessary reactions to normal programme content.

---

## 03. CONFLICT — Conflicting Signals

### Real-life situation

The audio level increases significantly, but the available contextual information suggests that the sound may be part of the programme rather than an advertisement.

### Sequence of observations

1. A noticeable increase in loudness occurs.
2. The advertisement classifier indicates a possible advertisement.
3. The audio context suggests music or programme content.
4. Further observations provide additional but not decisive information.
5. CEPA evaluates the relationship between the conflicting signals.

### CEPA interpretation

Different observations may suggest different explanations.

CEPA evaluates their relationships and considers the reliability and relevance of the available information. It does not automatically prioritise one signal without considering the wider context.

### Context-dependent decision

- **UNKNOWN — WAIT:** The available evidence does not establish a sufficiently reliable interpretation.
- **ROUTINE — WAIT:** A familiar programme pattern does not resolve the conflict between the signals.
- **CHANGED — WAIT:** The changed conditions introduce additional uncertainty.
- **SUPPORT — WAIT:** The available supporting information does not eliminate the conflict sufficiently to justify action.

### What this demonstrates

The importance of cautious interpretation when different signals do not support the same conclusion.

---

## 04. FALSE — False Loudness Trigger

### Real-life situation

A film contains a sudden explosion, musical accent or dramatic sound effect. The brief increase resembles an unwanted loudness event.

### Sequence of observations

1. The audio level increases sharply.
2. The system identifies a sudden event.
3. The increase is very brief.
4. The audio level quickly returns to its previous range.
5. CEPA evaluates whether the event developed into a persistent undesirable condition.

### CEPA interpretation

CEPA considers the duration, magnitude and context of the event.

A short dramatic sound effect should not automatically be interpreted as a sustained loudness problem. The absence of a continuing pattern is important when evaluating whether intervention is justified.

### Context-dependent decision

- **UNKNOWN — IGNORE:** The event was brief and did not develop into a persistent loudness problem.
- **ROUTINE — IGNORE:** The event is consistent with expected programme behaviour.
- **CHANGED — WAIT:** The changed conditions make the previous interpretation insufficient.
- **SUPPORT — IGNORE:** Additional evidence confirms the absence of a continuing undesirable pattern.

### What this demonstrates

The ability to distinguish a temporary audio event from a change that genuinely requires intervention.

---

## 05. DRIFT — Gradual Loudness Drift

### Real-life situation

During a long television programme, the audio gradually becomes louder. There is no single dramatic increase, but the overall listening level slowly changes.

### Sequence of observations

1. The programme begins at a comfortable reference level.
2. The audio level increases slightly.
3. Further small increases occur.
4. The accumulated deviation becomes more noticeable.
5. CEPA evaluates the direction, duration and magnitude of the overall change against the relevant reference range.

### CEPA interpretation

CEPA analyses the accumulated behaviour rather than treating every small variation as an isolated event.

A gradual change may become significant even when individual measurements appear relatively small.

A known programme routine does not automatically explain or justify a deviation that exceeds its expected range.

### Context-dependent decision

- **UNKNOWN — ACT:** The accumulated deviation is sufficiently significant to justify correction.
- **ROUTINE — ACT:** The observed drift exceeds the expected routine range and is not explained by normal programme behaviour.
- **CHANGED — WAIT:** The changed conditions require a new reference before the deviation can be assessed reliably.
- **SUPPORT — ACT:** Additional independent evidence confirms the significant deviation.

### What this demonstrates

The ability to recognise gradual behavioural changes and evaluate their accumulated significance.

---

## 06. CHANGE — Changing Audio Context

### Real-life situation

A television programme moves from normal dialogue into an advertising break and later returns to the original programme.

### Sequence of observations

1. Normal programme dialogue is detected.
2. The audio context begins to change.
3. An advertising segment starts with noticeably louder audio.
4. CEPA evaluates the new context and the significance of the loudness change.
5. The original programme returns, requiring the system to reassess the previous interpretation.

### CEPA interpretation

CEPA evaluates how a change in context affects the meaning of the observed audio level.

The same loudness value may have a different significance depending on whether the viewer is listening to dialogue, music or advertising.

When the surrounding conditions change, the previous interpretation must not be applied automatically.

### Context-dependent decision

- **UNKNOWN — WAIT:** The new context has not been sufficiently established to justify a reliable decision.
- **ROUTINE — WAIT:** The previous routine does not provide sufficient evidence for interpreting the new conditions.
- **CHANGED — ACT:** The new context has been evaluated and the excessive loudness is confirmed relative to the appropriate reference.
- **SUPPORT — ACT:** Additional evidence confirms the excessive loudness under the changed conditions.

### What this demonstrates

The ability to adapt interpretation when the surrounding situation changes and to reassess behaviour rather than relying blindly on previous conditions.

---

## 07. GAP — Irregular Event Intervals

### Real-life situation

Several loudness increases occur during a programme, but the intervals between them are irregular. Some events occur close together, while others are separated by longer periods.

### Sequence of observations

1. The first loudness event occurs.
2. A second event follows after a short interval.
3. A longer period of normal audio follows.
4. Another increase occurs.
5. A further event appears after a different interval, leaving the overall relationship uncertain.

### CEPA interpretation

CEPA considers not only the events themselves but also their temporal relationships.

Irregular intervals may indicate changing programme behaviour rather than a predictable repeating sequence.

The system evaluates whether the events are related and whether their combined significance can be established reliably.

### Context-dependent decision

- **UNKNOWN — WAIT:** The irregular events do not establish a sufficiently reliable pattern.
- **ROUTINE — WAIT:** The available routine information does not explain the irregular intervals sufficiently.
- **CHANGED — WAIT:** The changed conditions introduce further uncertainty about the relationship between events.
- **SUPPORT — WAIT:** The available supporting information does not establish a sufficiently reliable basis for action.

### What this demonstrates

The importance of temporal relationships when interpreting events that do not follow a regular rhythm.

---

## 08. MISSING — Incomplete Information

### Real-life situation

The audio changes, but some observations are unavailable or insufficient. The system cannot confidently establish what caused the change.

### Sequence of observations

1. An increase in audio level is observed.
2. Some contextual information is unavailable.
3. Further measurements provide only partial evidence.
4. The available information does not establish a reliable behavioural pattern.
5. CEPA evaluates the remaining evidence and identifies what is still unknown.

### CEPA interpretation

CEPA considers the limitations of the available information.

It distinguishes between what has been observed, what can reasonably be interpreted and what cannot yet be established.

A lack of evidence should not automatically be interpreted as evidence that nothing happened.

### Context-dependent decision

- **UNKNOWN — WAIT:** Essential information is missing.
- **ROUTINE — WAIT:** A known routine cannot replace the missing observations.
- **CHANGED — WAIT:** The changed conditions cannot be evaluated reliably with incomplete information.
- **SUPPORT — WAIT:** Additional information remains insufficient to establish a justified decision.

### What this demonstrates

The importance of uncertainty awareness and avoiding decisions based on incomplete evidence.

---

## 09. RECOVERY — Return to Normal Conditions

### Real-life situation

An advertising segment causes an increase in loudness. After the segment ends, the programme returns towards its previous listening level.

### Sequence of observations

1. The system identifies an undesirable loudness increase.
2. An initial corrective response may be applied if the evidence justifies it.
3. The advertising segment ends.
4. The audio returns towards the normal programme level.
5. CEPA evaluates whether stable conditions have returned and whether any further correction is necessary.

### CEPA interpretation

CEPA considers the transition from an undesirable condition towards a stable listening environment.

Recovery is not simply the disappearance of an event. It represents a change in the overall behavioural situation.

Once the original conditions have returned, further corrective action may no longer be necessary. A previous correction should not continue simply because it was justified earlier.

### Context-dependent decision

- **UNKNOWN — IGNORE:** The observations indicate that the undesirable condition has ended and further correction is not justified.
- **ROUTINE — IGNORE:** The audio has returned to the expected programme behaviour.
- **CHANGED — WAIT:** The changed conditions require further evaluation before confirming stable recovery.
- **SUPPORT — IGNORE:** Additional evidence confirms a stable return towards the appropriate reference level.

### What this demonstrates

The ability to recognise recovery, stop unnecessary corrective behaviour and avoid continuing an action after its original justification has disappeared.

---

## 10. AMBIGUOUS — Ambiguous Situation

### Real-life situation

A television programme moves from dialogue to music while the audio level increases. At the same time, the advertisement classifier produces an uncertain result.

### Sequence of observations

1. Normal dialogue is observed.
2. The audio level begins to increase.
3. Music becomes more prominent.
4. The classifier produces an uncertain result.
5. Additional observations provide more information, but the overall interpretation remains ambiguous.

### CEPA interpretation

The same audio change may have several possible explanations.

CEPA considers the available observations, their temporal relationships and the changing context.

Rather than forcing an immediate conclusion, it evaluates which interpretation best explains the overall situation.

### Context-dependent decision

- **UNKNOWN — WAIT:** Several explanations remain possible.
- **ROUTINE — WAIT:** The known routine does not resolve the ambiguity.
- **CHANGED — WAIT:** The changed conditions introduce uncertainty that requires further observation.
- **SUPPORT — WAIT:** The additional information does not establish a sufficiently clear reason for intervention.

### What this demonstrates

The ability to handle situations in which several interpretations are possible and avoid premature decisions.

---

## Overall Research Message

These ten scenarios illustrate how CEPA Logic interprets changing audio conditions through observation, event recognition, contextual analysis and behavioural evaluation.

Each scenario presents a sequence of five observations and can be examined under four different contexts.

Depending on the complete situation, CEPA may reach one of three decisions:

**ACT — IGNORE — WAIT**

The purpose is to demonstrate that a meaningful decision should result from understanding the relationship between events, their context and their development over time.

**CEPA Logic goes beyond detecting changes. It explores how to interpret them and determine when a response is justified.**
