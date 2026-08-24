# Bank Note Authentication API

A machine learning-powered backend application built to authenticate bank notes based on extracted wavelet-transformed image features. This repository contains the local python workspace environment, notebook execution support via Jupyter kernel integration, and dependency management configured through `uv`.

## 🚀 Features

* **Authentication Model Pipeline**: Processes feature variances, skewness, curtosis, and image entropy to detect counterfeit bank notes.
* **Jupyter Interactive Environment**: Fully configured with `ipykernel`, `ipython`, and interactive debugging tools (`debugpy`) for local exploratory data analysis.
* **Modern Dependency Locking**: Uses a precise `uv.lock` specification tied to Python `>=3.12` across 22 verified core and sub-dependency packages[cite: 8].
* **Editable Local Module**: Configured as an editable package (`bank-note-authentication` v0.1.0) for rapid local development[cite: 8].

![image_alt][Screenshot 2026-08-25 001348.png]

### Notebook Analysis & Feature Distributions
![Feature Analysis](docs/screenshots/analysis-preview.png)

### Model Evaluation & Prediction API
![Model Evaluation](docs/screenshots/model-preview.png)

## 🛠️ Tech Stack

* **Language**: Python `>=3.12`[cite: 8]
* **Package Manager**: `uv` / `pyproject.toml`
* **Interactive Environment**: Jupyter (`ipykernel` v7.3.0, `ipython` v9.16.1, `jupyter-client` v8.9.1)[cite: 8]
* **Low-Level Libraries**: `cffi` v2.1.1, `psutil`, `platformdirs`[cite: 8]

## 🏃‍♂️ Running Locally

1. **Clone the repository**
   ```bash
   git clone [https://github.com/your-username/bank-note-authentication.git](https://github.com/your-username/bank-note-authentication.git)
   cd bank-note-authentication
