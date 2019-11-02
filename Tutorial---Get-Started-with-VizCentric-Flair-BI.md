![VizCentric - Flair BI Introduction Video](./images/VizCentric-FlairBI-Introduction.PNG)
### Video Demo: [VizCentric - Flair BI Introduction Video & Demo](https://youtu.be/ulfuVxcv-8Q "YouTube VizCentric Home")


- [Introduction](#introduction)
- [Application Setup](#Application-Setup)
  - [Authentication](#authentication)
    - [User Management](#User-Management)
    - [Permissions Management](#Permissions-Management)
  - [Flair BI Hub](#Flair-BI-Hub)
  - [Create New Data Source](#Create-New-Data-Source)
  - [Create New Dashboard and View](#Create-New-Dashboard-and-View)
  - [In-Memory Caching](#In-Memory-Caching)

# Introduction 
* This tutorial helps you get started with VizCentric Flair BI. In this tutorial, we will cover the following: 


## Application Setup;

* Clone the [flair-tools](https://github.com/viz-centric/flair-tools) repository and `cd` into it.

```sh
# Clone
git clone https://github.com/viz-centric/flair-tools.git
# Go into that directory
cd ./flair-tools
docker-compose -f traefik.yml up -d
docker-compose -f flair-app.yml up -d
```

* Wait approximately 5 minutes before all containers start. Make sure all the docker containers are up and running. Following start message should appear in Flair-BI docker logs; hostname will appear as "localhost" if no hostname set.

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-log-app-start.PNG)

## Authentication

* VizCentric Flair BI application uses spring security to manage authentication and authorization. It uses session-based authentication. Currently, we are supporting three types of authentications mechanisms.
  1. Application 
  2. LDAP
  3. Okta

* The application layer will always handle the authorization.
Flair-Bi is a single page application, and the entire application is built on the REST principles. All the requests to the application are secured.

![VizCentric Flair BI Login Screen](./images/VizCentric-FlairBI-LoginScreen.PNG)

* An account with admin privileges is needed to login to create a new user account. If you are logging into to the application for the first time then Flair BI admin account "flairadmin" with password "admin". It is strongly recommended to change the flairadmin password to a stronger password or disable it after first use.

* You can use this flairadmin account to build dashboards as it has all admin privileges. 

* If a new user account needs to be created, login to the system using "flairadmin"/"admin". After login, the user will land in Flair Hub interface. In the Admin Section, click "User Management".

![VizCentric-FlairBI-Hub](./images/VizCentric_Flair_Hub_UM.png)

* Click on "Add User" to enter the details like Login ID, Email etc. 

## User Management

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-UserManagementCredentials.PNG)

* Once Created, the newly created user account is visible in User Management page, make sure to tick the activated checkbox, if it's not enabled user will not be able to login to the system. 

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-UserManagement-Activated.PNG)

* An Email with Password reset instructions will be sent to provided email address during registration. If you don't have SMTP setup, you can use dummy SMTP service provided within the Flair BI application. This email will contain a link with instructions to reset the password. Add the following to flair-app.yml file.

```sh
    fakesmtp:
        hostname: fakesmtp
        image: digiplant/fake-smtp
        ports:
        - "25:25"
        volumes:
        - ./email:/var/mail
```

* Once added start the container

```sh
docker-compose -f flair-app.yml up -d
```
![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-User-Verification-Email.PNG)

* Clicking on the link will redirect the user to New Password Page.

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-UserManagement-New-Password-Page.PNG)

## Permissions Management

* Depends on the type of Profiles set by the admin during the account creation determines whether a user can perform specific tasks like accessing dashboards, views, creating new user accounts etc. 

* Access to Flair BI dashboards & views can be controlled through permissions management, Permissions management widget can be found on Flair BI Hub page admin section.

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-Permissions-Management.PNG)

* Flair BI system have 3 Roles; 
1. ROLE_ADMIN
2. ROLE_DEVELOPMENT
3. ROLE_USER

* If a new user role need to be created click on the "New User Group" Icon. 
![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-PermissionsManagement-New-Group.PNG)

* Once necessary permissions are granted, users can access all the available dashboards they have access to, Flair Hub Dashboard Widget Tile shows the number of dashboards and views user have access to.

## Flair BI Hub

![VizCentric-FlairBI-Hub-UI](./images/VizCentric_Flair_Hub_UI_Widget_Tiles.png)

* Flair BI Hub page contains of 4 sections 
1. Quick Start
2. Help 
3. Recently Viewed, Recently Created
4. Admin

## Create New Data Source

* Before we start building dashboards, we need to create a schema. The schema shows where the data sources are coming from & how they are connected. You can create a new data source from the Quickstart menu by clicking on the New Data Source widget. By creating a data source, we are just creating a schema of the underlying table at the source system, so we are not importing the data into the BI platform. When the queries are fired from the Flair BI application they will be run on source systems

![VizCentric-FlairBI-Create-DataSource](./images/VizCentric-FlairBI-QuickStart(CreateDataSource).PNG)

* Flair BI provides a wide variety of native connectors and APIs that lets users connect to various data sources.
* These are the List of connectors available for users so they can easily connect & query the data directly from multiple data sources; including streaming data sources like Kafka that can generate several 100’s of events per second.

![VizCentric-FlairBI-Connect-Wizard](./images/VizCentric-FlairBI-DataSource-Connection-Wizard.PNG)

* To connect to a data source, you need different credentials depending on the type of data source.

![VizCentric-FlairBI-Data-Source-Connection-Wizard](./images/VizCentric-FlairBI-DataSource-Connection-Wizard-Credentials-Page.PNG)

* When you click on next button its display **Configure cache** section 

![VizCentric-FlairBI-Data-Source-Connection-Wizard](./images/configcache.png)

* When you click on next button its display **Configure datasource information** section in this section need to provide table table. when you type table name it display dropdown table table list.

![VizCentric-FlairBI-Data-Source-Connection-Wizard](./images/tablename.png)

* In **Configure datasource information** you can also check the data preview. for that need to click on S**how Data** bottom.  

![VizCentric-FlairBI-Data-Source-Connection-Wizard](./images/showdata.png)

* You can change the type of the data field from Dimension to measure, or you can untick the check fields checkboxes you don’t want to see in the dashboard.

![VizCentric-FlairBI-Config-Screen](./images/VizCentric-FlairBI-Connector-Wizard-Field-Type-Configuration-Screen.PNG)

* Now that we have created a data source, we can create a new dashboard by clicking on the New Data Source widget in Quick menu on Flair BI Hub. 

## Create New Dashboard and View

![VizCentric-FlairBI-New-Dashboard](./images/VizCentric-FlairBI-Quick-Start(New-Dashboard).PNG)

![VizCentric-FlairBI-Dashboard-Widget](./images/VizCentric-FlairBI-Create-Dashboard-Widget.PNG)

* A dashboard can have any number of views; views are like excel worksheets you can create multiple sheets one per department for example. A dashboard can have any number of views, Flair BI’s security framework allows granular security access control on dashboard and views that prevent unauthorized data access.

![VizCentric-FlairBI-Create-View](./images/VizCentric-FlairBI-Create-View-Widget.PNG)

* Once a view is created, click on the build button on the view widget it will take us to a Flair BI Dashboard Canvas, you see the Flair Canvas menu at the top and data properties menu on the right side of the canvas. 

1. Build Canvas Menu
2. Data Properties Menu (contains Visualizations, Data Properties, Dashboard Filter & Settings)

![VizCentric-FlairBI-Build-Page](./images/VizCentric-FlairBI-Flair-Canvas-Build-Page.PNG)

* Click on the toggle to enable EDIT mode. You can see all the available visualizations by clicking on the visualization icon.

![VizCentric-FlairBI-Visualizations](./images/VizCentric-FlairBI-Flair-Visualizations.PNG)

## In-Memory Caching

* Flair BI is architected differently to traditional BI tools. It has an engine meta-data layer that generates highly performant SQL queries that makes it easy to query the underlying database to perform the computations instead of loading data into data processing engine. Flair BI harnesses the power of your database.

* Flair BI uses RocksDB storage engine as a result-set caching layer. Flair BI Cache can use the faster persistent medium resulting in very fast query response times also supporting concurrent user scalability, on commodity hardware.

* Flair BI Caching layer offers the flexibility to adapt to a variety of production environments and the ability to store up to terabytes of data on local or remote storage systems. This means that the entire data set can be in memory or only result-set cache can be stored. 

* Each visualisation widget in a dashboard is a separate query. Flair BI generally recommends 8 - 10 visualisation widgets per dashboard for optimal performance. When an end-user loads the dashboard for the first time performance might be slower as the data is fetched by executing SQL directly against the underlying data source, once the query result-set is cached response times will be faster.

* Flair Cache offers options to clear memory cache after a set time interval instead of holding the memory forever. Users can set a time limit to clear the cache that isn’t in use.

* When a user interacts through the dashboard, these queries related to each widget goes through the Flair cache first to check if the data exist in the cache before it’s sent to the Flair engine layer that runs on the underlying data source. 

* User can choose to enable caching with creating a data source

   ![](./images/CACHE/1CacheConfiguration.png)

 * User will be presented with 3 caching parameters
       * Purge after minutes : Remove the result set from the cache completely
       * Refresh after times read : Cache refresh after certain number of reads
       * Refresh after minutes : User can choose to refresh the cache with new result set by querying the underlying data 
         source after certain minutes 

   ![](./images/CACHE/2CacheConfigurationParameters.png)

If result set cache is not enabled at the time of creating a datasource cache can be enabled by clicking on the edit button in "Configured Data Source"

   ![](./images/CACHE/3EditCacheConfiguration.png)



   ![](./images/CACHE/4EditCacheConfigurationParameters.png)



   ![](./images/CACHE/5EditCacheConfigurationValues.png)

* If caching is enabled then user is notified through a blue dot

   ![](./images/CACHE/6CachingIcononVisualizationWidget.png)



