# Forest Fires Prevention 🔥

## Project Overview
This project analyzes historical forest fire data to identify factors associated with burned area and explore machine learning techniques for predicting fire outcomes.

The project uses data analysis, regression, classification and regularization to generate insights that can support forest fire prevention and management.

## Objectives
- Explore factors associated with forest fire size and severity.
- Develop regression and classification models.
- Evaluate model performance using appropriate metrics.
- Identify patterns and provide recommendations for forest fire prevention.

## Dataset
The project uses the **UCI Forest Fires Dataset**.

It contains information about:
- Geographic coordinates (X and Y)
- Weather conditions
- Temperature and relative humidity
- Wind and rainfall
- Fire weather indices
- Burned area in hectares

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Statsmodels

## Project Workflow
1. Data loading and exploration
2. Data cleaning and preparation
3. Exploratory Data Analysis (EDA)
4. Regression model development
5. Model diagnostics and evaluation
6. Ridge and Lasso regularization
7. Classification using Logistic Regression
8. Multicollinearity analysis using VIF
9. Interpretation of results and recommendations

## Models Used
- Linear Regression
- Quadratic Regression
- Interaction Regression
- Ridge Regression
- Lasso Regression
- Logistic Regression

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/cynthiamuthiora/forest-fires-prevention.git
   ```

2. Navigate to the project folder:

   ```bash
   cd forest-fires-prevention
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter
   ```

4. Ensure `forestfires.csv` is in the project folder.

5. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open the project notebook and run the cells.

## Key Findings
The analysis explored relationships between weather conditions, geographic variables and recorded burned area. Regression and classification models were evaluated, while Ridge and Lasso were used to investigate the effect of regularization.

The results highlight the challenges of predicting forest fire outcomes using a relatively small dataset and the importance of collecting additional environmental information.

## Recommendations
- Improve environmental and weather data collection.
- Monitor seasonal patterns in historical fire records.
- Include additional factors such as vegetation and land cover in future analysis.
- Validate predictive models using more data before operational use.

## Limitations
- The dataset contains only 517 observations.
- Burned area is highly skewed, with many zero-area records.
- Some important environmental and human factors are not included.
- Model performance is limited and requires further validation.

## Author
**Cynthia Muthiora**

Data Science Project | Moringa School

---

*This project was completed for educational purposes as part of a data science learning programme.*
