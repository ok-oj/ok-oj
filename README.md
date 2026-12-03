<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:000000,100:1a1a1a&height=200&section=header&text=ok-oj&fontSize=80&fontColor=ffffff&fontAlignY=38&desc=Data%20Science%20%2F%20Machine%20Learning&descAlignY=58&descSize=16&descColor=888888)

</div>

<br/>

```python
owen_tsebe = {
    "role":       "data scientist / machine learning engineer",
    "focus":      "models that support decisions where being wrong is expensive",
    "domains":    ["risk", "fraud", "credit", "pricing", "operations"],
    "sectors":    "open to any: consulting, financial services, retail,
                   telecom, insurance, public sector",
    "stack":      ["Python", "SQL", "pandas", "scikit-learn", "pytest"],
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
+ explainability                        reason codes, permutation importance,
+                                       scorecards a regulator or client can read
+ engineering discipline                tests, type checking, CI, reproducible
+                                       environments, documented limitations
```

<br/>

---

### selected work

Each project answers one type of question a business actually pays for. Numbers
are from real runs; every repo carries a "what this does not show" section.

| project | the question it answers | result |
|---|---|---|
| **application scorecard** <br/>*credit risk* | Which applicants will repay? Needs to be explainable per decision, not just accurate. | **Gini 0.636**, KS 0.480 · monotone WOE binning, points scaling, adverse-action reason codes |
| **alert triage** <br/>*fraud / financial crime* | Of the alerts an analyst team can work this week, how many are real? | **12% precision@100** — 42× lift over random at a 0.28% base rate |
| **corporate risk grading** <br/>*obligor rating* | Can a model reproduce an expert grade from financial ratios, and how much of it is real signal? | **AUC 0.816** on unseen entities · grouped vs temporal validation, 11-page report |
| **learning series** | Can I explain the pipeline from first principles? | 5 runnable steps: CSV → chart → split → model → metrics, plus a Git drill |

<sub>Source code is private. Happy to walk through any of it, share a repository, or send the written report — just ask.</sub>

<br/>

---

### how i work

```python
# the short version
1. read the data before modelling it         # class balance, group structure, leaks
2. choose the split before the algorithm     # grouped / temporal, never random by default
3. report the metric the decision needs      # precision@k, Gini, calibration
4. write the limitation section first        # it is the only part a skeptic reads
5. leave a test behind for every bug found   # the code stays correct without me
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
