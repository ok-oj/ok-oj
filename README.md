<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:000000,100:1a1a1a&height=200&section=header&text=ok-oj&fontSize=80&fontColor=ffffff&fontAlignY=38&desc=Data%20Science%20%2F%20Machine%20Learning&descAlignY=58&descSize=16&descColor=888888)

</div>

<br/>

```python
owen_tsebe = {
    "role":       "data analyst — data science / ml engineering",
    "now":        "technical data analyst, saint-gobain (midrand)",
    "working_on": "khanyi (sgchat) - an internal ai assistant at saint-gobain",
    "focus":      "models that support decisions where being wrong is expensive",
    "domains":    ["risk", "fraud", "credit", "pricing", "operations"],
    "sectors":    "open to any: consulting, financial services, retail,
                   telecom, insurance, public sector",
    "stack":      ["Python", "SQL", "Snowflake", "pandas", "NumPy", "scikit-learn",
                   "pytest", "Git", "GitHub Actions"],
    "principle":  "a model is only as good as its validation",
}
```

I build machine learning for tabular problems where the cost of a wrong
prediction is asymmetric — approving a bad risk, missing a fraudulent account,
mispricing a customer. That shape appears in every industry, so the methods
transfer: careful splitting, honest metrics, calibrated probabilities, and
explanations a non-technical stakeholder can act on.

<br/>

---

### what i do

```diff
+ supervised learning on tabular data   classification, imbalanced classes,
+                                       regularised regression, gradient boosting
+ validation and leakage control        grouped and temporal splits, no train/test
+                                       contamination, out-of-time testing
+ evaluation that matches the decision   ROC AUC, PR AUC, precision@k, Brier,
+                                       calibration - never accuracy alone
+ experimentation                       power and MDE, sample-ratio checks, sequential
+                                       boundaries, CUPED, decision rules written first
+ explainability                        reason codes, permutation importance,
+                                       scorecards a regulator or client can read
+ engineering discipline                tests, type checking, CI, reproducible
+                                       environments, documented limitations
```

<br/>

---

### stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![matplotlib](https://img.shields.io/badge/matplotlib-11557C?style=flat-square&logo=matplotlib&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![mypy](https://img.shields.io/badge/mypy-2A6DB2?style=flat-square&logo=python&logoColor=white)
![ruff](https://img.shields.io/badge/ruff-D7FF64?style=flat-square&logo=astral&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</div>

```
languages     Python · SQL
data          pandas · NumPy · matplotlib
modelling     scikit-learn — logistic regression, gradient boosting, pipelines
validation    grouped / temporal cross-validation · calibration · PSI · Gini · KS
engineering   pytest · ruff · mypy (strict) · GitHub Actions CI · uv lockfiles
environment   Linux · Git · reproducible builds
```

<sub>Everything listed here is used in the repositories below — nothing is aspirational. If a tool is not listed, I have not shipped with it yet.</sub>

<br/>

---

### selected work

Each project answers one type of question a business actually pays for. Numbers
are from real runs; every repo carries a "what this does not show" section.

| project | the question it answers | result |
|---|---|---|
| **[ab-testing](https://github.com/ok-oj/ab-testing)** <br/>*experimentation* | Did the change actually help, or did it just look like it? | **90,189 randomised** · 7-day retention **−0.82 pp, p=0.0016** → **do not ship** · power, SRM, sequential, CUPED |
| **[sa-credit-scorecard](https://github.com/ok-oj/sa-credit-scorecard)** <br/>*credit risk* | Which applicants will repay? Needs to be explainable per decision, not just accurate. | **Gini 0.636**, KS 0.480 · monotone WOE binning, points scaling, adverse-action reason codes |
| **[aml-alert-triage](https://github.com/ok-oj/aml-alert-triage)** <br/>*fraud / financial crime* | Of the alerts an analyst team can work this week, how many are real? | **12% precision@100** — 42× lift over random at a 0.28% base rate |
| **[cib-credit-rating](https://github.com/ok-oj/cib-credit-rating)** <br/>*risk grading* | Can a model reproduce an expert grade from financial ratios, and how much of it is real signal? | **AUC 0.816** on unseen entities · grouped vs temporal validation, 11-page report |

<sub>Each repo ships tests, strict typing, CI, and a limitations section. The number in a README is worth nothing without the sentence that limits it — and one of these four projects ends in "do not ship", which is the point.</sub>

<br/>

---

### how i work

```python
# the short version
1. read the data before modelling it         # class balance, group structure, leaks
2. choose the split before the algorithm     # grouped / temporal, never random by default
3. report the metric the decision needs      # precision@k, Gini, calibration
4. write the limitation section first        # it is the only part a skeptic reads
5. write the decision rule before the result # ship / hold / reject, agreed in advance
6. leave a test behind for every bug found   # the code stays correct without me
```

<br/>

---

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=ok-oj&show_icons=true&hide_border=true&bg_color=000000&title_color=ffffff&text_color=666666&icon_color=888888&count_private=true)

</div>

<br/>

---

<div align="center">

``` 
"so we beat on, boats against the current"
```

**Open to data scientist / ML engineer roles — consulting, financial services, retail, telecom, insurance, public sector.**

`owentsebe@gmail.com`

</div>

<br/>

<div align="center">

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:1a1a1a,100:000000&height=120&section=footer)

</div>
