### What is Authentication?
It is the process of verifying the identity of a user, device or application before granting access to the system.
### What is Authorization?
Authorization is the process of defining and controlling what an authenticated user, device or application can do or access within the System.
### RBAC
Role Based Access Control or RBAC in short is security control that limits the access to the system based on the roles of an authenticated user, granting granular permissions based on roles rather than individual user identities. This minimizes the effort of user management for the System.
![alt](https://github.com/Mind-Blowing-Mornings/docs/blob/main/z2025/backend/wiki/Authorization.drawio.png)

### Single Sign On (SSO) [TBD]
Enterprise users ( a seller for example) might want to use their Directory for authentication, may not want user credentials stored in an external system.
[17 Sep 2025] SSO through Social (Google/FB etc.) will be supported, the implementation relies on JWT token, access token & refresh token mechanism, hopefully this will make it easier to integrate with the SSO of sellers.