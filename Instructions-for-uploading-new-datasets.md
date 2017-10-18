To upload a new dataset into Zenvisage,  click on the "+" button on the left-hand "Dataset" panel.

## Select csv file

Click on the "Choose dataset file" button to select a csv file. Note that all files loaded into Zenvisage must be comma separated, does not contain any missing values or NaNs, and have attribute names as the first line of the file corresponding to each data column. Next, type in the name of the dataset and click "upload". 

<img src="https://i.imgur.com/fqptp0F.png"  style="text-align:center; width:200px">

## Select data attribute properties 

After csv file selection, Zenvisage will automatically parse data from the csv to detect axis and data type information for each attribute in the header. 

The first configuration parameter is the axis. The default selection for all X, Y, Z axis is "Auto select" which selects  "int" and "float" attributes that were detected for the X and Y axis, and "string" attributes for the Z axis. The "select all" checkbox for each axis selects all attributes to be included in that axis. Deselecting "Select all" will uncheck all boxes. The "Auto select" and "Select all" attributes are useful when there are too many attributes to handle. 
At any point, the user may select individual attributes to be included in a particular axis so the user has total control over axis assignment. For example, if the user wants to select only 1 attribute for an axis, the easiest approach would be to toggle "Select all" twice to clear the check boxes, and then find the attribute and select it manually. 

The second configuration parameter is the data type. For each attribute, data types of "int", "float", or "string" from the dropdown will specify how Zenvisage should parse data in each attribute. The types are initialized as data types that are detected by Zenvisage.  

Click "submit" when finished. 

<img src="https://i.imgur.com/RpD0jl8.png"  style="text-align:center; width:200px">

## View the uploaded dataset 

A popup will show up after the dataset has been loaded successfully. To explore the new dataset, select the dataset under the dropdown menu in the "Dataset" panel.


