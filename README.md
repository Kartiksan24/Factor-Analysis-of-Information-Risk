# Factor Analysis of Information Risk: a small example

How much could a cyber scenario cost in an ordinary year, and in a bad one?

[`example_FAIR_model.ipynb`](example_FAIR_model.ipynb) simulates yearly losses for two scenarios, a data breach and ransomware. It is a simplified model in the style of FAIR (Factor Analysis of Information Risk), which splits risk into how often losses happen and how much each one costs.

**All inputs are invented.** Replace them with your own estimates before you use any result.

## The main finding

A common shortcut multiplies the yearly event rate by the cost of one event. It gets the average right and the bad year wrong, because real years have whole events, and often none.

| Data breach example | Shortcut | Counting events |
|---|---|---|
| Average year | $292k | $292k |
| Median year | $245k | $0 |
| 1-in-20 year | $676k | $1.12m |

More than half of the simulated years have no loss at all. The 1-in-20 year is about 65% higher than the shortcut suggests.

## What the notebook covers

1. Low, most likely and high estimates for event frequency and cost
2. A simulation that counts individual events, next to the shortcut
3. Average, median, 1-in-20 and 1-in-100 years, with a chart
4. What a control is worth, by asking what happens if it fails
5. Checks against the exact average and across random seeds
6. What the model leaves out

## Run it

```
pip install numpy pandas matplotlib jupyter
jupyter notebook example_FAIR_model.ipynb
```

## What changed

The first version (July 2025) used the shortcut, so it understated bad years. It also described a PyFAIR integration that did not run and a loss distribution approach that was not fitted to loss data. This version corrects the first and removes the other two. The separate bow-tie section, which used different inputs, is now a control test on the same inputs.

## About

By [Kartik Balasubramaniam](https://kartiksan24.github.io/). Built with help from Claude (claude.ai). Views are my own and do not represent those of any employer, past or present. This is a teaching example, not professional advice.

BSD 2-Clause License. See [LICENSE](LICENSE).
