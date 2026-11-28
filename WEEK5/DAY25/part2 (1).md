# 2. Regression

## 2.1 What is Regression?

Regression is a **supervised learning** technique that learns the pattern by understanding the relationship between the **independent (input) columns** and the **dependent (output/target) column**, in order to predict **continuous numerical values**.

- Input columns = independent columns / features
- Output column = dependent column / target

**When to use Regression?**
If the target/output column has continuous numerical values, we use a regression algorithm.

**Examples:**

- Weather prediction (predicting temperature)
- House price prediction
- Winning percentage prediction (e.g., predicting a cricket team's win % against different opponents based on past matches)
- Exam score prediction, based on features like study hours and previous score:

| Study Hours | Previous Score | Exam Score (Target) |
|---|---|---|
| 1 | 20 | 10 |
| 5 | 25 | 20 |
| 6 | 90 | 95 |
| 3 | 50 | 60 |

After training, for a **new input** (e.g., study hours = 4, previous score = 45), the model predicts a continuous output (e.g., ~60%). A classification algorithm would instead try to force the prediction into one of the fixed values seen during training (like 10, 20, 95, 60) — which is wrong for regression-style problems, because regression algorithms predict continuous values, not fixed categories.

## 2.2 Covariance

**What is Covariance?**
Covariance is a statistical method that finds the relation between two columns (typically Input and Output).

- If Feature ↑ and Target ↑ together → **Positive Covariance**
- If Feature ↑ and Target ↓ (opposite direction) → **Negative Covariance**

Example notation from notes: (feature `f1`, Target) → covariance value like `+5000x` (positive) means as `f1` increases, Target increases; `-5000x` (negative) means as `f1` increases, Target decreases.

## 2.3 Correlation

**What is Correlation?**
Correlation is a statistical method which shows the relationship between two (or more) columns, **and also tells how strong that relationship is** — on a scale from -1 to +1 (or 0 to 1 in magnitude terms).

|   | f1 | f2 | Target |
|---|---|---|---|
| f1 | 1 | ... | -0.9 → 90% (inversely proportional, strong relation) |
| f2 | ... | 1 | 0.7 → 70% |
| Target | -0.9 | 0.7 | 1 |

**Correlation strength scale (magnitude of correlation coefficient):**

| \|Correlation\| range | Strength |
|---|---|
| 0 – 0.2 | Very weak (almost no relation) |
| 0.2 – 0.4 | Weak |
| 0.4 – 0.6 | Moderate |
| 0.6 – 0.8 | Strong |
| 0.8 – 1.0 | Very strong |

- A **positive** correlation value means the two columns are **directly proportional** (both increase or decrease together).
- A **negative** correlation value means the two columns are **inversely proportional** (one increases while the other decreases).

Correlation also tells us **which features to consider** for building a Linear Regression model — features that are strongly correlated with the target are more useful/important predictors.

**Python:**
```python
import pandas as pd
df = pd.read_csv("filepath")   # e.g., salary.csv
df.info()
df.corr()
# Example conclusion: Year_Exp vs Salary correlation ≈ 0.8 (strong, positive)
```

## 2.4 Scatter Plot

A scatter plot tells us how two columns are related, and how strongly they are related, by visually showing the pattern of points.

```python
import matplotlib.pyplot as plt
plt.scatter(feature_column_values, target_column_values)
plt.scatter(df['Year_Exp'], df['Salary'])
```

- If the points follow a **straight line pattern** → the columns are **strongly correlated** (linear data).
  - If, as X increases, Y also increases → **directly proportional** (positive slope).
  - If, as X increases, Y decreases → **indirectly proportional** (negative slope).
- If the points do **not** follow a straight-line pattern → the data is **non-linear**.

We can determine whether data is linear or not by using a scatter plot before choosing an algorithm.

## 2.5 Non-Linear Data

Data is non-linear when the relationship between X and Y does **not** follow a straight-line pattern (it curves, clusters oddly, or shows no clear linear trend). This is identified visually via scatter plot.

**Why not use (linear) regression on non-linear data?**
Linear Regression tries to fit a straight-line pattern. If we force a straight line onto non-linear data, the line will not capture the true, complex relationship in the data — leading to a weak/inaccurate fit and wrong predictions.

**When NOT to use Linear Regression:**

- If the data is non-linear.
- If the data is not strongly correlated.

**Solutions for non-linear data:**

1. **Polynomial Regression** (a preprocessing technique, not an algorithm by itself).
2. **Tree-based algorithms** — Decision Tree, Random Forest, XGBoost.

---

## 2.6 Linear Regression

**Definition:** Linear Regression is a supervised learning regression algorithm which learns the pattern by finding the **best fit (straight) line** to understand the relationship between the independent and dependent columns.

**When to use Linear Regression?**

- If the data is linear and strongly correlated.
- If the target column has continuous values.

### Straight Line Equation

$$y = mx + c$$

- **y** → predicted output (what we are trying to predict)
- **x** → new input (based on this input, we predict the numerical value of y)
- **m** → **slope** (weight)
- **c** → **intercept**

### Slope (m)

The slope tells us **how constantly / at what rate y changes** with respect to x.

- **Definition:** Rate of change of y with respect to x, by 1 unit (the difference in x is always assumed to be 1 unit when interpreting slope this way).

**With one feature:**
$$ \text{Slope} = \frac{Cov(X, Y)}{Var(X)} $$

**With multiple features** (X1, X2, ..., Y):
$$ \text{Slope}_1 = \frac{Cov(X_1, Y)}{Var(X_1)} \quad \text{(importance of first feature)} $$
$$ \text{Slope}_2 = \frac{Cov(X_2, Y)}{Var(X_2)} \quad \text{(importance of second feature)} $$

**Weights** tell us the **importance of a feature** — a higher (magnitude of) weight means that feature contributes more strongly to the prediction.

### Intercept (c)

The intercept is the **base/initial value of y** when x = 0.

### Implementing Linear Regression

```python
from sklearn.linear_model import LinearRegression   # uses Ordinary Least Squares internally
```

```
Scenario 1 (wrong way):
    X, Y -> Linear Regression (learns pattern from X & Y, i.e., 100% of data)
         -> New Input -> Output
```
In Scenario 1, the model fails to be evaluated properly because we are **not testing on unseen data** — we train on 100% of the data and immediately predict on new input. We never actually check whether the model's predictions are correct/accurate, so we cannot know if the model is really performing well.

```
Scenario 2 (correct way):
    X (100%), Y (100%) -> Train & Test split
         -> Train Data (Seen Data)   -> Linear Regression (learns pattern from train data) -> Evaluate
         -> Test Data (Unseen Data)  -----------------------------------------------------> Evaluate (checks how the model performs on new/unseen data)
```

In Scenario 2, we split the data into **Train data (seen data)** and **Test data (unseen data)**. We train the model only on the train data, then evaluate it on the test data to see how well it generalizes to data it hasn't seen before.

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, train_size=0.8)
```
`train_test_split` returns a list of 4 values: `[X_train, X_test, y_train, y_test]`.

**Training and predicting:**
```python
model = LinearRegression()
model.fit(X_train, y_train)     # finds the best m (slope) and c (intercept): y = mx + c
model.predict(X_test)
```

**Why is `transform()` not used here?**

- `transform()` is a method of **preprocessing objects** such as `StandardScaler` and `OneHotEncoder`; it changes the input features into the format the model expects.
- `LinearRegression` itself does not need a separate `transform()` step. After it learns the weights with `fit()`, use `predict()` to generate the output values.
- If preprocessing is required, fit it only on `X_train`, transform both datasets using the same fitted object, and then train/predict:

```python
scaler.fit(X_train)
X_train_scaled = scaler.transform(X_train)
X_test_scaled = scaler.transform(X_test)

