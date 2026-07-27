# USDINR and VIX FPI Research

This repository contains two comprehensive empirical research studies analyzing the dynamics of Foreign Portfolio Investment (FPI) flows and the USD/INR exchange rate, with a focus on volatility transmission and vector autoregression (VAR) frameworks.

## Repository Structure

```
.
├── data/
│   └── master_dataset.csv          # Combined daily dataset spanning 2010 to 2026
├── docs/
│   ├── research_plan.pdf           # Initial research plan
│   └── research_proposal_temp.pdf  # Project proposal document
├── notebooks/
│   ├── usdinr_var_research.ipynb   # Jupyter notebook for study 1 (USDINR VAR)
│   └── vix_fpi_research.ipynb      # Jupyter notebook for study 2 (VIX FPI Asymmetry)
├── reports/                        # HTML/PDF generated exports of the notebooks
├── paper_usdinr_var/               # LaTeX source and build for Study 1
└── paper_vix_fpi/                  # LaTeX source and build for Study 2
```

## Studies Included

### 1. Impact of FPI Debt Flows on USD/INR Exchange Rate Dynamics: A Vector Autoregression Framework
This study investigates the dynamic relationship between FPI debt flows and the USD/INR exchange rate. It employs daily data and a VAR(2) model to uncover bidirectional causality, revealing a prominent feedback loop where past exchange rate depreciation induces further capital outflows, alongside analyzing the efficacy of standard carry-trade mechanisms.

**Key Files:**
- Code: `notebooks/usdinr_var_research.ipynb`
- Paper: `paper_usdinr_var/main.tex`

### 2. Decoupling Fear: An Empirical Analysis of the Asymmetric Impact of US VIX and India VIX on FPI Flows
This research explores how global (US VIX) and local (India VIX) volatility asymmetrically affect FPI debt and equity flows in India. By analyzing specific asset sensitivities and establishing a non-linear "panic threshold," it provides a rigorous look at how debt and equity investors react to distinct risk paradigms using a six-variable VAR framework.

**Key Files:**
- Code: `notebooks/vix_fpi_research.ipynb`
- Paper: `paper_vix_fpi/main.tex`

## Setup and Usage

- **Data**: All analysis is built on `data/master_dataset.csv`.
- **Notebooks**: Install dependencies like `pandas`, `statsmodels`, `matplotlib`, etc. Run the `.ipynb` files sequentially.
- **Papers**: Compile the LaTeX source files located inside the respective `paper_*` directories using pdflatex or standard LaTeX compilation engines.
