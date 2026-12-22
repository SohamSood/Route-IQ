# Route-IQ

**Predict. Adapt. Navigate.** — An AI/ML-powered NYC traffic speed prediction and dynamic route optimization system combining NYC Yellow Taxi trip records, machine learning, OpenStreetMap road networks, and custom A\* / Dijkstra pathfinding.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SohamSood/Route-IQ/blob/main/RouteIQ.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Overview

Static shortest-path routing ignores how traffic speed changes by time of day, day of week, and neighborhood. **Route-IQ** solves this in two stages:

1. **Traffic Speed Prediction (ML):** Cleans and engineers temporal + spatial features from **3.72M NYC TLC Yellow Taxi trips (January 2026)**, trains and compares multiple regression models (with 5-fold cross-validation), and predicts zone-level road speeds.
2. **Time-Aware Route Optimization (Graph Search):** Maps predicted speeds onto the **Manhattan OpenStreetMap road network** and compares static shortest-distance routing against time-aware **Dijkstra** and **A\*** (Haversine & Manhattan heuristics), including best-departure-hour analysis.

---

## Key Results

* **Dataset:** 3,724,889 raw trips → **3,490,695 clean trips** (93.7% retained); 300,000-trip modeling sample (240k train / 60k test).
* **Model Comparison (Test Set):**

| Model | MAE (mph) | RMSE (mph) | R² |
| :--- | :---: | :---: | :---: |
| **Random Forest** | **2.392** | **3.383** | **0.725** |
| KNN (`k=15`) | 2.551 | 3.573 | 0.693 |
| Decision Tree | 2.544 | 3.584 | 0.692 |
| Polynomial Regression (`deg=2`) | 2.673 | 3.723 | 0.667 |
| Linear Regression | 2.880 | 3.996 | 0.616 |

*(The notebook also includes `HistGradientBoostingRegressor` and a `StackingRegressor` hybrid ensemble for extended experimentation.)*

* **Validation:** Random Forest achieved **0.713 ± 0.007** mean R² across 5-fold cross-validation and **3.87 min** trip-time MAE (vs. 13.4 min median trip duration).
* **Routing Performance (Wed 18:00):**
  * **A\*** matches Dijkstra's optimal travel time while expanding up to **14.83% fewer nodes** (e.g., Times Square → Brooklyn Bridge).
  * **Wall Street → Central Park Zoo:** 5.69 mi in 45.2 min at 18:00 vs. **26.9 min** at the optimal departure hour (`02:00`).

---

## How to Run

### Option 1: Run in Google Colab (Recommended — No Setup)
Click the **Open in Colab** badge at the top of this page (once pushed to `main`), or open:
`https://colab.research.google.com/github/SohamSood/Route-IQ/blob/main/RouteIQ.ipynb`

### Option 2: Run Locally (VS Code / Jupyter)
```bash
git clone https://github.com/SohamSood/Route-IQ.git
cd Route-IQ
pip install -r requirements.txt
jupyter notebook RouteIQ.ipynb
```

---

## Repository Structure

```text
Route-IQ/
├── RouteIQ.ipynb       # End-to-end data pipeline, EDA, ML models, and A*/Dijkstra routing
├── requirements.txt    # Python dependencies for local execution
├── README.md           # Project overview, results, and run instructions
├── LICENSE             # MIT License
└── .gitignore
```

---

## License

This project is licensed under the [MIT License](LICENSE).