model.fit(X_train_scaled, y_train)
model.predict(X_test_scaled)
```

When preprocessing and the model are combined in a `Pipeline`, calling `pipeline.fit()` and `pipeline.predict(X_test)` performs the required transformation automatically.

---

## 2.7 Model Evaluation Metrics (Regression)

`sklearn.metrics` is a module in scikit-learn that contains model evaluation methods, including:

- **MSE** (Mean Squared Error)
- **RMSE** (Root Mean Squared Error)
- **MAE** (Mean Absolute Error)
- **R² Score**

**Error** = Actual output − Predicted output (i.e., the "mistake" made by the model)

- `y_train` (or `y_test`) → the **actual** output
- `y_pred = model.predict(X_train)` (or `X_test`) → the **predicted** output
- Error = `y_train − y_pred`

If there are few/small errors, the model is performing well. If there are large/many errors, the model has not learned well — and we quantify this using metrics.

### Mean Squared Error (MSE)

$$ MSE = \frac{\sum (y_i - \hat{y}_i)^2}{n} $$

- $y_i$ = actual output, $\hat{y}_i$ = predicted output
- MSE is a regression metric primarily used **during model training** and when we have **few/no outliers**.
- Squaring the errors penalizes larger errors more heavily.

### Root Mean Squared Error (RMSE)

$$ RMSE = \sqrt{MSE} $$

- A regression metric used for **model evaluation** — it checks the "risk factor" and highlights whether there are large errors, because it is in the **same unit as the output** (unlike MSE, which is in squared units).

### Mean Absolute Error (MAE)

$$ MAE = \frac{\sum |y_i - \hat{y}_i|}{n} $$

- Used mainly for **model evaluation**, especially when there **are outliers** in the target column, since it doesn't square (and hence doesn't overly amplify) large errors.

**Which metric to use — MSE or MAE?**

- **Model training** → typically MSE (most scenarios).
- **Model evaluation**:
  - If there **are outliers** in the target column → use **MAE**.
  - If there are **no outliers** in the target column → use **MSE / RMSE**.

**Comparing RMSE and MAE (worked example from notes):**

| Actual Output | Predicted Output | Error |
|---|---|---|
| 10 | 5 | 5 |
| 20 | 10 | 10 |
| 30 | 20 | 10 |
| 40 | 30 | 10 |
| 98 | 40 | 58 (outlier-like large error) |

$$ RMSE = \sqrt{\frac{25 + 100 + 100 + 100 + 3364}{5}} = \sqrt{\frac{3689}{5}} = \sqrt{737.8} \approx 27.16 $$

$$ MAE = \frac{5+10+10+10+58}{5} = \frac{93}{5} = 18.6 $$

- If RMSE is **almost equal to** MAE → the model is performing well (capturing the pattern properly, no major outlier effect).
- If RMSE is **far greater than** MAE → the model is **not** capturing the outliers well (RMSE penalizes big errors much more due to squaring).
- If we only check MAE, we might conclude the model is "moderate" — but comparing MAE and RMSE together reveals whether there are significant outliers/large errors that MAE alone hides.
- We cannot directly compare MSE with MAE because MSE is in **squared** units of the output, while MAE and RMSE are in the **same** unit as the output — so RMSE vs MAE is the valid comparison.

### R² Score (Coefficature / Coefficient of Determination)

**Definition:** R² Score is a regression metric that tells **how well the model has captured the overall pattern** in the data (overall model performance). Its value typically lies between **0 and 1** (no negative values in the ideal well-behaved case), with 1 meaning perfect fit.

$$ R^2 = 1 - \frac{MSE}{Var(Y)} = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y}_i)^2} $$

where $\bar{y}$ is the average of actual y (the denominator is essentially the variance-like total sum of squares).

**Interpreting R²:**

- $R^2 = 1 - 0.2 \rightarrow 80\%$: the model has captured the data well; performance is good.
- $R^2 = 1 - 0.8 \rightarrow 20\%$: the model has **not** captured the data well; performance is poor.

**Relationship to other metrics:** When R² Score is high (model performing well), then MAE and RMSE also tend to be close to each other (MAE ≈ RMSE).

### Variance (context for R²)

Variance tells us **how far the data points are from the mean**.

- If variance is **high** → more spread out data → more risk of outliers → unstable.
- If variance is **low** → data points are close to the mean → stable.
- (Standard Deviation is in the same unit as X / the actual values, unlike Variance which is squared.)

### Syntax — Metrics in scikit-learn

```python
from sklearn.metrics import mean_squared_error, mean_absolute_error, root_mean_squared_error, r2_score

