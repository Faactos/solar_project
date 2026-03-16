# Phoenix Fertility Engine 🌿

A Streamlit-based machine learning web application that predicts fertilizer safety and toxicity based on soil and chemical parameters, helping farmers make better crop management decisions.

## Features

- **Toxicity Prediction** — Uses a Random Forest Classifier to determine if a fertilizer is safe or harmful for plants
- **Sensor Metrics Overview** — Interactive donut charts visualizing soil chemical levels
- **Adjustable Parameters** — Sliders to manually tune soil values and re-run predictions
- **Fertilizer Recommendations** — Actionable advice based on pH, Nitrogen, Phosphorus, Potassium, Organic Matter, Soil Moisture, Pest Mortality Rate, and Plant Health Index
- **Multi-language Support** — English and Tamil (தமிழ்) interfaces
- **Dark / Light Theme** — Switchable UI theme

## Tech Stack

| Tool | Purpose |
|---|---|
| [Streamlit](https://streamlit.io/) | Web UI framework |
| [scikit-learn](https://scikit-learn.org/) | Random Forest Classifier model |
| [Plotly](https://plotly.com/) | Interactive charts |
| [Pandas](https://pandas.pydata.org/) | Data loading and processing |

## Installation

```bash
# Clone the repository
git clone https://github.com/Faactos/solar_project.git
cd solar_project

# Install dependencies
pip install streamlit pandas plotly scikit-learn
```

## Usage

```bash
streamlit run app.py
```

Open your browser at `http://localhost:8501`.

## Dataset

`fertilizer_ph_data.csv` — Contains soil and chemical measurements with a `Toxicity` label (`Safe` / `Unsafe`) used to train the model.

| Column | Description |
|---|---|
| pH | Soil acidity/alkalinity level |
| Nitrogen | Nitrogen content |
| Phosphorus | Phosphorus content |
| Potassium | Potassium content |
| OrganicMatter | Organic matter percentage |
| SoilMoisture | Soil moisture percentage |
| PestMortalityRate | Effectiveness against pests |
| PlantHealthIndex | Overall plant health score |
| Toxicity | Target label — Safe or Unsafe |

## Model Performance

The Random Forest Classifier is trained on the full dataset with accuracy and precision scores displayed directly in the app after each prediction.

## License

MIT
