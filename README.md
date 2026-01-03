# Car Price Prediction
Machine learning solution to predict vehicle market values using AutoGluon automated ML framework.

## Features
- Exploratory data analysis of automotive specifications
- Data cleaning and preprocessing for price ranges and units
- Feature engineering with domain-driven transformations
- AutoGluon automated machine learning
- Model evaluation with RMSE, MAE, and R² metrics
- Feature importance analysis
- Residual diagnostics and prediction visualization

## Project Structure
```
.
├── data
│   └── raw
│       └── Cars Datasets 2025.csv
├── notebook
│   └── car price prediction.ipynb
├── pyproject.toml
├── README.md
└── uv.lock
```

## Setup
-  Create a virtual environment (at the project root):

    ```
    uv init
    ```
    ```
    uv sync
    ```

- Activate it:

    (Linux/Mac) 
    ```
    source .venv/bin/activate
    ``` 
    
    (Windows)
    ```
    .venv\Scripts\Activate.ps1
    ``` 

- Install dependencies:

    ```
    uv add pandas numpy matplotlib seaborn autogluon scikit-learn ipywidgets
    ```

- Enable Jupyter widgets:
    ```
    jupyter nbextension enable --py widgetsnbextension
    ```

## How to Run
Open and run the Jupyter notebook:
```bash
jupyter notebook "notebook/car price prediction.ipynb"
```