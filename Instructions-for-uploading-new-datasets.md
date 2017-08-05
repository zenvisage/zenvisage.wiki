# Data requirements 

Zenvisage requires that data is in the comma-separated format. Each row in the data file consists of x, y, and z values associated with a record, entry or observation in the dataset. In our example, we have a weather dataset which consists of measurements of temperature as a function of time measured in months for each city. 

For example, 


# Schema file 

The schema file is a metadata dependency used by Zenvisage for specifying the data and axis type of a data column. We can use the file [zvschemautil.py](https://github.com/zenvisage/zenvisage/blob/master/zvschemautil.py) to automatically ------

The x values are independent variables such as time. The y values are measure variables, such as sales or temperature. The y values can include non-time series attributes related to the data such as the product category or population of the city. The z values are identifiers of a data row, such as product or city.

# Uploading data onto Zenvisage