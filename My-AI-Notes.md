### Model Creation
* Load Data ` data = pd.read_csv(file_location)`
* Inspect Columns, identify relevant features (X), and target (y) `data.columns, data.head(), data.describe()`
* Clean Data, e.g. remove nulls, etc  `data.dropna(axis=0)`
* features = ['col1', 'col2']
* X = DF[features]

### Model Validation
* Prediction Accuracy - It is the measure of Model Quality and represents how close predictions are to actual values.
* Instead of measuring/comparing each and every predicted value, model quality is summarized into a single metric - One such metric is MAE - Mean Absolute Error
* MAE = average(|error - prediction|)