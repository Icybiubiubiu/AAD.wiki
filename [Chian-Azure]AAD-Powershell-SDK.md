
# Issue Description#   
Cannot use Microsoft Graph PS SDK in Mooncake.   Always hit error   AADSTS700016, the specific application was not installed in your tenant.

![image](https://user-images.githubusercontent.com/61815812/203077174-48363863-1ce4-4591-b15f-e146487e9c3a.png)

# Solution#         
## The Microsoft Graph PowerShell app registration is not a 1P appId.  It is created as a 3P appId.  There has been no appId provisioned into         mooncake. Users should consider adding a special application registration for Mooncake.This effort will build upon the existing model used by GE - microsoftgraph/microsoft-graph-explorer-v4#955.              
## Steps:             
1.Register an app in your tenant     
2.Grant permission     
3.Upload cert      
4.Install cert in your client                  
## Two ways to complete login:             
Connect-MgGraph -Scopes "User.Read.All" -ClientId "8ea6979f-b3d1-44bb-bdb2-5eac81fe8e0e" -TenantId "954ddad8-66d7-47a8-8f9f-1316152d9587" -Environment         China -UseDeviceAuthentication                  
![image](https://user-images.githubusercontent.com/61815812/203078045-264603a7-87f1-403d-b889-37c3cb0fc676.png)

Or use cert to login silently.        
Connect-MgGraph -Environment China -AppId "8ea6979f-b3d1-44bb-bdb2-5eac81fe8e0e" -TenantId "954ddad8-66d7-47a8-8f9f-1316152d9587" -CertificateThumbprint "5AC15796AD7CCB6848B919ADE688126297229D59" -Debug    
![image](https://user-images.githubusercontent.com/61815812/203078271-b3e1e7b5-cec2-4c2e-9227-e6dcf87880a9.png)


