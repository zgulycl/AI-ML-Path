# Support Vector Machines (SVM)

Small hands-on projects to understand how **Support Vector Machines** work, from building one from scratch to using scikit-learn on real datasets.

## Notebooks

| Notebook | Description |
|---|---|
| [`SVMfromscratch.ipynb`](SVMfromscratch.ipynb) | A linear SVM written from scratch with NumPy: hinge loss, gradient descent and the decision boundary. |
| [`iris.ipynb`](iris.ipynb) | Classifying iris flower species with scikit-learn's `SVC`, comparing kernels and visualising decision boundaries. |
| [`MNIST.ipynb`](MNSIT.ipynb) | Handwritten digit recognition on the MNIST dataset with an SVM. |

## Concepts covered

- Maximum-margin classifiers and support vectors
- Hinge loss and soft margins (the `C` parameter)
- The kernel trick (linear, polynomial, RBF)
- Multi-class classification (one-vs-rest / one-vs-one)
- Feature scaling and hyperparameter tuning

## Tech stack

Python · NumPy · pandas · scikit-learn · Matplotlib

## How to run

The notebooks were built in **Google Colab**. Open any `.ipynb` file on GitHub and click **"Open in Colab"**, or run them locally:

```bash
pip install numpy pandas scikit-learn matplotlib jupyter
jupyter notebook
```

## 📚 Part of [AI-ML-Path](../)

This folder is one step in my machine learning learning path. See the main repo for other topics.
