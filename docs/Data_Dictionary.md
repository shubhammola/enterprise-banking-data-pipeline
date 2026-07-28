# Data Dictionary

## transactions.csv

| Column | Type | Description |
|---------|------|-------------|
| transaction_id | String | Unique transaction identifier |
| customer_id | String | Customer identifier |
| branch_id | String | Branch identifier |
| transaction_date | Date | Transaction date |
| transaction_type | String | CREDIT / DEBIT |
| channel | String | ATM, Mobile, Internet, Branch, Debit Card, Credit Card |
| amount | Decimal | Transaction amount |
| currency | String | Transaction currency |
| status | String | SUCCESS / FAILED |

---

## customers.csv

| Column | Type | Description |
|---------|------|-------------|
| customer_id | String | Customer identifier |
| customer_name | String | Customer name |
| city | String | Customer city |
| account_type | String | Savings / Current |

---

## branches.csv

| Column | Type | Description |
|---------|------|-------------|
| branch_id | String | Branch identifier |
| branch_name | String | Branch name |
| city | String | Branch city |