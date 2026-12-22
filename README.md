# SQL Injection Detection Using Machine Learning

A machine-learning project by **Afsar Fazil** that detects SQL injection patterns in query text, helping identify potentially malicious database inputs.

> This repository contains project documentation (README) only; source code and datasets are not included here.

## Overview

SQL injection is a common attack on database-driven applications. This project explores how machine learning can classify query inputs as malicious or benign, combining text feature extraction with a tree-based classifier.

## Tech Stack

- **Python**
- **pandas** for data handling
- **TF-IDF** for text feature extraction
- **Random Forest** classifier

## Dataset & Results

- **30,649 records**
- Approximately **77.9% testing accuracy**

## Methodology

1. Collected and prepared a dataset of SQL query records.
2. Cleaned and explored the data with Python and pandas.
3. Converted query text into numeric features using TF-IDF.
4. Trained a Random Forest classifier to distinguish SQL injection patterns from normal queries.
5. Evaluated the model on test data, achieving approximately 77.9% testing accuracy.

## Features

- Text-based detection of SQL injection patterns
- TF-IDF feature extraction from query text
- Random Forest classification
- Data preparation and analysis with pandas

## Author

**Afsar Fazil** — Aspiring Data Analyst & Software Developer

- LinkedIn: [afsar-fazil008](https://www.linkedin.com/in/afsar-fazil008)
- GitHub: [AFSARFAZIL](https://github.com/AFSARFAZIL)