# usage pattern: metric_name(y_true, y_pred)
mean_squared_error(y_train, y_pred_train)
```

**Correct workflow using Train and Test data:**

```python
model = LinearRegression()
model.fit(X_train, y_train)

y_pred_train = model.predict(X_train)
train_score = r2_score(y_train, y_pred_train)

y_pred_test = model.predict(X_test)
test_score = r2_score(y_test, y_pred_test)
```

⚠️ **Common mistake:** Do not mix inconsistent samples, e.g. `r2_score(y_train, y_pred_test)` — the samples on both sides must correspond to the *same* dataset split (both train, or both test).

### Visual check using scatter plot (Train data)

```python
plt.scatter(X_train, y_train)              # actual data pattern
plt.scatter(X_train, y_train_pred)         # predicted line/pattern
```
This lets us directly conclude how well the model is performing, by visually comparing the actual scatter with the model's predicted line.

- **Linear data:** predicted line follows the scatter of points closely (`y = mx + c` fits well).
- **Non-linear data:** the straight predicted line clearly does not follow the curved/non-linear pattern of the actual points — high error, poor fit.

---

## 2.8 Handling Non-Linear Data

We **cannot** apply Linear Regression directly on non-linear data, because Linear Regression can only capture a straight-line pattern.

**Two ways to handle non-linear data:**

1. **Polynomial Regression** (a preprocessing technique — not an algorithm by itself)
2. **Tree-based algorithms** — Decision Tree, Random Forest, XGBoost

```
X, Y -> Train/Test split
      -> (Linear Regression alone: fails on non-linear data) ✗
      -> Polynomial Regression (Polynomial Features) -> then Linear Regression -> works ✓
```

### Polynomial Regression / Polynomial Features

**Definition:** Polynomial Regression is a **preprocessing technique** that helps handle non-linear data patterns, by adding extra (engineered) features with the help of a chosen **degree**.

- Used **only for feature columns**, not for the target column.
- Best suited for data with a "V"-shaped or curved pattern where points are relatively close together / with fewer outliers. If data is very scattered/has many outliers, Polynomial Regression is not a good choice.

```python
from sklearn.preprocessing import PolynomialFeatures

poly = PolynomialFeatures(degree=2)   # creates extra features based on degree

