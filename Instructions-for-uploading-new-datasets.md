To upload a new dataset into Zenvisage,  click on the "+" button on the left-hand "Dataset" panel.

<img src="https://i.imgur.com/SEC18Vd.png"  style="text-align:center; width:200px;  border: 5px solid black;">

## Data file requirements
The data file should be in comma-separated format. Each row in the data file consists of x, y, and z values associated with a record, entry or observation in the dataset. In our example, we have a weather dataset which consists of measurements of temperature as a function of time measured in months for each city. Each row in our data file contains one measurement for a city. You can see examples of data and schema files inside the [data directory](https://github.com/zenvisage/zenvisage/tree/master/data). Note that the data file should not contain missing data or NaN values. Dates should be formatted as separate year, month, and dayofyear columns as shown below, since the x-axis doesn't currently support non-numeric values.
```
location,month,dayofyear,year,temperature
SANFRAN,1,1,1995,46.7
SANFRAN,1,2,1995,47.3
SANFRAN,1,3,1995,49.6
...
CHICAGO,12,351,1995,28.6
CHICAGO,12,352,1995,34.5
CHICAGO,12,353,1995,32.7
```
## Select csv file

Click on the "Choose dataset file" button to select a csv file. Next, type in the name of the dataset and click "upload". 

<img src="https://i.imgur.com/fqptp0F.png"  style="text-align:center; width:200px;">

## Select data attribute properties 

After csv file selection, Zenvisage will automatically parse data from the csv to detect axis and data type information for each attribute in the header. 

The first configuration parameter is the axis. The x values are independent variables, such as time. The y values are measure variables, such as sales or temperature. The y values can include non-time series attributes related to the data such as the product category or population of the city. The z values are identifiers of a data row, such as product or city.

By default, Zenvisage auto-selects the X, Y, Z axis by detecting "int" and "float" attributes as X and Y axis, and "string" attributes for the Z axis. The "select all" checkbox for each axis selects all attributes to be included in that axis. At any point, the user may select individual attributes to be included in a particular axis so the user has total control over axis assignment. For example, if the user wants to select only 1 attribute for an axis, the easiest approach would be to toggle "Select all" twice to clear the check boxes, and then find the attribute and select it manually. 

The second configuration parameter is the data type. For each attribute, data types of "int", "float", or "string" from the dropdown menu will specify how Zenvisage should parse data in each attribute. The types are initialized as data types that are detected by Zenvisage.  

Click "submit" when finished. 

<img src="https://i.imgur.com/RpD0jl8.png"  style="text-align:center; width:200px">

## View the uploaded dataset 

A popup will show up after the dataset has been loaded successfully. To explore the new dataset, select the dataset under the dropdown menu in the "Dataset" panel.

<img src="https://i.imgur.com/bhZhmRy.png"  style="text-align:center; width:200px">
