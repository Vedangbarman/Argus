# Data findings: my first models scored well for a suspect reason

## Dataset

| | Phishing (1) | Legitimate (0) |
|---|---|---|
| Source | Phishing.Database, ACTIVE domains | Tranco top 1M |
| After cleaning | 393,372 | 999,679 |
| Sampled | 50,000 | 50,000 |

321 Tranco domains also appeared in the phishing list. I kept them as phishing. "Legitimate" means presumed normal, not verified.

## First results

Test set: 18,957 domains.

| Model | PR AUC | Recall at 1% false alarms | p50 latency |
|---|---|---|---|
| Logistic Regression | 0.9523 | 0.761 | 0.09 ms |
| LightGBM | 0.9519 | 0.759 | 1.15 ms |
| Random Forest | 0.9465 | 0.747 | 54.22 ms |
| XGBoost | 0.9458 | 0.742 | 0.43 ms |
| AdaBoost | 0.8981 | 0.652 | 20.16 ms |

## The mistake

I took legitimate names from a list made mostly of bare domains (`example.com`), while many phishing names have subdomains. The models flagged real-looking names that have subdomains:

- `support.microsoft.com` was flagged by all five models.
- `my-very-long-university-portal.edu.in` (a made-up legitimate name) was flagged by four of five.

The likely cause is that the models learned "has a subdomain" as a sign of phishing. This means the scores above are probably too optimistic. These were hand picked examples, so they show the problem but not its size.

## Other gaps

- All five models missed `xn--pple-43d.com`, a lookalike of `apple.com`.
- A 1% false-alarm rate is too high for a browser warning. I still need to report recall at 0.1%.

