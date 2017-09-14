The dynamic class creation feature in Zenvisage allows users to slice and dice their dataset based on their specified ranges and create custom classes. They can then compare between these custom classes using the Zenvisage system. 

For example, the following sample dataset contains personal information consisting of income, age, high school gpa, and how many miles they drive in a year.

### Table 1    
|ID|income|age|gpa|miles/yr|      
|:---|:---|:---|:---|:---|  
|1|80000|30|3.5|10000|   
|2|24000|25|2.5|15000|  
|3|50000|28|3.0|12000|    
|4|1000000|47|3.8|5000|    
|5|48000|52|3.1|12000|
|...|...|...|...|...|       

Using dynamic class creation, you could divide the groups based on income and age.
<img src="https://imgur.com/HFr5nca.png" alt="alt text" width="347" height="292">

and plot to see if there are any differences in their gpa vs. miles/yr chart for the 4 different income and age groups.

You can also divide the dataset into smaller groups as such.
 
<img src="https://imgur.com/YNYLqBp.png" alt="alt text" width="364" height="280">

To create these groups in Zenvisage, you can do so by clicking on the **+** button next to the **Category** section header.

<img src="https://imgur.com/QmQ0UGg.png" alt="alt text" width="364" height="264">


This will bring up the dynamic class creation modal. Currently, the number of attributes are limited to 4, but you can divide the single attribute into as many subgroups as they wish.

<img src="https://imgur.com/yQ08DfR.png" alt="alt text" width="364" height="162">

Here, a user has created 2 groups for age, and 3 groups for income, creating a total of 6 classes. 

<img src="https://imgur.com/8NIeweg.png" alt="alt text" width="364" height="162">

You can create a group using the following syntax: **[x, y]**. To create additional groups, you can simply create more brackets, separated by commas: **[x, y], [y, z]**. The words **min** and **max** are hard-coded to represent the minimum and maximum values for the attribute.

Once you have created the groups, you can click on the **i** icon next to the **Category** section header to see the created classes.

<img src="https://imgur.com/lSvyYa5.png" alt="alt text" width="364" height="293">

To use the dynamic classes created for comparison, you simply need to select **dynamic_class** under the **Category** dropdown menu and start exploring.

<img src="https://imgur.com/1LNULQ5.png" alt="alt text" width="200" height="200">
 
