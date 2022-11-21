# Scenario#
For a software workload running outside of Azure, you need to use application credentials (a secret or certificate) to access Azure AD protected resources (such as Azure, Microsoft Graph, Microsoft 365, or third-party resources). 
 
You use workload identity federation to configure an Azure AD app registration or [user-assigned managed identity](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fazure%2Factive-directory%2Fmanaged-identities-azure-resources%2Fhow-manage-user-assigned-managed-identities&data=05%7C01%7CBing.Lin%40microsoft.com%7C2b5be1135cee46cf844008dacbc8de31%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638046361034649205%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=HOP5AjzjfXw%2BfqVXpbNtkkmGhbi83MgkP6eJ8OEvRDw%3D&reserved=0) to trust tokens from an external identity provider (IdP), such as GitHub. Once that trust relationship is created, your software workload can exchange trusted tokens from the external IdP for access tokens from Microsoft identity platform. Your software workload then uses that access token to access the Azure AD protected resources to which the workload has been granted access. 
 
# How it works#
 
![image](https://user-images.githubusercontent.com/61815812/203075440-22e3a641-7477-4f72-b8b4-0664c45142f8.png)

 
# Configure#
## App registration or Managed identity 
#az identity create --name "icyoidcidentity" --resource-group "oidcaks" --location "lchinaeast2" --subscription "e3fadxxxxxxxxxxf4858c577c"
 
## OIDC issuer generate(here I use k8s)
#AKS_OIDC_ISSUER="$(az aks show -n icyoidcaks -g oidcaks --query "oidcIssuerProfile.issuerUrl" -otsv)"
 
![image](https://user-images.githubusercontent.com/61815812/203076460-74abedcd-7116-4af7-a9f0-d18538d687d5.png)

 
## Federated identity credential create
 
![image](https://user-images.githubusercontent.com/61815812/203075698-4b7150f2-698e-4bde-bc79-a3395d6f7552.png)

 
## Create test pod and verify Token#
### In pod, we can directly use az login to access azure.
![image](https://user-images.githubusercontent.com/61815812/203076032-3ec445ea-887e-4de9-9e8b-ac473c913988.png)

 
### Token file
![image](https://user-images.githubusercontent.com/61815812/203076080-3e4178f6-181f-4d69-855c-7dd2bda39c51.png)

 


## Use postman to verify:
[https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-client-creds-grant-flow#third-case-access-token-request-with-a-federated-credential](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fazure%2Factive-directory%2Fdevelop%2Fv2-oauth2-client-creds-grant-flow%23third-case-access-token-request-with-a-federated-credential&data=05%7C01%7CBing.Lin%40microsoft.com%7C2b5be1135cee46cf844008dacbc8de31%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638046361034649205%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=KEAll%2B4u0yYKL5Kl0IhjCM4JzF9TyiydPRM58VnBWo8%3D&reserved=0)
### AKS发出的token，或者是github发出的token
 
![image](https://user-images.githubusercontent.com/61815812/203076214-8e6c825d-6946-40da-85e3-3a0c27622539.png)

### 利用该token兑换AAD token：
![image](https://user-images.githubusercontent.com/61815812/203076241-6956db13-9999-4107-afca-a1d6fcc90350.png)


Ref
[https://learn.microsoft.com/en-us/azure/active-directory/develop/workload-identity-federation](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fazure%2Factive-directory%2Fdevelop%2Fworkload-identity-federation&data=05%7C01%7CBing.Lin%40microsoft.com%7C2b5be1135cee46cf844008dacbc8de31%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638046361034649205%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=cUE3OF9v5UGChK787fbdBGD0f9QudnCxg%2Fgk7mIbuZM%3D&reserved=0)