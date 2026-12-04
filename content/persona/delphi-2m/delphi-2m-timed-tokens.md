---
title: "Notes on Delphi-2M: When Medical History Becomes a Sequence of Timed Tokens"
subtitle: "Six questions about generated disease trajectories, continuous-time risk, and the observation process behind medical records."
description: "Six questions about generated disease trajectories, continuous-time risk, and the observation process behind medical records."
date: "2026-12-04"
draft: false
personaKicker: "Research Reading · Delphi-2M"
url: "/persona/delphi-2m-timed-tokens/"
translationUrl: "/zh/persona/delphi-2m-timed-tokens/"
translationLabel: "中文"
translationCta: "Read in Chinese"
series: ["Persona", "Delphi-2M"]
tags: ["Medical AI", "Disease Trajectories", "Reading Notes"]
provenanceStatus: "verified"
provenanceSources: ["https://doi.org/10.1038/s41586-025-09529-3", "https://doi.org/10.1038/s41586-025-09879-y", "https://github.com/gerstung-lab/Delphi", "https://github.com/gerstung-lab/Delphi/blob/main/model.py"]
provenanceNote: "Checked against the paper, its loss-sign correction, and official generation code. Examples are illustrative; proposed extensions and uses are identified as interpretation."
personaAudio:
  src: "/audio/persona/delphi-2m/delphi-2m.en.m4a"
  duration: "22:34"
  note: "The audio uses illustrative numbers and stronger language than the evidence supports. Delphi primarily uses first-recorded diagnoses and selected background variables, not every lab result. Observation bias does not mean it only predicts doctor visits. Simulated disease trajectories do not establish accurate forecasts of beds or medicines needed."
  clarifications:
    - "The static-snapshot comparison is a simplification, not a description of all earlier clinical models. A gap without recorded diagnoses does not prove biological stability or complete observation."
    - "Around 07:30, hazard should be understood as an instantaneous event rate, not a probability. The bus example assumes exponential waiting; it is not a general claim about bus schedules. Around 11:01, the implementation description is inaccurate: the official generation loop passes the growing token-and-age sequence through the model again."
    - "The examples of exact dates, hospital beds and screening savings are hypothetical, not validated outcomes. A random trajectory is not destiny, but that does not make individual risk estimation meaningless. The paper-cut example is also hypothetical: a generic hospital-visit token is not the input representation described by this paper."
    - "The closing insurance and mandatory-care scenario is speculative, not a documented deployment or paper finding. Delphi already allows updates using no-event tokens; a smooth baseline-hazard extension is commentary. The official model release is for research, not clinical decision-making."
build:
  list: never
  render: always
---

At its core, ChatGPT reads a sequence of text tokens and predicts the next token. Delphi-2M, published in Nature in 2025, adapts this framing to electronic health records (EHRs). It packages the first recorded occurrence of each diagnosis alongside the patient's age at the time—say, hypertension at 45.3, diabetes at 51.7—into time-stamped "disease tokens." A Transformer then reads the available prior sequence to predict both what the next health event will be and roughly when it will happen.

## 1. Standard clinical models already estimate disease risk. What is actually new here?

Many familiar risk scores work like a static snapshot: they compress a patient's current age, lab values, and smoking status into a single row of a table to estimate a fixed outcome, such as five-year myocardial infarction risk. Delphi-2M uses an ordered timeline and dynamically estimates hazard rates across more than a thousand diseases plus death simultaneously. Even if two patients both have chronic kidney disease today, someone who arrived there via hypertension and diabetes may have a different risk profile from someone who got there via autoimmune disease and infection. Under the hood, the model keeps a fairly classic competing-risks skeleton, but uses a Transformer to compress the recorded history supplied to it into a current risk state—overcoming the classic first-order Markov limitation of only looking at the present while forgetting the path that led there.

## 2. The model can "generate" decades of future medical history. Is it telling a person's fortune?

