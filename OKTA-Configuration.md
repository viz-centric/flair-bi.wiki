Flair BI can be configured to any IDP that supports OAuth based authentication. Follow the steps below to configure Fliar BI.

**Prerequisites**

1. OKTA account
2. Access to create applications in OKTA

**Steps**

1. Create a new application by clicking on add application
![create new application](./images/okta-config/point 1.png)
2. Select Web application 
![select web application](./images/okta-config/point 2.png)
3. Provide the following information  
    - **Name** : "Your application name"
    - **Base URIs** : "application-DNS"
    - **Login redirect URIs** : "application-DNS/login"
    - **Logout redirect URIs** : "application-DNS"
![configure application](./images/okta-config/point 2.png)
4. Click on done once necessary information is provided
5. Once the application is created you could retrieve client credentials which contains `OAUTH_CLIENT_ID`and `OAUTH_CLIENT_SECRET`
6. For `OAUTH_ACCESS_TOKEN_URI`, `OAUTH_USER_AUTHORIZATION_URI`, `OAUTH_USER_INFO_URI`, change the URLs to your OKTA account
7. Add this information in `flair-app.yml` file


```
   flair-bi:
        image: flairbi/flairbi:v2.5.1-SNAPSHOT.a80fd927
        hostname: flair-bi
        container_name: flair-bi
        environment:
            - OAUTH_CLIENT_ID=xxxxxxxx
            - OAUTH_CLIENT_SECRET=xxxxxxxx
            - OAUTH_ACCESS_TOKEN_URI=https://xxxxxxxx.okta.com/oauth2/default/v1/token
            - OAUTH_USER_AUTHORIZATION_URI=https://xxxxxxxx.okta.com/oauth2/default/v1/authorize
            - OAUTH_USER_INFO_URI=https://xxxxxxxx.okta.com/oauth2/default/v1/userinfo
```

