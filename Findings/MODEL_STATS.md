# Model stats: first run

These results come from data with a known subdomain bias (see [DATA_FINDINGS.md](DATA_FINDINGS.md)), so they are probably too optimistic.

Test set: 18,957 domains (10,037 legitimate, 8,920 phishing).

## Classification metrics

These use a different threshold from the confusion matrices further down.

| Model | Accuracy | Balanced acc. | Precision | Recall | F1 | ROC AUC |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.8890 | 0.8836 | 0.9651 | 0.7927 | 0.8704 | 0.9414 |
| LightGBM | 0.8861 | 0.8806 | 0.9647 | 0.7868 | 0.8667 | 0.9415 |
| XGBoost | 0.8776 | 0.8713 | 0.9700 | 0.7636 | 0.8545 | 0.9336 |
| AdaBoost | 0.8401 | 0.8343 | 0.9061 | 0.7365 | 0.8126 | 0.8885 |
| Random Forest | 0.8873 | 0.8821 | 0.9594 | 0.7941 | 0.8689 | 0.9331 |

## At a 1% false-alarm target

| Model | Recall | Threshold | PR AUC | Brier | TN | FP | FN | TP |
|---|---|---|---|---|---|---|---|---|
| Logistic Regression | 0.7613 | 0.6166 | 0.9523 | 0.0842 | 9,938 | 99 | 2,129 | 6,791 |
| LightGBM | 0.7591 | 0.6276 | 0.9519 | 0.0844 | 9,937 | 100 | 2,149 | 6,771 |
| XGBoost | 0.7417 | 0.6064 | 0.9458 | 0.0905 | 9,938 | 99 | 2,304 | 6,616 |
| AdaBoost | 0.6515 | 0.5288 | 0.8981 | 0.1842 | 10,008 | 29 | 3,109 | 5,811 |
| Random Forest | 0.7473 | 0.6650 | 0.9465 | 0.0893 | 9,940 | 97 | 2,254 | 6,666 |

AdaBoost's actual false-alarm rate is about 0.3%, not 1%.

## Latency

| Model | p50 (ms) | p95 (ms) | p99 (ms) | Batch of 18,957 (ms) | Domains/s in batch |
|---|---|---|---|---|---|
| Logistic Regression | 0.094 | 0.168 | 0.198 | 4.6 | 4,116,434 |
| LightGBM | 1.150 | 1.474 | 1.855 | 179.5 | 105,638 |
| XGBoost | 0.429 | 1.196 | 3.105 | 381.5 | 49,693 |
| AdaBoost | 20.161 | 31.466 | 38.856 | 530.2 | 35,755 |
| Random Forest | 54.220 | 81.244 | 96.884 | 1,074.0 | 17,651 |

## Hand-picked examples

Score, with `P` for flagged as phishing and `S` for marked safe.

| Domain | Type | LogReg | LightGBM | XGBoost | AdaBoost | RandomForest |
|---|---|---|---|---|---|---|
| `paypa1-secure.com` | Typosquat | P 0.90 | P 0.83 | S 0.50 | S 0.48 | P 0.79 |
| `g00gle-login.xyz` | Typosquat | P 0.87 | P 0.89 | P 0.75 | S 0.48 | P 0.84 |
| `hdfc-kyc-update.top` | Typosquat | P 0.91 | P 0.91 | P 0.78 | S 0.48 | P 0.71 |
| `login-paypal.github.io` | Shared host | P 1.00 | P 1.00 | P 1.00 | P 0.68 | P 0.99 |
| `verify-bank.pages.dev` | Shared host | P 1.00 | P 1.00 | P 1.00 | P 0.68 | P 0.99 |
| `my-very-long-university-portal.edu.in` | Legitimate (long) | P 0.93 | P 0.88 | P 0.85 | S 0.52 | P 0.73 |
| `support.microsoft.com` | Legitimate | P 1.00 | P 1.00 | P 1.00 | P 0.71 | P 0.94 |
| `xn--pple-43d.com` | Punycode lookalike | S 0.03 | S 0.17 | S 0.26 | S 0.48 | S 0.42 |
