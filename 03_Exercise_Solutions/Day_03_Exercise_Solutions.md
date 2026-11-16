# Day 3: ML Pipeline and Bias–Variance
## Exercise Solutions – Instructor Copy

**Dataset:** TabReD Delivery ETA  
**Task:** Regression  
**Metric:** RMSE  
**Companion student notebook:** `Day_03_ML_Pipeline_Student_Practice.ipynb`  
**Companion instructor notebook:** `Day_03_ML_Pipeline_Instructor.ipynb`

> **Instructor use only.** Keep this file in the private instructor repository. Do not place it in the student repository.

---

## 1. Imports and dataset metadata

Run the notebook from the project root.

```python
from pathlib import Path
import json

import numpy as np
import pandas as pd

from sklearn.impute import SimpleImputer
from sklearn.dummy import DummyRegressor
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import mean_squared_error

DATA_DIR = Path("data/TabReD_Delivery_ETA/delivery-eta")

info_path = DATA_DIR / "info.json"
if not info_path.exists():
    raise FileNotFoundError(f"Could not find {info_path}")

with open(info_path, "r", encoding="utf-8") as file:
    dataset_info = json.load(file)

print(json.dumps(dataset_info, indent=4))

assert dataset_info.get("task", {}).get("type") == "regression"
assert dataset_info.get("task", {}).get("score") == "rmse"
```

**Expected interpretation:** `info.json` confirms regression and RMSE scoring. It does not establish the target's business meaning, unit or transformation.

## 2. Load and inspect the arrays

```python
expected_shapes = {
    "x_num": (416451, 221),
    "x_cat": (416451, 1),
    "x_bin": (416451, 1),
    "x_meta": (416451, 2),
    "y": (416451,),
}

arrays = {}
for name, expected_shape in expected_shapes.items():
    file_path = DATA_DIR / f"{name}.npy"
    if not file_path.exists():
        raise FileNotFoundError(f"Missing required file: {file_path}")

    arrays[name] = np.load(file_path, mmap_mode="r", allow_pickle=False)
    print(f"{name:7} | shape={arrays[name].shape!s:18} | dtype={arrays[name].dtype}")

    if arrays[name].shape != expected_shape:
        raise ValueError(
            f"{name} has shape {arrays[name].shape}; expected {expected_shape}"
        )

assert len({array.shape[0] for array in arrays.values()}) == 1

for name in ["x_num", "x_cat", "x_bin", "x_meta", "y"]:
    sample = np.asarray(arrays[name][:5])
    print(f"\n{name} — first five rows/values:")
    print(sample)

target = np.asarray(arrays["y"])
print("\nTarget summary:")
print(pd.Series(target).describe())
print("Target NaN count:", int(np.isnan(target).sum()))
```

Expected array information:

| Array | Shape | Data type |
|---|---:|---|
| `x_num` | (416451, 221) | float32 |
| `x_cat` | (416451, 1) | int64 |
| `x_bin` | (416451, 1) | float32 |
| `x_meta` | (416451, 2) | int64 |
| `y` | (416451,) | float32 |

Do not infer target units from numerical values. `x_cat` is integer-coded but its category mapping is not documented in the inspected metadata. The meaning of `x_meta` is also undocumented.

## 3. Load and validate the official split indices

```python
SPLIT_DIR = DATA_DIR / "splits" / "default"

train_idx = np.load(SPLIT_DIR / "train.npy", allow_pickle=False)
val_idx = np.load(SPLIT_DIR / "val.npy", allow_pickle=False)
test_idx = np.load(SPLIT_DIR / "test.npy", allow_pickle=False)

for name, idx in [
    ("train", train_idx),
    ("validation", val_idx),
    ("test", test_idx),
]:
    print(
        f"{name:10} | records={len(idx):,} "
        f"| min={idx.min():,} | max={idx.max():,}"
    )

n_records = len(arrays["y"])

for name, idx in [
    ("train", train_idx),
    ("validation", val_idx),
    ("test", test_idx),
]:
    assert idx.ndim == 1
    assert np.issubdtype(idx.dtype, np.integer)
    assert idx.min() >= 0
    assert idx.max() < n_records
    assert len(np.unique(idx)) == len(idx)

train_set = set(train_idx.tolist())
val_set = set(val_idx.tolist())
test_set = set(test_idx.tolist())

assert train_set.isdisjoint(val_set)
assert train_set.isdisjoint(test_set)
assert val_set.isdisjoint(test_set)

used_indices = np.concatenate([train_idx, val_idx, test_idx])
unique_used_count = len(np.unique(used_indices))
unused_count = n_records - unique_used_count

print("Index checks passed.")
print(f"Records in arrays: {n_records:,}")
print(f"Records referenced by supplied splits: {unique_used_count:,}")
print(f"Records not referenced by these splits: {unused_count:,}")
```

