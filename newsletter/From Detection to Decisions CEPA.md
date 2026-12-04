<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/newsletter/AdBuster%20Research%20Notes%20Cover.png" alt="AdBuster Research Notes" width="100%">
</p>

# From Detection Flags to Decisions: Reading the AdBuster PRO Logs

## What Experimental Data Reveals About the Relationship Between ML Detection and CEPA Logic

During recent AdBuster PRO experiments, I examined an extended dataset containing **60,495 recorded observations across 22 data fields**, collected between 25 and 27 October 2026.

The objective was not simply to measure how often the system detected advertising-like audio patterns.

Instead, I wanted to understand what happened after a detection signal appeared, how that signal was evaluated by CEPA Logic, and how the different decision layers behaved before any action was considered.

The analysis revealed one of the most important characteristics of the system's architecture:

**A detection flag is not a decision.**

And in many cases, it is not even a confirmed event.

---

## 1. A Detection Signal Is Not a Final Decision

One of the first observations involved the relationship between the machine-learning detection layer and the contextual state maintained by CEPA Logic.

Across the dataset:

- **310 observations were recorded with `ad_detected = 1`**
- **Only 11 observations were recorded with `context = AD`**
- **299 observations retained the `NORMAL` context**

These figures represent recorded observations, not 310 independently confirmed advertising events.

At first glance, such a difference might suggest a classification problem.

However, a closer review of the decision logs revealed something more interesting.

The majority of detection signals did **not** progress to an AD context because additional confirmation conditions were not satisfied.

In other words:

**The system intentionally rejected most detection signals as insufficient evidence.**

This observation supports one of the central design principles behind CEPA Logic:

> Detection and decision-making are separate processes.

The machine-learning layer can suggest that an event may be advertisement-like.

The decision layer must still evaluate whether enough evidence exists to justify changing context or initiating further action.

---

## 2. Looking Inside the Confirmation Process

The recorded decision messages provide additional insight into how advertising evidence is evaluated.

The logs show that confirmation is based on combinations of conditions rather than a single threshold.

Examples include:

- Advertising evidence accumulation of **4 out of 12**
- Advertising evidence accumulation of **5 out of 12**
- Probability thresholds around **0.70–0.71**
- Additional minimum loudness requirements
- Context-dependent decision rules

The loudness conditions recorded in the logs include different levels such as 16 and 22.

This is important because it demonstrates that the system does not rely on a simple "detected or not detected" model.

Instead, multiple sources of evidence contribute to the final evaluation.

The machine-learning model provides information.

CEPA Logic evaluates that information within a broader context.

Only when sufficient evidence accumulates can the operational context change.

This approach reduces the likelihood that isolated or short-lived detections automatically influence system behaviour.

---

## 3. The Importance of Operational States

Another interesting aspect of the dataset is the distribution of CEPA operational states.

The logs record activity across several states:

- NORMAL
- TRANSITION_UP
- TRANSITION_DOWN
- AD
- RETURN

The most frequently populated records were associated with the transition states.

This suggests that a significant portion of system activity involves evaluating changing conditions rather than remaining permanently inside one context.

That observation is important because real-world audio environments are rarely static.

Programmes, advertisements, dialogue, music and effects continuously alter the characteristics of the signal.

A contextual system must therefore spend considerable time evaluating transitions rather than simply classifying isolated moments.

At the same time, record counts alone do not reveal how long the system remained in a given state.

To understand stability and transition behaviour more accurately, event timing and chronological sequences must also be examined.

This is one reason detailed logging remains such a valuable engineering tool.

---

## 4. Detection, Decision and Execution Are Different Stages

The dataset also records several decision sources, including:

- AUTO
- CEPA
- HYBRID

These records make it possible to investigate how different decision mechanisms interact.

More importantly, they reinforce another engineering distinction that is easy to overlook:

**Detection, decision and execution are not the same thing.**

A machine-learning detection does not automatically become a contextual decision.

A contextual decision does not automatically become a volume-adjustment request.

A recorded decision does not independently confirm that an infrared command was transmitted.

And a transmitted command does not independently prove that the television actually changed its volume.

Each stage requires its own evidence.

Maintaining that separation is essential when evaluating real-time control systems.

Otherwise, it becomes easy to confuse what the software observed, what it decided and what actually happened in the external environment.

---

## 5. Why This Analysis Matters

The value of this experiment is not simply the number of records collected.

Its value comes from examining relationships between different layers of the system.

The dataset provides a practical basis for investigating:

- How ML detections enter the decision process
- How accumulated evidence influences confirmation
- How probability thresholds affect contextual classification
- How operational states evolve over time
- How decision sources interact
- How proposed actions move toward execution

Equally important, the logs reveal which questions still require investigation.

The observations do not prove that every mechanism is functioning perfectly.

They do not establish causation.

And they do not independently validate overall system reliability.

What they provide is something arguably more valuable during development:

Evidence that helps identify where further testing should be focused.

---

## 6. From Experimental Logs to Better Engineering Questions

One of the most useful outcomes of detailed logging is the ability to replace assumptions with evidence.

Instead of asking:

"Did the system detect an advertisement?"

it becomes possible to ask:

- What evidence was available at that moment?
- Which confirmation conditions were satisfied?
- What operational context was active?
- Why was context changed or maintained?
- Why was an action selected, delayed or withheld?
- Did the intended command actually reach the television?

These questions describe different stages of the same decision chain.

Answering them requires different forms of evidence.

For AdBuster PRO, this makes it possible to examine machine learning, CEPA Logic and volume-control mechanisms as interconnected parts of a larger experimental system.

---

## Final Thoughts

The analysis highlights an important engineering principle:

**A detection signal is an observation.**

**A confirmed event is an evaluation.**

**An action is a separate decision.**

The most striking observation in this dataset was not that the machine-learning layer produced 310 advertising detections.

It was that only 11 observations ultimately progressed to the AD context.

This suggests that the majority of detection signals were treated as insufficient evidence rather than automatic triggers.

Whether that behaviour is always beneficial requires additional testing.

What it clearly demonstrates is that CEPA Logic is designed to evaluate detections rather than simply react to them.

For me, this is one of the most valuable aspects of the ongoing AdBuster PRO research.

The objective is not to build a system that reacts to everything it detects.

The objective is to understand when, why and under what conditions a response is justified.

Because in real-time systems, detection is only the beginning of the decision process.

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
