We offer several different system options and settings in Zenvisage on the top right panel, which we will describe here.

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
- __Data Smoothing__:  When your data is noisy, the visualization pattern can be overwhelmed by noise, which can lead to bad pattern matching. Smoothing tries to capture important features in the data while lessening the noise. Different methods of smoothing are available through the drop-down, and the magnitude of smoothing can be changed through the slider.
  - Moving Average: Simple box average smoothing, which takes an equally-weighted average of neighbouring points that lie in a specified window. The smoothing constant determines the size of this boxed window.
  - Exponential: A second-order smoothing technique based on a tunable smoothing parameter alpha, which assigns exponentially decreasing weights for data farther away from the window of interest. 
<br><img src="https://wikimedia.org/api/rest_v1/media/math/render/svg/0248d7cdd017b01a3c1d29d857915f1e7a2eac04"  style="text-align:center; width:225px">
  - Gaussian: Discrete Gaussian convolution over the pattern, the width of the Gaussian is specified by the smoothing constant.
  - Loess: A non-parametric regression technique that performs a nearest neighbour search, then using a smoothing parameter to determine subsets of data for fitting the smoothed data. This tends to work well on densely sampled dataset and can take a while to run. 
- __Filter Constraint__: Specifying a condition used for filtering data used in the system. This is useful if you are interested in a particular subset of the data. All valid operators that could be in a [SQL WHERE clause](https://www.w3schools.com/sql/sql_where.asp) and all data columns (including non-visualized attributes) can be used to specify filter constraints. Other examples include: 
  - Selecting particular objects of interest (e.g. gene="Esrrb")
  - Specifying multiple conditions (e.g. mag>20 AND radius <0.5)
- __Input Equation__: This function allows you to specify a query pattern using an equation, e.g. y=sin(0.5*x).

<br><img src="https://i.imgur.com/5DjFTjZ.gif"  style="text-align:center; width:500px">

- __Consider x-range__: Queries will find patterns that happen at similar x ranges. When turned off, the location of the pattern along the x-axis will not affect pattern search. For example, you might be interested in looking for peaks in your time series, independent of whether the peak occurred in September or March. 
The following are display settings for the displayed visualizations:
- __Show original sketch__: Shows the original query pattern as a pale green line on top of the visualization results, checked by default.
- __Show scatterplot__: Showing the raw data points as a scatterplot.
- __Reverse y-axis__: Flipping the y-axis of all visualizations. 
Here is an example showing what these plotting changes look like:
<br><img src="https://i.imgur.com/u2ld9ss.png"  style="text-align:center; width:300px">