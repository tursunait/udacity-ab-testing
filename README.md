# A/B Testing the Udacity Website

This project analyzes Udacity’s onboarding experiment using **A/B testing methodology**. The goal was to evaluate whether a redesigned enrollment flow — which asked students to self-assess their weekly time commitment before starting a trial — improved student retention without negatively impacting paid conversions.

---

## Project Overview

* **Context:** Udacity wanted to reduce trial drop-offs by setting clearer expectations upfront.
* **Experiment Design:**

  * **Control group:** Original onboarding flow.
  * **Treatment group:** Added readiness-check question (≥5 hours/week vs <5 hours/week).
* **Dataset:** Daily aggregated observations of user activity (pageviews, clicks, enrollments, and payments).
* **Objective:** Assess whether the new flow improved the student experience without harming revenue-critical metrics.

---

## Data & Metrics

**Key Variables:**

* **Pageviews** – unique visitors to the site
* **Clicks** – users who clicked “Start Free Trial”
* **Enrollments** – users who enrolled in the trial
* **Payments** – users who converted to paying customers

**Evaluation Metrics:**

* **Overall Evaluation Criterion (OEC):**

  $$
  \text{OEC} = \frac{\text{Enrollments – Payments}}{\text{Clicks}}
  $$

  Captures trial-to-payment mismatch (lower is better).

* **Guardrail Metric:**

  $$
  \text{Payments per Click}
  $$

  Ensures paid conversions are not negatively impacted.

---

## Methodology

1. **Data Preparation**

   * Combined treatment and control datasets into a single dataframe with a treatment flag.
   * Cleaned missing values for enrollments and payments.

2. **Validation of Randomization**

   * Checked pre-treatment variables (**pageviews** and **clicks**) for balance.
   * Conducted t-tests → no significant differences (p > 0.05).

3. **Treatment Effect Estimation**

   * Compared OEC and Guardrail metrics between groups using:

     * Two-sample t-tests
     * Linear regression (with and without date fixed effects)
   * Date controls reduced standard errors by \~30% but did not change effect size.

---

## Results

* **OEC (Enrollments – Payments per Click):** No statistically significant improvement.
* **Guardrail Metric (Payments per Click):** No significant reduction, meaning no harm to revenue.
* **Interpretation:** The intervention did not significantly reduce student drop-offs but also did not negatively impact conversions.

---

## Recommendations

* Do **not** roll out the readiness check universally based on this data.
* Run additional experiments with larger samples or different messaging.
* Explore alternative strategies, such as:

  * Personalized onboarding based on user behavior,
  * Adaptive trial recommendations,
  * Improved coaching or support for low-time-commitment students.

---

## Tech Stack

* **Language:** Python
* **Libraries:** Pandas, SciPy, Statsmodels, Matplotlib/Seaborn
* **Tools:** Jupyter Notebook

---

## Running the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/yourusername/udacity-ab-testing.git
   cd udacity-ab-testing
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the notebook:

   ```bash
   jupyter notebook udacity_abtesting.ipynb
   ```

---

## 📂 Repository Structure

```
udacity-ab-testing/
│
├── udacity_abtesting.ipynb   # Main analysis notebook
├── README.md                  # Project overview
├── requirements.txt           # Dependencies
└── data/                      # (Optional) Data folder if storing locally
```


