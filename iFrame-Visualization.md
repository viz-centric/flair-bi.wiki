I-Frame allows rendering visualization from a different dashboard or data source.
also share visualization with other users in applications.


### Get share link URL

* click on share option 
* its open share dialog
![](./images/doc_images_0720/Share_dialog.png) 
* Click on the copy button  
![](./images/doc_images_0720/ShareLink.png)


[get a share link for visualization.](https://github.com/viz-centric/flair-bi/wiki/Flair-Visualizations-settings-and-configuration#share)


### Add filter parameter in the share link 

add a **filters** key in URL query string.

filters are the JSON object of filter collection. 

`http://localhost:8002/#/visual/?visualisationId=515e5d3b2bf9db3ff27a32cdfb000efe--4655d27e-2b84-4207-83ec-f92ab0003421&datasourceId=503&viewId=1002&filters=`

### add **contains** in filters 

* for contains filter add the name of dimensions and array of values.

* adding a filter for product and transaction_status dimensions

**`http://localhost:8002/#/visual/?dashboardName=Order Dashboard&viewName=order view&dashboarID=1030&visualisationId=3e98ae3a8902ce2faf21460d820023ff--7ccd94c2-5cb4-476c-b67c-eb220c30a2b6&datasourceId=50250&viewId=1081&filters={"country":["Finland","Germany","Russia"],"product":["Mobiles","Jewellary","Accessories"]}`**

* same as for data time dimension

**`http://localhost:8002/#/visual/?dashboardName=Order Dashboard&viewName=order view&dashboarID=1030&visualisationId=3e98ae3a8902ce2faf21460d820023ff--7ccd94c2-5cb4-476c-b67c-eb220c30a2b6&datasourceId=50250&viewId=1081&filters={"inserted_on":["2020-07-10 06:58:12.214099","2020-07-10 06:58:07.832733","2020-07-10 06:58:06.858540","2020-07-10 06:58:06.086463"]}`**

### Add data range in filters 

**add a filter with a start date and end date**

* for dynamic date type is **date-range**

`http://localhost:8002/#/visual/?dashboardName=Order Dashboard&viewName=order view&dashboarID=1030&visualisationId=3e98ae3a8902ce2faf21460d820023ff--7ccd94c2-5cb4-476c-b67c-eb220c30a2b6&datasourceId=50250&viewId=1081&filters={"inserted_on":{"value":["2020-06-08 12:54:42.613844","2020-06-08 12:54:49.091639"],"type":"date-range"}}`

### Add a dynamic date in the filter

* for dynamic date type is **date-range**

`http://localhost:8002/#/visual/?dashboardName=Order Dashboard&viewName=order view&dashboarID=1030&visualisationId=3e98ae3a8902ce2faf21460d820023ff--7ccd94c2-5cb4-476c-b67c-eb220c30a2b6&datasourceId=50250&viewId=1081&filters={"inserted_on":{"value":["Last 30 days"],"type":"date-range"}}`

**support following the dynamic dates**

1. Last 7 days
1. Last 30 days
1. Last 90 days
1. Last 365 days
1. Week to date
1. Month to date
1. Quarter to date
1. Year to date

### Add a custom date in the filter

* for custom date filter type is **custom-date**

two types of custom-date

1. Custom X hours
1. Custom X days

**Custom X hours**

In Custom X hours filter set number of hours 

**`http://localhost:8002/#/visual/?dashboardName=Order Dashboard&viewName=order view&dashboarID=1030&visualisationId=3e98ae3a8902ce2faf21460d820023ff--7ccd94c2-5cb4-476c-b67c-eb220c30a2b6&datasourceId=50250&viewId=1237&filters={"order_date":{"value":["Custom X hours",5],"type":"custom-date"}} `**

here 5 is hours specify any hours 

**Custom X days**

In Custom X days filter set number of days 

**` http://localhost:8002/#/visual/?dashboardName=Order Dashboard&viewName=order view&dashboarID=1030&visualisationId=3e98ae3a8902ce2faf21460d820023ff--7ccd94c2-5cb4-476c-b67c-eb220c30a2b6&datasourceId=50250&viewId=1081&filters={"order_date":{"value":["Custom X days",5],"type":"custom-date"}} `**

here 5 in days specify any days 
