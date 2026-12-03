<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:000000,100:1a1a1a&height=200&section=header&text=ok-oj&fontSize=80&fontColor=ffffff&fontAlignY=38&desc=Data%20Science%20%2F%20Machine%20Learning&descAlignY=58&descSize=16&descColor=888888)

</div>

<br/>

```python
owen_tsebe = {
    "focus":      "machine learning for banking and credit",
    "building":   ["credit risk models", "financial crime analytics"],
    "looking":    "data science / ML roles at South African banks and insurers",
    "stack":      ["Python", "SQL", "pandas", "scikit-learn", "pytest"],
    "principle":  "a model is only as good as its validation",
}
```

I build ML systems for problems banks actually pay to solve — credit risk,
financial crime, and the model governance that sits around both. Every project
below is tested, reproducible, and reports its own limitations before anyone
else has to.

<br/>

---

### projects

| project | what it does | headline |
|---|---|---|
| **[sa-credit-scorecard](https://github.com/ok-oj/sa-credit-scorecard)** <br/>`Python` `scikit-learn` `pytest` | Retail application scorecard: monotone WOE binning, points scaling, Gini/KS, PSI, adverse-action reason codes | **Gini 0.636** / KS 0.480 on 9.5k holdout applications |
| **[cib-credit-rating](https://github.com/ok-oj/cib-credit-rating)** <br/>`Python` `scikit-learn` `reportlab` | Corporate obligor grading for CIB credit risk — 678 firms, 7.8k agency ratings, two evaluation protocols reported side by side | **AUC 0.816** on unseen obligors; written 11-page report |
| **[aml-alert-triage](https://github.com/ok-oj/aml-alert-triage)** <br/>`Python` `pandas` `scikit-learn` | Financial-crime alert triage: ranks accounts by laundering risk across 5.08M transactions, evaluated at the analyst capacity a bank can actually fund | **12.0% precision@100** — 42× lift at a 0.28% base rate |

<sub>Each repo ships tests, strict typing, CI, and a "what this does not show" section. The number in a README is worth nothing without the sentence that limits it.</sub>

**Learning in public:** **[ml-foundations](https://github.com/ok-oj/ml-foundations)** — five short runnable steps from loading a CSV to evaluating a credit model, plus a hands-on Git drill. Same data as the scorecard, none of the abstraction.

<br/>

---

### what i actually work with

```diff
+ credit risk      scorecards, WOE/IV, monotone binning, Gini/KS, PSI,
+                  obligor grading, PD/LGD/EAD and IFRS 9 concepts
+ financial crime  alert triage, class imbalance, cost-sensitive thresholds,
+                  precision at fixed analyst capacity
+ engineering      Python, pandas, scikit-learn, SQL, pytest, ruff, mypy
+                  (strict), GitHub Actions, reproducible uv environments
+ practice         leakage control, grouped and temporal validation, calibration,
+                  and reporting where a model fails
```

<br/>

---

### how i work

```python
# the short version
1. read the data before modelling it        # class balance, panel structure, leaks
2. pick the split before the algorithm      # grouped / temporal, never random by default
3. report the metric the domain uses        # Gini and KS, not accuracy
4. write the limitation section first       # it is the only part a skeptic reads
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

`owentsebe@gmail.com` · open to data science & ML roles in South African banking

</div>

<br/>

<div align="center">

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:1a1a1a,100:000000&height=120&section=footer)

</div>
