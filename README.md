# Employee Salary Clustering with K-Means

A Streamlit web app for clustering employee data using K-Means on `Age` and `Income` features.

## Project Structure

- `kmeans_app.py` - Main Streamlit application.
- `requirements.txt` - Python dependencies for the app.
- `kmeans.pkl` - Pretrained KMeans model file (required for the app to run).

## Features

- Upload a CSV file containing `Age` and `Income` columns.
- View raw data preview and cluster summary statistics.
- Visualize clusters and cluster centers.
- Display model inertia.
- Predict cluster membership for new `Age` / `Income` input.

## Requirements

- Python 3.10+ recommended
- Streamlit
- pandas
- scikit-learn
- matplotlib
- seaborn

You can install the dependencies with:

```bash
pip install -r requirements.txt
```

## Running the App

From the project directory, run:

```bash
streamlit run kmeans_app.py
```

Then open the local Streamlit URL shown in the terminal.

## Input Data Format

The uploaded CSV file should include at least these columns:

- `Age`
- `Income`

Example:

```csv
Age,Income
25,50000
30,65000
45,120000
```

## Model Deployment

This app uses a pretrained KMeans model stored in `kmeans.pkl`. To deploy the model correctly:

1. Train the model on sample data using the same `Age` and `Income` features.
2. Apply `MinMaxScaler` to the data, then fit the `KMeans` model on the scaled values.
3. Save the trained model to `kmeans.pkl` using `pickle`.
4. Place `kmeans.pkl` in the same directory as `kmeans_app.py`.

Example training and serialization script:

```python
import pickle
import pandas as pd
from sklearn.cluster import KMeans
from sklearn.preprocessing import MinMaxScaler

# Load training data
train_df = pd.read_csv("employee_salary.csv")
X = train_df[["Age", "Income"]]

# Scale data
scaler = MinMaxScaler()
X_scaled = scaler.fit_transform(X)

# Train model
model = KMeans(n_clusters=3, random_state=42)
model.fit(X_scaled)

# Save model
with open("kmeans.pkl", "wb") as f:
    pickle.dump(model, f)
```

> Note: In the current Streamlit app, the scaler is created at runtime and fit on uploaded data. For production deployment, ensure the same scaler used for training is also saved and reused when predicting new points.

## Notes

- The app expects the same scaling logic used during model training.
- Ensure `kmeans.pkl` exists in the same folder as `kmeans_app.py`.
- If the model file is missing, the app will not load.
- The deployment is designed for local or simple cloud deployment using Streamlit.

## License

This project is provided as-is for demonstration and educational use.
