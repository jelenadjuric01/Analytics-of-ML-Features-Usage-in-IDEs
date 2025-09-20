# Analytics of ML Features Usage in IDEs - Analysis Report

## Executive Summary

This analysis examines three months of user interaction data (March-May 2025) with large language models, features, and license types in IDEs. The dataset contains 122,746 records across 13 columns, revealing clear usage patterns, cost structures, and growth trends that inform strategic recommendations for JetBrains AI Assistant optimization.

---

## Data Quality & Preparation

**Data Integrity:** All quality checks passed with zero nulls, zero invalid values, and zero duplicates on the key composite identifier (uuid, day_id, feature, model, license). The dataset spans March-May 2025 with proper datetime parsing and standardized data types.

**Derived Features Added:**
- Time aggregation fields: `month` (YYYY-MM) and ISO `week`
- Cost efficiency metric: `avg_spend_per_request` with zero-division protection
- Quality control flags: `neg_requests_flag`, `neg_spend_flag`, `invalid_date_flag` (retained for auditability)

## Dataset Overview

**Scale:** 122,746 rows representing daily user activities across March-May 2025

**Growth Trajectory:** Monthly activity shows significant acceleration:
- March 2025: 30.79% of total activity
- April 2025: 31.44% (+2.1% MoM growth)
- May 2025: 37.77% (+20.1% MoM, +22.7% vs March)

**License Distribution:**
- Basic: 31.96%
- Standard: 30.44%
- Enterprise: 19.16%
- Premium: 18.44%

**Usage Intensity:** Heavy-tailed distributions with median daily requests of 32 per record (99th percentile: 222) and median spend of 8.02 credits (99th percentile: 45.80).

## Core Findings

### 1. Cost Structure Analysis

**Two-Tier Model Pricing Identified:**
- **Low-cost models (≈0.18-0.20 credits/request):** Models C, D, E
- **High-cost models (≈0.36-0.38 credits/request):** Models A, B
- **Cost differential:** ~2× between tiers

**Feature cost consistency:** All features operate within a narrow band (0.22-0.26 credits/request), confirming that model choice—not feature selection—drives cost differences.

**License-level spending:** Similar per-request costs across all license types (0.234-0.246 credits/request), indicating that license-based spending differences result from volume and mix effects rather than differential pricing.

### 2. Volume-Cost Relationship

**Linear correlation confirmed:** Strong relationship between requests and spending (Pearson correlation and scatter analysis) with:
- Slope: ≈0.211 credits/request
- R² ≈ 0.891
- Minimal fixed costs (small intercept relative to volumes)

**Implication:** Spend is primarily volume-driven across all user segments, with no evidence of distinct pricing regimes for high-volume users.

### 3. Usage Patterns & Adoption

**Dominant combinations** (as confirmed by heatmap analysis):
- **Model C × Feature 1:** Single largest usage cell
- **Model D:** Strong performance across Features 1 and 2
- **Features 4-5:** Long-tail adoption across all models

**Feature affinity analysis** reveals over- and under-indexing patterns:

*Over-indexed pairs (lift > 1):*
- Model B—Feature 3 (1.40×): Feature 3 shows strong B-model preference
- Model A—Feature 3 (1.29×): Confirmed A/B models favor Feature 3
- Model D—Feature 5 (1.27×): D users disproportionately select Feature 5

*Under-indexed pairs (lift < 1):*
- Model A—Feature 1 (0.86×): A users avoid Feature 1 relative to average
- Model E—Feature 3 (0.83×): E users show low Feature 3 adoption

### 4. Temporal Trends

**Weekly patterns:** Consistent weekday peaks with weekend troughs, confirming business-day usage dominance. Both requests and spending track closely over time, validating stable per-request costs identified in cost analysis.

**Monthly growth acceleration:** The May surge represents genuine usage growth rather than calendar effects, as confirmed by weekly resampling analysis.

### 5. Usage Consistency Across Perspectives

**Bias control validation:** Rankings remain stable across different aggregation methods:

*Time-normalized (monthly averages):* C—F1 (14.7%), D—F1 (12.8%), D—F2 (9.7%)
*User-normalized (per-user averages):* C—F1 (31.8%), D—F1 (27.6%), A—F1 (24.4%)

Both perspectives confirm Feature 1 dominance across Models C, D, and A, validating the robustness of usage patterns identified in the heatmap analysis.

### 6. Market Concentration

**License diversification (HHI analysis):**
- Enterprise: 0.218 (most diversified model usage)
- Standard: 0.259
- Premium: 0.257  
- Basic: 0.256

Enterprise users demonstrate the most balanced model adoption, while other license types show modest concentration around specific models.

## Actionable Recommendations

### Immediate Actions (0-3 months)

1. **Optimize Default Suggestions**
   - Configure model-aware feature recommendations: suggest Feature 3 when users select Models A or B
   - Promote Model C and D alternatives when users attempt to use Model A with Feature 1 (under-indexed combination)

2. **Cost Guidance Implementation**
   - Display real-time cost estimates showing ~2× difference between model tiers
   - Implement smart defaults favoring Models C/D/E for general use cases
   - Reserve Models A/B recommendations for advanced/specialized tasks

3. **Capacity Planning**
   - Scale infrastructure for continued May-level growth trajectory (+20% MoM)
   - Focus scaling efforts on Model C × Feature 1 combination (highest volume)

### Short-term Initiatives (3-6 months)

4. **User Experience Enhancement**
   - Develop cost-aware workflows that guide users toward optimal model-feature combinations
   - Create usage analytics dashboards for Enterprise users (most diverse usage patterns)

5. **Product Development Prioritization**
   - Invest in Models C and D optimization (dominant low-cost tier)
   - Consider Feature 4-5 adoption barriers (currently long-tail)

### Long-term Strategy (6-12 months)

6. **Market Expansion**
   - Leverage stable cost structure and strong volume-growth correlation for predictable scaling
   - Consider tiered pricing strategies based on the natural 2× cost differential between model groups

7. **Advanced Analytics**
   - Implement real-time monitoring for the linear spend-volume relationship (early warning for pricing model changes)
   - Develop predictive models for user adoption patterns based on the identified affinity relationships

### Success Metrics

- **Cost efficiency:** Track adoption rates of low-cost models (C/D/E) for general use cases
- **User satisfaction:** Monitor engagement with model-aware feature recommendations
- **Revenue optimization:** Measure improvement in spend prediction accuracy using volume-based models
- **Growth sustainability:** Track maintenance of linear spend-volume relationship during scaling

These recommendations leverage the analysis findings to optimize both user experience and business outcomes while maintaining the stable cost structure that enables predictable growth planning.