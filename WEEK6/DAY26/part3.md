# 3. Classification

## 3.1 What is a Classification Algorithm?

Classification is a supervised learning technique which predicts **categorical values** (discrete class labels) rather than continuous numbers.

**Examples:**

1. **Email spam detection** — classification algorithm predicts: Spam / Not Spam.
2. **Sentiment analysis** — classification algorithm predicts: Positive / Negative / Neutral.

**How to choose between Regression and Classification algorithms?**

- If the target column values are **continuous** → use a **Regression** algorithm.
- If the target column values are **categorical** → use a **Classification** algorithm.

---

## 3.2 Logistic Regression

Despite the name "Regression," Logistic Regression is a **supervised learning algorithm** that comes under (is related to) regression mathematically, but is **used for classification scenarios**.

**Why the name "Logistic"?**
The term "logistic" refers to the **sigmoid function**. The sigmoid function is used to output binary class labels (i.e., the target column's values are used to classify).

**Sigmoid function follows an "S-curve" pattern:**

$$ p = \frac{1}{1 + e^{-z}} $$

This formula outputs a value between **0 and 1**.

Internally, before applying sigmoid, the regression formula is used to compute `z`:
$$ z = w_0 + w_1 x_1 + w_2 x_2 + \dots $$

(i.e., the same linear combination of weights and inputs as in linear regression), and then this `z` is passed through the sigmoid function to "squash" it into the 0–1 probability range.

- If the sigmoid output ≥ 0.5 → classified as class **1**.
- If the sigmoid output < 0.5 → classified as class **0**.

**Why not use plain Linear Regression for classification?**
If we used Linear Regression directly for a classification scenario, we would not get outputs strictly bounded between 0 and 1 — because Linear Regression's output keeps increasing/decreasing without limit as x increases/decreases (it's not "capped"/bounded). It is designed to predict continuous values, and its values are not forced into the 0–1 range needed to represent a class probability/threshold. This is why we should not use plain Linear Regression for classification scenarios.

### Techniques Logistic Regression uses internally:

1. **Loss Function**
2. **Cost Function**
3. **Sigmoid Function**
4. **Regularization techniques** (L1, L2, Elastic Net)
5. **Gradient Descent**

1. **Loss Function** — measures the error **per individual record** (one data point at a time).
2. **Cost Function** — measures the **overall** mistakes of the model across all records combined; internally, Logistic Regression uses **Log Loss** (log-loss / binary cross-entropy) as its cost function.
3. **Sigmoid Function** — classifies binary class labels by converting the raw score `z` into a probability between 0 and 1.
4. **Regularization** — an ML technique that helps reduce variance (overfitting) with the help of penalties (L1, L2, Elastic Net).

---

## 3.3 Gradient Descent

**How are weights calculated in Linear/Logistic Regression?**
Unlike some fixed-formula approaches, weights here are found using **Gradient Descent** — there's no single fixed formula; it's an iterative optimization process.

**Steps:**

1. First, weights are **randomly initialized** (typically between 0 and 0.5).
2. Then, with the help of Gradient Descent, the algorithm iteratively finds the **best weights** — it takes multiple iterations to converge on optimal weights that minimize the cost function.

**Where is Gradient Descent used in ML?**

- **Logistic Regression** internally uses Gradient Descent to find the best weights.
- **Extreme Gradient Boosting (XGBoost)** uses Gradient Descent to find the best weights.
- **Regularization techniques** use Gradient Descent to find the best weights while also reducing variance.

**Steps of how weights are optimized (in classification, using Gradient Descent):**

1. Randomly assign initial weights.
2. Use the sigmoid function to get confidence scores (probabilities).
3. Use the Cost function (log-loss) to measure error — compare actual vs predicted (confidence scores) to compute overall error/cost.
4. Add penalties (regularization) to reduce/correct model mistakes and reduce variance.
5. Gradient Descent optimizes/updates the weights iteratively to minimize this cost, converging on the best weights.

---

## 3.4 Regularization

**Definition:** Regularization is a ML technique that helps reduce variance (i.e., correct model mistakes / avoid overfitting) with the help of **penalties**.

Types: **L1 (Lasso)**, **L2 (Ridge)**, **Elastic Net** (= L1 + L2 combined).

### L1 Regularization (Lasso)

- Used when we have **more features**.
- It **selects only the important features**, by pushing the weights of unimportant features **towards zero, and even exactly to zero**.
- If a weight becomes exactly zero, it means that feature is considered **not important** (effectively removed from the model).

