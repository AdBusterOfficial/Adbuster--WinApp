<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/newsletter/AdBuster%20Research%20Notes%20Cover.png" alt="AdBuster Research Notes" width="100%">
</p>

# From Detection Flags to Decisions: Reading the AdBuster PRO Logs

## What Experimental Data Reveals About the Relationship Between ML Detection and CEPA Logic

During recent AdBuster PRO experiments, I examined an extended dataset containing **60,495 recorded observations across 22 data fields**, collected between 25 and 27 October 2026.

The objective was not to measure advertising-detection accuracy, nor to determine how many advertisements were present in the analysed material.

Instead, the analysis focused on how information moved through different layers of the system after a detection signal was recorded.

More specifically, I wanted to understand:

- How detection signals appear in the logs.
- How those signals interact with CEPA Logic.
- How operational contexts evolve over time.
- How decision records are generated.
- How observations, evaluations and proposed actions relate to one another.

The analysis revealed an architectural distinction that is easy to overlook when examining automated systems:

**A detection signal is not necessarily a confirmed event, and a confirmed event is not necessarily an action.**

---

## 1. Detection Signals and Operational Context

One of the first observations involved the relationship between the machine-learning detection field (`ad_detected`) and the contextual state maintained by CEPA Logic.

Across the analysed dataset:

- 310 observations were recorded with `ad_detected = 1`.
- 11 observations were recorded with `context = AD`.
- 299 observations retained the `NORMAL` context.

These figures describe recorded observations within the dataset.

They should not be interpreted as counts of unique advertisements, independently verified advertising events, or measures of classification performance.

Instead, they illustrate that recorded detection signals and contextual classifications are not equivalent concepts within the system.

The logs indicate that additional conditions are evaluated before an operational context changes.

This architectural separation is intentional.

Machine-learning detections provide information to the wider decision process, but they do not independently determine operational context.

---

## 2. Looking Inside the Confirmation Process

The recorded decision messages provide insight into how advertising-related evidence is evaluated.

The logs contain combinations of conditions rather than one universal acceptance threshold.

Examples include:

- Accumulated advertising evidence levels such as 4 of 12.
- Accumulated advertising evidence levels such as 5 of 12.
- Probability thresholds around 0.70 and 0.71.
- Additional loudness-related requirements.
- Context-dependent evaluation rules.

The analysis does not establish which combination produces the best results, nor does it determine the effectiveness of individual thresholds.

However, it demonstrates that decisions are based on multiple sources of evidence rather than on a single detection flag.

This distinction is important because it allows observations to be examined within a broader decision-making framework instead of being treated as automatic triggers.

---

## 3. The Importance of Operational States

Another interesting aspect of the dataset is the distribution of CEPA operational states.

The logs contain records associated with:

- NORMAL
- TRANSITION_UP
- TRANSITION_DOWN
- AD
- RETURN

A significant proportion of populated records were associated with transition states.

This suggests that the system spends a considerable amount of time evaluating changing conditions rather than remaining permanently within a single context.

However, record frequency alone does not indicate how long the system remained in a particular state, nor does it establish stability characteristics.

Answering those questions requires analysis of event sequences, timings and state transitions across complete sessions.

The logs therefore provide useful observations about system behaviour without necessarily establishing explanations for that behaviour.

---

## 4. Detection, Evaluation and Execution Are Different Stages

The dataset also records several decision sources, including:

- AUTO
- CEPA
- HYBRID

These records help illustrate how different parts of the system contribute to the overall decision process.

More importantly, they reinforce an engineering distinction that applies to many real-time systems:

**Detection, evaluation and execution represent different stages of operation.**

A recorded detection indicates that a particular condition was observed.

A contextual evaluation represents an interpretation of available information.

A proposed action represents a potential response.

An executed command represents a separate stage.

And even an executed command does not independently confirm the resulting state of an external device.

Maintaining these distinctions helps prevent different types of observations from being treated as equivalent evidence.

---

## 5. Why This Analysis Matters

The value of this experiment does not come primarily from the size of the dataset.

Its value comes from examining relationships between different system layers.

The logs provide a basis for investigating:

- How detection signals enter the wider decision process.
- How contextual evaluations are recorded.
- How operational states evolve.
- How decision sources interact.
- How proposed actions move toward execution.

Just as importantly, the analysis helps identify which areas require further testing.

The observations do not establish overall system reliability.

They do not independently validate detection performance.

And they do not prove that any individual mechanism is always behaving correctly.

What they provide is visibility into how the system processes information internally.

---

## 6. From Experimental Logs to Better Engineering Questions

One of the most useful outcomes of detailed event logging is the ability to move beyond assumptions.

Instead of asking only:

"Did the system detect an advertisement?"

it becomes possible to ask:

- What evidence was available at that moment?
- Which conditions were satisfied?
- Which context was active?
- Why was a context maintained or changed?
- Why was an action proposed, delayed or withheld?
- Which stage of the decision process produced the recorded outcome?

These questions shift the focus from isolated detections to the broader behaviour of the system.

For experimental research, that distinction can be as informative as the detection itself.

---

## Final Thoughts

The analysis highlights an important engineering principle:

**An observation is not the same as an evaluation.**

**An evaluation is not the same as a decision.**

**A decision is not the same as an executed action.**

The dataset provides an opportunity to study how information moves through these stages within AdBuster PRO.

It does not establish whether every decision was correct or whether every mechanism performed optimally.

What it does provide is transparency.

The logs make it possible to observe how different system components interact and where future investigation may be most valuable.

For me, this is one of the most useful aspects of experimental development.

Not simply collecting data, but using that data to understand how a system reaches its conclusions.

Because in real-time systems, understanding the decision process can be just as important as understanding the detection itself.

---

## About the Project

**CEPA Logic — Contextual Event Pattern Analysis**

Methodology research and prototype development by D.P-G., Dublin, Ireland.

Explore the AdBuster PRO project, prototype and technical documentation:

🟢 **Website:** [AdBuster PRO – Official Project Website](https://sites.google.com/view/adbuster-winapp)

🔵 **GitHub:** [Complete Project Documentation](https://github.com/AdBusterOfficial/Adbuster--WinApp)

🟣 **LinkedIn Newsletter:** [AdBuster Research Notes](https://www.linkedin.com/newsletters/adbuster-research-notes-7515027727326916608/)

I welcome discussions with engineers and researchers interested in real-time systems, observability, machine learning, contextual decision-making and behavioural signal analysis.

© 2026 D.P-G. | AdBuster Research Labs, Dublin

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/footer.png" alt="Footer" width="100%">
</p>
