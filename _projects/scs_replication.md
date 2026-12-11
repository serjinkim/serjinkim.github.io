---
layout: page
title: Shrinking the Cross-Section, Replicated
description: A replication and out-of-sample extension of Kozak, Nagel, and Santosh (JFE, 2020)
img:
importance: 2
category: research
github: https://github.com/serjinkim/scs-replication
---

This project replicates [Kozak, Nagel, and Santosh (2020), "Shrinking the Cross-Section"](https://doi.org/10.1016/j.jfineco.2019.06.008), _Journal of Financial Economics_. The paper estimates the stochastic discount factor from a large set of characteristic-based portfolios using a Bayesian prior that shrinks the contributions of low-variance principal components.

We rebuilt the paper's inputs from raw CRSP, Compustat, and Ken French data: the Fama-French 25 portfolios, 50 anomalies, 80 WRDS financial ratios, and their nonlinear interactions (1,375 and 3,400 portfolios). We then reproduced Figures 1–8 and Tables 1–4.

**Beyond the original paper:**

- Extended the sample from December 2017 to the latest available date, and ran the estimation on the post-2017 data alone
- A true out-of-sample test: models fit through 2017 and evaluated only on later data, with all betas, scalings, rotations, and penalties fixed at the split
- Side-by-side comparisons of the printed results, the authors' released code, and our rebuild
- Documentation of discrepancies between the paper and the released code, including a covariance shrinkage step in the code that the paper does not describe, which matters most for the largest portfolio sets

_Class project for 15.470 Asset Pricing (PhD), MIT Sloan (2026). Co-authored with Rose Wang. Written in MATLAB._
