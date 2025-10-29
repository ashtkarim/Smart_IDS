# Smart_IDS — Network Intrusion Detection Notebook

This repository contains a Jupyter Notebook (`code.ipynb`) that demonstrates downloading, cleaning, preprocessing, and training a simple LSTM classifier on a network intrusion dataset (sourced from Kaggle). The notebook includes data wrangling, label normalization, feature scaling, and an example LSTM training pipeline.

## Project structure

- `code.ipynb` — Main notebook. Performs dataset download, cleaning, EDA, preprocessing, and trains an LSTM model.
- `dataset/` — Folder created by the notebook (contains the downloaded/unzipped dataset files).
- `Dataset_clean_dropna.csv` — (Optional) cleaned CSV the notebook writes after preprocessing.

## What the notebook does (high level)

1. Downloads the dataset using the Kaggle API and unzips it into `dataset/`.
2. Loads CSV files, concatenates them, removes duplicates, and normalizes label names.
3. Cleans and removes NaN/inf values, drops high-zero columns (>90% zeros), and performs basic EDA (correlation heatmap).
4. Scales features (MinMaxScaler), reshapes data for LSTM, one-hot encodes labels.
5. Trains a small LSTM model and reports test loss & accuracy.

## Requirements

- Python 3.8+ recommended
- The notebook uses these packages (install via pip):

  pandas, numpy, scikit-learn, tensorflow (or tensorflow-cpu), seaborn, matplotlib, kaggle, jupyter

You can install them with:

```bash
python -m pip install --upgrade pip
python -m pip install pandas numpy scikit-learn tensorflow seaborn matplotlib kaggle jupyter
```

Or create a `requirements.txt` with the above packages and run:

```bash
python -m pip install -r requirements.txt
```

## Kaggle API setup (for automatic download)

The notebook uses the Kaggle API command-line to download the dataset. To enable this:

1. Create or login to your Kaggle account and go to "Account" → "API" → "Create New API Token".
2. Save the downloaded `kaggle.json` file to `~/.kaggle/kaggle.json` and set permissions:

```bash
mkdir -p ~/.kaggle
cp /path/to/kaggle.json ~/.kaggle/
chmod 600 ~/.kaggle/kaggle.json
```

3. Verify the `kaggle` CLI works:

```bash
kaggle datasets list
```

If you prefer not to use the Kaggle API, manually download the dataset from the Kaggle page and place the contents into a `dataset/` folder in the project root.

## Running the notebook

Open `code.ipynb` in Jupyter Notebook, JupyterLab, or VS Code and run the cells in order. The first cell tries to remove/create the `dataset/` folder and download the dataset via Kaggle.

Quick run (execute the notebook from terminal):

```bash
# optionally activate your virtualenv or conda environment first
jupyter nbconvert --to notebook --execute code.ipynb --inplace
```

Notes:
- The download cell in the notebook uses commands like `!curl -L -o data.zip https://www.kaggle.com/api/v1/datasets/download/...` and `!unzip data.zip -d dataset`. Make sure Kaggle API access is configured correctly for this to succeed.
- If running locally without Kaggle API, skip the download cell and place the dataset files under `dataset/`.

## Expected outputs

- A cleaned CSV may be written by the notebook as `Dataset_clean_dropna.csv`.
- The notebook prints dataset shapes, displays a correlation heatmap, and prints final test loss and accuracy for the LSTM model.

## Tips and troubleshooting

- Memory / performance: The dataset can be large. If you run out of memory, try:
  - Reducing the number of rows (sample),
  - Training on a subset of features,
  - Lowering `epochs` in the training cell,
  - Using `tensorflow-cpu` if GPU drivers are misconfigured.

- Column names: The notebook removes spaces from column names (e.g., `' Label'` → `Label`) — if you modify columns, double-check the name cleanup steps.

- NaNs and infinite values: The notebook replaces `inf` with `NaN` and drops rows with missing values. If you want to impute instead, modify the notebook where `dropna()` is called.

## Reproducibility / next steps

- Consider modularizing the preprocessing and model training into `.py` scripts for easier reuse.
- Add a `requirements.txt` and (optional) a small script to download and prepare the dataset.
- Replace the example LSTM with other models (RandomForest, XGBoost) to compare performance on tabular intrusion-detection data.

## License & contact

This repository is provided as-is for experimentation and learning. If you want help improving the pipeline, tests, or adding alternative models, open an issue or contact the maintainer.
