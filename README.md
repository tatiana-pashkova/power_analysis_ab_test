# 📈 A/B Testing | Optimization of Website Conversion

## 📌 Project Overview

This project demonstrates how **power analysis, funnel analysis, causal inference, and statistical hypothesis testing** can support data-driven business decisions.

Using experimental data from Eniac, an e-commerce retailer specializing in Apple products, we evaluated the effectiveness of four call-to-action (CTA) button designs in encouraging customers to progress through the purchase funnel.

The project covers the key stages of experimental analysis, from determining the required sample size to translating statistically significant findings into actionable business recommendations.

The project was completed collaboratively as part of the Data Science training programme at WBS Coding School, using simulated experimental data to address a realistic business challenge.

## 🎯 Business Challenge

Eniac aimed to increase customer engagement by optimizing the CTA button on its homepage banner.

The central business questions were:

- Does CTA button design causally affect customer click-through rates?
- Which button version performs best?
- Is there sufficient statistical evidence to justify a change to the existing website design?

## 🔬 Experimental Design and Causal Inference

### Experimental Design

The experiment followed a randomized, four-variant A/B test with a **2 × 2 factorial design**, manipulating two characteristics of the CTA button: colour and wording.

| Version | Colour | Wording |
|---|---|---|
| A (control) | White | SHOP NOW |
| B | Red | SHOP NOW |
| C | White | SEE DEALS |
| D | Red | SEE DEALS |

### Causal Inference

Website traffic was randomly allocated across the four experimental conditions through split traffic.

Randomization minimizes the risk of systematic differences between experimental groups by balancing both observed and unobserved confounding factors.

Unlike observational studies, in which associations do not necessarily imply causation, this randomized experimental design provides a basis for attributing systematic differences in CTR to the intervention itself — the CTA button design — rather than to pre-existing differences between customers.

**The randomized experimental design establishes the basis for causal inference, while statistical hypothesis testing assesses the strength of the evidence for differences between experimental conditions.**

## 📊 Methodology

### 1. Funnel Analysis

The experiment targeted a specific stage of the customer conversion funnel: the transition from the homepage to the deals page.

```mermaid
flowchart TD
    A[Homepage] --> B[Deals Page]
    B --> C[Product Selection]
    C --> D[Checkout]
    D --> E[Purchase]
    style A fill:#2563eb,color:#fff
    style B fill:#2563eb,color:#fff
```

The objective was to increase the proportion of homepage visitors progressing to the next stage of the funnel.

**Primary success metric:**

- Click-through rate (CTR) = CTA button clicks / homepage visits

**Proposed guardrail metrics:**

- Drop-off rate
- Homepage-return rate

These additional metrics could help determine whether higher click-through rates translate into meaningful customer engagement further down the funnel.

### 2. A Priori Power Analysis

An a priori power analysis was conducted to determine the minimum sample size needed to detect a business-relevant improvement in CTR.

| Parameter | Value |
|---|---:|
| Baseline CTR | 2% |
| Relative minimum detectable effect (MDE) | 20% |
| Target CTR | 2.4% |
| Significance level (α) | 0.05 |
| Statistical power (1 − β) | 80% |
| Minimum sample size per variant | 19,784 visits |
| Planned experiment duration | At least 14 days |

The planned experiment duration covered two full weekly business cycles to account for potential variations in customer behaviour across weekdays.

The experiment collected **100,182 website visits**, with each experimental condition exceeding the initial sample size requirement.

The power calculation established the sample size for an individual comparison. Multiple comparisons were subsequently accounted for during statistical inference.

