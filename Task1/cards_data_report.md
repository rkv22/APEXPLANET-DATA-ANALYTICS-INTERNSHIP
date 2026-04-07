# Cards Data — Profiling, Cleaning & Feature Engineering Report

**File:** `cards_data.csv`  
**Output:** `cleaned_cards_data.csv`  
**Script:** `cards_data_cleaning.py`  
**Date:** April 2026  

---

## 1. Initial Data Profile

| Property | Value |
|---|---|
| Total Rows | 6,146 |
| Total Columns | 13 |
| Duplicate Rows | 0 |
| Duplicate `card_number` | 0 |
| Missing Values | **None** |

### 1.1 Column Overview

| Column | Raw Type | Description |
|---|---|---|
| `id` | int | Unique card identifier |
| `client_id` | int | Customer identifier |
| `card_brand` | str | Visa / Mastercard / Amex / Discover |
| `card_type` | str | Debit / Credit / Debit (Prepaid) |
| `card_number` | int | 15 or 16-digit card number |
| `expires` | str | MM/YYYY format |
| `cvv` | int | 3-digit security code (stored without leading zeros) |
| `has_chip` | str | YES / NO |
| `num_cards_issued` | int | Number of cards per client |
| `credit_limit` | str | Dollar amount with `$` prefix |
| `acct_open_date` | str | MM/YYYY format |
| `year_pin_last_changed` | int | Year only |
| `card_on_dark_web` | str | Yes / No |

---

## 2. Issues Identified

### 2.1 Formatting Issues

| Column | Issue | Count Affected |
|---|---|---|
| `credit_limit` | `$` prefix — stored as string, not numeric | All 6,146 |
| `expires` | String `MM/YYYY` — not datetime | All 6,146 |
| `acct_open_date` | String `MM/YYYY` — not datetime | All 6,146 |
| `has_chip` | `YES`/`NO` string — should be boolean | All 6,146 |
| `card_on_dark_web` | `Yes`/`No` string — should be boolean | All 6,146 |
| `cvv` | Stored as integer — leading zeros lost (e.g., `007` stored as `7`) | 617 rows |
| `card_number` | Stored as integer — may cause scientific notation in export | All 6,146 |

### 2.2 Categorical Inconsistencies

| Column | Values Found | Notes |
|---|---|---|
| `card_brand` | Visa, Mastercard, Amex, Discover | Consistent, no issues |
| `card_type` | Debit, Credit, Debit (Prepaid) | Consistent |
| `card_on_dark_web` | Only `"No"` | Zero positive cases — column has no analytical variation |

### 2.3 Outliers

| Column | Observation | Count |
|---|---|---|
| `credit_limit` | Values below $100 (prepaid/micro cards) | 575 |
| `credit_limit` | Values above $100,000 (premium/corporate) | 6 |
| `credit_limit` | IQR-based statistical outliers | 235 |
| `credit_limit` | Minimum value of $0 | Present |

### 2.4 Structural / Design Notes

| Observation | Detail |
|---|---|
| `card_number` length = 15 | Corresponds to Amex cards (402 rows) |
| `card_number` length = 16 | Standard Visa/Mastercard/Discover (5,744 rows) |
| All cards are expired | `expires` ranges from Jul 1997 to Dec 2024 — all before Apr 2026 |
| `year_pin_last_changed` is year-only | Cannot calculate exact PIN age precisely |

---

## 3. Cleaning Steps Applied

### Step 1 — Remove Duplicates

```python
df = df.drop_duplicates()
# Result: 0 duplicates removed (data was already clean)
```

### Step 2 — Fix Data Types

```python
# credit_limit: strip "$" → float
df["credit_limit"] = df["credit_limit"].str.replace("$", "").astype(float)

# Date columns → datetime
df["expires"]        = pd.to_datetime(df["expires"],        format="%m/%Y", errors="coerce")
df["acct_open_date"] = pd.to_datetime(df["acct_open_date"], format="%m/%Y", errors="coerce")

# Boolean conversions
df["has_chip"]         = df["has_chip"].str.upper().map({"YES": True, "NO": False})
df["card_on_dark_web"] = df["card_on_dark_web"].str.capitalize().map({"Yes": True, "No": False})

# CVV: zero-pad to restore leading zeros (stored as string)
df["cvv_formatted"] = df["cvv"].astype(str).str.zfill(3)

# card_number: string (prevents scientific notation / precision loss)
df["card_number"] = df["card_number"].astype(str)
```

