```
# Predict Movie Licensing Revenue

This project uses machine learning to predict a movie’s **licensing revenue category** based on movie metadata such as ratings, runtime, genres, language, engagement, and awards.

The focus is on building a **simple and complete ML pipeline** from data loading to prediction.

---

##  Project Files

```

Predict-Movie-Licensing/
├── movie_revenue_analysis.ipynb   # Main notebook
├── train.csv                      # Training data
├── test.csv                       # Test data
├── submissions.csv                # Predictions output
├── requirements.txt               # Dependencies
└── README.md

````
---

## What the Project Does

- Loads and explores movie data  
- Engineers useful features from raw columns  
- Handles missing values and encodes categories  
- Trains multiple models:
  - Logistic Regression
  - Random Forest
  - Gradient Boosting
- Selects the best model
- Generates predictions for unseen data  

---

## Tools Used

- Python
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- Jupyter Notebook on Vscode

---

## How to Run

1. Clone the repo:
```bash
git clone https://github.com/NimahMasuud/Predict-Movie-Licensing.git
cd Predict-Movie-Licensing
````

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open and run:

```
movie_revenue_analysis.ipynb
```

Run all cells from top to bottom.

---

## Output

The model creates a file called:

```
submissions.csv
```

Containing:

* movie title
* predicted revenue category

## Push it

```bash
git add README.md
git commit -m "Add README"
git push
````

```
## Future Improvements
Hyperparameter tuning with GridSearchCV
Cross-validation for all models
Model persistence (joblib)
API or dashboard deployment
```