[Power analysis calculator and parameters](https://www.evanmiller.org/ab-testing/sample-size.html#!2;80;5;20;1)

### 3. Exploratory Data Analysis and Data Preparation

Four click-tracking data exports were processed using Python and Pandas.

The data preparation workflow included:

- Extracting homepage visit counts from unstructured metadata using regular expressions.
- Identifying CTA button clicks across experimental conditions.
- Aggregating experimental data into a structured summary table.
- Calculating CTR for each website variant.
- Constructing a 4 × 2 contingency table of clicks and non-clicks for statistical testing.

### 4. Statistical Inference

A two-stage statistical testing approach was implemented.

#### Omnibus Chi-Square Test of Independence

A chi-square test was conducted to determine whether CTA button design and click behaviour were statistically associated.

- **H₀:** All four website variants have the same CTR.
- **H₁:** At least one website variant has a different CTR.
- **Significance level:** α = 0.05.

Given the randomized experimental design, statistically significant differences provide evidence of a causal effect of the intervention on CTR, subject to the assumptions of the experiment and statistical test.

#### Post-Hoc Pairwise Comparisons

Following the rejection of the null hypothesis, six pairwise chi-square tests were conducted to identify which experimental conditions differed significantly.

The **Bonferroni correction** was applied to control the family-wise Type I error rate across the six comparisons.

## 📈 Results

### Observed Click-Through Rates

| Version | Homepage visits | CTA clicks | CTR |
|---|---:|---:|---:|
| A — White SHOP NOW | 25,326 | 512 | 2.02% |
| B — Red SHOP NOW | 24,747 | 281 | 1.14% |
| C — White SEE DEALS | 24,876 | 527 | **2.12%** |
| D — Red SEE DEALS | 25,233 | 193 | 0.76% |
| **Total** | **100,182** | **1,513** | **1.51%** |

Version C achieved the highest observed CTR, while Version D achieved the lowest.

### Omnibus Chi-Square Test

| Statistic | Result |
|---|---:|
| Chi-square statistic | 224.019 |
| Degrees of freedom | 3 |
| p-value | 2.716 × 10⁻⁴⁸ |

The overall test revealed a statistically significant difference in CTR across the experimental conditions.

### Pairwise Comparisons

| Comparison | Observed CTRs | Bonferroni-adjusted p-value | Significant |
|---|---:|---:|---|
| A vs B | 2.02% vs 1.14% | 1.20 × 10⁻¹⁴ | Yes |
| A vs C | 2.02% vs 2.12% | 1.000 | No |
| A vs D | 2.02% vs 0.76% | 1.17 × 10⁻³² | Yes |
| B vs C | 1.14% vs 2.12% | 3.06 × 10⁻¹⁷ | Yes |
| B vs D | 1.14% vs 0.76% | 1.15 × 10⁻⁴ | Yes |
| C vs D | 2.12% vs 0.76% | 2.39 × 10⁻³⁶ | Yes |

Five of the six pairwise comparisons were statistically significant after correcting for multiple testing.

## 💡 Key Findings

- Both white CTA button variants (A and C) significantly outperformed both red variants (B and D).
- Compared with the original design, Version B resulted in an approximately **44% lower CTR** and Version D in an approximately **62% lower CTR**.
- Version C achieved the highest observed CTR.
- However, the difference between Versions A and C was not statistically significant.
- No single statistically superior variant could be identified between the two best-performing designs.

The randomized experimental design provides evidence that the observed statistically significant differences in CTR are attributable to the intervention rather than to systematic differences between customer groups.

These findings also highlight the importance of distinguishing between **observed performance differences, statistical significance, and practical business relevance**.

## 🚀 Business Recommendations

### 1. Reject Versions B and D

Both variants significantly underperformed the existing CTA design. Implementing either would risk reducing customer engagement while incurring unnecessary implementation costs.

### 2. Conduct Further Experimentation

If resources are available, run a focused A/B test comparing Versions A and C, with a sample size recalculated for a business-relevant effect.

### 3. Evaluate Guardrail Metrics

If additional funnel data are available, compare Versions A and C in terms of drop-off and homepage-return rates to inform the final decision.

### 4. Retain the Existing Design if Further Analysis Is Not Feasible

If neither further experimentation nor additional funnel data is available, retain the original design (Version A) and allocate resources to more promising optimization opportunities.

## ⚠️ Limitations and Future Directions

- Guardrail metrics were not available in the provided data exports.
- CTR measures progression through one stage of the funnel rather than final purchase conversion or revenue.
- The absence of a statistically significant difference between Versions A and C does not establish their equivalence.

## 💼 Business Value

This project demonstrates how randomized experimentation, causal inference, and rigorous statistical analysis can help businesses:

- Make evidence-based product and design decisions.
- Evaluate the causal impact of interventions on customer behaviour.
- Identify interventions that negatively affect customer engagement.
- Optimize individual stages of the customer conversion funnel.
- Avoid unnecessary implementation costs.
- Prioritize further experimentation and allocate resources effectively.

## 🛠️ Tech Stack

| Technology | Application |
|---|---|
| Python | Data processing and statistical analysis |
| Pandas | Data extraction, manipulation and aggregation |
| SciPy | Chi-square tests of independence |
| Statsmodels | Bonferroni correction for multiple comparisons |
| Regular expressions (Regex) | Extraction of unstructured metadata |
| Jupyter Notebook | Reproducible analytical workflow |
| Evan Miller's A/B Testing Calculator | A priori power analysis |

## 🎓 Skills Demonstrated

- Causal inference through randomized controlled experimentation
- A/B testing and factorial experimental design
- A priori power analysis and sample size determination
- Customer conversion funnel analysis
- Exploratory data analysis and data preparation
- Frequentist statistical inference
- Statistical hypothesis testing
- Multiple-comparison correction
- Interpretation of statistical and practical significance
- Evidence-based business recommendations

