ZQL ("zee-quel") is a high-level visual data exploration language that enables users to operate (e.g., filter, compare, and sort) on collections of visualizations, much like one would operate on relational data with SQL. 

For example, a user may want to filter out all visualizations with a decreasing trend from a collection, or a user may want to retrieve a collection of visualizations that are most similar to a specific visualization. 

To switch to ZQL, click on the button ZQL table: 
<br><img src="https://imgur.com/UxGqon8.gif"  style="text-align:center; width:500px">


# ZQL Syntax

At a high-level, a ZQL query consists of one more more rows, where each row has well-defined columns:  Name, X, Y, Z,, Constraints, and Process. These columns can be 
grouped into two categories: X, Y, Z,, Constraints columns that define a collection
of visualizations (with Name column as identifier of the collection) so users can compose visualizations using these columns, and the Process column that operates on well-defined collections of visualizations, letting users filter, sort, and compare visualizations based on trends, and patterns.



## Composing Visualizations

The X and Y columns specify the attributes for the x and y axes of the visualization, while the Z column enumerates or specifies the subsets of data that make different visualizations in the collection. ⟨attribute_name⟩.⟨attribute-value⟩ notation is used for the Z column to denote the selection of data. For example, Table 1 depicts a query for composing a single visualization for the state of California with X axis as ‘year’ and Y-axis as ‘soldprice’. In other words, this visualization represents the soldprice over year trend for the state of NY.

|X|Y|Z|      
|:---|:---|:---|      
|x1<-{'year'}|y1<-{'soldprice'}|z1<-'state'.*|    
#### Table 1.    

For creating visualizations for two states, say NY and CA, ‘state.{NY,CA}’ can be used. ‘state.*’ can be used to create a visualization for each state.  One can also compose a collection of visualizations over different attributes. For example,  {‘location’, ‘product’}.* will create  a visualization for every location and a visualization for every product in the collection.

Similar to Z column, users can also specify more than one one attributes for the X and Y columns if they wish to compose visualizations with different combinations (formed by taking cartesian-product) of X and Y axes.  For instance, Table 2 would return the collection of four visualizations with specifications: {(X: ‘year’, Y: ‘soldprice’), (X: ‘year’, Y: ‘listingprice’), (X: ‘month’, Y: ‘ soldprice’), (X: ‘month’, Y: ‘ listingprice’)}.

|X|Y|Z|     
|:---|:---|:---|     
|x1<-{'year', 'month'}|y1<-{'soldprice', 'listingprice'}|z1<-'state'.'CA'|    
#### Table 2.    

### Constraints
The Constraints column allows users to specify constraints on subsets of data, with a syntax similar to  ‘WHERE’ clause in SQL. For example, Table 3 depicts a query for generate a visualization for each city in the state of NY.

|**Name**|X|Y|Z|Constraint|
|:---|:---|:---|:---|:---|
|*f1|x1<-{'year'}|y1<-{'soldprice'}|z1<-'city'.*|state='NY'|
#### Table 3.

### Naming the Collection
The Name column is used to identify the collection of visualizations composed using  X, Y, Z, and Constraints columns. Name is used to refer to the collection in the Process column, while applying operations on collection.

In Table 4, the user uses "f1" and "*f2" as the Name for the collection of visualizations. The * in front of "f3" signifies that the collection is an output collection; that is, ZQL should return this collection of visualizations to the front-end for displaying them to the user. More than one row can have the *.

|**Name**|X|Y|Z|
|:---|:---|:---|:---|
|f1|x1<-{'year'}|y1<-{'soldprice'}|z1<-'state'.*|
|*f2|x1|y1|z2<-'city'.*|
#### Table 4.



## Process
The Process column allows users to compare, sort, and filter visualizations based on trends and patterns.

Consider the example in Table 6. The first row specifies a visualization for soldprice over year for the state of NY (f1), the second row composes a collection of visualizations for soldprice over year for all states (f2), followed by operating (via the Process column) on these two collections to find the top-5 states where the soldprice over year is most different from the state of NY. The third row displays the visualizations of the top-5 states which have the most different trends from the state of NY. 

|**Name**|X|Y|Z|Constraint|Process|
|:---|:---|:---|:---|:---|:---|
|f1|x1<-{'year'}|y1<-{'soldprice'}|v1<-'state'.NY’|||
|f2|x1|y1|v2<-’state’.*|| v3<-argmin_{v2}[k=5]DEuclidean(f1,f2)|
|*f3|x1|y1|v3|||
#### Table 5.


The Process column has the following syntax:

⟨ **variable** ⟩<-⟨ **argopt** ⟩_⟨ **axvar** ⟩[ ⟨ **limiter** ⟩ ]⟨ **expr** ⟩


*    **expr**: It consists of a data-mining primitive, operating over one or more collections of visualizations. Currently, we support two primitves: DEuclidean to compare two  visualizations across two collections, and T for measuring the increasingness (or postive slope) of the trend within each visualization of a single collection. For iterating over the collection (s), data-mining primitives use the iterator as specified by **axvar**.
For example, DEuclidean(f1,f2) in Table 6 above iterates over f1 using v2 (corresponding to values of states), and measures (scores) the Euclidean distance between each visualization in f1 with the visualization specified in f2. The output of  **expr** contains the list of key-value pairs, where the keys are values in **axvar** and values are scores. Similarly, T(f1) takes one visualization from f1 and measure the slope of the trend. 

*    **axvar**:  Refers to the variable that is used for iterating the collections while evaluating **expr**. It can be a single axis variable (eg. {z1}), or at times a cross product of two axis varibles (eg. {z1}x{z2}). Axis variable is a variable referring to either the X or Y or Z column values within the visualization collection. For example, in Table 6, axis variable x1 refers to year that make the X axis of the visualizations in f1. The output (or scores) from **expr** are assigned to the values of **axvar*.
 
*    **argopt**: Either *argmax* or *argmin*, and sorts **axvar** values based on their scores.

*    **limiter**: Returns the top-k **axvar** values.


Here are some additional examples the depict the kind of queries that can be issued using ZQL.

|**Name**|X|Y|Z|Constraint|Process|
|:---|:---|:---|:---|:---|:---|
|f1|x1<-{'year'}|y1<-{'soldprice'}|z1<-'state'.'NY'|||
|f2|x1|y1|z2<-'city'.*||v2<-argmax_{z2}[k=3]DEuclidean(f1,f2)|
|*f3|x1|y1|v2|||

#### Table 6: Find three cities in the state of NY which have its soldprice over year trend very different from the state’s overall trend.

|**Name**|X|Y|Z|Constraint|Process|
|:---|:---|:---|:---|:---|:---|
|f1|x1<-{'year','month'}|y1<-{'soldprice','listingprice'}|z1<-'state'.'CA'|||
|f2|x1|y1|z2<-'state'.'NY'||x2,y2<-argmin_{x1,y1}[k=3]DEuclidean(f1,f2)|
|*f3|x2|y2|state.{'NY','CA'}|||

#### Table 7: Find three X and Y combinations where CA and NY have the most similar trend.


|**Name**|X|Y|Z|Constraint|Process|
|:---|:---|:---|:---|:---|:---|
|f1|x1<-{'year'}|y1<-{'soldprice'}|z1<-'state'.*||v1<-argmax_{z1}[k=10]T(f1)|
|*f2|x1|y1|v1|||

#### Table 8: Find 10 states that have an increasing trend of soldprice over year.



For more details on the syntax and capabilities of ZQL, please refer to our VLDB'17 paper [here](https://data-people.cs.illinois.edu/papers/zenvisage-vldb.pdf).



