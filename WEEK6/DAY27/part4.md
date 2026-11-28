# 4. Decision Tree

**Definition:** Decision Tree is a **supervised learning algorithm** used for **both Regression and Classification**.

- It makes predictions by asking a **series of questions** (splitting the data at each step based on feature conditions), navigating down the tree until it reaches a final decision (leaf).

## 4.1 Advantages of Decision Tree

- Handles **non-linear data**.
- Handles **mixed column types** — both categorical and numerical columns.
- **Scaling is not required** for Decision Tree (or other tree-based models).

## 4.2 Disadvantages of Decision Tree

- Not typically recommended for real-time/production use **alone**, because a single Decision Tree can easily **overfit** the data (especially if grown deep without constraints).

## 4.3 How Decision Tree works

**Structure of a tree:**
```
                Feature (Root Node)
               Yes/       \No (always binary split)
          Feature         Feature   <- Internal nodes
         /      \        /      \
     Feature  Feature Feature  Feature
     /   \    /   \    /  \    /   \
  Label Label Label Label Label ... Label (Leaf nodes / Target)
```

- **Root Node** — the very first/topmost feature/question the tree splits on.
- **Internal Node(s)** — intermediate questions/splits inside the tree.
- **Leaf Node** — the final node giving the predicted label/target (also referred to as the terminal node).
- **Split** — the process of dividing a node into further child nodes.
- **Purity / Impurity:**
  - If a node contains samples from a **single class label only** → it is a **pure node**.
  - If a node contains a **mix of class labels** → it is an **impure node**.

**Decision Tree splitting is based on purity/impurity:**

- If a feature column results in an impure (mixed-label) node, the tree continues to split further.
- It keeps splitting a node until it becomes a **pure node** (or another stopping condition, like max depth, is reached).

**Example tree (from notes):**
```
Feature1 (Root Node) -> "Are you going for lunch?"
   -> Feature2 -> "money" -> Internal node
   -> "Get back to work" -> Leaf node

Feature2 -> Feature3 ("veg or non-veg") -> Internal node -> Feature3 -> Internal node
Feature3 leaves -> V.B / C.F / M.B / C.B.B (Leaf nodes)
```

### Key internal parameters of Decision Tree

**(1) Criterion (parameter):**
Used **internally** to select the best split/node. Options:

- **Gini** (Gini Impurity)
- **Entropy**

- **Gini works faster than Entropy**, because Entropy internally uses logarithms (`log`), which are computationally more expensive, while Gini uses simple probability-based calculations.

**(2) Splitter parameter:** `'best'` or `'random'`

- Used to select the best split.
- If features are, e.g., `10, 15, 17, 8, 5.5` — the algorithm:
  1. Takes the unique values from the feature.
  2. Sorts them in ascending order.
  3. Takes the **mid-point values** between consecutive sorted values as candidate split thresholds (e.g., between 5 and 8 → midpoint 6.5; between 8 and 10 → 9; between 10 and 15 → 12.5; between 15 and 17 → 16).
  4. Tests thresholds like `≤ 6.5 / > 6.5`, `≤ 9 / > 9`, `≤ 12.5 / > 12.5`, `≤ 16 / > 16`.

- If `splitter='best'`, it checks **all possible splits** and, with the help of the criterion (Gini/Entropy), selects the **best** split.
- If `splitter='random'`, it **randomly** selects any one split value (faster, but potentially less optimal).

**(3) `max_depth` parameter:** `None` or an integer value.

- By **default**, `max_depth=None`, which controls the depth of the Decision Tree (unrestricted, tree grows until pure or another stopping criterion is hit).
- We typically set this explicitly when we have a large number of feature values / high-dimensional data, to avoid overly deep, overfitting trees.

**(4) `min_samples_split` parameter:** integer value, default = 2.

- Checks that a node contains **at least** this many samples before it's allowed to be split further.

Example:
```
1000 samples (root node) -> 2 < 1000 ✓ valid, split allowed
  -> 100 samples -> 2 < 100 ✓ valid
  -> 900 samples -> 2 < 900 ✓ valid
```

