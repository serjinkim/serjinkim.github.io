---
layout: page
title: When Does a Wider Prior Help a Causal PFN?
description: How widening the simulation prior affects causal prior-data fitted networks, checked against exact Bayes estimators
img:
importance: 1
category: research
github: https://github.com/serjinkim/cfm-priors
---

Causal prior-data fitted networks (PFNs) learn an estimator from simulated tasks. A wider simulation prior covers more mechanisms, but each mechanism then gets a smaller share of a fixed training budget. This project asks when adding task families to the prior actually helps.

In a linear-Gaussian treatment-effect model, the Bayes estimator is exact for every prior. This lets us compare the gain a trained network gets from adding a task family with the exact Bayes gain from that addition.

**What the project includes:**

- Task families, their exact Bayes estimators, and evaluation sets
- An exact Bayes map over 875,900 prior expansions
- A GPT-2-based PFN trained on near and far additions to the prior, with controls for exposure, training dynamics, and model capacity
- Committed results from which every figure and table can be rebuilt on a CPU

_Class project for 9.520 Statistical Learning Theory and Applications (PhD), MIT (2026). Co-authored with Weichen Nie._
