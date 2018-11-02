# Introduction
This wiki page describes the detail of how similarity search is performed on the raw data. When a pattern query is submitted, we first construct a ZvQuery, which performs a series of data processing described below (Most of the modules for data processing are inside `edu.uiuc.zenvisage.service`, see [ZvMain](https://github.com/zenvisage/zenvisage/blob/v3.0/src/main/java/edu/uiuc/zenvisage/service/ZvMain.java#L621) for the logic for processing pattern queries).
# Step 1: Execute SQL to retreive visualization values from Postgres.
* Code: [SQLQueryExecutor::ZQLQueryEnhanced](https://github.com/zenvisage/zenvisage/blob/v3.0/src/main/java/edu/uiuc/zenvisage/data/remotedb/SQLQueryExecutor.java#L319)
* Params: X-axis, Y-axis, Category, Aggregation, Filter Constraint
* A SQL query is constructed to select x-axis, y-axis, category from the database, and group records by category and x-axis, then order records by x-axis. The selected aggregation function is applied to y-axis at this step. Filter Constraint is also added to the ZQL.
* Example: `SELECT city,month,avg(soldpricepersqft) FROM real_estate GROUP BY city,month ORDER BY month`

# Step 2 : Create a list of VisualComponent to store visualization results.
* Code: [SQLQueryExecutor::executeSQL](https://github.com/zenvisage/zenvisage/blob/v3.0/src/main/java/edu/uiuc/zenvisage/data/remotedb/SQLQueryExecutor.java#L367)
* After retrieving the SQL query results from Postgres, we create a list of visual components to store each query results. This list wrap records in the format of `{category_1={x_1=y_1}, ...}`. 
* Example: `{Owings Mills={1.0=158.1212, 2.0=156.50624, 3.0=157.00546, 4.0=156.00743, 5.0=158.76848, 6.0=159.91148, 7.0=163.07622, 8.0=164.44722, 9.0=164.47598, 10.0=162.51263, 11.0=161.08316, 12.0=160.30064}...}`

# Step 3: Smooth Data
* Code: [SmoothingUtil::applySmoothing](https://github.com/zenvisage/zenvisage/blob/v3.0/src/main/java/edu/uiuc/zenvisage/service/SmoothingUtil.java#L20)
* Params: Data Smoothing, Smoothing Constant
* We perform data smoothing on the data in the visual component depending on the given smoothing parameter from the frontend (none by default). Zenvisage currently supports Moving Average, Gaussian, Exponential, and Loess Smoothing. To add your own smoothing functionality, add a case inside `applySmoothing` and a private function to perform the smoothing in `SmoothingUtil.java`.
* We set the `window size` as the x-axis range multiplied by the user-given smoothing constant. Then smoothing function is applied to each sliding window.
* Example: `data smoothing = 'Moving Average', smoothing constant = 0.5, x-axis in [1,12]. Then apply 'Moving Average' to data[8] using data[5],data[6],data[7],data[8],data[9],data[10].`


# Step 4 : Interpolate Data and Sketch Pad
* Params: Sketch Pad, Input Equation
* Get the y-value to the interpolate points for sketch pad, and estimate the y-value for the data. The default number of interpolate point is 100. The input equation draws the sketch pad programmatically.
* Example: `If range of x-axis of sketch pad is [1,11], then the interpolate points are [1, 1.1, 1.2, ... , 11], and y-value is estimated by estimated_y[1.1] = y[1] + (1.1 - 1) * ((y[2] - y[1]) / (x[2] - x[1]))`
* [Code](https://github.com/zenvisage/zenvisage/blob/v3.0/src/main/java/edu/uiuc/zenvisage/service/utility/DataReformation.java#L61)

# Step 5 : Normalization
* The default method is linear normalization. Normalize the interpolated y-value.
* Example: `y[i] = (y[i] - min(y)) / (max(y) - min(y)) * 100`
* [Code](https://github.com/zenvisage/zenvisage/blob/v3.0/src/main/java/edu/uiuc/zenvisage/service/utility/LinearNormalization.java#L12)

# Step 6 : Score by Distance
* Params: Similarity
* Calculate score for each category using similarity metric and sort the scores. The score is the distance between the vector of interpolated y-value of sketch pad and that of data.
* Example: `The vector of interpolated y-value of sketch pad is [y_1, ... y_100], and for the data it's [z_1, ... z_100]. Then the score is the distance between the two vectors`
* [Code](https://github.com/zenvisage/zenvisage/blob/v3.0/src/main/java/edu/uiuc/zenvisage/service/Similarity.java#L69)

# Step 7 : Create Chart Output
* Params: Number of Results, Similarity Cutoff
* Create chart output for those whose score is higher than the output. And the number of charts should be smaller than the number of results.
* [Code](https://github.com/zenvisage/zenvisage/blob/v3.0/src/main/java/edu/uiuc/zenvisage/model/ChartOutputUtil.java#L80)

# Aside
* The creation for representative and outlier graphs is the same, except that it uses K-means to find clusters of the data grouped by the category. Representative graphs find those trends that have the highest number of similar trends. And outlier graphs find those trends that are furthest away from the centers of clusters.
