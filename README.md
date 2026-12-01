# California Housing - Machine Learning Capstone Project

## Project Overview
This project applies three major Machine Learning techniques to the California Housing dataset:

- **Regression:** Predicting median house values.
- **Classification:** Classifying houses into Low Price and High Price categories.
- **Clustering:** Grouping housing records using K-Means.

The project was developed using Python and Google Colab.

## Dataset
The project uses the California Housing dataset, which contains information about housing districts in California.

- Number of records: 20,640
- Number of features: 9 input features
- Target variable: `median_house_value`
- Dataset file: `housing.csv`

## Tools & Libraries
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

### 1. Data Exploration and Preprocessing
- Exploring the dataset and its statistical information.
- Checking missing values and duplicate records.
- Visualizing numerical features and correlations.
- Handling missing values using SimpleImputer.
- Encoding categorical features using OneHotEncoder.
- Scaling numerical features using StandardScaler.
- Splitting the data into training and testing sets.

### 2. Regression
**Algorithm:** Linear Regression

The model predicts median house values.

Evaluation metrics:
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

### 3. Classification
**Algorithm:** Decision Tree Classifier

The target values are divided into two classes:
- Low Price
- High Price

The classification model is evaluated using:
- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-Score

### 4. Clustering
**Algorithm:** K-Means

The clustering process includes:
- Elbow Method
- Silhouette Score
- Cluster visualization using Truncated SVD

## Results

| Model | Evaluation Metric | Result |
|---|---|---|
| Linear Regression | R² Score | 0.6254 |
| Linear Regression | RMSE | 70,059.19 |
| Decision Tree | Accuracy | 81.47% |
| K-Means | Number of Clusters | 2 |
| K-Means | Silhouette Score | 0.4024 |

*Note: The Silhouette Score was calculated using a sample of 3,000 records.*

## Project Structure

```text
ML-Capstone-Project/
│
├── data/
│   └── housing.csv
│
├── notebooks/
│   └── California_Housing_Capstone.ipynb
│
├── results/
│   └── model_comparison.png
│
├── project_report.pdf
└── README.md
```

## How to Run the Project

1. Open the notebook using the Google Colab link below.
2. Make sure the dataset is available in the required Google Drive folder.
3. Run the notebook cells in order.
4. Review the visualizations and model evaluation results.

### Google Colab Notebook
[Open the Project in Google Colab](https://colab.research.google.com/drive/1YoUYV7eBolvNaLfqbYw1PysyPzIQCnmS?usp=sharing)

## Conclusion
This project demonstrates the application of Regression, Classification, and Clustering on a real-world housing dataset. It provides practical experience in data preprocessing, exploratory data analysis, model training, evaluation, and visualization.
