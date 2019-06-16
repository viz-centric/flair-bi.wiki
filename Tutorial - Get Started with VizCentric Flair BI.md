![VizCentric - Flair BI Introduction Video](./images/VizCentric-FlairBI-Introduction.png)
[VizCentric - Flair BI Introduction](https://youtu.be/ulfuVxcv-8Q "YouTube VizCentric Home")


- [Introduction](#introduction)
- [Application Setup](#Application-Setup)
  - [Authentication](#authentication)
    - [User Management](#User-Management)
    - [Permissions Management](#Permissions-Management)
  - [Flair BI Hub](#Flair-BI-Hub)
  - [Create New Data Source](#Create-New-Data-Source)
  - [Create New Dashboard & View](#Create-New-Dashboard-&-View)
    - [Credentials](#credentials)
  - [Network](#network)
  - [Hardware](#hardware)
  - [Operating system](#operating-system)
  - [Flair docker images and binaries](#flair-docker-images-and-binaries)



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

* Wait approximately 5 minutes before all containers start. Make sure all the docker containers are up and running. Following start messsage should appear in Flair-BI docker logs; hostname will appear as "localhost" if no hostname set.

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-log-app-start.PNG)

## Authentication

* Flair-BI application uses spring security to manage authentication and authorization. It uses session based authentication. Currently, we are supporting three types of authentications mechanisms.
  1. Application 
  2. LDAP
  3. Okta

* The authorization will always be handled by the application layer.
Flair-Bi is a single page application and the entire application is built on the REST principles. All the requests to the application are secured except few like login page, reset password which requires anonymous access.

![VizCentric Flair BI Login Screen](./images/VizCentric-FlairBI-LoginScreen.PNG)

* An account with admin privileges is needed to login to create a new user account. If you are logging into to the application for the first time then Flair BI admin account "flairadmin" with password "admin". It is strongly recommended to change the flairadmin password to a stronger password or disable it after first use.

* If an new user account needs created login to the system using "flairadmin"/"admin". After login the user will land in Flair Hub interface. In the Admin Section click "User Management"

![VizCentric-FlairBI-Hub](./images/VizCentric_Flair_Hub_UM.PNG)

* Click on "Add User" and enter the details like Login ID, Email etc. 

## User Management

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-UserManagementCredentials.PNG)

* Once Created the newly created user account is visible in User Management page, make sure to tick the activated checkbox, if it's not enabled user will not be able to login to system. 

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-UserManagement-Activated.PNG)

* An Email with Password reset instructions is sent to provided email address during registration. If you don't have SMTP setup you can use dummy SMTP service provide with in the Flair BI application. This email will contain a link with instructions to reset the password. Add the following to flair-app.yml file. 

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

* Depends on the type of Profiles set by the admin during the account creation determines whether a user can perform certain tasks like accessing dashboards, views, creating new user accounts etc. 

* Access to Flair BI dashboards & views are controlled through permissions management, Permissions management widget can be found on Flair BI Hub page admin section

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-Permissions-Management.PNG)

* Flair BI system have 3 Roles; 
1. ROLE_ADMIN
2. ROLE_DEVELOPMENT
3. ROLE_USER

* If a new role need to be created click on the "New User Group" Icon. 
![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-PermissionsManagement-New-Group.PNG)

* Once necessary permissions are granted, User can access all the available dashboards they have access to on the Flair Hub Widget Tiles.

## Flair BI Hub

![VizCentric-FlairBI-Hub-UI](./images/VizCentric_Flair_Hub_UI_Widget_Tiles.PNG)

* Flair BI Hub page contains of 4 sections 
1. Quick Start
2. Help 
3. Recently Viewed, Recently Created
4. Admin

## Create New Data Source

* Before we start building dashboards we need to create a schema. The schema shows where the data sources are coming from & how they are connected. You can create a new data source from Quickstart menu by clicking on the New Data Source widget. By creating a data source we are just creating a schema of the underlying table at source system, so we are not importing the data into the BI platform. When the queries are fired from the Flair BI applicatoin they will be run on source systems

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-QuickStart(CreateDataSource).PNG)

* Flair BI provides a wide-variety of native connectors and APIs that lets users connect to various data sources.
* These are the List of connectors available for users so they can easily connect & query the data directly from multiple data sources; including streaming data sources like Kafka that can generate several 100’s of events per second.

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-DataSource-Connection-Wizard.PNG)

* To connect to a data source you need different credentials depending on the type of data source.

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-DataSource-Connection-Wizard-Credentials-Page.PNG)

* You can change the type of the data field from Dimension to measure or you can untick the check fields checkboxes you don’t want to see in the dashboard

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-Connector-Wizard-Field-Type-Configuration-Screen.PNG)

* Now that we have created data source we can create a new dashboard by clicking on New Data Source widget in Quick menu on Flair BI Hub. 

## Create New Dashboard & View

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-Quick-Start(New-Dashboard).PNG)

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-Create-Dashboard-Widget.PNG)

* A dashboard can have any number of views, views are like excel worksheets You may way to create multiple worksheets one per department for example. A dashboard can have any number of views, Flair BI’s security framework allows granular security access control on dashboard and views that prevent unauthorized data access.

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-Create-View-Widget.PNG)

* Once a view is created, click on the build button on the view widget it will take us to a Flair BI Dashboard Canvas, You see the Flair Canvas menu at the top and data properties menu on the right side of the canvas. 

1. Build Canvas Menu
2. Data Properties Menu (contains Visualizations, Data Properties, Dashboard Filter & Settings)

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-Flair-Canvas-Build-Page.PNG)

* Click on the toggle to enable EDIT mode. You can see all the available visualizations by clicking on the visualization icon.

![VizCentric-FlairBI-log-app-start](./images/VizCentric-FlairBI-Flair-Visualizations.PNG)