Expected partition sizes and ranges:

| Partition | Records | Minimum index | Maximum index |
|---|---:|---:|---:|
| Training | 279,415 | 0 | 279,414 |
| Validation | 34,174 | 279,415 | 313,588 |
| Testing | 36,927 | 313,589 | 350,515 |

Expected totals:
- Array rows: **416,451**
- Rows referenced by the supplied partitions: **350,516**
- Rows not referenced by these partitions: **65,935**

Preserve the supplied partitions exactly. Do not create a new random split or assign the unreferenced rows to a partition.

## 4. Prepare the baseline feature matrix

Use `x_num` and `x_bin` only. Exclude `x_cat` until its category encoding is documented, and exclude `x_meta` until its meaning is documented.

```python
X_all = np.concatenate(
    [
        np.asarray(arrays["x_num"], dtype=np.float32),
        np.asarray(arrays["x_bin"], dtype=np.float32),
    ],
    axis=1,
)

y_all = np.asarray(arrays["y"], dtype=np.float32)

print("Feature matrix:", X_all.shape)
print("Target vector:", y_all.shape)

assert X_all.shape == (416451, 222)
assert y_all.shape == (416451,)
assert np.isfinite(y_all).all()

X_train = X_all[train_idx]
y_train = y_all[train_idx]

X_val = X_all[val_idx]
y_val = y_all[val_idx]

X_test = X_all[test_idx]
y_test = y_all[test_idx]

print("Training:", X_train.shape, y_train.shape)
print("Validation:", X_val.shape, y_val.shape)
print("Testing:", X_test.shape, y_test.shape)
```

Expected shapes:

| Partition | X shape | y shape |
|---|---:|---:|
| Training | (279415, 222) | (279415,) |
| Validation | (34174, 222) | (34174,) |
| Testing | (36927, 222) | (36927,) |

## 5. Build and fit the scikit-learn Pipeline

```python
baseline_pipeline = Pipeline(
    steps=[
        ("imputer", SimpleImputer(strategy="median")),
        ("scaler", StandardScaler()),
        ("model", DummyRegressor(strategy="mean")),
    ]
)

baseline_pipeline.fit(X_train, y_train)
print(baseline_pipeline)
```

Explanation:
1. `SimpleImputer` learns median replacement values from the training features.
2. `StandardScaler` learns scaling statistics from the training features.
3. `DummyRegressor(strategy="mean")` learns the mean training target and predicts that same value for every record.

The pipeline is fitted only on training data. Validation and test data are transformed using the training-derived preprocessing parameters.

`DummyRegressor` is a benchmark, not a production delivery model. It does not learn relationships between features and target.

## 6. Calculate training and validation RMSE

```python
def calculate_rmse(y_true, y_pred):
    # Calculate root mean squared error.
    return float(np.sqrt(mean_squared_error(y_true, y_pred)))


train_predictions = baseline_pipeline.predict(X_train)
val_predictions = baseline_pipeline.predict(X_val)

train_rmse = calculate_rmse(y_train, train_predictions)
val_rmse = calculate_rmse(y_val, val_predictions)

results = pd.DataFrame(
    {
        "Partition": ["Training", "Validation"],
        "Records": [len(y_train), len(y_val)],
        "RMSE": [train_rmse, val_rmse],
    }
)

display(results)
```

Do not insert pre-written numerical RMSE values into the training material. Generate the exact scores by running the notebook against the local dataset version.

Expected interpretation:
- Training RMSE measures error on records used to fit the pipeline.
- Validation RMSE measures error on a separate partition not used to fit it.
- A substantially higher validation error can warn that performance may not carry over to unseen records.
- Similar scores do not prove usefulness; both may be poor.
- This `DummyRegressor` cannot demonstrate every overfitting/underfitting pattern.

## 7. Test-set evaluation

