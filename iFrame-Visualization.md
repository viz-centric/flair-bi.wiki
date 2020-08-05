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

**`http://localhost:8002/#/visual/?visualisationId=515e5d3b2bf9db3ff27a32cdfb000efe--4655d27e-2b84-4207-83ec-f92ab0003421&datasourceId=503&viewId=1002&filters={"product":["Car Parts","Sports Equipment","Gardening Equipment"],"transaction_status":["PENDING APPROVAL","VERICATION FAILED","CLOSED"]}`**

* same as for data time dimension

**`http://localhost:8002/#/visual/?visualisationId=515e5d3b2bf9db3ff27a32cdfb000efe--4655d27e-2b84-4207-83ec-f92ab0003421&datasourceId=503&viewId=1002&filters={"inserted_on":["2020-06-08 12:54:39.011845","2020-06-09 12:54:39.011865","2020-06-10 12:54:39.666878"]}`**

### Add data range in filters 

**add a filter with a start date and end date**

* for dynamic date type is **date-range**

`http://cloud.devsupport-vizcentric.com:80/#/visual/?visualisationId=9cd337e1446f803a4c6506769400072d--d7559777-031a-467f-b0e4-d5d89582a280&datasourceId=60150&viewId=12567&filters={"inserted_on":{"value":["2020-06-08 12:54:42.613844","2020-06-08 12:54:49.091639"],"type":"date-range"}}`

### Add a dynamic date in the filter

* for dynamic date type is **date-range**

`http://localhost:8002/#/visual/?visualisationId=9cf2fc746c0e04600fdc608ba7000a48--393c663e-55f4-4b74-9aad-4706ef79be45&datasourceId=60500&viewId=1237&filters={"inserted_on":{"value":["Last 30 days"],"type":"date-range"}}`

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

**`http://localhost:8002/#/visual/?visualisationId=9cf2fc746c0e04600fdc608ba7000a48--393c663e-55f4-4b74-9aad-4706ef79be45&datasourceId=60500&viewId=1237&filters={"order_date":{"value":["Custom X hours",5],"type":"custom-date"}} `**

here 5 is hours specify any hours 

**Custom X days**

In Custom X days filter set number of days 

**` http://localhost:8002/#/visual/?visualisationId=9cf2fc746c0e04600fdc608ba7000a48--393c663e-55f4-4b74-9aad-4706ef79be45&datasourceId=60500&viewId=1237&filters={"order_date":{"value":["Custom X days",5],"type":"custom-date"}} `**

here 5 in days specify any days 
