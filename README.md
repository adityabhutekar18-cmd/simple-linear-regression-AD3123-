# Salary Prediction using Simple Linear Regression

A beginner-friendly Machine Learning project that predicts an employee's
salary based on their years of work experience using **Simple Linear
Regression**.

## 👨‍💻 Author

[![GitHub](https://img.shields.io/badge/GitHub-complexiota-black?logo=github)](https://github.com/complexiota)

GitHub Profile: <https://github.com/complexiota>

## 📌 Project Overview

This project uses a salary dataset to study the relationship between
**Years of Experience** and **Salary**. A Linear Regression model is
trained on the dataset and then used to predict salary values for new
experience inputs.

The implementation is provided in a Jupyter Notebook and can be run in
Google Colab or a local Python environment.

## 📂 Project Files

  -----------------------------------------------------------------------
  File                                Description
  ----------------------------------- -----------------------------------
  `Simple_Linear_Regression.ipynb`    Notebook containing data
                                      exploration, visualization, model
                                      training, evaluation, and salary
                                      prediction

  `Salary_dataset.csv`                Dataset containing years of
                                      experience and salary values
  -----------------------------------------------------------------------

## 📊 Dataset

-   **Rows:** 30 records
-   **Input feature:** `YearsExperience`
-   **Target column:** `Salary`
-   **Additional column:** `Unnamed: 0` (an index column; it is not used
    as a model feature)

The model uses years of experience as the input (`X`) and salary as the
output (`y`).

## 🛠️ Technologies and Libraries

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Scikit-learn
-   Jupyter Notebook / Google Colab

## ⚙️ Project Workflow

1.  Import the required Python libraries.
2.  Load `Salary_dataset.csv` using Pandas.
3.  Explore the dataset, check its shape, missing values, and
    statistical summary.
4.  Visualize the relationship between years of experience and salary
    using a scatter plot.
5.  Separate the input feature (`YearsExperience`) and target
    (`Salary`).
6.  Split the data into training and testing sets using an 80:20 split
    (`random_state=42`).
7.  Train a `LinearRegression` model.
8.  Predict salaries for the test data.
9.  Plot the regression line against the actual data.
10. Evaluate the model using MAE, MSE, RMSE, and R² score.
11. Predict salary for a new employee by entering their years of
    experience.

## 📐 Linear Regression Equation

The model follows the equation:

`Salary = Intercept + (Slope × YearsExperience)`

For the supplied dataset and the notebook's train-test split, the fitted
equation is approximately:

`Salary = 24380.20 + (9423.82 × YearsExperience)`

The coefficients are learned when the notebook is executed.

## 📈 Model Evaluation

Using the notebook's 80:20 split with `random_state=42`, the evaluation
metrics are:

  Metric               Value
  ---------- ---------------
  MAE               6,286.45
  MSE          49,830,096.86
  RMSE              7,059.04
  R² Score            0.9024

These values describe this particular train-test split. Results may vary
if the dataset or split settings are changed.

## ▶️ How to Run

### Option 1: Google Colab

1.  Open [Google Colab](https://colab.research.google.com/).
2.  Upload `Simple_Linear_Regression.ipynb`.
3.  Upload `Salary_dataset.csv` to the Colab session.
4.  Make sure the CSV is available at `/content/Salary_dataset.csv` (the
    path used in the notebook).
5.  Run the notebook cells from top to bottom.

### Option 2: Run Locally

1.  Clone or download this repository.

2.  Install the required libraries:

    ``` bash
    pip install pandas numpy matplotlib seaborn scikit-learn jupyter
    ```

3.  Keep `Salary_dataset.csv` in the same location expected by the
    notebook, or update the CSV path in the notebook.

4.  Start Jupyter:

    ``` bash
    jupyter notebook
    ```

5.  Open `Simple_Linear_Regression.ipynb` and run all cells.

## 🔮 Try a Salary Prediction

The notebook includes an input section where you can enter an employee's
years of experience. The trained model then predicts the estimated
salary.

Example input used in the notebook: `5` years of experience.

## 🎯 Learning Outcomes

-   Understand the basic idea of Simple Linear Regression.
-   Identify input and target variables.
-   Split data into training and testing sets.
-   Train a regression model using Scikit-learn.
-   Visualize actual data and the regression line.
-   Evaluate regression performance using common metrics.
-   Make predictions for new input values.

## 📝 Conclusion

This project demonstrates how Simple Linear Regression can be used to
estimate salary from years of experience. It covers the basic machine
learning workflow, from loading and exploring data to training,
evaluation, visualization, and prediction.

------------------------------------------------------------------------

**If you find this project useful, feel free to explore the repository
and connect with me on GitHub:**\
<https://github.com/complexiota>
