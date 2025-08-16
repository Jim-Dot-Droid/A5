# Crash Predictor with Multiple Betting Modes

This Streamlit app predicts 'Above' or 'Under' in a crash game using an under-count strategy on the last 20 rounds.
It supports multiple betting modes:

- Flat Bet (always 0.01 SOL when 'Above')
- Fixed Bet (always 0.02 SOL when 'Above')
- Martingale Bet (double bet after loss, reset after win)
- Custom Bet (choose amount and whether to bet only on 'Above')

## Installation

```bash
pip install -r requirements.txt
```

## Running the App

```bash
streamlit run app.py
```

## Usage

1. Upload a CSV of past multipliers or add them manually.
2. Select betting mode in the sidebar.
3. Enter actual results to track prediction accuracy and balance.

---
Author: ChatGPT
