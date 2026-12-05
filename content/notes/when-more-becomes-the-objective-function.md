---
title: "When More Becomes the Objective Function"
date: 2026-12-05
draft: false
contentType: "reading-note"
sourceBook: "The Molecule of More"
sourceBookZh: "贪婪的多巴胺"
description: "Why efficiency can lower resource intensity without lowering total consumption, and what AI systems should measure before claiming that optimization produced savings."
url: "/blogs/when-more-becomes-the-objective-function/"
series: ["Systems Analytics", "Boundary Notes"]
topic: "Data & Computing Systems"
tags: ["Sustainability", "Systems Thinking", "Optimization"]
provenanceStatus: "verified"
provenanceSources:
  - "https://www.simonandschuster.com/books/The-Molecule-of-More/Daniel-Z-Lieberman/9781948836586"
  - "https://doi.org/10.1016/j.apenergy.2021.117409"
  - "https://doi.org/10.1093/reep/rev017"
  - "https://www.iea.org/reports/energy-and-ai/"
---

Suppose an AI system cuts the energy required for one inference in half. Has it reduced energy consumption?

Only if the number of inferences does not more than double.

That distinction sounds obvious when written as arithmetic. It disappears surprisingly often in claims about efficiency. We report a cheaper unit, faster model, or more efficient process and quietly treat the improvement as a reduction in total demand.

It is not the same claim.

> Efficiency changes the cost of one unit. Sustainability depends on how many units the system produces after the cost changes.

## The Denominator Is Not the System Boundary

Efficiency is a ratio:

\[
\text{Efficiency} = \frac{\text{Useful Output}}{\text{Resource Input}}
\]

Improving it means producing the same service with less energy, material, money, or time per unit. Total resource use, however, has another term:

\[
\text{Total Resource Use}
=
\text{Resource per Unit}
\times
\text{Number of Units}
\]

The first term can fall while the second rises. Lower marginal cost may invite more uses, more users, larger models, longer workflows, or new products that were previously uneconomic.

This response is commonly discussed as a **rebound effect**. When added use offsets part of the expected savings, rebound is below 100%. When it eliminates all savings and raises total use, the stronger case is often called **backfire** or Jevons paradox.

Neither outcome is an automatic law. Rebound varies by technology, market, price response, behavior, and system boundary. In one household electricity study using China Family Panel Studies data from 2010–2018, the authors estimated an average direct rebound of 48%. That estimate belongs to that data, method, and setting; it is evidence that rebound can be material, not a universal constant.

## AI Makes the Same Accounting Error Tempting

AI can lower the marginal cost of many cognitive tasks. A summary that once took an hour may take minutes. Code, images, translations, and analyses can be generated in quantities that were previously impractical.

The natural unit-level conclusion is "this task became more efficient." The system-level outcome depends on what happens next:

- Does the organization perform the same number of tasks with fewer resources?
- Does it raise the expected number of tasks per worker?
- Does cheaper inference create new automated loops that run continuously?
- Does faster production increase review, storage, communication, and coordination work elsewhere?
- Does higher demand justify larger infrastructure?

The International Energy Agency's *Energy and AI* analysis treats both sides of this boundary: AI may improve energy-system operations, while AI deployment also creates electricity demand through data centres. That is the right shape of the question. "AI is efficient" and "AI reduces total resource use" require different evidence.

The same logic applies to time. If AI halves the time required for one report but the expected report volume triples, the worker did not receive half the day back. The organization converted lower task cost into higher task demand.

That is a plausible rebound mechanism. It should be measured, not assumed.

## Efficiency Improves Control, Not the Objective

*The Molecule of More* frames human progress as a recurring movement toward the next possibility. Once one target becomes normal, attention moves to the next.

Translated into systems language, the problem is not optimization itself. The problem is an objective with no explicit constraint or stopping rule.

An efficiency intervention can improve control capacity:

- more output per unit of energy;
- more predictions per dollar;
- more work per hour;
- more mobility per unit of fuel.

It does not decide whether more output should be produced. It does not assign a carbon budget, protect worker attention, preserve quality, or define "enough."

A more complete formulation is constrained and multi-objective:

\[
\max_x \; \text{Value}(x)
\]

subject to

\[
\text{Energy}(x) \leq B_E,
\quad
\text{Carbon}(x) \leq B_C,
\quad
\text{Review Load}(x) \leq B_R,
\quad
\text{Quality}(x) \geq Q_{min}
\]

The exact variables will differ by system. The design principle does not: efficiency belongs inside the constraint set, not in place of it.

## Measure Intensity, Scale, and Total Together

A credible efficiency claim should report at least three levels.

| Level | Question | Example measure |
| --- | --- | --- |
| Intensity | How much resource does one unit require? | kWh per inference; analyst-minutes per report |
| Scale | How many units are now produced? | Inferences per day; reports per month |
| Total | What did the whole system consume? | Total kWh; total labor and review hours |

Two additional measures make the result interpretable:

| Diagnostic | Question |
| --- | --- |
| Rebound | How much of the expected saving was offset by added demand? |
| Outcome quality | Did the extra output create useful value, or only more volume? |

For AI workflows, the before-and-after comparison should include downstream work. Generation may become cheaper while verification, coordination, and error correction grow. Moving cost outside the measured step is not a system saving.

## A Practical Decision Rule

Before claiming that an optimization reduced resource use, ask:

1. What is the unit of service?
2. What resource intensity changed?
3. Did the marginal cost of use change?
4. How did demand respond?
5. What is the full system boundary, including downstream work?
6. Did total resource use fall?
7. Which constraint or stopping rule prevents savings from being converted entirely into more volume?

Efficiency remains valuable. It creates room inside a constrained system. The mistake is expecting efficiency to supply the constraint.

> A better optimizer can take us toward a target with less waste. It cannot tell us whether the target should keep expanding.

That decision belongs to system design.

## Sources

- Lieberman DZ, Long ME. [*The Molecule of More*](https://www.simonandschuster.com/books/The-Molecule-of-More/Daniel-Z-Lieberman/9781948836586). BenBella Books.
- Lin B, Zhu P. [Measurement of the direct rebound effect of residential electricity consumption: An empirical study based on the China Family Panel Studies](https://doi.org/10.1016/j.apenergy.2021.117409). *Applied Energy*. 2021.
- Gillingham K, Rapson D, Wagner G. [The Rebound Effect and Energy Efficiency Policy](https://doi.org/10.1093/reep/rev017). *Review of Environmental Economics and Policy*. 2016.
- International Energy Agency. [Energy and AI](https://www.iea.org/reports/energy-and-ai/). 2025.
