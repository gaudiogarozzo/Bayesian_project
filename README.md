# Bayesian Data Analysis Project

This repository contains a data analysis project that compares the frequentist and Bayesian approaches on an A/B test from digital marketing. The work covers data exploration and validation, a two-proportion z-test with a confidence interval, a conjugate Beta-Binomial model whose posterior is sampled via Monte Carlo, a ROPE analysis, and a comparison of the two approaches for the final decision.

---

## Structure of the Repository

```text
Bayesian_project/
│
├── dataset3.csv          # A/B test dataset (user_id, group, views, clicks)
├── progetto.ipynb        # Notebook containing the code and analysis
├── requirements.txt      # Python dependencies
└── README.md
```

## How to Run the Notebook

1. Clone the repository:
   ```bash
   git clone https://github.com/gaudiogarozzo/Bayesian_project.git
   cd Bayesian_project
   ```

2. (Optional but recommended) Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # on Windows: venv\Scripts\activate
   ```

3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook and run all cells:
   ```bash
   jupyter notebook progetto.ipynb
   ```

## Methods

- **Frequentist:** two-proportion z-test on the Click-Through Rates of the control and test groups, with a 95% Wald confidence interval for the difference.
- **Bayesian:** Beta(1, 1) prior on each group's CTR and binomial likelihood. Because the prior is conjugate, the posterior is a Beta distribution in closed form; 200,000 Monte Carlo samples are drawn from it to estimate P(p_test > p_control), the expected difference and its 95% credible interval.
- **ROPE:** a region of practical equivalence of ±0.05 percentage points, to check whether the effect is practically relevant and not only statistically significant.

The notebook also contains Quarto options (`#| include: false`) used to render it as an HTML report.
