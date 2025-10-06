# Alzheimer's Disease Detection using Multimodal Machine Learning

This project aims to detect early Alzheimer's Disease (AD) by combining clinical and 
neuroimaging (MRI) data using machine learning techniques. The workflow involves data cleaning, 
preprocessing, and model development.

## Project Structure

- **`raw_data/`**: Contains the three original datasets from the ADNI database.
- **`preprocessed_data/`**: Stores intermediate datasets after initial cleaning.
- **`processed_data/`**: Contains the final cleaned datasets ready for model training.
- **`requirements.txt`**: Lists all Python dependencies for the project.
- **Notebooks**:
  - `raw_data_cleaning.ipynb`: Cleans and merges raw datasets into `clinical_data` and `mri_data`.
  - `data_preprocessing.ipynb`: Preprocesses the data (handles missing values, feature engineering, etc.).
  - `alzheimer_ml_models.ipynb`: Trains and evaluates machine learning models for AD detection.

## How to Reproduce the Results

1. **Set up the environment**:
   ```bash
   pip install -r requirements.txt
   ```
2. **Run `raw_data_cleaning.ipynb`**:
   - Cleans the raw datasets and saves `clinical_data` and `mri_data` in `preprocessed_data/`.

3. **Run `data_preprocessing.ipynb`**:
   - Preprocesses the data and saves the final datasets in `processed_data/`.

4. **Run `alzheimer_ml_models.ipynb`**:
   - Trains unimodal (Random Forest, XGBoost, SVM) and multimodal (DNN) models.
   - Evaluates performance and compares results.