A single generated trajectory has no meaning as personal destiny; run the same patient through the model again, and you can easily get a completely different future. It helps to picture a row of alarm clocks ticking simultaneously—heart attack, stroke, cancer, and death all competing. Whichever clock rings first becomes the next event, gets appended back into the history, and resets the speeds of all the remaining clocks. If death rings first, the generation stops—not because the AI understands mortality, but simply because the code treats death as a termination token. Because every step is a random draw, repeated Monte Carlo simulations let us examine distributions of possible futures rather than treat one path as fate. Population disease burden and healthcare planning are potential uses; reproducing recorded disease patterns does not by itself validate a forecast of service demand.

## 3. Exponential waiting times are "memoryless." How can the model still rely on prior medical history?

This sounds like a contradiction at first, but the two properties operate at different levels. At the first level, the Transformer reads the available longitudinal history to compute the current hazard rate for each disease—essentially deciding how fast each alarm clock ticks. At the second level, once those speeds are set, the waiting time within that local interval follows an exponential distribution, which is indeed memoryless: how long you have already waited does not change the distribution of how much longer you have to wait. In short, history sets the speed of the clocks; the clocks themselves simply tick forward without memory.

## 4. Is assuming a constant hazard between diagnoses biologically reasonable?

It is clean and stable from an engineering standpoint, but fairly rough biologically. Technically, it is a piecewise constant hazard approximation. In reality, risk rarely stays flat between events: risk can change with time since a previous event or with advancing age, even when no new diagnosis is recorded. The authors add "no-event tokens" at an average rate of one per five years so predictions can update as time advances. These are artificial time markers, not observations confirming good health. One extension I would like to explore would be to separate a smooth, age-specific population baseline hazard from the Transformer's individual history effect—though doing so quickly runs into familiar statistical headaches like sparse data for rare diseases and double-counting age effects.

## 5. The timestamps in the data are precise to the day. Does that mean the model captures disease onset accurately?

There is a very real mismatch here: the record captures the age at recorded diagnosis, not the biological age of onset. For example, imagine a condition beginning at 41 but first entering the database after a checkup at 45. Those ages are illustrative, not results from this study. A timestamp precise to the exact calendar day reflects high precision, not high validity. No matter how sophisticated the model architecture becomes, it cannot erase years of detection delay baked into the timestamps.

## 6. Healthy people rarely visit hospitals. How reliable is a model trained on medical records?

Electronic health records are never a direct video recording of human biology. They are a mixture of underlying disease, healthcare utilization, physician testing habits, coding practices, and uneven coverage across hospitals and primary care registries. Patients who visit the clinic frequently are more likely to accumulate new diagnoses—partly because they may be sicker, and partly because they are simply observed more often (ascertainment bias and informative observation). Add in the healthy-volunteer selection bias inherent to UK Biobank, and even a model with impressive predictive metrics may learn aspects of the observation process alongside disease biology. The paper itself reports data-source and missingness effects; this does not establish that all of the predictive signal is about healthcare use.

As a methodological synthesis, Delphi-2M is impressive: it brings longitudinal history, continuous time, competing risks, and generative simulation into a single coherent framework. Yet looking back at the data itself, what it ultimately models is not the pure natural history of human disease, but an observational history co-authored by human biology and the healthcare system. When reading papers like this, high predictive accuracy is only the starting line. The harder, more practical question remains: is the model actually predicting the target we think it is?

## Sources

- Shmatko A, Jung AW, Gaurav K, et al. [Learning the natural history of human disease with generative transformers](https://doi.org/10.1038/s41586-025-09529-3). *Nature* 647, 248–256 (2025).
- [Author Correction](https://doi.org/10.1038/s41586-025-09879-y).
- [Delphi: official code repository](https://github.com/gerstung-lab/Delphi), including the [generation implementation](https://github.com/gerstung-lab/Delphi/blob/main/model.py).
