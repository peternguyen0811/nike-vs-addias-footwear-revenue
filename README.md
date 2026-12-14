# Nike vs. Adidas: A Statistical Analysis of Product Revenue and Growth (2017–2025)

**Name:** Peter Nguyen  
**Course:** SEIS 631 – Data Preparation and Analysis  
**Project:** Choose Your Own Hypothesis (CYOH)

## 1. Project Overview

The purpose of this project is to investigate the differences in revenue and annual revenue growth between Nike and Adidas from 2017 to 2025. I selected this topic because I am interested in the sportswear industry and wanted to understand how the financial performance of these two major brands differs over time.

This project uses exploratory data analysis, permutation testing, and bootstrapping to evaluate revenue performance and quantify statistical uncertainty.

## 2. Research Question and Hypothesis

**Research Question:** Do Nike and Adidas have different average annual footwear revenue growth rates?

| Component | Description |
|---|---|
| Null Hypothesis (H₀) | The difference in average annual footwear revenue growth between Nike and Adidas is equal to zero. |
| Alternative Hypothesis (H₁) | The difference in average annual footwear revenue growth between Nike and Adidas is not equal to zero. |
| Test Statistic | Mean paired annual growth difference (Nike − Adidas). |
| Model of Chance | Brand labels are assumed to be exchangeable within each fiscal year, with independent label swaps across years. |
| Significance Level | 0.05 |
| Test Type | Two-sided paired permutation test. |

## 3. Data Sources

The dataset was compiled using annual financial reports from Nike and Adidas. Historical exchange rates were used to convert Adidas revenue from EUR to USD.

### Data source references

- [Nike 2019 Form 10-K](https://investors.nike.com/sec-filings/all-sec-filings/content/0000320187-19-000051/nke-531201910k.htm)
- [Nike 2022 Form 10-K](https://investors.nike.com/sec-filings/all-sec-filings/content/0000320187-22-000038/nke-20220531.htm)
- [Nike 2025 Form 10-K](https://investors.nike.com/sec-filings/all-sec-filings/content/0000320187-25-000047/nke-20250531.htm)
- [Adidas 2025 Ten-Year Overview](https://report.adidas-group.com/2025/en/additional-information/ten-year-overview.html)
- [Federal Reserve Economic Data – Historical Exchange Rates](https://fred.stlouisfed.org/data/AEXUSEU)

### Dataset Overview

| Attribute | Description |
|---|---|
| Revenue observations | 54 |
| Growth observations | 48 |
| Variables in original CSV | 8 |
| Brands | Nike and Adidas |
| Product categories | Footwear, Apparel, Equipment/Accessories |
| Revenue period | 2017–2025 |
| Annual growth period | 2018–2025 |
| Paired footwear growth observations | 8 |

## 4. Methodology

The analysis was conducted using Python, pandas, NumPy, and Matplotlib.

| Method | Purpose |
|---|---|
| Data Cleaning | Check missing values, duplicates, data consistency, and currency conversion calculations. |
| Exploratory Data Analysis | Examine revenue trends, distributions, composition, and annual growth rates. |
| Permutation Test | Evaluate the observed mean footwear growth difference using all 256 possible paired label-swap combinations. |
| Bootstrap Mean | Estimate uncertainty using 10,000 bootstrap samples. |
| Bootstrap Median | Estimate uncertainty for a statistic where the standard sample-mean CLT does not directly apply. |

## 5. Key Findings

### Exploratory Data Analysis

Nike generated higher average annual revenue across all three product categories. However, higher revenue did not always correspond to stronger growth.

| Product Category | Nike Average Growth | Adidas Average Growth |
|---|---:|---:|
| Footwear | 4.72% | 2.46% |
| Apparel | 4.02% | 2.38% |
| Equipment/Accessories | 5.91% | 7.96% |

Nike also relied more heavily on footwear, which accounted for approximately 66.2% of its combined product revenue, compared to 56.7% for Adidas.

### Permutation Test Results

| Statistic | Result |
|---|---:|
| Observed mean difference | 2.25 pp |
| Total permutations | 256 |
| Extreme permutations | 162 |
| P-value | 0.6328 |
| Significance level | 0.05 |
| Statistical decision | Fail to reject H₀ |

### Bootstrap Results

| Statistic | Mean | Median |
|---|---:|---:|
| Bootstrap samples | 10,000 | 10,000 |
| Observed difference | 2.25 pp | 5.84 pp |
| Standard error | 4.34 pp | 5.78 pp |
| 95% CI lower bound | -6.34 pp | -14.29 pp |
| 95% CI upper bound | 10.49 pp | 12.25 pp |
| Includes zero | Yes | Yes |

*Note: pp represents percentage points.*

## 6. Conclusion

Although Nike experienced higher average annual footwear revenue growth during the observed period, the permutation test produced a p-value of 0.6328. Therefore, I fail to reject the null hypothesis under the assumed model of chance.

Both bootstrap confidence intervals include zero, indicating considerable uncertainty in the estimated growth differences. The results do not provide sufficient statistical evidence to conclude that Nike and Adidas have different underlying average annual footwear revenue growth rates.

## 7. Limitations and Scope of Inference

- Only eight paired annual footwear growth observations were available.
- Consecutive annual observations may not be independent.
- Nike and Adidas have different fiscal reporting periods.
- Exchange rate fluctuations may influence Adidas's calculated growth rates.
- Product classifications may differ between the companies.
- The observational data cannot establish causation.
- The results cannot be confidently generalized to future years or other sportswear companies.

## 8. BS-Audit

### Question Your Source

The data comes from official financial reports produced to inform investors, regulators, and stakeholders. Although these sources are credible, differences in accounting practices, product classifications, and reporting methods may affect comparability.

### Check Your Comparisons

Revenue was standardized to USD, and footwear growth observations were paired by fiscal year. However, different fiscal reporting periods and exchange rate movements remain limitations.

### Interrogate a Too-Good or Too-Bad Result

Nike generated nearly twice the average annual footwear revenue of Adidas, but the growth difference was not statistically significant. I calculated growth separately by brand and product category and included all eight available paired years. The large p-value and wide confidence intervals suggest that the observed difference could reasonably occur under the assumed null model.

### Sanity-Check the Magnitude

For a hypothetical company generating $20 billion in annual footwear revenue, a growth difference of 2.25 percentage points would represent approximately $450 million. This is a financially plausible magnitude given the size of both companies, although it is an illustrative estimate rather than their actual revenue difference.

### Name Your Confirmation Bias

I initially expected Nike to achieve stronger growth because of its larger business size and market presence. To reduce confirmation bias, I used a two-sided test, retained all available paired years, and accepted the non-significant results instead of changing the hypothesis. A larger and more representative dataset could provide evidence that changes my conclusion.

## 9. Repository Structure

| File | Description |
|---|---|
| `README.md` | Project documentation and main findings |
| `data/nike_adidas_product_revenue_2017_2025.csv` | Curated product revenue dataset |
| `data/revenue-analysis.ipynb` | Main analysis notebook |

## 10. Reproducibility

The following Python libraries are required:

- pandas
- NumPy
- Matplotlib
- Jupyter Notebook

To reproduce the analysis:

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open `revenue-analysis.ipynb` inside the `data` folder.
4. Restart the notebook kernel and run all cells in order.

A fixed random seed of 42 is used in the bootstrap analyses to ensure reproducible results.
