# Fetal health from cardiotocography: exploratory analysis

Exploratory data analysis of 2,126 fetal cardiotocograms (CTGs) to find which measurements are most associated with an unhealthy fetal state, and to check those findings against clinical guidance.

## The question

Obstetricians classify each CTG as **Normal**, **Suspect** or **Pathologic** (the `NSP` label). Which CTG features best explain the move away from Normal?

## Data

[`CTG - Raw Data.csv`](CTG%20-%20Raw%20Data.csv): the [UCI Cardiotocography dataset](https://archive.ics.uci.edu/dataset/193/cardiotocography). Each row is one CTG with features such as baseline fetal heart rate (`LB`), accelerations (`AC`), fetal movements (`FM`), uterine contractions (`UC`), short and long term variability (`ASTV`, `MSTV`, `ALTV`, `MLTV`) and decelerations (`DL`, `DS`, `DP`), labelled by three expert obstetricians.

## Approach

In [`EDA CTG data project.ipynb`](EDA%20CTG%20data%20project.ipynb):

1. Profile distributions and skew, and handle outliers with quantile clipping.
2. Correlate each feature with `NSP`.
3. Compare the findings with [NICE guideline NG229](https://www.nice.org.uk/guidance/ng229/chapter/Recommendations) on fetal monitoring.
4. Test the main hypothesis with a two-sample t-test (SciPy).

## Key findings

- **Absent accelerations (`AC`) are the strongest signal** of a Suspect or Pathologic state; high `AC` points to a Normal state.
- High abnormal short and long term variability (`ASTV`, `ALTV`) and prolonged decelerations (`DP`) are positively correlated with an unhealthy state.
- Mean `AC` near zero holds consistently across samples of unhealthy CTGs (t-test, p > 0.05).

## Run it

```sh
pip install pandas numpy seaborn matplotlib scipy jupyter
jupyter notebook "EDA CTG data project.ipynb"
```

**Tech:** Python, pandas, seaborn, SciPy
