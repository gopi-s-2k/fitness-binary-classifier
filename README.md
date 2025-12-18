# Fitness Binary — Quick, Smart Fitness Classification

Bring fitness data to life: lightweight binary classification models and example notebooks for quickly exploring exercise-related predictions.

**TL;DR:** Train and evaluate small, easy-to-run binary classifiers on a fitness dataset. Ideal for learning model pipelines, feature engineering, and quick prototyping with `scikit-learn` and TensorFlow examples.

**What's inside**
- **Project:** `fitness_binary` — classification examples and notebooks.
- **Data:** `data_store/fitness_dataset.csv` — cleaned sample dataset used by notebooks.
- **Notebooks:** `lib_classification.ipynb`, `raw_classification.ipynb`, `tf_classification.ipynb` — step-by-step experiments.

**Dataset**
- The dataset used for all notebooks is Fitness Classification Dataset (Synthetic) - `https://www.kaggle.com/datasets/muhammedderric/fitness-classification-dataset-synthetic`. It includes features gathered for fitness/activity classification and a binary target column. See notebooks for processing steps and target details.

**Suggested experiments**
- Try different scalers and feature sets to see accuracy changes.
- Replace or augment models: logistic regression, random forest, or a simple DNN.
- Add cross-validation and hyperparameter search to improve robustness.

**Contributing**
- Bug reports and improvements welcome — open an issue or PR.
- Suggested PRs: add a `requirements.txt`, CI for notebooks, or polished module wrappers for the experiments.

**License**
- Add a `LICENSE` file to declare terms. If this is a personal learning repo, `MIT` is a common choice.

Enjoy exploring fitness data — ping me if you'd like help extending the experiments or packaging the notebooks into reusable scripts.