**When to use Lasso:**

1. When we have a large number of features.
2. For sentence-based / text classification scenarios (e.g., NLP tasks with many sparse features).

**Example:**
```
m1 = 0, m2 = 5, c = 10
y = m1*x1 + m2*x2 + c
x1 = 5 (weight is 0 -> not important)
x2 = 6 -> y = 0*5 + 5*6 + 10 (x2's weight of 5 is "important")
```
Since `m1 = 0`, feature `x1` contributes nothing to the prediction — Lasso has effectively determined `x1` is not important, keeping only `x2`.

### L2 Regularization (Ridge)

- A regularization penalty that keeps **all** the columns/features, by **shrinking** the weights (forcing them smaller) — but it **never pushes weights exactly to zero** (unlike L1).

**When to use Ridge:**

1. When **all** the feature columns are important (we don't want to eliminate any).
2. When the **multicollinearity** problem occurs (highly correlated features) — Ridge helps stabilize the model in this case.

### Elastic Net

- A regularization penalty that uses **both L1 and L2** together.
- It selects important features (like L1) **and** also handles the multicollinearity problem (like L2).
- Uses an **L1 ratio** parameter to decide what percentage of the penalty goes to L1 vs L2 (e.g., `l1_ratio = 0.3` means 30% L1, 70% L2).

**When to use Elastic Net:**

1. When we have many features **and**
2. When the multicollinearity problem occurs.

### Gradient Descent — summary of use in ML

- **Definition:** Gradient Descent is an optimization technique used to find the best weights.
- Used internally by: Logistic Regression (finding best weights), XGBoost (finding best weights), and Regularization techniques (finding best weights while reducing variance).

---

## 3.5 Generalization

**Definition:** Generalization is the ability of a trained model to perform well on **new, unseen data**, not only on the data used during training.

### How to check generalization

- A model is trained on **training data** and evaluated on separate **test data**.
- Similar, strong training and test scores usually indicate a **good fit**.
- A very high training score but a much lower test score indicates **overfitting**: the model memorized the training data instead of learning the general pattern.
- Low training and test scores indicate **underfitting**: the model is too simple to learn the pattern.

### How to improve generalization

1. Use a proper train/test split or cross-validation.
2. Apply regularization such as L1, L2, or Elastic Net.
3. Reduce model complexity, for example by limiting tree depth.
4. Collect more representative training data when possible.
5. Prevent data leakage by fitting preprocessing steps only on the training data.

---

## 3.6 Classification Metrics

Overview list:

1. **Confusion Matrix**
2. **Precision Score**
3. **Recall Score**
4. **F1-Score**
5. **Accuracy Score**

### 1. Confusion Matrix

**Definition:** A classification metric that tells us, out of all samples, how many samples are **correctly** and **wrongly** predicted, broken down by class labels.

**Structure (binary classification, labels 0 and 1):**

|  | Predicted 0 | Predicted 1 |
|---|---|---|
| **Actual 0** | TN (True Negative) | FP (False Positive) |
| **Actual 1** | FN (False Negative) | TP (True Positive) |

**Worked example (from notes):**
Total = 1000 samples; Actual Positive (1) = 700, Actual Negative (0) = 300.

|  | Predicted 0 | Predicted 1 |
|---|---|---|
| Actual 0 (300) | 100 (TN) | 200 (FP) |
| Actual 1 (700) | 500 (FN) | 200 (TP) |

**Interpretation:** Out of 300 actual negatives, only 100 were correctly predicted negative. Out of 700 actual positives, only 200 were correctly predicted positive, and 500 were wrongly predicted as negative — so the model is performing poorly here (many false negatives).

**Another example (spam detection):** Total = 500; Spam = 400, Not Spam = 100.

|  | Predicted 0 | Predicted 1 |
|---|---|---|
| Actual 0 (Spam=400) | 70 | 20 |
| Actual 1 (Not Spam=100) | 100 | 350 |

(model performance is good in this case since most predictions align with actual labels)

**Key rates:**

- **True Negative rate:** correctly predicted negatives → e.g., `100/1000 = 33%` were correctly predicted as negative.
- **False Negative:** actual positives wrongly predicted as negative → e.g., `500/700 ≈ 71%` (from the first worked example — a high FN rate is bad).

**Syntax:**
```python
from sklearn.metrics import confusion_matrix
confusion_matrix(y_train, y_pred_train)   # on train data
confusion_matrix(y_test, y_pred_test)     # on test data
```

### 2. Precision Score

**Definition:** A classification metric that tells, **out of all the predicted values (for a class)**, how many percent of the values were **correctly** predicted as that class.

**Precision for the positive label:**
$$ Precision = \frac{TP}{TP + FP} $$
"Out of all the predicted positive labels, how many percent are correctly predicted as positive."

**Precision for the negative label:**
$$ Precision_{negative} = \frac{TN}{TN + FN} $$
"Out of all the predicted negative labels, how many percent are correctly predicted as negative."

**Example conclusions (from notes):**

1. Out of all predicted positive labels (400), 75% of samples are correctly predicted as positive.
2. Out of all predicted spam labels (320), 93% of samples are correctly predicted as spam.
3. Out of all predicted negative labels (600), 15% of samples are correctly predicted as negative.
4. Out of all predicted "Not Spam" labels (180), 44% of samples are correctly predicted as "Not Spam".

```python
from sklearn.metrics import precision_score
precision_score(y_train, y_pred_train)    # pos_label = 1 by default
precision_score(y_test, y_pred_test)
```

### 3. Recall Score

**Definition:** A classification metric that tells, **out of all the actual values (for a class)**, how many percent were **correctly** predicted.

**Recall for the negative label:**
$$ Recall_{negative} = \frac{TN}{TN + FP} $$
"Out of all the actual negative labels, how many percent are correctly predicted as negative."

**Recall for the positive label:**
$$ Recall_{positive} = \frac{TP}{TP + FN} $$

**Example conclusions:**

1. Out of all actual negative values (300), 33% of values are correctly predicted as negative.
2. Out of all actual positive values (700), 28% of values are correctly predicted as positive.
3. Out of all actual "Not Spam" values (100), 80% of values are correctly predicted as "Not Spam".
4. Out of all actual "Spam" values (400), 75% of values are correctly predicted as spam.

### 4. Accuracy Score

**Definition:** A classification metric that tells, out of all samples, how many samples were **correctly predicted overall** (regardless of class).

$$ Accuracy = \frac{TN + TP}{TN + FN + TP + FP} $$

**When NOT to use Accuracy:** We should **not** use Accuracy when we have an **imbalanced dataset**, because the model might give a misleading, overly optimistic conclusion.

**Example (imbalanced data — cancer detection):**

- Not Cancer = 1000, Cancer = 200.
- If model predicts "Not Cancer" for everyone: Not Cancer correctly predicted = 1000 (100%), Cancer correctly predicted = 0 (0%).
- Overall Accuracy ≈ (1000+0)/(1000+200) ≈ 83% — looks decent!
- **But** the class labels are imbalanced: the model is actually failing completely (0%) at detecting the minority (Cancer) class, even though it's predicting "not having cancer" for someone who actually has cancer — a dangerous failure mode hidden by a high overall accuracy score.

**When to use Accuracy:** Use Accuracy Score only for a **balanced dataset** (roughly equal class distribution).

### 5. F1-Score

**Definition:** A classification metric that **balances both Precision and Recall**; we use this especially for **imbalanced datasets**.

$$ F1_{negative} = \frac{2 \times Precision_{neg} \times Recall_{neg}}{Precision_{neg} + Recall_{neg}} $$

$$ F1_{positive} = \frac{2 \times Precision_{pos} \times Recall_{pos}}{Precision_{pos} + Recall_{pos}} $$

If either Precision or Recall is 0 (or very low) for a class, the F1-score for that class will also be very low/0, correctly reflecting poor performance for that class — even if overall accuracy looks fine.

**Syntax reminder for train/test evaluation:**
```python
# Train data
confusion_matrix(y_train, y_pred_train)
precision_score(y_train, y_pred_train)

# Test data
confusion_matrix(y_test, y_pred_test)
precision_score(y_test, y_pred_test)
```

---

## Interview Questions — Logistic Regression, Regularization & Classification Metrics

**Q1. Why is Logistic Regression called "Regression" even though it's used for classification?**
A: The name comes from the fact that it uses a regression-style linear combination of weights and inputs (`z = w0 + w1x1 + w2x2 + ...`) internally, similar to Linear Regression. However, this raw score `z` is passed through the sigmoid function, which converts it into a probability (0 to 1), which is then thresholded to produce a class label — making it a classification algorithm despite its "regression" name and internal machinery.

**Q2. What is the Sigmoid function, and why is it used?**
A: The sigmoid function is `p = 1 / (1 + e^(-z))`. It converts any real-valued input `z` into a value strictly between 0 and 1, following an S-shaped curve. This is used in Logistic Regression to convert the raw linear score into a probability, which can then be thresholded (commonly at 0.5) to classify the observation into one of two classes.

**Q3. Why can't we use plain Linear Regression for a classification problem?**
A: Linear Regression's predicted output is unbounded — it can be any real number based on the input, and doesn't naturally restrict itself to a 0–1 range needed to represent class probabilities. This makes it unsuitable for producing a class decision boundary/probability directly, which is why Logistic Regression uses the sigmoid function to bound the output appropriately.

**Q4. What's the difference between a Loss function and a Cost function?**
A: A Loss function measures the error for a single individual record/prediction. A Cost function measures the overall/aggregate error across all records in the dataset (e.g., the average loss). In Logistic Regression, the cost function used internally is Log Loss (log-loss/binary cross-entropy).

**Q5. How are the weights (coefficients) found in Logistic Regression?**
A: There's no closed-form fixed formula (unlike simple covariance/variance based slope in linear regression with one feature) — weights are randomly initialized first, and then Gradient Descent is used to iteratively adjust them to minimize the cost function (log-loss) over multiple iterations, converging to the best weights.

**Q6. Explain the difference between L1 (Lasso), L2 (Ridge), and Elastic Net regularization.**
A: L1 (Lasso) regularization shrinks less important feature weights all the way to exactly zero, effectively performing feature selection — useful when you have many features and want to identify only the important ones. L2 (Ridge) regularization shrinks all weights toward smaller values but never exactly to zero, keeping all features in the model — useful when all features are considered important, or to address multicollinearity. Elastic Net combines both L1 and L2 (using an `l1_ratio` to balance them), useful when you have many features and multicollinearity is also a concern.

**Q7. When would you choose Ridge over Lasso?**
A: Choose Ridge when you believe all features are meaningfully contributing to the prediction and you don't want to eliminate any of them, or when multicollinearity (high correlation between features) is a problem, since Ridge is effective at stabilizing coefficient estimates in that scenario.

**Q8. What is a Confusion Matrix, and what do TP, TN, FP, FN mean?**
A: A Confusion Matrix is a table that summarizes classification results by comparing actual vs predicted class labels. TP (True Positive) = correctly predicted positive; TN (True Negative) = correctly predicted negative; FP (False Positive) = actual negative but predicted positive (Type I error); FN (False Negative) = actual positive but predicted negative (Type II error).

**Q9. What's the difference between Precision and Recall?**
A: Precision answers: "Out of everything the model predicted as positive, how many were actually positive?" (TP / (TP+FP)). Recall answers: "Out of everything that is actually positive, how many did the model correctly identify?" (TP / (TP+FN)). Precision focuses on the correctness of positive predictions; Recall focuses on how completely the model catches all actual positives.

**Q10. When would you prioritize Recall over Precision, or vice versa? Give an example.**
A: We prioritize Recall when missing a positive case (false negative) is very costly — e.g., in disease/cancer detection, missing an actual positive patient is dangerous, so we want high recall even if it means some false alarms (lower precision). We prioritize Precision when a false positive is costly — e.g., in spam detection, wrongly marking an important email as spam (false positive) is worse than letting a spam email through occasionally, so we want high precision.

**Q11. Why shouldn't Accuracy be used for an imbalanced dataset? Give an example.**
A: On an imbalanced dataset, a naive model that always predicts the majority class can achieve very high accuracy while completely failing on the minority class. For example, in a cancer dataset with 1000 "Not Cancer" and 200 "Cancer" cases, a model that always predicts "Not Cancer" gets ~83% accuracy but 0% detection rate for actual cancer cases — a dangerously misleading result that Accuracy alone hides.

**Q12. What is F1-Score, and why is it useful for imbalanced datasets?**
A: F1-Score is the harmonic mean of Precision and Recall, balancing both metrics into a single score. It's especially useful for imbalanced datasets because it will be low if either Precision or Recall is poor — so a model can't "hide" a bad Recall (or Precision) behind a deceptively high Accuracy; F1 forces a genuine balance between correctly identifying positives and not over-predicting them.

**Q13. What technique(s) does Logistic Regression use internally, end to end?**
A: It computes a raw linear score using weights and inputs, passes that through the sigmoid function to get a probability, measures error per record using a loss function and overall error using a cost function (log-loss), optionally applies regularization (L1/L2/Elastic Net) to control overfitting, and uses Gradient Descent to iteratively find the weights that minimize the cost function.
