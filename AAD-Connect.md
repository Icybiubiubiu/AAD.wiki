# What is AAD Connect
https://docs.azure.cn/en-us/active-directory/hybrid/how-to-connect-sync-whatis

The Azure Active Directory Connect synchronization services (Azure AD Connect sync) is a main component of Azure AD Connect. It takes care of all the operations that are related to synchronize identity data between your on-premises environment and Azure AD. Azure AD Connect sync is the successor of DirSync, Azure AD Sync, and Forefront Identity Manager with the Azure Active Directory Connector configured.
![image](https://user-images.githubusercontent.com/61815812/165012552-fde778ad-eab6-43da-9fb3-d0378d9a7b83.png)

# Prerequisite
1. Add and verify your domain in AAD
![image](https://user-images.githubusercontent.com/61815812/165029799-22f6864e-0ed5-43c4-88d1-b7fb5da1cde6.png)

2. Domain joined Windows Server 2012R2 or later
// to install AAD Connect

3. By default:
•	You can add 50,000 objects in AAD
•	When you verify your domain, the limits get increased to 300,000

4. Global Administrator user in AAD

5. By default, SQL express is installed with set up which has a limit of 10GB, and if you have more than 100,000 objects use full SQL instance

# Password sync methods
* Azure AD password hash synchronization

***
Authentication is processed by AAD and request should not be redirected to AD

* Azure AD Pass-through Authentication

***
Authentication is processed by AAD but request should not be redirected to AD

* Federated authentication

***
Domain is federated and the authentication is processed by local identity provider, like ADFS