poly.fit_transform(X_train)   # fit_transform -> only use on the TRAIN feature columns
poly.transform(X_test)        # transform -> only use on TEST / unseen data
```

- `fit` → learns the pattern from `X_train` and creates new features based on the chosen degree.
- `transform` → fills/creates the data using the learned pattern, for new/unseen feature columns (like `X_test`).
- Higher degree → more/richer features created (captures more complex curvature), but also more risk of overfitting.

⚠️ Whenever we update `X_train` with `poly.fit_transform`, we must also update `X_test` using `poly.transform` (not `fit_transform` again) — otherwise the number of feature columns won't match, and applying the model will throw errors or give incorrect results.

```python
updated_X_train = poly.fit_transform(X_train)
updated_X_test = poly.transform(X_test)

model = LinearRegression()
model.fit(updated_X_train, y_train)
model.predict(updated_X_test)
```

---

## 2.9 Model Evaluation: Underfit, Good Fit, Overfit (Bias-Variance)

**B** = Bias, **V** = Variance

| Scenario | Train Score | Test Score | Bias | Variance |
|---|---|---|---|---|
| **Underfit** | 30% | 27% | High | Low |
| **Good fit** | 80–90% | 78–85% | Low | Low |
| **Overfit** | 90%+ | ~20% | Low | High |

- **Underfit (High Bias, Low Variance):** The model is **too simple** and is not able to capture the pattern in the data at all — even the training score is very low.
  - Example: fitting Linear Regression on non-linear data — the model performs weakly even on training data.
  - Solution: use more powerful features (e.g., Polynomial Features) or a more capable algorithm → aim for a Good Fit.

- **Good Fit (Low Bias, Low Variance):** The model captures the complex pattern well — it performs well on both train and test data.
  - Example: Linear Regression on genuinely linear data.

- **Overfit (Low Bias, High Variance):** The model is **too complex** — it **memorizes** the training data pattern (very high train score) but **fails to generalize** to unseen test data (very low test score).

**Multicollinearity:** If the relationship between features is highly correlated with each other (features are strongly correlated among themselves), this is called multicollinearity, and it can lead to overfitting — the model is not well generalized.

**Solutions for Overfitting / Multicollinearity:**

- **PCA** (Principal Component Analysis)
- **Regularization**

**Generalization:** Refers to how well the model performs on unseen data.

- A **Good fit** model is well generalized — it captures the unseen data's pattern properly.
- An **Overfit** model is **not** well generalized — it fails to capture the pattern in unseen data (it has essentially memorized the training data instead of learning the general pattern).

---

## 2.10 Feature Scaling

**What is Scaling?**
Scaling is a preprocessing technique that scales the values of all feature columns to a comparable range, so that **equal importance** is given to all feature columns during model training.

**When to use Scaling?**

- Only for **numerical** columns, not for object/categorical columns.
- When numerical columns have **very different ranges** of values (e.g., Age: 21–30 vs Salary: 6,000–90,000), we should use a scaling technique — otherwise the column with the larger numeric range (e.g., Salary) will dominate and get more importance in the model than it should, purely due to its scale, not its actual predictive importance.

**Why Scaling matters:**
If we have widely different ranges among features (e.g., Age vs Salary), Linear Regression will end up giving more importance/weight to the larger-range column, when in reality both columns should be given importance based on their actual relationship with the target — not their raw numeric scale. So we scale first to place feature columns on an equal footing.

- Scaling **alone does not necessarily improve accuracy** — but it ensures fair/equal treatment of features by the model.
- For **tree-based models** (Decision Tree, Random Forest, XGBoost), scaling is generally **not required**, since these models split based on thresholds, not distances/magnitudes.

### Standardization (Standard Scaler)

**What is Standardization?**
A type of scaling/preprocessing technique.

- It scales the values, but does **not** compress them into a fixed range (unlike normalization).
- Standardization/scaling techniques are typically preferred when there are **more outliers** (compared to Min-Max scaling, which is sensitive to outliers).

**Standard Scaler:**

- A scaling/preprocessing technique that scales values using the **Z-score** method.
- Best used when there are **few outliers**.

$$ Z\text{-score} = \frac{x - \mu}{\sigma} $$

where $\mu$ = mean, $\sigma$ = standard deviation.

- It scales by removing the mean and dividing by the standard deviation.
- After scaling with StandardScaler, the resulting mean ≈ 0 and standard deviation ≈ 1 — this confirms scaling was applied correctly.

```python
from sklearn.preprocessing import StandardScaler
scale = StandardScaler()
updated_X_train = scale.fit_transform(X_train)   # fit finds mean and std dev, then transforms
updated_X_test = scale.transform(X_test)         # only transform (use train's learned mean/std)
```

### Robust Scaler

- A scaling/preprocessing technique that scales values using the **median** and **IQR (Interquartile Range)**.
- Used when there are **more outliers** in the data (it is "robust" to outliers because it doesn't rely on mean/std, which outliers distort heavily).

$$ X_{scaled} = \frac{x - Q_2}{IQR} $$

where $Q_2$ is the median, and $IQR = Q_3 - Q_1$.

```python
from sklearn.preprocessing import RobustScaler
scale = RobustScaler()
X_train_updated = scale.fit_transform(X_train)
X_test_updated = scale.transform(X_test)
```

### Min-Max Scaler (Normalization)

- Scales the values into a fixed range, typically **0 to 1**.

$$ X_{scaled} = \frac{x - X_{min}}{X_{max} - X_{min}} $$

```python
from sklearn.preprocessing import MinMaxScaler
scale = MinMaxScaler()
X_train_updated = scale.fit_transform(X_train)
X_test_updated = scale.transform(X_test)
```

**Rule of thumb:** When there are outliers, prefer Robust Scaler (uses median); Standard Scaler when there are few outliers; Min-Max Scaler when we want a bounded 0–1 range.

---

## 2.11 Encoding

**Encoding techniques** — used to convert categorical (string/text) values into numerical values, since ML models require numerical input:

1. **Label Encoder**
2. **One-Hot Encoder**
3. **Ordinal Encoder**
4. **Target Encoder**

### 1. Label Encoder

**Definition:** A preprocessing technique which accepts **one column** at a time and encodes its values from **0** onward, based on alphabetical order.

**How it works:**

1. Selects the unique values from the column.
2. Sorts them in alphabetical order.
3. Assigns values from 0 upward, in that sorted order.

Example:

| Original | Encoded |
|---|---|
| High School | 0 |
| UG | 1 |
| PG | 2 |
| PhD | 3 |

```python
from sklearn.preprocessing import LabelEncoder
encoder = LabelEncoder()
encoder.fit_transform(X_train['col_name'])
encoder.transform(X_test['col_name'])
```

**When to use Label Encoder?**

- Only when we have a **single categorical column** at a time.
- When there are **fewer unique values** (rule of thumb: ≤ 10).
- Most commonly used for the **target column** in classification problems.

**When NOT to use Label Encoder?**

- When we have **multiple columns** to encode at once (it only accepts one column).
- When the target column has **continuous** values (regression).
- When there are **too many unique values**.

⚠️ **Handling unknown values:** Label Encoder does **not** handle unknown values (values in test data that weren't seen during `fit`/`fit_transform` on train data) — it will throw an error if this happens.

### 2. One-Hot Encoder

**Definition:** A preprocessing technique that accepts **2D input** (one or more columns) and encodes categorical values by creating **new binary columns** for each unique category.

**When to use?**

- When feature columns have **two or more unique categorical values**.
- Best when there are **fewer unique values** (rule of thumb: ≤ 10) — otherwise it creates too many new columns based on unique values, which increases dimensionality/processing complexity.
- Used only for **feature columns**, not target columns.

**When NOT to use?**

- When there are **many unique values** (creates too many columns).
- (Not typically applied when there's only a single trivial feature column scenario where it isn't warranted.)

**How it works (step by step):**

1. Delete/collect unique values from all the columns.
2. Sort them by ascending order.
3. `fit()` step — creates a new column for each unique value (col-value).
4. `transform()` step — fills in 1s and 0s (one-hot: 1 where that row matches the category, 0 otherwise) based on those unique-value columns.

```python
from sklearn.preprocessing import OneHotEncoder
encoder = OneHotEncoder(handle_unknown='ignore')   # or 'error' (default)
# sparse_output = True/False (default True)

