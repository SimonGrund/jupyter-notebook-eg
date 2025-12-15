# Data Analysis Jupyter Notebook

A comprehensive Jupyter Notebook demonstrating a complete data science workflow using simulated data, from exploratory analysis to machine learning model evaluation.

## 📊 Overview

This notebook showcases best practices in:
- **Exploratory Data Analysis (EDA)**
- **Statistical Summary & Visualization**
- **Unsupervised Learning** (K-Means Clustering)
- **Supervised Learning** (Random Forest Classification)

All visualizations use **colorblind-friendly palettes** for accessibility.

## 🚀 Features

### 1. Data Generation
- Synthetic classification dataset with 1000 samples
- 5 features (3 informative, 1 redundant)
- 3-class classification problem
- Reproducible results with fixed random state

### 2. Statistical Analysis
- Comprehensive summary statistics
- Data type and integrity checks
- Distribution analysis

### 3. Data Visualization
- Pairplots showing feature relationships
- PCA-reduced cluster visualizations
- Colorblind-friendly color schemes

### 4. Machine Learning
- **Unsupervised**: K-Means clustering to discover data patterns
- **Supervised**: Random Forest classifier with performance metrics
- Model evaluation using confusion matrix and classification reports

## 📋 Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/SimonGrund/jupyter-notebook-eg.git
cd jupyter-notebook-eg
```

2. Install required packages:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Or using conda:
```bash
conda install pandas numpy matplotlib seaborn scikit-learn
```

## 🎯 Usage

### Running in Jupyter

```bash
jupyter notebook data_analysis.ipynb
```

### Exporting to HTML

Generate a static HTML report:
```bash
jupyter nbconvert --to html data_analysis.ipynb
```

## 📖 Notebook Structure

1. **Introduction** - Workflow overview and objectives
2. **Data Generation** - Creating synthetic classification data
3. **Summary Statistics** - Understanding data properties
4. **Visualization** - Exploring feature relationships with pairplots
5. **K-Means Clustering** - Unsupervised learning to discover patterns
6. **Random Forest Classification** - Supervised learning with evaluation
7. **Conclusion** - Key takeaways and next steps

## 📊 Results

The notebook demonstrates:
- Effective data visualization techniques
- How clustering can reveal natural data groupings
- Building and evaluating classification models
- Interpreting precision, recall, and F1-scores

## 🎨 Accessibility

All plots use the `colorblind` palette from Seaborn, ensuring visualizations are accessible to users with color vision deficiencies.

## 🔧 Customization

You can easily modify:
- Number of samples: Change `n_samples` in `make_classification()`
- Number of features: Adjust `n_features` parameter
- Number of clusters: Modify `n_clusters` in `KMeans()`
- Model parameters: Tune `RandomForestClassifier` hyperparameters

## 📝 Next Steps

Suggested extensions:
- Try different clustering algorithms (DBSCAN, Hierarchical)
- Experiment with other classifiers (SVM, XGBoost, Neural Networks)
- Perform feature importance analysis
- Implement cross-validation
- Add hyperparameter tuning with GridSearchCV

## 🤝 Contributing

Feel free to open issues or submit pull requests with improvements!

## 📄 License

This project is open source and available for educational purposes.

## 👤 Author

Simon Grund

## 🙏 Acknowledgments

- Built using scikit-learn, pandas, matplotlib, and seaborn
- Colorblind-friendly palettes ensure accessibility
