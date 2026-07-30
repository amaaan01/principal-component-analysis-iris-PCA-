# 🌸 Principal Component Analysis (PCA) on Iris Dataset

## 📌 Project Overview

This project demonstrates **Principal Component Analysis (PCA)** using the built-in **Iris dataset** from Scikit-learn.

PCA is an unsupervised machine learning technique used for **dimensionality reduction**, helping simplify datasets while preserving as much information as possible.

In this project, the original four-dimensional Iris dataset is transformed into two principal components for easier visualization and analysis.

---

# 🎯 Objective

The objective of this project is to:

- Understand how Principal Component Analysis (PCA) works.
- Reduce the dimensionality of the Iris dataset.
- Preserve maximum variance with fewer features.
- Visualize the transformed dataset in two dimensions.

---

# 📊 Dataset

This project uses the **built-in Iris dataset** provided by Scikit-learn.

Dataset Information:

- Total Samples: **150**
- Features: **4**
- Classes: **3**

Features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target Classes:

- Setosa
- Versicolor
- Virginica

Since the dataset is built into Scikit-learn, no external CSV file is required.

---

# ⚙️ Project Workflow

1. Load the Iris dataset
2. Standardize the features using StandardScaler
3. Apply PCA
4. Reduce dimensions from **4 → 2**
5. Analyze explained variance
6. Visualize the transformed data

---

# 🔧 Data Preprocessing

Before applying PCA:

- Feature scaling using **StandardScaler**
- Mean centered data
- Unit variance normalization

Feature scaling is important because PCA is sensitive to differences in feature scales.

---

# 🧠 Principal Component Analysis

PCA reduces the original four features into two new variables called **Principal Components**.

The first principal component captures the highest variance.

The second principal component captures the next highest variance while remaining orthogonal to the first.

---

# 📈 Results

### Original Features

- 4 Features

### Reduced Features

- 2 Principal Components

### Explained Variance Ratio

| Principal Component | Explained Variance |
|---------------------|-------------------:|
| PC1 | **72.96%** |
| PC2 | **22.85%** |

### Total Variance Preserved

**95.81%**

This means that reducing the dataset from **4 dimensions to 2 dimensions** still preserves approximately **96% of the original information**.

---

# 📊 Principal Components

The computed principal component vectors are:

```
[[ 0.52106591 -0.26934744  0.58041310  0.56485654]
 [ 0.37741762  0.92329566  0.02449161  0.06694199]]
```

These vectors indicate how much each original feature contributes to each principal component.

---

# 📉 Visualization

The transformed dataset is visualized using a 2D scatter plot.

The visualization helps observe how the three Iris species are distributed after dimensionality reduction.

---

# 🛠️ Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn

---

# 📂 Project Structure

```text
principal-component-analysis-iris/
│
├── .gitignore
├── README.md
└── pca.ipynb
```

---

# 📚 Key Learnings

Through this project, I learned:

- Dimensionality Reduction
- Principal Component Analysis (PCA)
- Feature Scaling
- Explained Variance
- Data Visualization
- Working with the Scikit-learn Iris Dataset

---

# 🚀 Future Improvements

- Apply PCA on larger real-world datasets
- Compare PCA with t-SNE and UMAP
- Build classification models before and after PCA
- Explore 3D PCA visualization
- Experiment with different numbers of principal components

---

# 💡 Conclusion

Principal Component Analysis effectively reduced the Iris dataset from **4 dimensions to 2 dimensions** while preserving approximately **95.81% of the original variance**. This demonstrates how PCA can simplify high-dimensional data with minimal information loss, making it easier to visualize and analyze.

---

# 👨‍💻 Author

**Amaan Shaikh**

Aspiring Data Science Engineer | Machine Learning Enthusiast

Feel free to explore the notebook and share your feedback!
