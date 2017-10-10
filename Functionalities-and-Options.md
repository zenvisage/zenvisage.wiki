## Querying capabilities
Zenvisage offers several querying modalities for expressing visual queries: 
- __Sketching__: Sketching a desired pattern as a query, and searching for similar visualizations.
<br><img src="https://imgur.com/e7Jw1Sc.gif"  style="text-align:center; width:500px">
- __Drag-and-drop__: Dragging and dropping a visualization from the result or overview panel, and searching for similar visualizations.
<br><img src="https://imgur.com/RP8Qhm5.gif"  style="text-align:center; width:500px">
- __Pattern Loading__: Loading the raw x,y data points depicting a pattern or trend, and searching for matching visualizations.
<br><img src="https://imgur.com/djlVjNu.gif"  style="text-align:center; width:500px">
- __Input Equation__: This function allows you to specify a query pattern using an equation, e.g. y=sin(0.5*x).
<br><img src="https://i.imgur.com/5DjFTjZ.gif"  style="text-align:center; width:500px">

## Option for Filtering and Grouping
- __Filter Constraint__: Applies filtering on the subset of data (defined by Z, X and Y attributes) used for generating visualizations. All valid operators that could be in a [SQL WHERE clause](https://www.w3schools.com/sql/sql_where.asp) and all data columns (including non-visualized attributes) can be used to specify filter constraints. Other examples include: 
  - Selecting particular objects of interest (e.g. gene="Esrrb")
  - Specifying multiple conditions (e.g. mag>20 AND radius <0.5)

- __Dynamic classes__: Using this option, users can dynamically create new classes (in other words, new attribues), representing subsets of data formed by applying constraints on one or more existing attributes. These classes can be used as Z axes for generating visualizations. More details on how to create and use dynamic classes in zenvisage can be found [here](https://github.com/zenvisage/zenvisage/wiki/Dynamic-Class-Creation). 


## Options for Matching Visualizations
- __Similarity__: This option allows you to select a distance metric or measure for matching visualizations.
    - __Euclidean__ (default):  Computes point-to-point distance between two visualizations using L2-norm.
    - __Segmentation__:  Smooths the visualization using one or more disjoint line-segments, and calculates the distance between the line-segments across the two visualizations. It is more robust to noise.
    - __DTW__:  Allows many-to-one point comparisons across the two visualizations; in other words, it aligns the points across two trends by warping the time axis iteratively until an optimal match (depicted in the figure below). It is good for matching two visualizations by their overall shape, instead of doing point-to-point comparisons along the x-axis.
<br><img src="https://upload.wikimedia.org/wikipedia/commons/a/ab/Dynamic_time_warping.png"  style="text-align:center; width:225px">
    - __MVIP__: Calculates the distance between only the visually important points (e.g., maximas and minimas) in the two visualizations. Visually important points represent the global or coarse trends of two visualizations. MVIP, like Segmentation, is more robust to noise as compared as compared to Euclidean, as well as helps in matching visualizations by their overall shape like DTW. However, MVIP is much faster than both Segmentation and DTW.

In addition to selecting one of distance measures, users can also use __Consider x-range__ to tell whether they want to consider x-range while matching.

 __Consider x-range__: Queries, by default, find patterns that happen at similar x ranges. When turned off, the location of the pattern along the x-axis will not affect pattern search. For example, you might be interested in looking for peaks in your time series, independent of whether the peak occurred in September or March. 


## Options for Data smoothing
Noise within data often adversely affect the pattern matching. In order to address this, zenvisage supports various smoothing options to capture important features in the trend while reducing the noise. The basic idea behind smoothing is to approximate or modify each value based on their neighbouring values within a small window.

Users can select one of the supported smoothing methods from the drop-down menu, as well as choose the right granularity or amount of smoothing using the “smoothing constant” slider. We, now, briefly describe the supported smoothing methods:

<br><img src="https://i.imgur.com/oiFpFAj.gif"  style="text-align:center; width:225px">
  - Moving Average: Takes an equally-weighted average of neighbouring points that lie in a specified window. The smoothing constant determines the size of this boxed window.
  - Exponential: Assigns exponentially decreasing weights to points further away from the point being smoothed. The decrease in weights depends on the smoothing parameter. 
<br><img src="https://wikimedia.org/api/rest_v1/media/math/render/svg/0248d7cdd017b01a3c1d29d857915f1e7a2eac04"  style="text-align:center; width:225px">
  - Gaussian: Applies Gaussian convolution over the pattern, the width of the Gaussian is specified by the smoothing constant.
  - Loess: Locally fits a line using regression over small subsets of data. More specifically, for every point, Loess looks at a small percentage of its neighbouring points, fits a line over them, and then predicts the smoothed value for point under consideration using the slope and intercept of the fitted line.  This tends to work well on densely sampled dataset, but can take a while to run.

## Options for Display
The following are display settings for the displayed visualizations:
- __Show original sketch__: Shows the original query pattern as a pale green line on top of the visualization results, checked by default.
- __Show scatterplot__: Showing the raw data points as a scatterplot.
- __Reverse y-axis__: Flipping the y-axis of all visualizations. 
Here is an example showing what these plotting changes look like:
<br><img src="https://i.imgur.com/u2ld9ss.png"  style="text-align:center; width:300px">

## Export to CSV or PNG
You can export each visualization as an image by double-clicking on it. We also support exporting the query result, representative and outlier patterns as csv files through the &#10515; button. Zenvisage offer the following download options : 
   - Choice of the number of results to download.
   - Enforcing a minimum similarity threshold of downloaded output.
   - Option to only export the y data. If unchecked, two data files would be download corresponding to the x and y-axis data. This option should be unchecked if your data has the same x-axis across all visualizations.
   - Option to include the x and y values of the query pattern as the first row in the downloaded data for future reference.
   - Option to download all data and their similarity scores. Clustering results download all data by default.
For the query and outlier results, the csv contains the Category axis in the first column, the similarity score in the second column, and the remaining column is populated with the x or y values, with filenames as <attribute name>.csv. For the cluster downloads, all data are downloaded with the first column as the cluster label (i.e. whether this visualization belongs to cluster #1 or cluster #5), with filename representative_<attribute name>.csv.

## Other System Settings
- __Aggregate__: The aggregation function describes how data is aggregated along the y-axis. We offer sum, average, and a None option for no aggregation (raw data points) along the y-axis.
- __Cluster Size__: KMeans clustering is used for identifying representative trends of the whole dataset. This option specifies the number of clusters to be displayed in the representative trends
- __Number of Results__: Specifies the number of results to be displayed in the query results panel.
- __Similarity Cutoff__: Specifies the minimum similarity score for a visualization to be displayed in the query results panel.