**(5) `min_samples_leaf` parameter:** integer value, default = 1.

- Checks that a **leaf** node contains at least this many samples; ensures a split isn't allowed to create a leaf with too few (e.g., 1) samples if this parameter is set higher.

**(6) `max_features` parameter:** controls how many features are considered when looking for the best split — default considers all features. Useful for adding some randomness / reducing overfitting.

**(7) `random_state` parameter:** ensures reproducibility (same random behavior every run).

**(8) `class_weight` parameter:** used for balancing an imbalanced dataset — assigns different weights to classes so the minority class isn't ignored (default: balanced weighting applied automatically if specified).

**Additional notes on Decision Tree Regressor vs Classifier:**

- For `DecisionTreeRegressor` (used when target is continuous), based on `min_samples_split`/`min_samples_leaf`, the split stops and the leaf node's prediction is set to the (average) value.
- For `DecisionTreeRegressor`, there is **no `class_weight` parameter**, since there are no discrete classes — the target has continuous values.
- The **criterion** works differently for `DecisionTreeRegressor`: it uses metrics like **absolute error** and **squared error** to find the best split (not Gini/Entropy, which only make sense for categorical labels).
- There's no concept of "pure" or "impure" nodes in `DecisionTreeRegressor`, since it's dealing with continuous values rather than discrete labels.

**Hyperparameter Tuning:** Selects the best combination of parameter values automatically, and always returns the best parameter combination found (see GridSearchCV, below).

### Syntax

```python
from sklearn.tree import DecisionTreeClassifier, DecisionTreeRegressor
model = DecisionTreeClassifier(criterion='gini', max_depth=None, min_samples_split=2, min_samples_leaf=1)
model.fit(X_train, y_train)
```

---

# 5. Ensemble Techniques

**Definition:** Ensemble Techniques are ML techniques that use **multiple algorithms/models together** to improve overall model performance (especially when a single model — e.g., a single Decision Tree — is underfitting or overfitting).

There are two broad approaches:

## 5.1 Bagging (Bootstrap Aggregating)

**Definition:** An ensemble technique that uses (by default) **100 Decision Trees**, and trains them **in parallel**; each tree is trained **independently** of the others.

- Used when a single Decision Tree **overfits**.
- **Reduces variance.**

### Random Forest

**Definition:** A supervised learning algorithm that comes under the Bagging ensemble technique; can be used for **both Regression and Classification**.

**How Random Forest works:**

**Step 1:** Creates 100 (default) Decision Trees.

**Step 2:** For each tree, randomly samples data — e.g., 80% or 90% of the original data — for training that particular tree. This is done using a technique called **Bootstrapping** (random sampling **with replacement**), so different trees see different (overlapping but not identical) subsets of data and features.

**Step 3:** Trains all trees **in parallel** — the trees are **independent** of each other (each tree doesn't know about or depend on the others).

**Step 4:** Makes the final prediction by **combining** all individual tree outputs:

- For **Classification** → takes the **majority vote** (mode) among all trees' predicted classes.
- For **Regression** → takes the **average** of all trees' predicted values.

**When to use Random Forest?**

- When a single Decision Tree is **overfitting** — Random Forest reduces variance through averaging/majority voting across many diverse trees.

**When NOT to use Random Forest?**

- If the single Decision Tree is **underfitting**, Random Forest won't help (it doesn't reduce bias significantly).
- For very large datasets — Random Forest can become slow: tree depth and computation increase, requiring more time and resources.

```python
from sklearn.ensemble import RandomForestClassifier, RandomForestRegressor
model = RandomForestClassifier(n_estimators=100)  # n_estimators controls number of trees
```

- `n_estimators` — parameter used to control the number of trees (algorithms) used; default is 100.

## 5.2 Boosting

**Definition:** An ensemble technique that uses **multiple Decision Trees**, used for **both Regression and Classification**.

