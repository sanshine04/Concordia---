# Concordia — Entity Resolution Engine

A PySpark-based pipeline that reconciles messy customer records across 3 disparate data sources (CRM, Billing, Support) into unified "golden records" using fuzzy matching and rule-based conflict resolution.

## Problem
Companies with data spread across multiple systems constantly face mismatches — same customer, different IDs, conflicting records, name variants, and formatting inconsistencies. Concordia solves this automatically.

## Approach
1. **Simulate** 3 messy datasets with intentional corruption (nickname swaps, typos, null values, phone formatting differences)
2. **Block** candidate pairs using Soundex phonetic matching + email prefix to reduce comparisons from 10,000 → 93
3. **Score** each candidate pair using Jaro-Winkler string similarity
4. **Resolve** conflicts using weighted scoring (name 60%, email 40%) with a 0.7 threshold
5. **Produce** a golden record per customer using coalesce-based source priority

## Results
- 93% reconciliation rate (93/100 customers successfully unified)
- Reduced candidate comparisons by 99% using blocking

## Tech Stack
Python, PySpark, Jellyfish, Faker, Pandas

## How to Run
```bash
git clone https://github.com/yourusername/concordia.git
cd concordia
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
# Open 01_generate_datasets.ipynb in VS Code and run all cells
```

## Output
- `outputs/golden_records.csv` — unified customer records
- `outputs/match_scores.csv` — all candidate pair scores with similarity scores