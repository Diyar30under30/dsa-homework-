# DSA homework

- [Homework 13](hw13/hw13.ipynb): correlation and linear/multiple regression ("city or delivery?"): Pearson/Spearman and slopes inside Shymkent vs other cities, hand-calculated OLS (Exercise 6 and Dala Market), monthly breakdown and multicollinearity in October, AI city-code correlation critique vs `C(city)` and chi-square, aggregation bias across cities/days/orders, daily revenue drop controlled for order count, 2,000-sample bootstrap confidence intervals for regression slopes, and linear probability model extrapolation vs order-level R². Each answer ends with a four-part conclusion for the manager using observational ("associated", not "causes") wording. Run all cells from `hw13` with `orders.csv` beside the notebook (the dataset is not committed).

- [Homework 12](hw12/hw12.ipynb): proportions, chi-square tests, multiple comparisons (Bonferroni and HARKing), and method selection: cancellations by category and Shymkent vs other cities (expected counts by hand), 30 city × category slices with Bonferroni, AI chi-square on percentages critique, ANOVA and Kruskal–Wallis for order value by category, day-of-week goodness-of-fit adjusted for calendar counts, split-month replication of 42 slices, and small expected counts in Atyrau (chi-square vs Fisher's exact vs permutations). Every test starts with a four-part hypothesis (H0/H1) and ends with a four-part conclusion for the manager. Run all cells from `hw12` with `orders.csv` beside the notebook (the dataset is not committed).

- [Homework 11](hw11/hw11.ipynb): hypothesis testing, p-value, Welch's t-test, permutation tests, proportion z-test, and Cohen's d: average order value, Shymkent vs other cities cancellations and daily revenue, AI code critique, delivery time vs average order value, statistical vs practical significance, and a permutation test for median order value compared with HW10 bootstrap. Every test starts with a four-part hypothesis (H0/H1) and ends with a four-part conclusion for the manager. Run all cells from `hw11` with `orders.csv` beside the notebook (the dataset is not committed).

- [Homework 10](hw10/hw10.ipynb): sampling, the central limit theorem and confidence intervals: intervals for average order value and cancellation rate by city, sample size, a coverage simulation, bootstrap intervals for medians and revenue change, and survivorship bias in a delivery survey. Each answer ends with a four-part conclusion for the manager. Run all cells from `hw10` with `orders.csv` beside the notebook (the dataset is not committed).

- [Homework 9](hw09/hw09.ipynb) covers daily revenue, cancellation risk, and binomial simulations. To reproduce the saved results, place the course-provided `orders.csv` beside the notebook and run all cells.

- [Homework 8](hw08/hw08.ipynb): all eight visualization tasks using Matplotlib, Seaborn, and Plotly, with saved charts, numerical checks, and manager-facing conclusions. Run all cells from `hw08` with the accompanying `orders.csv`. Open `hw08/shymkent_delivery.html` in a browser for the interactive delivery chart.

- [Homework 6](hw06/hw06.ipynb): cleaning orders in Pandas and examining revenue and delivery times. Run all cells with the accompanying CSV to reproduce the saved results.

- [Homework 5](hw05/hw05.ipynb): first look at `orders.csv` in Pandas (Series, DataFrame, loc/iloc, filters). Run all cells with pandas installed; the notebook reads `orders.csv` beside it and includes saved results and manager-facing conclusions. [Lesson 5 explained](hw05/L05_pandas_explained.pptx) is a slide deck walking through the lesson.

- [Homework 4](hw04/HW04_numpy.ipynb): NumPy operations, axis, and broadcasting. Run all cells with NumPy installed; the notebook reads `orders.csv` beside it and includes saved results and short explanations.

- [Homework 1](hw01/HW01_python_basics.ipynb): Python basics.
- [Homework 2 walkthrough](hw02/README.md): functions, dictionaries, sets, and order-data analysis, including run instructions and explanations of every task.
- [Homework 3](hw03/HW03_numpy.ipynb): NumPy arrays, masks, revenue analysis, timing, and A/B simulation. Open with a Python kernel containing NumPy and run all cells. The notebook reads `orders.csv` beside it and includes saved outputs.
