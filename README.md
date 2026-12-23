# scikit-learn Practice

A collection of Jupyter notebooks, datasets and saved models from my hands-on machine learning practice. It covers classic scikit-learn algorithms, model evaluation, data preparation, and a few deep learning projects with Keras and PyTorch.

## Algorithms and topics covered

| Topic | Notebook(s) |
|---|---|
| Simple and multiple linear regression | `Simple linear regression*.ipynb`, `FirstLinearRegression.ipynb`, `MultipleLinearRegression.ipynb` |
| Regularization (L1 / L2, Lasso, Ridge) | `FirstL1andL2.ipynb` |
| Decision trees | `FirstDecisionTree.ipynb` |
| Random forest | `FirstRandomForest.ipynb` |
| Support vector machines | `FirstSVM.ipynb` |
| Naive Bayes (Gaussian and Multinomial) | `FirstSpamDectorNBayes.ipynb`, `TitanicNaviBayes1.ipynb` |
| Classification (Titanic, loan approval) | `Titanic.ipynb`, `Loan-Experiment-Data-Scientist.ipynb` |
| Cross-validation and hyperparameter search (K-Fold, GridSearchCV) | `FirstKFCV.ipynb` |
| One-hot encoding and preprocessing | `one_hot_encoding.ipynb`, `section08_*` |
| House price prediction | `FirstHousingprice*.ipynb`, `homepricesDV.ipynb` |
| Car price prediction | `CarPricePRediction.ipynb` |
| Saving and loading models (pickle / joblib) | `SaveModels.ipynb` |
| Neural networks (Keras ANN and CNN on CIFAR-10) | `Project 1 - ...ANNs.ipynb`, `Project 2 - ...CNNs.ipynb`, `Imageproject.ipynb` |
| PyTorch basics | `Pytorch.ipynb` |
| Data gathering, cleaning, EDA and visualization | `section04_*` to `section09_*` |

## Folder structure

```
.
├── *.ipynb                          # Practice notebooks
├── *.csv / *.xlsx / *.txt / *.db    # Datasets used by the notebooks
├── *.pkl / *.pickle / model_*       # Saved scikit-learn models
├── saved_models/                    # Trained Keras CIFAR-10 models
├── requirements.txt
└── .gitignore
```

## Technologies

Python, NumPy, Pandas, Matplotlib, Seaborn, scikit-learn, SciPy, statsmodels, TensorFlow / Keras, PyTorch, Jupyter Notebook.

## Installation

```bash
git clone https://github.com/KodandaraoChellapilli/scikit-learn-practice.git
cd scikit-learn-practice
python -m venv venv
# Windows: venv\Scripts\activate    macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

## Running the notebooks

```bash
jupyter notebook
```

Open any `.ipynb` file from the browser. Run it from this folder, because the notebooks read datasets with relative paths.

## Notes

- The versions in `requirements.txt` are the ones used to write the notebooks. TensorFlow and PyTorch are large, so install them only if you want the deep learning notebooks.
- A few notebooks use things that are not included: `mysql-connector-python` (database example in `section04_gathering_data_code.ipynb`) and local `PackageA` / `prediction_model` packages.
- Only load the saved `.pkl` / `.pickle` models if you trust this repository.
