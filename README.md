# Wine_Classification

**Wine Classification Using Classical Machine Learning Models**

**Project Summary**

This project demonstrates a complete multi‑class classification workflow using the Wine dataset from scikit‑learn. The goal is to compare several classical machine learning algorithms and evaluate their performance using confusion matrices, classification reports, and multi‑class ROC‑AUC curves.

The workflow includes:
- Data loading and inspection
- Exploratory visualizations
- Feature scaling
- Train/test split
- Training four ML models
- Evaluation using multiple metrics
- Final comparison and conclusion

**Dataset Overview**

The Wine dataset contains chemical analysis results of wines derived from three different cultivars. It includes:
- 13 numerical features (alcohol, malic acid, flavanoids, etc.)
- Target variable: wine class (0, 1, 2)
  
The dataset is clean, balanced, and ideal for demonstrating classical ML techniques.

**Step 1: Load Dataset**

The dataset is loaded using scikit‑learn’s load_wine() function and converted into a Pandas DataFrame.
A target column is added to represent the wine class.

**Step 2: Data Inspection**

Initial inspection includes:
- Dataset structure (df.info())
- Summary statistics (df.describe())
- Class distribution (value_counts())
  
The dataset shows:
- No missing values
- Balanced class distribution
- Well‑structured numerical features

**Step 3: Data Visualization**

Two key visualizations are generated:
1. Class Distribution
A count plot shows the number of samples in each wine class.
2. Correlation Heatmap
   
A heatmap reveals relationships between chemical features, helping understand feature interactions.

**Step 4: Scaling + Train/Test Split**

To prepare the data for modeling:
- Features are standardized using StandardScaler
- Data is split into 80% training and 20% testing
- Stratification ensures equal class representation in both sets
  
This ensures fair and consistent model performance.

**Step 5: Train Machine Learning Models**

Four classical ML models are trained:

1. Logistic Regression
- Linear model
- Interpretable and efficient
  
2. Random Forest Classifier
- Ensemble of decision trees
- Handles non‑linear relationships well
  
3. Support Vector Machine (SVM)
- Uses RBF kernel
- Strong performance on high‑dimensional data
  
4. K‑Nearest Neighbors (KNN)
- Distance‑based classifier
- Simple and effective
  
Each model is trained on the scaled training data and used to predict test labels.

**Step 6: Confusion Matrices**

Confusion matrices are plotted for all four models to visualize:
- Correct predictions
- Misclassifications
- Class‑wise performance
  
These heatmaps provide a clear understanding of model behavior across all three classes.

**Step 7: Classification Reports**

For each model, a classification report is generated showing:
- Precision
- Recall
- F1‑score
- Support
  
These metrics help compare model performance beyond simple accuracy.

**Step 8: ROC‑AUC Curves (Multi‑Class)**

Multi‑class ROC curves are plotted using the One‑vs‑Rest (OvR) strategy.

For each model:
- Predicted probabilities are computed
- ROC curves are plotted for all three classes
- AUC values are displayed in the legend
  
This provides a deeper look into model discrimination ability.

**Step 9: Final Comparison Table**

A comparison table is created showing accuracy scores for all models:

## 📊 Final Comparison Table

| Model               | Accuracy |
|---------------------|----------|
| Random Forest       | 1.000000 |
| Logistic Regression | 0.972222 |
| SVM                 | 0.972222 |
| KNN                 | 0.972222 |

(Random Forest and SVM typically achieve the highest accuracy.)

**Final Conclusion**

Overall Findings
- All models perform well due to the dataset’s clean structure.
- Random Forest and SVM consistently deliver the highest accuracy.
- Logistic Regression performs strongly and remains highly interpretable.
- KNN is competitive but slightly less stable across runs.
  
**Best Overall Model:**

Random Forest or SVM (depending on accuracy in this run)

This project demonstrates a complete, well‑structured multi‑class classification pipeline with strong visualizations and clear evaluation metrics.
