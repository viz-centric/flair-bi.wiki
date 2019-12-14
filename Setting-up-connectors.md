# Setting up connectors

Once you have the application up and running, you will need to connnect to your datasources to start visualizing data and gain insights from it. Flair BI is built to support various datasources.

> **Note**: We consider datasource as an entity in a database or file system. For example: If there is a table names `Sales` in a `Postgres` database, we call `Sales` as a datasource which can be queries using a `Postgres` connector.

## Available Connnectors

- [Setting up connectors](#setting-up-connectors)
  - [Available Connnectors](#available-connnectors)
  - [Connector configuration](#connector-configuration)
    - [Postgres](#postgres)
    - [MySQL](#mysql)
    - [Redshift](#redshift)
    - [Oracle](#oracle)
    - [CockroachDB](#cockroachdb)
    - [Athena](#athena)
    - [Kafka](#kafka)
    - [MongoDB](#mongodb)
    - [Spark](#spark)
    - [Snowflake](#snowflake)
  - [Connectors in the Roadmap](#connectors-in-the-roadmap)

## Connector configuration

This section assumes that you have the application up and running. If, thats not the case you can setup the application by following the [quick start guide](https://github.com/viz-centric/flair-bi/wiki/Quick-start)

If the application is started with the reverse proxy, open [https://localhost/flairbi/#/](https://localhost/flairbi/#/), if not [http://localhost:8002/#/](http://localhost:8002/#/) in your favourite browser. We recommond `Google Chrome`.

* Click on the datasources tile on the top of the screen. On clicking this tile, it will display list of all the datasources you have configured. By default, flair comes with some default datasources which can be used to playaround with some sample data.

* Now, click on the `New Datasource` button which is to the top right corner of the datasources table.
  
* This will take you to the connectors page, where you can create a new connector. 
![Flair BI Connectors Page](./images/flair-bi-connectors.png)

### Postgres

1. Click Postgres icon and click `Next`
2. Enter connection details
    * __Connection Name__:Any connection name
    * __Hostname__: Postgres server address
    * __Port__: 5432
    * __Database__:Database name
    * __Username__: username
    * __Password__: password
3. Click `Next`
4. Fill in Caching details
    * __Refresh after minutes__: minutes after which the cache is considered stale
    * __Refresh after times read__: the amount of cache reads after which the cache is considered stale 
    * __Purge after minutes__: minutes after which a cache can be purged if not accessed within that period
5. Choose a table from the datasource. (A drop down will be populated, as you start typing)
6. Test the connection by clicking on `Test Connection`
7. Click `Create Datasource`
8. Configure Dimensions and Measures. Choose what columns of that table are measures and which ones are dimensions.
9. Click `Finish`

### MySQL

1. Click MySQL icon and click `Next`
2. Enter connection details
    * __Connection Name__:Any connection name
    * __Hostname__: MySQL server address
    * __Port__: 3306
    * __Database__:Database name
    * __Username__: username
    * __Password__: password
3. Click `Next`
4. Fill in Caching details
    * __Refresh after minutes__: minutes after which the cache is considered stale
    * __Refresh after times read__: the amount of cache reads after which the cache is considered stale 
    * __Purge after minutes__: minutes after which a cache can be purged if not accessed within that period
5. Choose a table from the datasource. (A drop down will be populated, as you start typing)
6. Test the connection by clicking on `Test Connection`
7. Click `Create Datasource`
8. Configure Dimensions and Measures. Choose what columns of that table are measures and which ones are dimensions.
9. Click `Finish`

### Redshift

1. Click Redshift icon and click `Next`
2. Enter connection details
    * __Connection Name__:Any connection name
    * __Hostname__: Redshift server address (e.g. xxx.redshift.amazonaws.com)
    * __Port__: 5439
    * __Database__: Database name
    * __Username__: Username
    * __Password__: Password
3. Click `Next`
4. Fill in Caching details
    * __Refresh after minutes__: minutes after which the cache is considered stale
    * __Refresh after times read__: the amount of cache reads after which the cache is considered stale 
    * __Purge after minutes__: minutes after which a cache can be purged if not accessed within that period
5. Choose a table from the datasource. (A drop down will be populated, as you start typing)
6. Test the connection by clicking on `Test Connection`
7. Click `Create Datasource`
8. Configure Dimensions and Measures. Choose what columns of that table are measures and which ones are dimensions.
9. Click `Finish`

### Oracle

1. Click Oracle icon and click `Next`
2. Enter connection details
    * __Connection Name__:Any connection name
    * __Hostname__: Oracle server address
    * __Port__: 1521
    * __Database__: Database name
    * __Service name__: Service name
    * __Username__: username
    * __Password__: password
3. Click `Next`
4. Fill in Caching details
    * __Refresh after minutes__: minutes after which the cache is considered stale
    * __Refresh after times read__: the amount of cache reads after which the cache is considered stale 
    * __Purge after minutes__: minutes after which a cache can be purged if not accessed within that period
5. Choose a table from the datasource. (A drop down will be populated, as you start typing)
6. Test the connection by clicking on `Test Connection`
7. Click `Create Datasource`
8. Configure Dimensions and Measures. Choose what columns of that table are measures and which ones are dimensions.
9. Click `Finish`

### CockroachDB

1. Click Cockroach DB icon and click `Next`
2. Enter connection details
    * __Connection Name__:Any connection name
    * __Hostname__: Cockroach server address
    * __Port__: 26257
    * __Database__: Database name
    * __Username__: Username
    * __Password__: Password
3. Click `Next`
4. Fill in Caching details
    * __Refresh after minutes__: minutes after which the cache is considered stale
    * __Refresh after times read__: the amount of cache reads after which the cache is considered stale 
    * __Purge after minutes__: minutes after which a cache can be purged if not accessed within that period
5. Choose a table from the datasource. (A drop down will be populated, as you start typing)
6. Test the connection by clicking on `Test Connection`
7. Click `Create Datasource`
8. Configure Dimensions and Measures. Choose what columns of that table are measures and which ones are dimensions.
9. Click `Finish`

### Athena

1. Click Athena icon and click `Next`
2. Enter connection details
    * __Connection Name__:Any connection name
    * __Hostname__: Athena server address (e.g. athena.eu-west-1.amazonaws.com)
    * __Port__: 443
    * __Database__:Database name
    * __S3 output location__: (e.g. s3://aws-athena-query-results-1111-eu-west-1/)
    * __Username__: amazon access key
    * __Password__: amazon secret key
3. Click `Next`
4. Fill in Caching details
    * __Refresh after minutes__: minutes after which the cache is considered stale
    * __Refresh after times read__: the amount of cache reads after which the cache is considered stale 
    * __Purge after minutes__: minutes after which a cache can be purged if not accessed within that period
5. Choose a table from the datasource. (A drop down will be populated, as you start typing)
6. Test the connection by clicking on `Test Connection`
7. Click `Create Datasource`
8. Configure Dimensions and Measures. Choose what columns of that table are measures and which ones are dimensions.
9. Click `Finish`

### Kafka

1. Click Kafka icon and click `Next`
2. Enter connection details
    * __Connection Name__:Any connection name
    * __Hostname__: KSQL server address
    * __Port__: 8088
    * __is secure__: check it if you need to access KSQL over HTTPS
3. Click `Next`
4. Fill in Caching details
    * __Refresh after minutes__: minutes after which the cache is considered stale
    * __Refresh after times read__: the amount of cache reads after which the cache is considered stale 
    * __Purge after minutes__: minutes after which a cache can be purged if not accessed within that period
5. Choose a KTable or KStream from the datasource. (A drop down will be populated, as you start typing)
6. Test the connection by clicking on `Test Connection`
7. Click `Create Datasource`
8. Configure Dimensions and Measures. Choose what columns of that table are measures and which ones are dimensions.
9. Click `Finish`

### MongoDB

1. Click MongoDB icon and click `Next`
2. Enter connection details
    * __Connection Name__: Any connection name
    * __Hostname__: MongoDB server address 
    * __Port__: 27017
    * __Database__: Database name
    * __Username__: username
    * __Password__: password
3. Click `Next`
4. Fill in Caching details
    * __Refresh after minutes__: minutes after which the cache is considered stale
    * __Refresh after times read__: the amount of cache reads after which the cache is considered stale 
    * __Purge after minutes__: minutes after which a cache can be purged if not accessed within that period
5. Choose a table from the datasource. (A drop down will be populated, as you start typing)
6. Test the connection by clicking on `Test Connection`
7. Click `Create Datasource`
8. Configure Dimensions and Measures. Choose what columns of that table are measures and which ones are dimensions.
9. Click `Finish`

### Spark

1. Click Spark icon and click `Next`
2. Enter connection details
    * __Connection Name__:Any connection name
    * __Hostname__: Spark server address
    * __Port__: 4040
    * __Database__: Database name
    * __Username__: Username
    * __Password__: Password
3. Click `Next`
4. Fill in Caching details
    * __Refresh after minutes__: minutes after which the cache is considered stale
    * __Refresh after times read__: the amount of cache reads after which the cache is considered stale 
    * __Purge after minutes__: minutes after which a cache can be purged if not accessed within that period
5. Choose a table from the datasource. (A drop down will be populated, as you start typing)
6. Test the connection by clicking on `Test Connection`
7. Click `Create Datasource`
8. Configure Dimensions and Measures. Choose what columns of that table are measures and which ones are dimensions.
9. Click `Finish`

### Snowflake

1. Click Snowflake icon and click `Next`
2. Enter connection details
    * __Connection Name__:Any connection name
    * __Account name__: Snowflake account name
    * __Database name__: Snowflake database name
    * __Schema name__: Snowflake schema name
    * __Additional parameters__: Additional parameters to be added to JDBC connection string, e.g. `&param1=value1&param2=value2`
    * __Username__: amazon access key
    * __Password__: amazon secret key
3. Click `Next`
4. Fill in Caching details
    * __Refresh after minutes__: minutes after which the cache is considered stale
    * __Refresh after times read__: the amount of cache reads after which the cache is considered stale 
    * __Purge after minutes__: minutes after which a cache can be purged if not accessed within that period
5. Choose a table from the datasource. (A drop down will be populated, as you start typing)
6. Test the connection by clicking on `Test Connection`
7. Click `Create Datasource`
8. Configure Dimensions and Measures. Choose what columns of that table are measures and which ones are dimensions.
9. Click `Finish`

## Connectors in the Roadmap

* BigQuery
* Snowflake DWH
* Kenisis
* Google Pub/Sub
