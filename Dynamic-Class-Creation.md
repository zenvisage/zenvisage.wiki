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

<img src="https://imgur.com/MRm08E3.png" alt="alt text" width="364" height="264">

This will bring up the dynamic class creation popup. Currently, the number of attributes is limited to 4, but you can divide the single attribute into as many subgroups as they wish.

<img src="https://imgur.com/79KTWq2.png" alt="alt text" width="364" height="268">

You can create a group using the following syntax: **[x, y]**. To create additional groups, you can simply create more brackets, separated by commas: **[x, y], [y, z]**. The words **min** and **max** are hard-coded to represent the minimum and maximum values for the attribute.

You can click on the **Create classes** button to create classed see the created classes. The classes will be shown in the same modal. Here, a user has created 2 groups for month, and 2 groups for year, creating a total of 4 classes. 

<img src="https://imgur.com/Z1xomMD.png" alt="alt text" width="364" height="382">

You can rename a class by editing its name and clicking the **rename** button next to it. You can also delete a class by clicking the **x** button in its row.

To use the dynamic classes created for comparison, you simply click **Load Dynamic Class** button. The **Category** dropdown menu will be selecting **dynamic_class** and the results will be shown in the **Results** section. After dynamic classes are created, **dynamic_class** will be an option in the **Category** dropdown menu and you can select it whenever you like.

<img src="https://imgur.com/66cuKRq.png" alt="alt text" width="490" height="200">

Here, a user has renamed class 2 to classA, and deleted class 3.