encoder.fit_transform(X_train[['col_name']])   # note: double brackets for 2D input
encoder.transform(X_test[['col_name']])
```

By default, `handle_unknown='error'` — meaning it throws an error for any category seen at transform-time that wasn't present in fit-time data. Setting `handle_unknown='ignore'` allows it to gracefully handle unseen categories (typically encoding them as all-zero).

### 3. Ordinal Encoder

**Definition:** An encoding preprocessing technique that encodes categorical values **based on a specified order** (unlike Label Encoder, which just uses alphabetical order regardless of any real-world ranking).

- Accepts 2D input (one or more columns), like One-Hot Encoder.

**Without specifying an order**, Ordinal Encoder behaves like Label Encoder: it selects unique values from all columns, sorts them in ascending/alphabetical order, and assigns increasing integer codes.

Example (default, no order specified):

| Category | Encoded |
|---|---|
| High School | 0 |
| UG | 1 |
| PG | 2 |
| PhD | 3 |

**With order specified**, you pass the actual real-world ranking, and the encoder respects that order instead of alphabetical order:

```python
from sklearn.preprocessing import OrdinalEncoder
encoder = OrdinalEncoder(categories=[['col1_order_list'], ['col2_order_list']])
encoder.fit_transform(X_train[['col1', 'col2']])
encoder.transform(X_test[['col1', 'col2']])
```

⚠️ If you specify a `categories` order, you must pass the order for **all** the columns being encoded — otherwise it throws an error.

**When to use Ordinal Encoder?**

- When there are **fewer unique values**.
- When the categorical feature column **follows a natural order/ranking** (e.g., Education level: High School < UG < PG < PhD) — use Ordinal Encoder with the order specified.
- Without a specified order, it behaves like Label Encoder.

**When NOT to use?**

- When there are **many unique values**.
- When there is **no meaningful order** among the categories (in that case, One-Hot Encoding is usually more appropriate).

**Handling unknown values:**
```python
encoder = OrdinalEncoder(handle_unknown='error', unknown_value=None)  # 'error' is default
# to allow unknowns, use handle_unknown='use_encoded_value', unknown_value=-1
encoder.transform([['Category_A'], ['Category_G']])
```
We typically use `unknown_value = -1` (not 0), because 0 is usually already assigned to some known category, so we can't reuse it for unknowns; -1 keeps it distinct.

### 4. Target Encoder

**Definition:** An encoding preprocessing technique that encodes categorical feature values **based on the target column** — i.e., it replaces each category with a statistic (like the mean) of the target values associated with that category.

**How it decides the encoded value:**

- If the target column has **continuous** values → it takes the **average (mean)** of the target for each category.
- If the target column has **categorical** values → it takes the **majority class** for each category.

```python
from category_encoders import TargetEncoder
encoder = TargetEncoder()
encoder.fit_transform(X_train, y_train)   # learns the pattern from BOTH X_train and y_train
encoder.transform(X_test)                 # transforms using only X_test (no y_test needed here)
```

**Why does `fit_transform` need both X_train and y_train?** Because Target Encoding needs to learn the relationship/pattern between the categorical feature values and the target column — it computes, for each category, the average (or majority) target value. In `transform()`, we only pass `X_test` because the encoder has already stored/learned this pattern during `fit`, and now just applies (assigns) those learned values to the new data.

**Worked example:**

| col1 | col2 | Target |
|---|---|---|
| S | App | 100 |
| I | App | 200 |
| V | App | 50 |
| V | App | 300 |

Step 1 — Group the values:

| col1 | grouped Target values |
|---|---|
| S | 100, 200 |
| I | ... |
| V | 50, 300 |

Step 2 — `fit()`: find average of each group:

| col1 | avg |
|---|---|
| S | 150 |
| I | 200 |
| V | 175 |

`transform()` then assigns these learned averages to the corresponding rows.

**Important note:** the following method signature pattern (fit_transform/transform) is common across all preprocessing techniques in scikit-learn:
```python
obj_name.fit_transform(X_train)               # or (X_train, y_train) for target encoder
obj_name.fit_transform(X_test)                 # NOT correct — never fit on test data!
obj_name.fit_transform([['values']])           # for encoding a raw list of values
obj_name.fit_transform(X)                      # (rare, only in special cases)

