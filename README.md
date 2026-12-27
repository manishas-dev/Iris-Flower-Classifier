# Iris Flower Classifier

A beginner-friendly machine learning project that classifies Iris flowers into Setosa, Versicolor, and Virginica using the classic Iris dataset.

## Project objectives

- Load and explore the Iris dataset with scikit-learn.
- Inspect dataset dimensions, class counts, and summary statistics.
- Visualize petal length and petal width by species.
- Split the dataset into 80% training data and 20% test data.
- Compare a majority-class baseline with K-nearest neighbours (KNN) and a Decision Tree.
- Evaluate the models using test accuracy and confusion matrices.

## Tools and libraries

- Python 3
- Google Colab or Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- scikit-learn

## Run the project

### Option 1: Google Colab
1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `iris_classifier.ipynb`.
3. Select **Runtime → Run all**.

### Option 2: Local Jupyter Notebook
Install the dependencies:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Start Jupyter:

```bash
jupyter notebook
```

Open `iris_classifier.ipynb` and run all cells from top to bottom.

## Dataset

The notebook loads the Iris dataset directly from `sklearn.datasets.load_iris()`. It contains 150 flower samples, four numeric measurements, and three species classes.

## Models

| Model | Description |
|---|---|
| Majority-class baseline | Always predicts the most frequent class in the training set. |
| K-nearest neighbours | Predicts the class based on nearby training samples. |
| Decision Tree | Learns feature-based decision rules. |

## Results

Run the notebook to generate the actual test accuracies and confusion matrices. Add your results here after running it:

| Model | Test accuracy |
|---|---:|
| Majority-class baseline | Add result |
| KNN (k=5) | Add result |
| Decision Tree | Add result |

## Key findings

After running the notebook, explain:
- Which model performed best on the held-out test set.
- Whether the trained models beat the baseline.
- Any species that were misclassified.
- Which model you would choose and why.

## Project structure

```text
iris-flower-classifier/
├── iris_classifier.ipynb
└── README.md
```

## Notes

The test set is kept separate from training. A fixed `random_state` makes the split reproducible. Model performance can vary if you change the split or model settings.
