# Users and Groups in Flair BI 
This section deals whith various concepts in detail to help you to configure and maintain user management concept.

## Users
Users log in to Flair-BI and each user is unique and holds information profile information together with privilages information.

User are often members of groups which simplifies the allocation of permissions/privileges.

## Groups
Groups are the collection of users. The primary purpose is to simplify the maintenance process by reducing the number of entities to be updated, as changes made to the group is applied to all users in the group.

With the planning an specific group can be created with necessary permissions and user can be assiged.

You can define your own set of groups and extend the role to separate between each from other roles. 

As an example you can define a group called "DEV_ACCESS_FINANCE" and give access necessary to the build the dashboards. In the similar way there might be user who need just access to view the finance dashboards in this case create "VIEW_ACCESS_FINANCE" and just provide access to view the dashboards.

If the same access privilages are used for multiple users it is recommended to create group and give necessary permission and assign users to the groups.

### Hierarchy of permissions
There are chances that each user can be part of multiple groups in this case algoritm selects the best suitable match. Appliaction first checks if user has necessary privilages when accessing a resource then it checks if any of the assigned group has access. 

## Built in Users and Groups

| User ID | Type | Description |
|------------|----------|----------|
| ROLE_ADMIN | Group | Full access to dashboards and views|
| ROLE_DEVELOPMENT | Group | Developer access to dashboards and views|
| ROLE_USER | Group |  View access to dashboards and views|
| flairadmin | User | System admistrator with full access rights. We recommend to change the password of this user or create a new admin user with strong password and delete this user|
| flairdev | User |  User with development role which is necessary to build the dashboards|
| user | User |  User with access to view assigned dashboards|

## User creation process