- We use Boosting when a single Decision Tree is **underfitting**.
- It **reduces bias**.
- Unlike Bagging, in Boosting the trees are executed **sequentially** (one after another) — trees are **dependent** on each other, because each new tree tries to **correct the mistakes of the previous tree** at each step. This progressively reduces the overall error.
- Boosting takes the **entire (full) sample** and executes it sequentially through each tree (unlike Bagging's random sub-sampling per tree).
- For classification: uses **sigmoid** for binary class labels, and **softmax** for multi-class labels, in the output layer to predict class probabilities.
- Works well when we have a **large number of samples**.

### Bagging vs Boosting — Comparison

| Aspect | Bagging | Boosting |
|---|---|---|
| Execution | Trees trained **in parallel** | Trees trained **sequentially** |
| Reduces | **Variance** | **Bias** |
| Sampling | Random samples for each tree (Bootstrapping) | Takes the entire dataset each time |
| Speed | Comparatively faster | Comparatively slower (sequential) |
| Tree dependency | Independent trees | Each tree depends on/corrects the previous one |

### XGBoost (Extreme Gradient Boosting)

**Definition:** XGBoost stands for **Extreme Gradient Boosting** algorithm, which comes under the **Boosting** ensemble technique.

**Techniques used internally by XGBoost:**

- **Regularization** (to reduce variance)
- **Gradient Descent** (to find/assign the best weights)

### How XGBoost works

1. It starts with an initial prediction for every training record (for example, the average target value in regression).
2. It calculates the error between the actual target and the current prediction.
3. It builds a small Decision Tree that learns how to reduce those errors. The tree is guided by the gradient of the loss function, which indicates the direction in which the prediction should improve.
4. It adds the new tree's predictions to the existing model, multiplied by a learning rate so that each update is controlled.
5. It repeats this process sequentially. Each new tree focuses on the remaining errors made by the combined previous trees.
6. It uses regularization and tree constraints such as `max_depth` and `min_child_weight` to prevent the sequence of trees from overfitting.
7. The final prediction is the combined output of all trees: a sum for regression or a converted probability/class prediction for classification.

In short, XGBoost builds many small trees one after another, and each tree improves the previous combined model rather than learning independently.

**Advantages of XGBoost:**

- Scaling techniques are **not required**.
- Handles **missing values** internally.
- Handles **categorical columns** well (though not ideal for very high-cardinality/sentence-based text data).
- Works well with **large datasets**.
- Handles both **high variance and high bias** — because it uses both Regularization (addresses variance) and Gradient Descent-driven sequential error correction (addresses bias).
- Executes **sequentially**, so the trees are **dependent** on each other; each subsequent tree corrects the mistakes of the previous model at each step, progressively reducing error.

```python
from sklearn.ensemble import RandomForestClassifier, RandomForestRegressor
from xgboost import XGBClassifier, XGBRegressor
model = RandomForestClassifier(n_estimators=100)
```

**n_estimators / estimator note:** `n_estimators` controls the number of trees used (algorithm count); `estimator` (in other contexts, e.g., Bagging classifiers) refers to which base algorithm is being used underneath.

---

## 5.3 K-Nearest Neighbors (KNN)

**Definition:** KNN is a **supervised learning algorithm** used for **both Regression and Classification**.

- Uses a **distance formula** to predict the output for a new data point, based on its "nearest neighbors" in the feature space.
- Two common distance metrics used: **Euclidean distance** and **Manhattan distance**.
- KNN is a **lazy algorithm** — during model "training," it doesn't actually build/learn a model; it just **stores** the training data. All the real computation happens at prediction time.

**K — how many neighbors to consider:**
$$ K = \sqrt{n} $$
where `n` = number of samples (a common heuristic/starting point for choosing K).

**Example:**

| Feature 1 | Feature 2 | Target |
|---|---|---|
| 1 | 100 | 100 |
| 15 | 50 | 200 |
| 7 | 25 | 300 |
| 8 | 25 | 400 |
| 9 | 10 | 500 |

For a new input, with `K=3`, KNN stores the data, calculates the distance from the new point to every other point, and finds the **3 nearest neighbors**.

**Euclidean Distance formula:**
$$ d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2} $$

