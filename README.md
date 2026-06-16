# NYC Airbnb Price Analysis

Analyzed 48,895 Airbnb listings across New York City to identify which listing
characteristics most strongly predict nightly price using Excel PivotTables,
correlation analysis, and multiple linear regression.

---

## Business Problem

Airbnb hosts need to understand which listing characteristics have the greatest
impact on pricing in order to maximize revenue while remaining competitive.

**Key question:** Which factors most strongly predict nightly Airbnb price in NYC?

---

## Dataset

| Detail | Info |
|---|---|
| Source | NYC Airbnb Open Data (publicly available) |
| Listings | 48,895 |
| Boroughs | Manhattan, Brooklyn, Queens, Bronx, Staten Island |

**Variables analyzed:** Price, Room Type, Neighbourhood Group, Minimum Nights,
Number of Reviews, Availability (365)

---

## Tools & Methods

- **Microsoft Excel** — data cleaning, outlier treatment, analysis
- **PivotTables** — trend identification by room type and borough
- **Correlation Matrix** — relationships between price and all variables
- **Multiple Linear Regression** — statistical significance testing
- **Dummy Variable Encoding** — categorical variables converted for regression

> Outlier treatment: listings priced above $1,000/night (<0.5% of records)
> were excluded to reduce skew and improve model fit.

---

## Key Findings

### 1. Property Type Is the Strongest Pricing Signal

| Room Type | Avg. Nightly Price | vs. Grand Average |
|---|---|---|
| Entire home/apt | $211.79 | +39% |
| Private room | $89.78 | -41% |
| Shared room | $70.13 | -54% |
| **Grand Total** | **$152.72** | — |

Entire homes averaged **$122 more per night** than private rooms —
the single largest predictor in the regression model.

---

### 2. Location Commands a Clear Premium

| Borough | Avg. Price | Entire Home | Private Room |
|---|---|---|---|
| Manhattan | $196.88 | $249.33 | $116.78 |
| Brooklyn | $124.38 | $178.50 | $76.50 |
| Queens | $99.52 | $147.00 | $71.76 |
| Staten Island | $114.81 | $173.61 | $63.30 |
| Bronx | $87.50 | $127.50 | $66.78 |

Manhattan listings averaged **29% above the city-wide average**,
driven by tourism demand and proximity to attractions.

---

### 3. Correlation Summary

| Variable | Correlation With Price | Interpretation |
|---|---|---|
| Room type (Entire Home) | +0.256 | Moderate positive — strongest predictor |
| Borough (Manhattan) | +0.164 | Moderate positive — strong predictor |
| Availability (365) | +0.082 | Weak positive — statistically significant |
| Minimum nights | +0.043 | Very weak — NOT significant in regression |
| Number of reviews | -0.048 | Weak negative — significant but small effect |

The negative relationship between reviews and price is likely a **selection
effect**: lower-priced listings attract more bookings and accumulate reviews
faster, not that reviews drive prices down.

---

### 4. Minimum Nights Has No Significant Impact on Price

The regression model found minimum nights was **not a statistically significant
predictor** of nightly price (p > 0.05). Hosts using longer minimum stays as a
revenue strategy are unlikely to see a pricing benefit.

---

## Business Recommendations

| Priority | Recommendation | Rationale |
|---|---|---|
| 1 | List entire homes where possible | Largest pricing predictor — +$122/night over private rooms |
| 2 | Target Manhattan or Brooklyn | Borough is 2nd strongest predictor; Manhattan carries ~29% premium |
| 3 | Price competitively early to build reviews | Lower prices attract more bookings and reviews, improving visibility |
| 4 | Keep availability high | Higher availability correlated with higher prices |
| 5 | Don't use minimum nights to inflate price | Not statistically significant in regression model |

---

## Limitations

- No data on amenities, guest ratings, property size, or host experience
- Borough is a rough proxy for location — proximity to transit/attractions
not precisely captured
- No seasonality data — prices likely vary significantly by month
- Model R² suggests additional unexplained variance beyond variables available

---

## Skills Demonstrated

`Microsoft Excel` `PivotTables` `Correlation Analysis` `Multiple Linear Regression`
`Data Cleaning` `Outlier Treatment` `Data Visualization` `Business Communication`