obj_name.transform(X_train)   # (not typical usage — transform is usually for test/new data)
obj_name.transform(X_test)
obj_name.transform([new_input])
```
⚠️ Only ever call `fit()` / `fit_transform()` on the **training** data. Always use `transform()` (never `fit_transform()`) on test data or new incoming data — this prevents **data leakage** and keeps the evaluation on test data honest/unbiased.

⚠️ **Common pitfall (from notes):** If you `fit_transform()` the **test** set separately (instead of just `transform()` using the pattern learned from train), the model will effectively be tested with a mismatched/overridden encoding pattern (the pattern learned from `X_test` overrides what was learned from `X_train`), so some data patterns that the model actually learned during training won't be correctly represented at prediction time — leading to wrong / meaningless predictions, even though no runtime error may occur.

Similarly, when a truly **new/unseen category** appears in test data or new input (a category never seen in train), the number of encoded columns can differ or the value might not have been learned at all — this typically leads to an incorrect (though not necessarily error-throwing) prediction, since the model doesn't have the correct learned pattern for that unseen category.

---

## 2.12 Column Transformer

**Definition:** A ML technique that **combines multiple preprocessing techniques** and executes them **in parallel** (each on its designated set of columns).

- Inside a Column Transformer, we specify only **preprocessing techniques** (scalers/encoders) — not a model/algorithm.
- ⚠️ We should **not** apply the same/one preprocessing technique to **multiple different transformations** inside a single Column Transformer call in a conflicting way — each block should have its own clearly assigned technique and column(s).

```python
from sklearn.compose import ColumnTransformer