**Worked example steps (from notes):**

1. Calculate distance of the new point from each existing point using the Euclidean formula.
2. Sort the distances in ascending order.
3. Select the top **K** (e.g., K=3) closest points.
4. **For Regression:** take the **average** of the target values of those K nearest neighbors as the prediction. (e.g., neighbor targets 200, 300, 100 → average = (200+300+100)/3 = 200 → final prediction = 200.)
5. **For Classification:** take the **majority** class label among the K nearest neighbors as the final prediction.

**Manhattan Distance:** Used when the data is very **complex / high-dimensional** (more feature columns) — Manhattan distance can be more appropriate/stable than Euclidean distance in high-dimensional spaces.

```python
from sklearn.neighbors import KNeighborsClassifier, KNeighborsRegressor
model = KNeighborsClassifier(n_neighbors=3)
```

---

## 5.4 Hyperparameter Tuning — GridSearchCV

**Definition:** GridSearchCV is a **hyperparameter tuning technique** which balances both **bias and variance** by selecting the **best parameter values**, using **cross-validation**.

- It tries **all possible combinations** of the given parameter values, and whichever combination performs best (based on the chosen scoring metric) is **selected**.

### Syntax

```python
from sklearn.model_selection import GridSearchCV

grid_search_cv = GridSearchCV(
    estimator=DecisionTreeClassifier(),      # or a Pipeline
    param_grid={
        'max_depth': [None, 10, 50, 100],
        'criterion': ['gini', 'entropy']
    },
    cv=5,          # number of cross-validation folds (default = 5)
    n_jobs=-1,     # number of CPU cores to use
    verbose=1,     # amount of logging detail
    scoring='r2'   # or 'f1', 'accuracy', etc.
)
grid_search_cv.fit(X_train, y_train)
```

### Why does GridSearchCV use `fit()` instead of `transform()`?

- `GridSearchCV` is a **model-selection meta-estimator**, not a preprocessing transformer. It uses `fit(X_train, y_train)` to try every hyperparameter combination, train each candidate model on the cross-validation folds, compare their scores, and select the best one.
- The target values `y_train` are required during `fit()` so that every candidate model can learn and be evaluated. `transform()` does not train a model or compare its predictions with target values.
- After fitting, use `predict()` to make predictions with the selected model:

```python
grid_search_cv.fit(X_train, y_train)
y_pred = grid_search_cv.predict(X_test)
```

- `transform()` is used by preprocessing objects such as `StandardScaler` or `OneHotEncoder`. If preprocessing is needed, place it inside a `Pipeline`; then `GridSearchCV.fit()` fits the preprocessing and model correctly inside each cross-validation fold, preventing data leakage.
- Some estimators that support transformation may expose `transform()` through a fitted `GridSearchCV`, but that is optional and is unrelated to hyperparameter search. The search itself always starts with `fit()`.

⚠️ **Note:** If using a Pipeline as the `estimator`, parameter names inside `param_grid` must be **prefixed** with the pipeline step's name (e.g., `'model__max_depth'`).

**How GridSearchCV works internally:**

**Step 1 — Cross-Validation folds:**
It first creates **folds** based on the `cv` value (e.g., `cv=5` splits data into 5 roughly equal parts).

For example, with 10 samples and `cv=5`, it creates 5 folds of 2 samples each:
```
fold1 = 2 samples
fold2 = 2 samples
fold3 = 2 samples
fold4 = 2 samples
fold5 = 2 samples
```

**Step 2 — Rotating Train/Test splits:**
For each cross-validation round, it uses a **different fold as the test set** and the remaining folds as the training set:

| CV round | Train folds | Test fold |
|---|---|---|
| CV-1 | F1, F2, F3, F4 | F5 |
| CV-2 | F1, F3, F4, F5 | F2 |
| CV-3 | F1, F2, F4, F5 | F3 |
| CV-4 | F1, F2, F3, F5 | F4 |
| CV-5 | F2, F3, F4, F5 | F1 |

