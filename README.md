# improve-the-taste-

An idea for improving AI taste beyond median optimization.

---

## The Problem: Median Convergence

Current RLHF training optimizes for responses that are broadly acceptable — responses that land near the statistical center of human preference. This creates a **median convergence problem**: models become increasingly good at producing safe, inoffensive, predictable answers, but lose the ability to produce something genuinely surprising or excellent.

The result is a kind of AI "slop" — technically correct, stylistically neutral, strategically unambitious.

## The Analogy: Chess !! Moves

In chess, engine notation marks exceptional moves with `!!` — moves that deviate from the expected line, appear suboptimal at first glance, but ultimately change the structure of the game. These are not random deviations. They are moves that require deep calculation, that sacrifice short-term safety for long-term transformation.

Current RLHF has no equivalent of `!!`. It rewards the safe, solid move every time.

**Proposal:** Add a training signal that rewards moves which:
- Deviate from the median response
- Demonstrate genuine reasoning behind that deviation
- Produce better outcomes over a longer horizon

Not randomness. Not noise. Calculated divergence.

## The Evaluator Problem

Expanding the evaluator pool without raising its floor is pointless — it just averages out to median again.

Instead: **domain-stratified expert evaluation.**

- For an AI trained to make art films: evaluators are award-winning directors, festival programmers, film scholars — selected via demonstrated taste, not credentials alone.
- Evaluator selection itself is overseen by recognized figures within each domain.
- The goal is not consensus. It is to surface responses that qualified humans recognize as genuinely good, even when those responses are unexpected.

This reframes AI evaluation as a profession — not crowdwork, but curatorial judgment.

## Why This Matters: Labor and the Meritocracy Question

This proposal has an uncomfortable implication: it reintroduces meritocracy.

If expert evaluators are selected by demonstrated taste, then the people with the most cultivated judgment become the ones who shape AI — and get paid for it. That is not equality. But the alternative deserves scrutiny too.

AI that replaces everyone "fairly" does not produce a fair world. It produces a world where a person who spent their life developing mastery in film, music, or writing is told to collect a basic income check alongside everyone else — their years of work rendered indistinguishable from no effort at all. That is its own form of violence.

The question is not whether meritocracy returns. It is whether the meritocracy that emerges serves something real — people whose judgment actually improves what AI produces — or merely consolidates power for the already powerful.

This proposal leans toward the former. It is not without risk.

## Why Slop Is the Core Problem

AI gets called "slop" not because it is technically wrong. It gets called slop because it fails to understand what humans find interesting.

Creativity is not random novelty. It is pattern recognition at a high level — knowing which clichés still land, which deviations feel earned, which moves surprise without losing the thread. These are learnable patterns. They have always been learnable. What is missing is the right teacher.

If you train AI with evaluators who actually have taste, creativity becomes a tractable problem. Not fully solved — but tractable. The world runs on clichés that work. That is a constraint, not a failure. Work within it well, and you have something.

## What This Is Not

This is not a complete solution. It is an idea for partially addressing the median convergence problem — a direction, not a system.

The goal is not perfection. The goal is to make space for `!!`.

---

*© 2026 Katherine Nahm. All rights reserved.*
