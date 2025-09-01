This project demonstrates a complete workflow for predicting Netflix's stock closing prices using historical data and machine learning techniques. The analysis is performed in a Jupyter Notebook and covers data cleaning, exploratory data analysis (EDA), feature engineering, outlier handling, model training, evaluation, and validation.

## Project Structure

- **Data Loading & Cleaning:**  
    - Loads historical Netflix stock data (`NFLX.csv`).
    - Checks for missing values and duplicates.
    - Converts date columns to datetime format.

- **Exploratory Data Analysis (EDA):**  
    - Visualizes feature distributions and correlations.
    - Analyzes trends in closing prices, trading volume, and daily price range.

- **Feature Engineering:**  
    - Extracts temporal features (day of the week, month).
    - Computes daily price range (high - low).

- **Outlier Handling:**  
    - Detects outliers in numeric columns.
    - Applies log transformation to minimize outlier impact.

- **Data Preparation:**  
    - Splits data into features and target variable.
    - Scales features using standard scaling.
    - Performs train-test split.

- **Model Building & Evaluation:**  
    - Trains a Linear Regression model.
    - Evaluates performance using Mean Squared Error (MSE) and R² score.
    - Checks for overfitting.
    - Validates model using TimeSeriesSplit cross-validation.

## Results

- The linear regression model provides a solid baseline for predicting Netflix's closing stock price.
- Feature engineering and outlier handling improve model robustness.
- Cross-validation confirms model stability over time.

## Getting Started

1. **Clone the repository:**
        ```bash
        git clone https://github.com/yourusername/netflix-stock-prediction.git
        cd netflix-stock-prediction
        ```

2. **Install dependencies:**
        ```bash
        pip install -r requirements.txt
        ```

3. **Add the dataset:**
        - Place `NFLX.csv` (historical Netflix stock data) in the project directory.

4. **Run the notebook:**
        - Open `Netflix_Stock_Prediction.ipynb` in Jupyter Notebook or JupyterLab and execute the cells sequentially.

## Dependencies

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## License

This project is licensed under the MIT License.

---

**Note:**  
For best results, use the latest Netflix stock data and consider experimenting with more advanced models for improved accuracy.
