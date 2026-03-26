# 📊 Statistical Hypothesis Testing in Practice
### Applying the FACT Framework to Real-World Business Scenarios

> *"Anyone can run a test. Very few can tell the story."*

This project demonstrates how to move beyond running statistical tests and into delivering **real business insights** — using the FACT Framework as a structured thinking process across two independent scenarios.

---

## 🧠 The FACT Framework

![FACT Framework](images/fact_framework.png)

| Step | What It Means |
|------|--------------|
| **F**rame | Define the business question precisely |
| **A**ssemble | Gather the right data with context |
| **C**alculate | Run the appropriate statistical test |
| **T**ell | Translate numbers into actionable insights |

The framework is taught at the University of Illinois. This project is my practical application of it.

---

## 📁 Project Structure

```
├── images/
│   ├── fact_framework.png          # The FACT Framework reference slide
│   ├── scenario1_healthcare.jpg    # Excel workbook — Scenario 1
│   └── scenario2_hr.jpg            # Excel workbook — Scenario 2
├── Unit3_Statistical_Calculations.xlsx   # Full Excel workbook (both scenarios)
└── README.md
```

---

## 🏥 Scenario 1: Healthcare Management — GeneralCare Hospital

![Scenario 1 Excel Workbook](images/scenario1_healthcare.jpg)

### 🔲 Frame — What is the real question?

GeneralCare Hospital reported an average patient wait time of **55 minutes**.
The national benchmark is **45 minutes**.

The business question: *Is GeneralCare's wait time statistically and meaningfully higher than the national average — or could this difference be random variation?*

This matters because acting on noise wastes resources. Acting on a real signal saves patients.

---

### 🔲 Assemble — The data

| Parameter | Value |
|-----------|-------|
| Sample Mean (x̄) | 55 minutes |
| Population Benchmark (μ₀) | 45 minutes |
| Population Std Dev (σ) | 12 minutes |
| Sample Size (n) | 150 patients |
| Significance Level (α) | 0.05 |
| Test Type | One-sample Z-test, one-tailed (upper) |

**Why a Z-test?** The population standard deviation is known (σ = 12) and the sample size is large (n = 150 > 30), satisfying the Central Limit Theorem.

---

### 🔲 Calculate — The statistics

**Hypotheses:**
- H₀: μ ≤ 45 minutes *(wait times are at or below the benchmark)*
- Hₐ: μ > 45 minutes *(wait times exceed the benchmark)*

**Step-by-step:**

```
Standard Error (SE)  =  σ / √n  =  12 / √150  =  0.9798

Z-statistic          =  (x̄ − μ₀) / SE
                     =  (55 − 45) / 0.9798
                     =  10.21

P-value (one-tailed) =  ≈ 0.000
Critical Z (α = .05) =  1.645
```

**Decision:** z = 10.21 >> z* = 1.645 → **Reject H₀** ✅

---

### 🔲 Tell — The insight that matters

A junior analyst says:
> *"z = 10.21, p < .05 — we reject the null."*

A senior analyst says:
> *"GeneralCare's wait times are not just above average — they are statistically and practically far beyond the national benchmark. This is a systemic operational problem, not random variation. The hospital needs immediate workflow intervention: triage bottlenecks, peak-hour staffing gaps, and physician availability all need to be reviewed. This is not a staffing problem alone — it is a process problem."*

**Same test. Completely different value to the hospital.**

---

## 💼 Scenario 2: Business HR Management — Employee Productivity

![Scenario 2 Excel Workbook](images/scenario2_hr.jpg)

### 🔲 Frame — What is the real question?

A company launched a new employee training program for a cohort of 50 employees.
Historical average productivity score: **78**. Post-program mean: **82**.

The business question: *Did the training program produce a statistically significant improvement in productivity — or did scores just happen to be higher by chance?*

This matters because companies invest heavily in training. Leaders need evidence, not opinions, before scaling a program company-wide.

---

### 🔲 Assemble — The data

| Parameter | Value |
|-----------|-------|
| Sample Mean Post-Program (x̄) | 82 |
| Historical Mean Pre-Program (μ₀) | 78 |
| Population Std Dev (σ) | 10 |
| Sample Size (n) | 50 employees |
| Significance Level (α) | 0.05 |
| Test Type | One-sample Z-test, one-tailed (upper) |

**Why a Z-test?** The population standard deviation from historical records is known (σ = 10) and the sample is large enough (n = 50 > 30).

---

### 🔲 Calculate — The statistics

**Hypotheses:**
- H₀: μ ≤ 78 *(the program did not improve productivity)*
- Hₐ: μ > 78 *(the program improved productivity scores)*

**Step-by-step:**

```
Standard Error (SE)  =  σ / √n  =  10 / √50  =  1.4142

Z-statistic          =  (x̄ − μ₀) / SE
                     =  (82 − 78) / 1.4142
                     =  2.83

P-value (one-tailed) =  0.002
Critical Z (α = .05) =  1.645
```

**Decision:** z = 2.83 > z* = 1.645, p = .002 < .05 → **Reject H₀** ✅

---

### 🔲 Tell — The insight that matters

A junior analyst says:
> *"z = 2.83, p = .002 — we reject the null. The program works."*

A senior analyst says:
> *"The training program produced a statistically significant 4-point improvement in productivity scores. However, before scaling this company-wide, leadership should validate: Does a 4-point score improvement translate to measurable business output? Was the Q1 cohort representative of all employee types and departments? What was the cost-per-employee of the program versus the productivity gain? Statistics tell us the improvement is real — business judgment tells us whether it is worth scaling."*

**The z-test closes one question. The senior analyst opens the right ones.**

---

## 📌 Key Takeaways

| | Scenario 1: Healthcare | Scenario 2: HR |
|---|---|---|
| **Test Used** | One-sample Z-test | One-sample Z-test |
| **Z-statistic** | 10.21 | 2.83 |
| **P-value** | ≈ 0.000 | 0.002 |
| **Decision** | Reject H₀ | Reject H₀ |
| **Business Insight** | Systemic operational problem — act now | Program works — but validate before scaling |

---

## 💡 The Formula I Keep Coming Back To

```
Number from the data
    + Real-world context
    + "So what?" thinking
= Insight
```

Numbers do not speak for themselves. The analyst does.

---

## 🛠 Tools Used

- Microsoft Excel — hypothesis testing calculations and visualisation
- Z-distribution tables — critical value identification
- University of Illinois FACT Framework — analytical structure

---

## 👤 About

I am a data analyst in training based in **Kenya 🇰🇪**, documenting my learning journey in applied statistics, R, and data storytelling.

Connect with me on [LinkedIn](#) | Follow this repo for more applied statistics projects.

---

*Part of my Unit 3 Assignment — Statistical Problem Resolution and Hypothesis Testing*
