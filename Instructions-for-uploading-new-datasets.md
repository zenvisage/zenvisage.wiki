To upload a new dataset into Zenvisage, we need a data file and a schema file. 

# Data file requirements 

The data file should be in comma-separated format. Each row in the data file consists of x, y, and z values associated with a record, entry or observation in the dataset. In our example, we have a weather dataset which consists of measurements of temperature as a function of time measured in months for each city. Each row in our data file contains one measurement for a city. You can see examples of data and schema files inside the [``data/``](https://github.com/zenvisage/zenvisage/tree/master/data) directory. Note that the data file should not contain missing data or null values. Dates should be formatted as separate year, month, and dayofyear columns as shown below, since the x axis doesn't currently support non-numeric values.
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

# Schema file 

The schema file is a metadata dependency used by Zenvisage for specifying the data and axis type of a data column. We can use the file [ZVschema.py](https://github.com/zenvisage/zenvisage/blob/v2.0/ZVschema.py) to automatically generate the schema. 

In this Python script, you will need to change line 30-32 to a list of the names of data columns to determine their axis type accordingly. The x values are independent variables, such as time. The y values are measure variables, such as sales or temperature. The y values can include non-time series attributes related to the data such as the product category or population of the city. The z values are identifiers of a data row, such as product or city. In the weather example, you would change the script as such: 
```
x_attr = ['month','dayofyear','year']
y_attr = ['temperature']
z_attr = ['location']
```
Then you can simply run the script by running: 
```python ZVschema.py <data_filename>.csv```
This would output a file named `<data_filename>.txt` in the same directory. 

# Uploading data into Zenvisage 

To upload new data into Zenvisage, click on the "+" button on the left-hand panel on the Zenvisage webapp. A prompt will popup ask you to specify a name for the dataset and upload the data and schema file that you have created. A popup will show up after uploading the dataset is loaded successfully. To load a dataset for exploration, select the dataset under the dropdown menu in the Dataset panel.

<img src="https://i.imgur.com/bnFbfcy.png" width="400">

