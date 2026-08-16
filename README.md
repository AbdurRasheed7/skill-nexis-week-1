# Skill Nexis — Week 1 Assignment

## ML Fundamentals + Data Preprocessing

This repository contains the Week 1 assignment notebook based on the supplied Skill Nexis materials.

### Titanic Dataset

The mini-project uses the exact Kaggle dataset provided for the assignment:

**Yasser H. — Titanic Dataset**
https://www.kaggle.com/datasets/yasserh/titanic-dataset

The CSV filename is `Titanic-Dataset.csv`.

The notebook supports two ways to load it:

1. Place `Titanic-Dataset.csv` in the project root.
2. Install `kagglehub`; the notebook will download `yasserh/titanic-dataset` automatically.

### Contents

- `skill_nexis_week1_assignment.ipynb` — complete assignment
- `data/house_prices.csv` — practice dataset for exploration and Linear Regression
- `data/titanic_cleaned.csv` — generated after running the Titanic section
- `requirements.txt` — dependencies

### Run

```bash
pip install -r requirements.txt
jupyter notebook skill_nexis_week1_assignment.ipynb
```

Run all cells. The Titanic section will create:

```text
data/titanic_cleaned.csv
```

This repository is intended to be submitted as the Week 1 Skill Nexis project/code URL.
