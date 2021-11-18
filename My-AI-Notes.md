## Basic Model Set up and Training
### Set Up Data
* Load Data ` data = pd.read_csv(file_location)`
* Inspect Columns, identify relevant features (X), and target (y) `data.columns, data.head(), data.describe()`
* Clean Data, e.g. remove nulls, etc  `data.dropna(axis=0)`
* Identify features `features = ['col1', 'col2']`
* Get data for relevant features `X = data[features]`
* Get data for target `y = data.targetColumn`

### Model Train/Fit
* Pick a relevant model e.g. `sklearn.tree import DecisionTreeRegressor`
* 

### Model Validation
* Prediction Accuracy - It is the measure of Model Quality and represents how close predictions are to actual values.
* Instead of measuring/comparing each and every predicted value, model quality is summarized into a single metric - One such metric is MAE - Mean Absolute Error
* MAE = average(|error - prediction|)