preprocessing = ColumnTransformer(
    transformers=[
        ('name_of_the_preprocessing', preprocessing_object, ['col_names']),
        ...
    ],
    remainder='drop'  # or 'passthrough' (optional; default is 'drop')
)
```

- `remainder='drop'` → drops any column not explicitly mentioned inside the transformers list.
- `remainder='passthrough'` → keeps (passes through) any column not explicitly mentioned, unchanged.

**Example:**
```python
preprocessing = ColumnTransformer(
    transformers=[
        ('minmax_scaling', MinMaxScaler(), ['f1', 'f2']),
        ('robust_scaling', RobustScaler(), ['f3', 'f4']),
        ('target_encoder', TargetEncoder(), ['f5', 'f6']),
    ]
)
```

**Nested Pipelines inside Column Transformer:** If a single column (or set of columns) needs **multiple preprocessing techniques applied in sequence** (e.g., scaling then polynomial features), we nest a Pipeline inside the Column Transformer for that particular block:

```python
transformers = [
    ('num_pre', Pipeline(steps=[
        ('scaling', StandardScaler()),
        ('poly', PolynomialFeatures())
    ]), ['num_cols'])
]
```

## 2.13 Pipeline

**Definition:** A Pipeline is a ML technique that combines multiple steps — typically preprocessing step(s) and a model/algorithm — and executes them **one after another (sequentially)**.

```python
from sklearn.pipeline import Pipeline

main_pipeline = Pipeline(steps=[
    ('scaling', StandardScaler()),
    ('model', DecisionTreeRegressor())
])

main_pipeline.fit(X_train, y_train)
```

- We can use a plain Pipeline (like the example above) only when we're applying the **same single preprocessing technique to all feature columns**.
- When **different columns need different preprocessing techniques**, we use a **Column Transformer** instead (or combined with a Pipeline).

**Combining Column Transformer + Pipeline (typical real-world pattern):**
```python
preprocessing = ColumnTransformer(transformers=[
    ('scaling', StandardScaler(), ['num_cols']),
    ('encoding', OneHotEncoder(sparse_output=False, handle_unknown='ignore'), ['cat_cols'])
])

main_pipe = Pipeline(steps=[
    ('pre', preprocessing),
    ('model', DecisionTreeRegressor())
])