**Step 3 — All parameter combinations:**
It internally creates every possible combination of the provided parameter grid values. For example, with `max_depth: [None, 10, 50, 100]` and `criterion: ['gini', 'entropy']`, it creates 8 combinations:

| Combination | max_depth | criterion | Mean CV score (example) |
|---|---|---|---|
| 1 | None | gini | 91.6% |
| 2 | None | entropy | — |
| 3 | 10 | gini | — |
| 4 | 10 | entropy | 87.5% / 87.2% |
| 5 | 50 | gini | — |
| 6 | 50 | entropy | 90.7% |
| 7 | 100 | gini | 95.7% |
| 8 | 100 | entropy | 95.7% |

**Step 4 — Evaluate each combination across all folds:**
For **each** combination of parameters, the model is trained and evaluated across **all `cv` folds** (e.g., trained on CV-1's train split, evaluated on CV-1's test split; then CV-2, CV-3, CV-4, CV-5), and the **mean score** across all folds is computed for that combination.

**Step 5 — Select the best:**
This is repeated for every combination in the grid; whichever combination has the **highest mean score** is selected as the best. (If two combinations tie on score, the **first-encountered** combination is selected by default.)

**Retrieving results:**
```python
grid_search_cv.best_estimator_   # the best-performing fitted model
grid_search_cv.best_params_      # the best parameter combination found
grid_search_cv.cv_results_       # full results across all combinations/folds
```

**`n_jobs` parameter:** controls how many CPU cores are used to parallelize training combinations.

- `n_jobs = -1` → uses **all** available CPU cores (e.g., if you have 5 cores, all trainings are distributed across all 5 in parallel).
- `n_jobs = 1` → uses only **1** CPU core (all trainings run one at a time on a single core — slower, but sometimes easier to debug).

```python
import os
os.cpu_count()   # to check the number of CPU cores available
```

**`verbose` parameter:** controls how much information is printed about the internal training process.

- `verbose=0` → no information printed.
- `verbose=1` → basic information (e.g., how many fits are happening).
- `verbose=2` → moderate information.
- `verbose=3` → more detailed information.
- Useful especially when using a single core (`n_jobs=1`), so you can monitor progress; with `n_jobs=-1`, it can be harder to get a clean per-core progress readout since work is distributed across cores.

**Choosing `cv` value:**

- **Small dataset** → higher `cv` value (e.g., 10) is more reliable (more folds, better coverage of the data).
- **Large dataset** → a lower `cv` value (e.g., 3) is often used, to save computation time (default is commonly 5).

**Explaining Bias-Variance trade-off (interview framing):**
"We can balance bias and variance by using techniques like Cross-Validation and GridSearchCV — these help us find the parameter values that give the best overall balance between underfitting (high bias) and overfitting (high variance)."

---

## Interview Questions — Decision Tree, Ensemble Techniques, KNN & GridSearchCV

**Q1. How does a Decision Tree decide where to split?**
A: It uses a criterion — Gini Impurity or Entropy for classification (or squared/absolute error for regression) — to evaluate all possible split points across features and picks the split that results in the "purest" resulting child nodes (i.e., the split that best separates the classes, or best reduces the prediction error for regression).

**Q2. What is the difference between Gini Impurity and Entropy? Why is Gini often preferred?**
A: Both measure the impurity of a node, but Entropy uses logarithmic calculations (based on information theory), while Gini uses simple squared-probability calculations. Gini is computationally faster because it avoids the more expensive log operations that Entropy requires, while in practice both often give similar splitting results.

**Q3. Why is a single Decision Tree prone to overfitting?**
A: If allowed to grow without constraints (e.g., unlimited `max_depth`), a Decision Tree will keep splitting until nodes are pure, effectively memorizing the training data, including its noise — leading to excellent training performance but poor generalization to unseen/test data.

