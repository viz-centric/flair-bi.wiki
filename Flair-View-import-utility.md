### Flair View Export and Import


Flair BI Views are exported in JSON format, exported JSON format contains metadata of all visualizations to a specific Flair View. 

A Flair BI dashboard can have multiple views, Navigate to view that you wish to export then click on the export button in the view widget menu.

![](./images/Flair-View-import/8_Navigate.PNG)

Clicking on the export icon will download a JSON file name **view name-view ID.JSON**

For instance, a view with name "Order Transactions" and View ID 1029 will have file name **Order Transactions-1029.JSON**

![](./images/Flair-View-import/5_Json_File.PNG)

To import a view, navigate to Dashboard and then click on **Import View** button

![](./images/Flair-View-import/6_Import.PNG)

Once imported user can choose to rename the view by clicking on **Settings** icon in Flair View menu

**For a View to be imported succesfully it's mandatory to have all fields, derived fields & hierarchy objects, any missing objects should be created first before importing**; 