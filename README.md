# 🎯 ProbCI - Probability Confidence Interval Calculator

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Statsmodels](https://img.shields.io/badge/statsmodels-✅-green.svg)](https://www.statsmodels.org/)

**Professional statistical tool for calculating Wilson confidence intervals for binomial proportions.** Perfect for gambling analysis, A/B testing, and probability estimation.

## ✨ Features

- ✅ **Wilson Score Intervals** (most accurate for small samples)
- ✅ **Adjustable confidence levels** (90%, 95%, 99%, custom)
- ✅ **Clean, professional output**
- ✅ **Real-world interpretation**
- ✅ **Perfect for gambling/casino probability analysis**
- ✅ **Great for A/B testing and conversion rate estimation**

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/yourusername/probci.git
cd probci

# Install dependencies
pip install -r requirements.txt

# Run the calculator
python probci.py

📊 Basic Usage
python

Enter number of success: 5
Enter total number of trials: 36

Output:
text

----------------------------------------------------------------------------------------------------------------
Analysis: 5 successes from 36 trials
Sample proportion(p) = 13.8889%
----------------------------------------------------------------------------------------------------------------
95.0% CI Real p is between: [4.77% - 29.57%]
----------------------------------------------------------------------------------------------------------------

🎰 Real-World Applications
1. Gambling/Casino Analysis
python

# Dice game: How often does "6" appear?
# After 36 rolls, 5 sixes appeared
→ 95% CI: [4.77% - 29.57%]
# Conclusion: Can't reject fair die (16.67% is within CI)

2. A/B Testing
python

# Version A: 12 conversions from 100 visitors
# Version B: 18 conversions from 100 visitors
# Compare CIs to see if difference is statistically significant

3. Quality Control
python

# Factory defect rate: 3 defective items from 1000
→ 95% CI: [0.06% - 0.87%]
# Set quality thresholds based on CI

⚙️ Advanced Features
Adjust Confidence Level

Change alpha in the code:
python

alpha = 0.05    # 95% CI (default)
alpha = 0.10    # 90% CI
alpha = 0.01    # 99% CI

Multiple Methods Available

The code uses statsmodels which supports:

    'wilson' - Recommended (used here)

    'normal' - Normal approximation

    'agresti_coull' - Alternative method

    'jeffreys' - Bayesian approach

📈 Statistical Background
Why Wilson Interval?

For binomial proportions with small sample sizes, the Wilson score interval is superior because:

    Never produces impossible values (negative or >100%)

    More accurate coverage probability

    Works well even with extreme proportions (near 0% or 100%)

    Recommended by statistical literature for n < 100

Formula
text

Wilson CI = (p̂ + z²/2n ± z√[p̂(1-p̂)/n + z²/4n²]) / (1 + z²/n)

Where:

    p̂ = observed proportion

    n = sample size

    z = z-score for confidence level

🧪 Examples Directory

Check the examples/ folder for:

    gambling_dice.py - Casino game analysis

    ab_testing.py - Website conversion comparison

    binomial_analysis.py - Complete statistical report

📊 Sample Outputs
Case 1: Small Sample (n=6)
text

Analysis: 1 successes from 6 trials
95.0% CI Real p is between: [3.02% - 56.38%]
→ Interpretation: With only 6 trials, uncertainty is huge!

Case 2: Large Sample (n=1000)
text

Analysis: 150 successes from 1000 trials
95.0% CI Real p is between: [13.07% - 17.04%]
→ Interpretation: Precise estimate with large sample!

🔧 Requirements

    Python 3.8+

    statsmodels >= 0.13.0

    numpy >= 1.21.0

Install all dependencies:
bash

pip install statsmodels numpy

📚 Learning Resources

    Wilson Score Interval Wikipedia

    Statsmodels Documentation

    Real Statistics Using Excel: Wilson CI

👨‍💻 Author

Dinko Trendafilov

Data Scientist & Probability Enthusiast
Perfect tool for gambling interviews and statistical analysis!

⭐ Support

If you find this useful, please:

    Star the repository ⭐

    Share with colleagues

    Open issues for improvements

📄 License

MIT License - See LICENSE file for details.
