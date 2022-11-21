Scenario#
For a software workload running outside of Azure, you need to use application credentials (a secret or certificate) to access Azure AD protected resources (such as Azure, Microsoft Graph, Microsoft 365, or third-party resources). 
 
You use workload identity federation to configure an Azure AD app registration or [user-assigned managed identity](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fazure%2Factive-directory%2Fmanaged-identities-azure-resources%2Fhow-manage-user-assigned-managed-identities&data=05%7C01%7CBing.Lin%40microsoft.com%7C2b5be1135cee46cf844008dacbc8de31%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638046361034649205%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=HOP5AjzjfXw%2BfqVXpbNtkkmGhbi83MgkP6eJ8OEvRDw%3D&reserved=0) to trust tokens from an external identity provider (IdP), such as GitHub. Once that trust relationship is created, your software workload can exchange trusted tokens from the external IdP for access tokens from Microsoft identity platform. Your software workload then uses that access token to access the Azure AD protected resources to which the workload has been granted access. 
 
How it works#
 
 
Configure#
1.	App registration or Managed identity 
#az identity create --name "icyoidcidentity" --resource-group "oidcaks" --location "lchinaeast2" --subscription "e3fadf1f-643e-42a1-922d-6cf4858c577c"
 
2.	OIDC issuer generate(here I use k8s)
#AKS_OIDC_ISSUER="$(az aks show -n icyoidcaks -g oidcaks --query "oidcIssuerProfile.issuerUrl" -otsv)"
 
 
3.	Federated identity credential create
 
 
4.	Create test pod and verify Token#
	In pod, we can directly use az login to access azure.
 
	Token file
 


5.	Use postman to verify:
[https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-client-creds-grant-flow#third-case-access-token-request-with-a-federated-credential](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fazure%2Factive-directory%2Fdevelop%2Fv2-oauth2-client-creds-grant-flow%23third-case-access-token-request-with-a-federated-credential&data=05%7C01%7CBing.Lin%40microsoft.com%7C2b5be1135cee46cf844008dacbc8de31%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638046361034649205%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=KEAll%2B4u0yYKL5Kl0IhjCM4JzF9TyiydPRM58VnBWo8%3D&reserved=0)
	AKS发出的token，或者是github发出的token
 
•	利用该token兑换AAD token：
 

Ref
[https://learn.microsoft.com/en-us/azure/active-directory/develop/workload-identity-federation](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fazure%2Factive-directory%2Fdevelop%2Fworkload-identity-federation&data=05%7C01%7CBing.Lin%40microsoft.com%7C2b5be1135cee46cf844008dacbc8de31%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638046361034649205%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=cUE3OF9v5UGChK787fbdBGD0f9QudnCxg%2Fgk7mIbuZM%3D&reserved=0)