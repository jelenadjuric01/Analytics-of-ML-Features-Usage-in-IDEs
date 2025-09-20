# Analytics of ML Features Usage in IDEs

## Overview

This project analyzes user interaction data with large language models, features, and license types within JetBrains IDEs over a three-month period (March-May 2025). The analysis explores user behavior patterns, cost structures, and usage trends to provide actionable insights for optimizing JetBrains AI Assistant features.

## Task Description

**Objective**: Extract meaningful insights by exploring user behavior, identifying patterns, comparing models and features, and proposing recommendations based on findings from anonymized IDE usage data.

**Dataset**: The analysis covers daily aggregated user activity data containing:
- `uuid` - anonymized user identifier
- `day_id` - date of usage (daily aggregates)
- `license` - user license type (Basic, Standard, Enterprise, Premium)
- `model` - LLM model used (Models A-E)
- `feature` - IDE feature where requests were triggered (Features 1-5)
- `requests_cnt` - number of requests made per day
- `spent_amount` - credits consumed per day

**Note**: The dataset was provided by JetBrains for this analysis task and is not available in this repository due to confidentiality.

## Key Findings

- **Two-tier cost structure**: Models split into low-cost (~0.18-0.20 credits/request) and high-cost (~0.36-0.38 credits/request) tiers
- **Volume-driven spending**: Strong linear relationship (R² ≈ 0.891) between requests and spending
- **Growth acceleration**: 20.1% month-over-month growth from April to May 2025
- **Feature concentration**: Feature 1 dominates usage across multiple models
- **License consistency**: Similar per-request costs across all license types

## Project Structure

```
├── notebooks/
│   └── analysis.ipynb               # Main analysis notebook with comprehensive EDA
├── reports/                         # Generated analysis outputs
│   ├── findings.md                  # Detailed analysis report with methodology
│   ├── model_feature_summary.csv   # Model×Feature combinations with metrics
│   ├── top_triads_by_requests.csv  # License×Model×Feature ranked by requests
│   └── top_triads_by_spend.csv     # License×Model×Feature ranked by spending
├── .gitignore                       # Git ignore rules
├── README.md                        # This file
└── requirements.txt                 # Python dependencies
```

## Analysis Methodology

The analysis follows a comprehensive workflow:

1. **Data Quality Validation**: Schema validation, type conversion, and quality flag creation
2. **Exploratory Data Analysis**: Distribution analysis, temporal patterns, and correlation studies
3. **Usage Pattern Analysis**: Model×feature interactions, affinity analysis, and user behavior
4. **Cost Structure Analysis**: Linear regression modeling and outlier detection
5. **Bias Control**: Time and user-normalized perspectives for robust findings
6. **Market Analysis**: Concentration metrics and license-based usage patterns

## Key Visualizations

- Time series plots showing daily and weekly activity trends
- Heatmaps revealing model×feature interaction patterns
- Scatter plots demonstrating volume-cost relationships
- Bubble charts displaying adoption vs. cost intensity
- Stacked bar charts showing license composition patterns

## Results and Recommendations

**Detailed analysis results are available in the `reports/` folder**, including:

- **`findings.md`**: Comprehensive analysis report with methodology, findings, and actionable recommendations
- **CSV files**: Quantitative results for further analysis or dashboard creation

### Summary Recommendations

- **Cost optimization**: Default to low-cost models (C/D/E) for general use cases
- **User experience**: Implement model-aware feature suggestions based on affinity patterns
- **Capacity planning**: Scale infrastructure for continued growth trajectory
- **Product development**: Focus optimization efforts on dominant model-feature combinations

## Technical Requirements

- Python 3.8+
- pandas, numpy, matplotlib
- Jupyter Notebook environment

## Installation

```bash
# Clone repository
git clone [repository-url]
cd analytics-ml-features-usage

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter notebook
jupyter notebook notebooks/analysis.ipynb
```

## Data Privacy

This analysis uses anonymized user data provided by JetBrains. All user identifiers have been hashed and no personally identifiable information is included in the analysis or outputs.

## Contact

This analysis was conducted as part of the JetBrains AI Analytics internship application process. For questions about the methodology or findings, please refer to the detailed documentation in the `reports/` folder.