### Step 3 — Standardise Categorical Fields

```python
# Ensure consistent casing
df["card_brand"] = df["card_brand"].str.strip().str.title()
df["card_type"]  = df["card_type"].str.strip()

# Collapse card_type into a 3-category field
type_map = {"Credit": "Credit", "Debit": "Debit", "Debit (Prepaid)": "Prepaid"}
df["card_type_category"] = df["card_type"].map(type_map).fillna("Other")
```

### Step 4 — Outlier Flagging

Outliers were **flagged, not removed**, to preserve data integrity for downstream analysis.

```python
Q1, Q3 = df["credit_limit"].quantile([0.25, 0.75])
IQR     = Q3 - Q1
df["credit_limit_outlier"] = (df["credit_limit"] < Q1 - 1.5*IQR) | (df["credit_limit"] > Q3 + 1.5*IQR)
# 235 rows flagged
```

---

## 4. Feature Engineering

12 new columns were created from existing data:

| New Column | Source Column(s) | Description |
|---|---|---|
| `expiry_year` | `expires` | Year card expires |
| `expiry_month` | `expires` | Month card expires |
| `is_expired` | `expires` | Boolean — True if card expired before today |
| `acct_open_year` | `acct_open_date` | Year the account was opened |
| `acct_tenure_months` | `acct_open_date` | Months since account was opened |
| `years_since_pin_change` | `year_pin_last_changed` | How long ago PIN was last changed |
| `credit_limit_tier` | `credit_limit` | Prepaid/Micro / Low / Medium / High / Premium |
| `card_number_length` | `card_number` | 15 (Amex) or 16 (standard) |
| `is_multi_card_holder` | `num_cards_issued` | True if client holds more than 1 card |
| `card_type_category` | `card_type` | Simplified: Credit / Debit / Prepaid |
| `cvv_formatted` | `cvv` | Zero-padded 3-digit string (e.g., `007`) |
| `credit_limit_outlier` | `credit_limit` | IQR-based outlier flag |

### Credit Limit Tier Thresholds

| Tier | Range |
|---|---|
| Prepaid/Micro | < $100 |
| Low | $100 – $4,999 |
| Medium | $5,000 – $14,999 |
| High | $15,000 – $49,999 |
| Premium | ≥ $50,000 |

---

## 5. Final Dataset Summary

| Property | Before | After |
|---|---|---|
| Rows | 6,146 | 6,146 |
| Columns | 13 | **25** |
| Numeric columns | 5 | 8 |
| Boolean columns | 0 | 4 |
| Datetime columns | 0 | 2 |
| String columns | 8 | 11 |
| New engineered features | — | 12 |

### Distribution Snapshots

**Card Brand**

| Brand | Count | % |
|---|---|---|
| Mastercard | 3,209 | 52.2% |
| Visa | 2,326 | 37.8% |
| Amex | 402 | 6.5% |
| Discover | 209 | 3.4% |

**Card Type**

| Type | Count | % |
|---|---|---|
| Debit | 3,511 | 57.1% |
| Credit | 2,057 | 33.5% |
| Prepaid | 578 | 9.4% |

**Credit Limit Tier**

| Tier | Count |
|---|---|
| Medium ($5k–$15k) | ~2,800 |
| High ($15k–$50k) | ~1,800 |
| Low ($100–$5k) | ~700 |
| Prepaid/Micro (<$100) | 575 |
| Premium (>$50k) | ~250 |

---

## 6. Key Findings for Analysts

1. **No missing values or duplicate records** — the raw data is structurally clean.
2. **All cards in the dataset are expired** — suitable for historical/behavioural analysis only, not active portfolio management without an updated extract.
3. **575 prepaid/micro cards** (credit limit < $100) behave differently from standard cards — segment them separately in any credit analysis.
4. **617 CVV values had leading zeros** that were silently dropped by integer storage — corrected via `cvv_formatted`.
5. **`card_on_dark_web` has no positive cases** — drop this column if running models, as it carries zero information.
6. **235 IQR outliers** in `credit_limit` are flagged but retained — review before any statistical modelling.
7. **Amex cards (402)** have 15-digit card numbers vs. the standard 16 — the `card_number_length` column makes filtering straightforward.

---

## 7. How to Run

```bash
# Place cards_data.csv in the same directory as the script
python cards_data_cleaning.py

# Output: cleaned_cards_data.csv  (6146 rows × 25 columns)
```

**Dependencies:** `pandas`, `numpy`

```bash
pip install pandas numpy
```
