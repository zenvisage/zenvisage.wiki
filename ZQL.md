ZQL ("zee-quel") is a visual exploration language. ZQL enables users to operate at a high level on collections of visualizations much like one would operate on relational data with SQL. For example, a user may want to filter out all visualizations with a decreasing trend from a collection, or a user may want to retrieve a collection of visualizations which are most similar to a specific visualization. Regardless of the query, ZQL provides a flexible specification mechanism for users to express the desired patterns of interest using a small number of ZQL lines. Overall, ZQL provides users the ability to compose collections of visualizations, filter them, and sort and compare them in various ways.

ZQL has six columns to support the specification of visualizations. We will describe each of them below.
*    **X**
*    **Y**
*    **Z**
*    **Name**
*    **Constraints**
*    **Process**

## X,Y, and Z

The X and Y columns specify the attributes used for the x and y axes. In Table 1, the returned visualization should have ‘year’ for its x-axis and ‘soldprice’ for its y-axis. The user may also specify a collection of values for the X and Y columns if they wish to refer to a collection of visualizations in one ZQL row as one can see in Table 2. In the case that multiple columns contain collections, a Cartesian product is performed, and visualizations for every combination of values is returned. For instance, Table 2 would return the collection of visualizations with specifications: {(X: ‘year’, Y: ‘soldprice’), (X: ‘year’, Y: ‘listingprice’), (X: ‘month’, Y: ‘ soldprice’), (X: ‘month’, Y: ‘ listingprice’)}.

For the Z column, the user can select which subset of the data they wish to construct their visualizations from. ZQL uses the ⟨attribute⟩.⟨attribute-value⟩ notation to denote the selection of data. The query in Table 2 denotes that the user wishes to retrieve the visualization for only California. Collections are allowed for both the attribute and the attribute value in the Z column. Table 1 shows an example of using  * to specify a collection of visualizations, one for each state. A Z column which has a collection over attributes might look like: {‘location’, ‘product’}.* (i.e., a visualization for every location and a visualization for every product). 

### Table 1    
|X|Y|Z|      
|:---|:---|:---|      
|x1<-{'year'}|y1<-{'soldprice'}|z1<-'state'.*|    

### Table 2    
|X|Y|Z|     
|:---|:---|:---|     
|x1<-{'year', 'month'}|y1<-{'soldprice', 'listingprice'}|z1<-'state'.'CA'|    


## Name
The Name column is used to specify the collection of visualizations defined by the values of X, Y, Z columns of each row. The Name can also be used in the Process column to refer to the collection.

In Table 3, the user uses "f1, f2, and *f3" as the Name for the collection of visualizations. The * in front of "f3" signifies that the collection is an output collection; that is, ZQL should return this collection of visualizations to the user. Only one row should have the * to indicate the output collection.

### Table 3.
|**Name**|X|Y|Z|
|:---|:---|:---|:---|
|f1|x1<-{'year'}|y1<-{'soldprice'}|z1<-'state'.*|
|f2|x1|y1|z2<-'city'.*|
|*f3|x1|y1|v2|

## Constraints
The Constraints column allows users to specify constraints on the Z column, such as "state='NY'" as seen in Table 4. Table 4 gives an example of a query which looks at soldprice of state of NY. 

### Table 4.
|**Name**|X|Y|Z|Constraint|
|:---|:---|:---|:---|:---|
|*f1|x1<-{'year'}|y1<-{'soldprice'}|z1<-'state'.*|state='NY'|

## Process
ZQL’s Process column allows users to filter visualizations based on trend and search for similar-looking visualizations. 
Consider the example in Table 5. The first row specifies a visualizations of the soldprice over year for state of NY (f1), the second row assembles the visualizations for soldprice over year for all states (f2), followed by operating (via the Process column) on these two collections to find the top-5 states where the soldprice over year is most different from the state of NY. The third row displays the results of the top-5 states which have the most different trend from state of NY. 

The Process column must be completed following the below syntax.

⟨ **variable** ⟩<-⟨ **argopt** ⟩_⟨ **axvar** ⟩[ ⟨ **limiter** ⟩ ]⟨ **expr** ⟩

*    **argopt**: Either *argmax* or *argmin*. *argmax* returns the largest expression, *argmin* returns the smallest expression.
*    **axvar**:  Refers to the axis variables that is being processed. It can be a single axis variable (eg. {z1}), or at times a cross product of two axis varibles (eg. {z1}x{z2}).
*    **limiter**: Currently supports the number of outputs (eg. k=N, where N is the number of outputs).
*    **expr**: Either DEuclidean or T. DEuclidean(f1,f2) takes two visualizations f1 and f2 and measures the Euclidean distance between the visualizations. T(f) takes a visualization f and returns an ordered list of values measuring the upwards trends of f. The values are larger if the overall trend is upwards and smaller for downwards trends. 

Examples

### Table 5.
|**Name**|X|Y|Z|Constraint|Process|
|:---|:---|:---|:---|:---|:---|
|f1|x1<-{'year'}|y1<-{'soldprice'}|z1<-'state'.'NY'|||

Plot how the soldprice of homes changes yearly in the state of New York    

### Table 6.
|**Name**|X|Y|Z|Constraint|Process|
|:---|:---|:---|:---|:---|:---|
|f1|x1<-{'year'}|y1<-{'soldprice'}|z1<-'state'.'CA'|||
|f2|x1|y1|z1|| v1<-argmin_{z1}[k=7]DEuclidean(f1,f2)|
|*f3|x1|y1|v1|||

Find seven states where the yearly trend of soldprice of homes is similar to the state of California using Euclidean distance as the similarity metric

### Table 7.
|**Name**|X|Y|Z|Constraint|Process|
|:---|:---|:---|:---|:---|:---|
|f1|x1<-{'year','month'}|y1<-{'soldprice','listingprice'}|z1<-'state'.'CA'|||
|f2|x1|y1|z2<-'state'.'NY'||x2,y2<-argmin_{x1,y1}[k=3]DEuclidean(f1,f2)|
|*f3|x2|y2|state.{'NY','CA'}|||

Find three X and Y combinations where CA and NY have the most similar trend.

### Table 8.
|**Name**|X|Y|Z|Constraint|Process|
|:---|:---|:---|:---|:---|:---|
|f1|x1<-{'year'}|y1<-{'soldprice'}|z1<-'state'.*|state='NY'||
|f2|x1|y1|z2<-'city'.*||v1,v2<-argmax_{z1}x{z2}[k=3]DEuclidean(f1,f2)|
|*f3|x1|y1|v2|||

Find three cities in the state of NY which have its soldprice over year trend very different from the state’s overall trend.

### Table 9.
|**Name**|X|Y|Z|Constraint|Process|
|:---|:---|:---|:---|:---|:---|
|f1|x1<-{'year'}|y1<-{'soldprice'}|z1<-'state'.*||v1<-argmax_{z1}[k=15]T(f1)|
|*f2|x1|y1|v1|||

find 15 states that have an increasing trend of soldprice over year


