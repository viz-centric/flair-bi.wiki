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
  - [Connectors in the Roadmap](#connectors-in-the-roadmap)

## Connector configuration

This section assumes that you have the application up and running. If, thats not the case you can setup the application by following the [quick start guide](https://github.com/viz-centric/flair-bi/wiki/Quick-start)

If the application is started with the reverse proxy, open [https://localhost/flairbi/#/](https://localhost/flairbi/#/), if not [http://localhost:8002/#/](http://localhost:8002/#/) in your favourite browser. We recommond `Google Chrome`.

* Click on the datasources tile on the top of the screen. On clicking this tile, it will display list of all the datasources you have configured. By default, flair comes with some default datasources which can be used to playaround with some sample data.

* Now, click on the `New Datasource` button which is to the top right corner of the datasources table.
  
* This will take you to the connectors page, where you can create a new connector. 
![Flair BI Connectors Page](./images/flair-bi-connectors.png)

### Postgres

### MySQL

### Redshift

### Oracle

### CockroachDB

### Athena

### Kafka

### MongoDB

### Spark

## Connectors in the Roadmap

* BigQuery
* Kenisis
* Google Pub/Sub
