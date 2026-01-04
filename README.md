# March Madness Tournament Predictor

A machine learning model that predicts NCAA tournament participation using team performance statistics and Decision Tree Classification. Built using 3,523 team-seasons of college basketball data.

## Project Overview

This project analyzes 10 years of NCAA Division I Men's Basketball data to predict tournament selection. Using a binary classification approach, the model identifies which teams will make the March Madness tournament based on their regular season performance metrics.


## Key Features

### Model Architecture
- **Decision Tree Classifier** with optimized depth tuning
- Binary classification: Tournament team (1) vs. Non-tournament team (0)
- Train/test split with random state for reproducibility

### Predictive Features
The model uses four primary features highly correlated with tournament selection:
- **BARTHAG** (0.576 correlation): Power rating combining offensive and defensive efficiency
- **ADJOE** (0.544 correlation): Adjusted offensive efficiency  
- **ADJDE** (-0.496 correlation): Adjusted defensive efficiency
- **W** (0.601 correlation): Total wins

### Additional Analysis
- **Postseason Performance Prediction**: Secondary model predicting tournament round reached (R68, R64, R32, S16, E8, F4, Championship)
- **Correlation Analysis**: Examined relationships between 24 basketball statistics
- **Depth Optimization**: Tested decision trees from depth 1-10 to identify optimal complexity

## Dataset

**Source**: NCAA Division I Men's Basketball Statistics  
**Size**: 3,523 team-seasons  
**Time Period**: Multiple seasons of historical data  
**Features**: 24 variables including efficiency metrics, tempo, shooting percentages, and rebounding stats

## Methodology

1. **Data Preprocessing**
   - Created binary `tournament_team` variable from postseason data
   - Mapped postseason rounds to numeric values for secondary analysis
   - Removed missing values from key features

2. **Exploratory Data Analysis**
   - Correlation matrix visualization for feature selection
   - Box plots comparing tournament vs. non-tournament teams
   - Scatter plots showing feature relationships

3. **Model Training**
   - 80/20 train-test split (random_state=110)
   - Decision tree with depth optimization
   - Accuracy tracking across training and test sets

4. **Model Evaluation**
   - Training vs. test accuracy comparison across tree depths
   - Optimal depth selection based on test performance
   - Visualization of depth-accuracy relationship

## Technologies Used

- **Python 3.12**
- **pandas**: Data manipulation and analysis
- **scikit-learn**: Machine learning models and metrics
- **matplotlib & seaborn**: Data visualization
- **NumPy**: Numerical operations

## Results

The model demonstrates strong predictive performance for tournament selection, with depth optimization showing the trade-off between model complexity and generalization. Test accuracy peaks at moderate tree depths before overfitting occurs at higher depths.

## How to Run

1. Clone the repository:
```bash
git clone https://github.com/yourusername/march-madness-predictor.git
cd march-madness-predictor
```

2. Install dependencies:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

3. Launch the notebook:
```bash
jupyter notebook finalProjectCode.ipynb
```

4. Run all cells to reproduce the analysis

## Project Structure
```
march-madness-predictor/
│
├── finalProjectCode.ipynb    # Main analysis notebook
├── mensD1bball.csv           # Dataset (not included - add your own)
├── README.md                 # This file
└── requirements.txt          # Python dependencies
```

## Key Insights

- **Win total** is the strongest single predictor of tournament selection (0.601 correlation)
- **BARTHAG** provides a comprehensive power rating incorporating both offense and defense
- Adjusted efficiency metrics significantly outperform raw statistics
- Optimal decision tree depth balances accuracy with generalization

## Future Enhancements

- Ensemble methods (Random Forest, Gradient Boosting)
- Feature engineering with advanced analytics (tempo-free stats, strength of schedule)
- Bracket prediction using tournament seeding
- Real-time predictions for current season teams
- Cross-validation for more robust performance metrics


## Acknowledgments

Dataset: NCAA Division I Men's Basketball Statistics  
Course: DATA 110, UNC Chapel Hill, Fall 2025  
Analysis completed using Python data science stack
