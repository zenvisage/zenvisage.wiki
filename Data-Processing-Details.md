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

# Step 3: Data Smoothing
* Code: [SmoothingUtil::applySmoothing](https://github.com/zenvisage/zenvisage/blob/v3.0/src/main/java/edu/uiuc/zenvisage/service/SmoothingUtil.java#L20)
* Params: Data Smoothing, Smoothing Constant
* We perform data smoothing on the data in the visual component depending on the given smoothing parameter from the frontend (none by default). Zenvisage currently supports Moving Average, Gaussian, Exponential, and Loess Smoothing. To add your own smoothing functionality, add a case inside `applySmoothing` and a private function to perform the smoothing in `SmoothingUtil.java`.
* We set the `window size` as the x-axis range multiplied by the user-given smoothing constant. Then smoothing function is applied to each sliding window.
* Example: `data smoothing = 'Moving Average', smoothing constant = 0.5, x-axis in [1,12]. Then apply 'Moving Average' to data[8] using data[5],data[6],data[7],data[8],data[9],data[10].`
* Note that to ensure equal matching, we also apply data smoothing to the interpolated pattern query (described next).


# Step 4 : Interpolation to Ensure Pattern & Viz Data Equal-Length
* Code: [DataReformation::getInterpolatedData](https://github.com/zenvisage/zenvisage/blob/v3.0/src/main/java/edu/uiuc/zenvisage/service/utility/DataReformation.java#L161)

* Params: Sketch Pad, Input Equation
* Since the pattern query often consists of only a discrete set of points that may be different from the number of datapoints in the actual data, we need to interpolate the values in the pattern query in order to perform the distrance computation (which requires input vectors with equal length). The data interpolation is done for pattern queries and sketched data, the input equation draws the sketch pad programmatically.
* We interpolate an estimation y for the datapoint a given y0 value using a linear interpolation: 
![](https://wikimedia.org/api/rest_v1/media/math/render/svg/8cd1838ecabafa019029fe20e05265378d042e16)
* Example: `If range of x-axis of sketch pad is [1,11], then the interpolate points are [1, 1.1, 1.2, ... , 11], and y-value is estimated by estimated_y[1.1] = y[1] + (1.1 - 1) * ((y[2] - y[1]) / (x[2] - x[1]))`
* The default number of interpolate point is 100. 

# Step 5 : Normalization
* Code: [LinearNormalization::normalize](https://github.com/zenvisage/zenvisage/blob/v3.0/src/main/java/edu/uiuc/zenvisage/service/utility/LinearNormalization.java#L12)
* To normalize the visualization and pattern data to the range of [0,1], we perform normalization on the data on the y-values.
* The default method is linear normalization. 
`y[i] = (y[i] - min(y)) / (max(y) - min(y)) * 100`
* To add your own custom normalization function, create a custom normalization class inside `zenvisage/service/utility/` (see [ZScore.java](https://github.com/zenvisage/zenvisage/blob/bbdbfa7c58fc6efc0a7b9785b6624aeeed78935e/src/main/java/edu/uiuc/zenvisage/service/utility/Zscore.java) as an example). We currently don't support changing normalization on the frontend, you can manually change `this.distanceNormalized` in `src/main/webapp/js/query.js` to the string corresponding to the normalization function. By default, it is set as `this.distanceNormalized = "linear"`.

# Step 6 : Compute Similarity Score
* Code: [Similarity::compute](https://github.com/zenvisage/zenvisage/blob/v3.0/src/main/java/edu/uiuc/zenvisage/service/Similarity.java#L69)
* Params: Similarity Metric
* Calculate similarity score for each visualization using similarity metric and sort the scores. The score is the distance between the vector of interpolated y-value of pattern query and the visualization.
* Example: `The vector of interpolated y-value of pattern query is [y_1, ... y_100], and for the visualization data it's [z_1, ... z_100]. The score is the distance between the two vectors`
* The similarity metric can be selected in the frontend. Zenvisage currently supports Euclidean, Segmentation, DTW and MVIP. To add your own similarity metric, add a custom Java class inside `edu/uiuc/zenvisage/service/distance` that implements the interface `Distance.java`. 

# Step 7 : Create Chart Output and Normalize Similarity Score
* Code: [ChartOutputUtil::chartOutput](https://github.com/zenvisage/zenvisage/blob/v3.0/src/main/java/edu/uiuc/zenvisage/model/ChartOutputUtil.java#L80)
* Params: Number of Results, Similarity Cutoff
* Create chart output for the top-k results, determined by the number of results specified in the frontend. The scores displayed on the frontend is the normalized scores, computed as the similarity score divided by the maximum distance amongst all visualizations in the collection ([code](https://github.com/zenvisage/zenvisage/blob/52bc39d14a8c86167b3f684b74e01957d6007f0b/src/main/java/edu/uiuc/zenvisage/model/ChartOutputUtil.java#L108)). 



Note that the creation for representative and outlier graphs goes through the same data preprocessing steps in creating a matrix of similarity score, except that it uses K-means to find clusters of the data grouped by visualizations. Representative patterns are trends that have the highest number of similar trends and selects one of such pattern in the cluster to be displayed on the frontend. Outlier graphs find those trends that are furthest away from the centers of clusters.
