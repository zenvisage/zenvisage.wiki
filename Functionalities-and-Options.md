## Querying capabilities
Zenvisage offers several mechanisms and options for you to express your query: 
- __Sketching__: Sketching a desired pattern as a query, and searching for similar visualizations.
<br><img src="https://imgur.com/e7Jw1Sc.gif"  style="text-align:center; width:500px">
- __Drag-and-drop__: Dragging and dropping a visualization from the result or overview panel, and searching for similar visualizations.
<br><img src="https://imgur.com/RP8Qhm5.gif"  style="text-align:center; width:500px">
- __Pattern Loading__: Loading the raw x,y data points depicting a pattern or trend, and searching for matching visualizations.
<br><img src="https://imgur.com/djlVjNu.gif"  style="text-align:center; width:500px">
- __Input Equation__: This function allows you to specify a query pattern using an equation, e.g. y=sin(0.5*x).
<br><img src="https://i.imgur.com/5DjFTjZ.gif"  style="text-align:center; width:500px">
## Data Operations
- __Consider x-range__: Queries, by default, find patterns that happen at similar x ranges. When turned off, the location of the pattern along the x-axis will not affect pattern search. For example, you might be interested in looking for peaks in your time series, independent of whether the peak occurred in September or March. 
- __Filter Constraint__: Specifying a condition used for filtering data used in the system. This is useful if you are interested in a particular subset of the data. All valid operators that could be in a [SQL WHERE clause](https://www.w3schools.com/sql/sql_where.asp) and all data columns (including non-visualized attributes) can be used to specify filter constraints. Other examples include: 
  - Selecting particular objects of interest (e.g. gene="Esrrb")
  - Specifying multiple conditions (e.g. mag>20 AND radius <0.5)

## Display Options
The following are display settings for the displayed visualizations:
- __Show original sketch__: Shows the original query pattern as a pale green line on top of the visualization results, checked by default.
- __Show scatterplot__: Showing the raw data points as a scatterplot.
- __Reverse y-axis__: Flipping the y-axis of all visualizations. 
Here is an example showing what these plotting changes look like:
<br><img src="https://i.imgur.com/u2ld9ss.png"  style="text-align:center; width:300px">

## Export 
You can export each visualization as an image by double-clicking on it. We also support exporting the query result, representative and outlier patterns as csv files through the &#10515; button. Zenvisage offer the following download options : 
   - Choice of the number of results to download.
   - Enforcing a minimum similarity threshold of downloaded output.
   - Option to only export the y data. If unchecked, two data files would be download corresponding to the x and y-axis data. This option should be unchecked if your data has the same x-axis across all visualizations.
   - Option to include the x and y values of the query pattern as the first row in the downloaded data for future reference.
   - Option to download all data and their similarity scores. Clustering results download all data by default.
For the query and outlier results, the csv contains the Category axis in the first column, the similarity score in the second column, and the remaining column is populated with the x or y values, with filenames as <attribute name>.csv. For the cluster downloads, all data are downloaded with the first column as the cluster label (i.e. whether this visualization belongs to cluster #1 or cluster #5), with filename representative_<attribute name>.csv.

## System Settings
We offer several different system options and settings in Zenvisage on the top right panel, described below.
- __Similarity__: All of the distance metrics are normalized by the maximum distance so that it fits in the range of 0 and 1, where 1 is the visualization that most resemble the query. This option allows you to select a choice of a distance metric for conducting similarity search.
    - __Euclidean__ (default): Point-to-point computation of Euclidean (L2-norm) distance.
    - __Segmentation__: Summarizes a trend into major line segments and calculates
the similarity based on the matching of the segments.
    - __DTW__: Measures similarity between two temporal sequences which may vary in speed.
    - __MVIP__: Matches visually important points, which depict the coarse trends, of two time series and uses the mismatch score as the distance.
In short, Euclidean distance compares the straight-line distance between two visualizations whereas the other algorithm tries to take into account shapes or temporal lags by transforming the visualization before calculating the distance, as seen in the figure below. 
<br><img src="https://upload.wikimedia.org/wikipedia/commons/a/ab/Dynamic_time_warping.png"  style="text-align:center; width:225px">

- __Aggregate__: The aggregation function describes how data is aggregated along the y-axis. We offer sum, average, and a None option for no aggregation (raw data points) along the y-axis.
- __Cluster Size__: KMeans clustering is used for identifying representative trends of the whole dataset. This option specifies the number of clusters to be displayed in the representative trends
- __Number of Results__: Specifies the number of results to be displayed in the query results panel.
- __Similarity Cutoff__: Specifies the minimum similarity score for a visualization to be displayed in the query results panel.

## Data Smoothing
When your data is noisy, the visualization pattern can be overwhelmed by noise, which can lead to bad pattern matching. Smoothing tries to capture important features in the data while lessening the noise. Different methods of smoothing are available through the drop-down, and the magnitude of smoothing can be changed through the slider.
<br><img src="https://i.imgur.com/oiFpFAj.gif"  style="text-align:center; width:225px">
  - Moving Average: Simple box average smoothing, which takes an equally-weighted average of neighbouring points that lie in a specified window. The smoothing constant determines the size of this boxed window.
  - Exponential: A second-order smoothing technique based on a tunable smoothing parameter alpha, which assigns exponentially decreasing weights for data farther away from the window of interest. 
<br><img src="https://wikimedia.org/api/rest_v1/media/math/render/svg/0248d7cdd017b01a3c1d29d857915f1e7a2eac04"  style="text-align:center; width:225px">
  - Gaussian: Discrete Gaussian convolution over the pattern, the width of the Gaussian is specified by the smoothing constant.
  - Loess: A non-parametric regression technique that performs a nearest neighbour search, then using a smoothing parameter to determine subsets of data for fitting the smoothed data. This tends to work well on densely sampled dataset and can take a while to run. 
