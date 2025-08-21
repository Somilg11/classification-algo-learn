## Classification Algorithms: Titanic Dataset

This project explores various classification algorithms using the Titanic dataset from Seaborn. The workflow includes data preprocessing, feature encoding, model training, and evaluation.

### Data Preprocessing
- Loaded the Titanic dataset using Seaborn
- Dropped irrelevant columns: `embark_town`, `deck`, `alive`, `class`, `who`, `adult_male`
- Filled missing values in `age` with the mean
- Dropped rows with missing `embarked` values
- Encoded categorical features (`sex`, `embarked`) using `LabelEncoder`
- Converted all columns to integer type

### Feature Selection
- Features (`X`): All columns except `survived`
- Target (`y`): `survived`
- Split data into training and test sets (80/20 split)

### Algorithms Implemented

#### 1. Logistic Regression
- Used `LogisticRegression` from scikit-learn
- Evaluated with accuracy, confusion matrix, and classification report

#### 2. K-Nearest Neighbors (KNN)
- Scaled features using `StandardScaler`
- Used `KNeighborsClassifier` with 5 neighbors
- Evaluated with accuracy, confusion matrix, and classification report

#### 3. Naive Bayes
- Used `GaussianNB` from scikit-learn
- Evaluated with accuracy, confusion matrix, and classification report

#### 4. Decision Tree
- Used `DecisionTreeClassifier`
- Trained on scaled features
- Evaluated with accuracy, confusion matrix, and classification report

#### 5. Support Vector Machine (SVM)
- Used `SVC` with RBF kernel
- Trained on scaled features
- Evaluated with accuracy, confusion matrix, and classification report

### Evaluation Metrics
- **Accuracy Score**: Measures the proportion of correct predictions
- **Confusion Matrix**: Shows the counts of true/false positives/negatives
- **Classification Report**: Includes precision, recall, f1-score for each class

### Requirements
- Python 3.x
- pandas, numpy, seaborn, matplotlib
- scikit-learn

### How to Run
1. Open `classification_algorithms.ipynb` in Jupyter Notebook or VS Code
2. Run all cells sequentially to reproduce the results

---
This notebook provides a hands-on comparison of popular classification algorithms on a real-world dataset, demonstrating preprocessing, model training, and evaluation best practices.