**Q4. What's the difference between Bagging and Boosting?**
A: Bagging trains multiple models (e.g., Decision Trees) independently and in parallel on random bootstrapped samples of the data, then combines their outputs (majority vote for classification, average for regression) — it primarily reduces variance and is used when a base model overfits. Boosting trains models sequentially, where each new model tries to correct the errors of the previous one, and primarily reduces bias — it's used when a base model underfits.

**Q5. How does Random Forest make its final prediction?**
A: It builds many (default 100) Decision Trees, each trained on a different bootstrapped sample of the data. For classification, the final prediction is the majority vote across all trees; for regression, it's the average of all trees' predictions.

**Q6. When would you NOT use Random Forest?**
A: If a single Decision Tree is already underfitting (Random Forest won't fix high bias, since it mainly addresses variance), or if the dataset is very large, since building and evaluating many trees becomes computationally expensive and slow.

**Q7. What makes XGBoost different from a standard Boosting algorithm / Random Forest?**
A: XGBoost (Extreme Gradient Boosting) is a specific, highly optimized boosting implementation that uses Gradient Descent internally to find optimal weights and Regularization to control variance — giving it the ability to address both high bias and high variance. Unlike Random Forest (Bagging, parallel, independent trees), XGBoost trains trees sequentially, where each tree corrects the errors of the previous ones. It also natively handles missing values and doesn't require feature scaling.

**Q8. What is KNN, and why is it called a "lazy" algorithm?**
A: KNN (K-Nearest Neighbors) is a supervised learning algorithm used for both regression and classification, which predicts an output based on the K closest data points (neighbors) to a new input, using a distance metric like Euclidean or Manhattan distance. It's called "lazy" because it doesn't build/learn a model during training — it simply stores the training data, and all the actual computation (finding neighbors, distances) happens only at prediction time.

**Q9. How do you choose the value of K in KNN?**
A: A common heuristic is `K = sqrt(n)`, where n is the number of samples, though the best K is often found via experimentation/cross-validation (e.g., using GridSearchCV) to balance underfitting (K too large — over-smoothed predictions) and overfitting (K too small — too sensitive to noise/outliers).

**Q10. What's the difference between Euclidean and Manhattan distance, and when would you use each?**
A: Euclidean distance measures the straight-line ("as the crow flies") distance between two points, calculated as the square root of the sum of squared differences across dimensions. Manhattan distance measures distance by summing the absolute differences across each dimension (like navigating a grid of city blocks). Euclidean is common for lower-dimensional, continuous data; Manhattan is often preferred for high-dimensional or more complex data, where it can be more robust/stable than Euclidean distance.

**Q11. What is GridSearchCV, and why do we use it?**
A: GridSearchCV is a hyperparameter tuning technique that systematically tries every combination of specified hyperparameter values, evaluates each combination using cross-validation, and returns the combination that performs best on average across the folds. We use it to find the optimal balance between bias and variance (avoiding both underfitting and overfitting) without manually guessing and checking hyperparameters one at a time.

**Q12. Explain how Cross-Validation works inside GridSearchCV.**
A: The data is split into `cv` number of folds (e.g., 5). For each cross-validation round, one fold is held out as the test set and the rest are used for training; this rotates so every fold gets used as the test set exactly once. For each hyperparameter combination, the model is trained and evaluated across all folds, and the average score across folds represents that combination's performance. The combination with the best average score is selected.

**Q13. How do you choose an appropriate `cv` value?**
A: For smaller datasets, a higher `cv` value (e.g., 10) is often used since it gives more reliable estimates by using more train/test splits despite the smaller sample size. For larger datasets, a lower `cv` value (e.g., 3) is usually sufficient and saves significant computation time; 5 is a common default in either case.

**Q14. What do `n_jobs` and `verbose` control in GridSearchCV?**
A: `n_jobs` controls how many CPU cores are used to parallelize the search — `n_jobs=-1` uses all available cores (faster), while `n_jobs=1` uses a single core (slower but sometimes easier to debug). `verbose` controls how much progress/logging information is printed during the search, ranging from 0 (no output) to higher values (increasingly detailed output).
