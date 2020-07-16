I-Frame allows rendering visualization from a different dashboard or data source.
also share visualization with other users in applications.


### Get share link URL

* click on share option 
* its open share dialog
* Click on the copy button  

[get a share link for visualization.](https://github.com/viz-centric/flair-bi/wiki/Flair-Visualizations-settings-and-configuration#share)


### Add filter parameter in the share link 

add a **filters** key in URL query string.

filters are the JSON object of filter collection. 

`http://localhost:8002/#/visual/?visualisationId=515e5d3b2bf9db3ff27a32cdfb000efe--4655d27e-2b84-4207-83ec-f92ab0003421&datasourceId=503&viewId=1002&filters=`

add **contains** in filters 

for contains filter add the name of dimensions and array of values.

adding a filter for product and transaction_status dimensions

`http://localhost:8002/#/visual/?visualisationId=515e5d3b2bf9db3ff27a32cdfb000efe--4655d27e-2b84-4207-83ec-f92ab0003421&datasourceId=503&viewId=1002&filters={"product":["Car Parts","Sports Equipment","Gardening Equipment"],"transaction_status":["PENDING APPROVAL","VERICATION FAILED","CLOSED"]}`

same as for data time dimension

` http://localhost:8002/#/visual/?visualisationId=515e5d3b2bf9db3ff27a32cdfb000efe--4655d27e-2b84-4207-83ec-f92ab0003421&datasourceId=503&viewId=1002&filters={"inserted_on":["2020-06-08 12:54:39.011845","2020-06-09 12:54:39.011865","2020-06-10 12:54:39.666878"]}`