```python
test_predictions = baseline_pipeline.predict(X_test)
test_rmse = calculate_rmse(y_test, test_predictions)

print(f"Training RMSE:   {train_rmse:.6f}")
print(f"Validation RMSE: {val_rmse:.6f}")
print(f"Test RMSE:       {test_rmse:.6f}")
```

In a real workflow, training data fit the model, validation data support comparison/tuning, and test data are reserved for final evaluation after choices are complete. Repeatedly using test scores to make modelling decisions weakens the test set's independence.

## 8. Data leakage – expected answers

| Example | Leakage risk? | Explanation |
|---|---|---|
| Fit a scaler on the complete dataset before splitting | Yes | Validation/test feature distributions influence preprocessing. Fit the scaler within a pipeline on training data only. |
| Use a delivery completion timestamp to predict an outcome that must be estimated before delivery | Yes | The timestamp is unavailable at prediction time and reveals post-outcome information. |
| Fit a pipeline on training data, then transform validation data using that fitted pipeline | No, by itself | This is the intended workflow. Validation data are transformed using training-derived parameters without refitting. |
| Repeatedly change the model based on test-set scores | Yes, in the evaluation process | The test set is indirectly used for model selection and is no longer a clean final assessment. |

A pipeline helps control preprocessing leakage. It cannot automatically identify a business-level leakage feature; feature availability at prediction time must still be reviewed.

## 9. Business recommendation – sample answer

> The current workflow establishes a simple benchmark and demonstrates how to keep preprocessing and model fitting within the training partition. The training, validation and test scores provide an initial view of baseline error on the supplied partitions. However, the `DummyRegressor` predicts a constant mean value and does not learn relationships between delivery features and the target. It should not be approved as a production prediction model. Before interpreting RMSE operationally, the team must verify the target definition, unit and any transformation, document feature meanings, and confirm that each feature is available at the intended prediction time. A more capable regression model should then be developed and compared with this baseline using the prescribed validation process, with the test partition reserved for final evaluation.

Accept equivalent answers that distinguish a workflow demonstration from production readiness.

## 10. Knowledge check – suggested answers

**1. What is the difference between training, validation and test data?**

- Training data fit the model and its preprocessing steps.
- Validation data support model comparison and selection.
- Test data are held aside for final evaluation after choices are complete.

**2. What problem does a scikit-learn Pipeline help reduce?**

It keeps preprocessing and modelling steps together. When fitted on training data, transformations learn parameters from that training data and are then applied consistently to validation/test data. This helps reduce preprocessing leakage and inconsistent transformations.

**3. Why is DummyRegressor useful even though it is not a strong predictive model?**

It provides a simple benchmark. A candidate model should demonstrate value beyond a basic strategy such as predicting the training-target mean.

**4. What is overfitting?**

Overfitting occurs when a model fits patterns—including noise or accidental details—in its training data too closely and performs less reliably on unseen data.

**5. What is underfitting?**

Underfitting occurs when a model is too simple or insufficiently trained to capture useful patterns, resulting in poor performance on training and unseen data.

**6. What is data leakage?**

Data leakage occurs when information that would not legitimately be available at prediction time influences model fitting or evaluation, producing an overly optimistic or invalid assessment.

**7. Why should the test partition not be repeatedly used for model selection?**

Repeated decisions based on test results indirectly adapt the modelling process to the test set. The test score becomes less independent and less trustworthy as a final estimate.

## 11. Instructor verification checklist

Before classroom delivery, run both notebooks against the same local dataset copy and verify:

- [ ] `info.json` reports regression and RMSE.
- [ ] All five arrays load and have expected shapes/dtypes.
- [ ] Official default split sizes and index ranges match the inspection report.
- [ ] Index bounds, uniqueness and disjointness checks pass.
- [ ] The 65,935 unreferenced rows remain unassigned.
- [ ] The baseline feature matrix has 222 columns (`x_num` + `x_bin`).
- [ ] `x_cat` and `x_meta` remain excluded until their semantics are documented.
- [ ] The pipeline is fitted only on training data.
- [ ] RMSE values are generated locally and recorded accurately if used in class.
- [ ] No target unit is claimed without authoritative documentation.

---

**Source and scope note:** This solution key follows the Day 3 student practice notebook and completed instructor notebook. It preserves the supplied TabReD metadata and split assumptions. Numerical model scores are intentionally not fabricated; they must be obtained by executing the notebooks against the course dataset.