main_pipe.fit(X_train, y_train)
```

**When to use plain Pipeline vs Column Transformer + Pipeline:**

1. If the **same** preprocessing step should be applied to **all** feature columns → a simple Pipeline is enough.
2. If **different columns** need **different** preprocessing techniques → use a **Column Transformer**.
3. If, inside the Column Transformer, a **single column (or column group) needs multiple preprocessing steps** applied in sequence → nest another **Pipeline** inside that Column Transformer block for those columns.

---

## Interview Questions — Regression, Metrics, Scaling & Encoding

**Q1. What is Regression and when do you use it?**
A: Regression is a supervised learning technique that learns the relationship between independent (feature) columns and a dependent (target) column in order to predict continuous numerical values. We use regression when the target column has continuous values (e.g., price, score, temperature) rather than categories.

**Q2. What is the difference between Covariance and Correlation?**
A: Covariance shows the direction of the relationship between two columns (positive or negative) but doesn't indicate the strength on a standard scale. Correlation also shows the direction, but additionally normalizes the value to a range (typically -1 to +1), telling us both the direction and the strength of the relationship between two or more columns.

**Q3. How do you decide whether to use Linear Regression on a dataset?**
A: I'd check two things: (1) whether the data is linear — visualized using a scatter plot, where points should roughly follow a straight-line pattern, and (2) whether the features are strongly correlated with the target, checked using a correlation matrix (`df.corr()`). If the data is linear and strongly correlated, Linear Regression is appropriate.

**Q4. What is the equation of a straight line used in Linear Regression, and what do the terms mean?**
A: `y = mx + c`, where `y` is the predicted output, `x` is the input, `m` is the slope (the weight — how much y changes per unit increase in x, indicating the importance of that feature), and `c` is the intercept (the base/initial value of y when x = 0).

**Q5. Why do we split data into train and test sets before training a model?**
A: If we train and evaluate on the same 100% of the data, we can't objectively verify whether the model actually learned useful patterns or just memorized the data — there's no unseen data to validate against. Splitting into train (seen) and test (unseen) data lets us train on one portion and evaluate on data the model has never seen, giving an honest measure of how well it generalizes.

**Q6. Explain the difference between MSE, RMSE, and MAE. When would you use each?**
A: MSE (Mean Squared Error) squares the errors before averaging, which heavily penalizes large errors; it's commonly used during model training and when there are few outliers. RMSE is the square root of MSE, bringing it back to the same unit as the target, and is used for evaluation to check the risk of large errors. MAE (Mean Absolute Error) averages the absolute errors without squaring, so it's less sensitive to outliers, and is preferred for evaluation when the target column has outliers. If RMSE is close to MAE, the model handles the data (including any outliers) well; if RMSE is much higher than MAE, there are likely large errors/outliers the model isn't capturing well.

**Q7. What does the R² score tell you, and what is a good value?**
A: R² score tells us how well the model has captured the overall pattern in the data, i.e., overall model performance, typically ranging from 0 to 1. A value closer to 1 (e.g., 0.8–0.9+) means the model explains most of the variance in the target and is performing well; a low R² (e.g., 0.2) means the model captures very little of the pattern.

**Q8. What is Overfitting and Underfitting? How do you detect them?**
A: Underfitting is when a model is too simple to capture the underlying pattern — it performs poorly on both training and test data (high bias, low variance). Overfitting is when a model is too complex and essentially memorizes the training data — it performs very well on training data but poorly on test data (low bias, high variance). We detect these by comparing train accuracy/score vs test accuracy/score: a big gap (high train, low test) indicates overfitting; low scores on both indicates underfitting.

**Q9. How do you fix an overfitting model?**
A: Common approaches include using Regularization (L1/Lasso, L2/Ridge, or ElasticNet) to penalize large weights, using PCA to reduce dimensionality/multicollinearity, using simpler models or tuning hyperparameters (e.g., limiting tree depth), gathering more training data, or using ensemble techniques like Bagging (e.g., Random Forest) which reduce variance.

**Q10. What is Polynomial Regression, and is it a separate algorithm?**
A: Polynomial Regression is not a separate algorithm — it's a preprocessing technique (via `PolynomialFeatures`) that creates additional engineered features (based on a chosen degree) from the existing features, which are then fed into a standard Linear Regression model. This lets Linear Regression capture non-linear/curved relationships. It's applied only to feature columns, never the target.

**Q11. Why must you use `poly.transform(X_test)` instead of `poly.fit_transform(X_test)`?**
A: `fit` learns the transformation pattern (which polynomial features to generate) from the training data. If we call `fit_transform` again on the test data, it would learn a new/different pattern instead of applying the one learned from training — this causes a mismatch between what the model was trained on and what it's being evaluated on, and can throw errors due to differing feature columns, or silently produce incorrect predictions. We should only ever `fit` on train data, and `transform` (not `fit_transform`) on test/new data.

**Q12. What is Feature Scaling and why is it needed?**
A: Feature scaling is a preprocessing technique that brings all numerical feature columns to a comparable range/scale, so that no single feature dominates the model purely because of its larger numeric magnitude (e.g., Salary in thousands vs Age in tens). It's needed for models sensitive to feature magnitude (like Linear Regression, KNN, SVM) but generally not required for tree-based models.

**Q13. What's the difference between Standard Scaler, Robust Scaler, and Min-Max Scaler?**
A: Standard Scaler uses the Z-score (subtracts mean, divides by standard deviation) and is best when there are few outliers. Robust Scaler uses the median and IQR, making it more resistant/robust to outliers — best when there are many outliers. Min-Max Scaler rescales values into a fixed range (typically 0 to 1) using the min and max values, but is sensitive to outliers since they distort the min/max range.

**Q14. When would you use Label Encoding vs One-Hot Encoding vs Ordinal Encoding?**
A: Label Encoding is used on a single categorical column at a time with few unique values, typically for the target column in classification. One-Hot Encoding is used for feature columns with a small number of unique categories with no inherent order — it creates a new binary column per category. Ordinal Encoding is used when the categorical feature follows a natural order or ranking (e.g., education level) — you explicitly specify the order so the encoding reflects that ranking rather than alphabetical order.

**Q15. What is Target Encoding and when would you use it?**
A: Target Encoding replaces each category in a feature column with a statistic derived from the target column — the mean of the target for continuous targets, or the majority class for categorical targets. It's useful when a categorical feature has many unique values (where One-Hot Encoding would create too many columns), but it requires care to avoid data leakage (it should be fit only on training data).

**Q16. Why is it important to only call `fit`/`fit_transform` on training data, and `transform` on test data?**
A: Calling `fit` learns parameters (mean, std dev, category mappings, etc.) from the data it's given. If we call `fit` (or `fit_transform`) on test data too, the model effectively "sees" information from the test set during preprocessing, which leaks information and gives an overly optimistic, invalid evaluation. We fit exclusively on train data, then apply that exact learned transformation (via `transform`) to the test/unseen data, keeping evaluation honest.

**Q17. What is a Column Transformer, and how is it different from a Pipeline?**
A: A Column Transformer applies different preprocessing techniques to different specified sets of columns, executing them in parallel/side-by-side, and combines the results — it only contains preprocessing steps, not a model. A Pipeline sequentially chains steps together — typically one preprocessing step followed by a model (or a Column Transformer followed by a model) — executing them one after another. Use a plain Pipeline when the same preprocessing applies to all columns; use a Column Transformer when different columns need different preprocessing.

**Q18. What is multicollinearity, and why is it a problem?**
A: Multicollinearity occurs when two or more feature columns are highly correlated with each other. This can confuse the model about which feature is actually contributing to the prediction, inflate coefficient/weight estimates, and lead to overfitting (the model doesn't generalize well). It's commonly addressed using PCA (to reduce redundant/correlated dimensions) or Regularization techniques (like Ridge/L2).
