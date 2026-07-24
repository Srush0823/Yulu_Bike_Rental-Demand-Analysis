# Yulu_Bike_Rental-Demand-Analysis
This project analyzes the operational factors affecting bike rental demand for YULU, a shared electric mobility platform. Using Exploratory Data Analysis (EDA) and Statistical Hypothesis Testing, the project identifies which business variables significantly impact rental demand and which variables have little or no influence.

# 🚲 Yulu — Hypothesis Testing on Shared Electric Cycle Demand

## 📌 Business Problem
Yulu provides shared electric cycles across Indian cities, earning revenue per ride/minute. Because fleet capacity and city operations are largely fixed costs, profitability depends heavily on how well supply is matched to real demand patterns. This project uses statistical hypothesis testing on 10,886 historical rental records to determine which factors — **working day, weather, and season** — actually drive demand, so Yulu can make evidence-based decisions on fleet sizing, pricing, and marketing instead of relying on intuition.

## 🎯 Objective
- Test whether **working days vs. weekends/holidays** significantly affect rental volume.
- Test whether **weather** and **season** significantly affect rental volume, individually and together.
- Test whether **weather and season are statistically independent** of one another.
- Translate findings into actionable **business recommendations and KPIs**.

## 🗂️ Dataset
- **Source:** `bike_sharing.csv` (10,886 rows × 12 columns)
- **Key fields:** `datetime`, `season`, `holiday`, `workingday`, `weather`, `temp`, `atemp`, `humidity`, `windspeed`, `casual`, `registered`, `count`
- No missing values across any column.

## 🧪 Methods Used
| Business Question | Statistical Test(s) |
|---|---|
| Does working day affect rental count? | 2-sample t-test, Levene's test, one-way ANOVA, Kruskal-Wallis |
| Is weather associated with season? | Chi-square test of independence |
| Do weather & season affect rental count (jointly)? | Two-way ANOVA |
| Does demand differ across seasons / weather types? | One-way ANOVA |

All tests were run at **α = 0.05**. Since the target variable (`count`) is right-skewed and fails the Shapiro-Wilk normality test, parametric tests were cross-checked against non-parametric alternatives to confirm robustness.

## 🔑 Key Findings
| Test | p-value | Conclusion |
|---|---|---|
| Working day vs. non-working day (t-test/ANOVA/Kruskal-Wallis) | 0.226 / 0.968 | **Not significant** — no effect on rental volume |
| Weather × Season independence (Chi-square) | 3.1 × 10⁻⁵ | **Significant** — weather and season are dependent |
| Weather effect on count (two-way ANOVA) | 1.3 × 10⁻⁴³ | **Highly significant** |
| Season effect on count (two-way ANOVA) | 1.3 × 10⁻⁶ | **Significant** |
| Weather × Season interaction | 0.0052 | **Significant** interaction effect |

## 💡 Business Insights
- **Weather is the strongest demand driver** — clear/partly cloudy days account for ~70% of all rentals; adverse weather sharply suppresses demand.
- **Season is a strong, independent driver** — fall and summer significantly outperform spring.
- **Weather and season interact and are not independent** — they must be planned for jointly, not separately.
- **Working day vs. weekend has no significant effect on total volume** — confirmed across four different tests — though working days show more high-demand outlier hours (commute peaks).
- **Registered (subscription) riders dominate ridership**, indicating a strong recurring-usage base.

## ✅ Recommendations
1. Size and reposition the fleet by **season × weather forecast**, not by calendar day type.
2. Use weather forecasts as an **operational trigger** for proactive fleet redeployment.
3. Apply **season/weather-aware dynamic pricing** to smooth utilization and protect revenue.
4. Focus marketing spend on **low-demand windows** (spring, adverse weather) rather than already-strong periods.
5. Address working-day demand via **intraday/commute-hour rebalancing**, not fleet-size campaigns.

## 📊 KPIs Tied to Revenue & Growth
- Rentals per bike per day, by season & weather bucket → fleet utilization → margin
- Weather-adjusted forecast accuracy → reduced idle-fleet cost
- Seasonal revenue per bike → validates seasonal pricing/fleet actions
- Registered vs. casual rider ratio → recurring revenue growth
- Peak-hour service level on working days → protects commute-hour revenue
- Revenue lost on adverse-weather days → justifies weather-responsive ops investment

## 🛠️ Tools & Libraries
`Python` · `pandas` · `numpy` · `matplotlib` · `seaborn` · `scipy.stats` · `statsmodels`

## 📁 Repository Contents
```
├── YULU_Hypothesis_Testing_CS.ipynb   # Full analysis notebook
├── Yulu_Hypothesis_Testing_Business_Case_Study.docx  # Business report
└── README.md
```

