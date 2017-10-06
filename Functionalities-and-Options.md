We offer several different system options and settings in Zenvisage on the top right panel, which we will describe here.

- Similarity: All of the distance metrics are normalized by the maximum distance so that it fits in the range of 0 and 1, where 1 is the visualization that most resemble the query. This option allows you to select a choice of a distance metric for conducting similarity search.
    - Euclidean (default) : y-invariance? 
    - Segmentation: 
    - DTW: 
    - MVIP: 
- Aggregate: The aggregation function describes how functions 
  - We offer sum, average, and a None option for no aggregation (raw datapoints) along the y axis.
- Cluster Size: Specifies how many clusters to display in the representative trends.
- Number of Results 
- Similarity Cutoff 
- Data Smoothing: 
  - Moving Average
  - Exponential
  - Loess
  - Gaussian
  - Smoothing Constant:  
- Filter Constraint: Specifying a condition used for filtering data used in the system. This is useful if you are interested in a particular subset of the data. All valid operators that could be in a [SQL WHERE clause](https://www.w3schools.com/sql/sql_where.asp) and all data columns (including non-visualized attributes) can be used to specify filter constraints. Other examples include: 
  - Selecting particular objects of interest (e.g. gene="Esrrb")
  - Specifying multiple conditions (e.g. mag>20 AND radius <0.5)
- Input Equation 
e.g. y=x^2

- Consider x-range
- Show original sketch
- Show scatterplot
- Reverse y-axis
