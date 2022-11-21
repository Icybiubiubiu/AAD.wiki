<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-US style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr'>



Issue Description#   Cannot use   Microsoft Graph PS SDK in Mooncake.   Always hit error   AADSTS700016, the specific application was not installed in your tenant.
--
Troubleshoot#       Try to find the        managed application(1st party application in this portal)        https://firstpartyportal.msidentity.com/      Not   found.       Compare with        Public Azure:          Public Azure: this        application was installed automatically in all tenants, and you can use        the service principle to login SDK PS.    Mooncake: there is no this        application installed, no way to use PS SDK for AAD totally.              Find the        application name in Public Azure and actually it is not a 1st party application at all!      Get-AzureADApplication -Filter "AppId eq '14d82eec-204b-4c2f-b7e8-296a70dab67e'"          Get-azureAdserviceprincipal -Filter "AppId   eq '839858a7-cb51-4fcf-ad2f-222fe0d2d0d0' "
Solution#         The Microsoft         Graph PowerShell app registration is not a 1P appId.  It is         created as a 3P appId.  There has been no appId provisioned into         mooncake. Users should consider adding a special application         registration for Mooncake..        This    effort will build upon the existing model used by GE - microsoftgraph/microsoft-graph-explorer-v4#955.              Steps:             Register an app in your         tenant     Grant permission     Upload cert      Install cert in your         client                  Two ways to         complete login:             Connect-MgGraph         -Scopes "User.Read.All"         -ClientId "8ea6979f-b3d1-44bb-bdb2-5eac81fe8e0e" -TenantId "954ddad8-66d7-47a8-8f9f-1316152d9587" -Environment         China -UseDeviceAuthentication                  这样也可以：    Connect-MgGraph -Scopes "User.Read.All" -ClientId "8ea6979f-b3d1-44bb-bdb2-5eac81fe8e0e" -TenantId "954ddad8-66d7-47a8-8f9f-1316152d9587" -Environment China              Or use cert to login         silently.        Connect-MgGraph -Environment China -AppId "8ea6979f-b3d1-44bb-bdb2-5eac81fe8e0e" -TenantId "954ddad8-66d7-47a8-8f9f-1316152d9587" -CertificateThumbprint "5AC15796AD7CCB6848B919ADE688126297229D59"    -Debug    get-mgcontext                   关于Microsoft         Graph支持的身份验证方式， 目前， 在Azure China Cloud中，         缺省的Graph Powersehll App并不存在，所以只能接受以下三类登录                                                Required      permission type                  User      Interactive required                  Sample command                                  Application      Only                  Application      Permission                  No                  $Body = @{               Grant_Type = "client_credentials"            Scope           =  $Scope               client_Id = $clientID              client_secret       = $clientSecret       }      $authUri = https://login.chinacloudapi.cn/$tenantID/oauth2/v2.0/token      $TokenResponse      = Invoke-RestMethod -Uri $authUri -Method POST -Body $Body      $token=      $($TokenResponse.access_token)                            User      Authenrication                  Use Role and      Application Delegation Permission                  Yes                  Connect-MgGraph      -ClientId $clientId -TenantId  $tenantID -Scopes      "User.Read.All","User.read" -Environment China                            Device code                  Use Role and      Application Delegation Permission                  Yes                  Connect-MgGraph      -ClientId $clientId -TenantId  $tenantID -Scopes      "User.Read.All","User.read" -Environment China      -UseDeviceAuthentication |   | Required      permission type | User      Interactive required | Sample command | Application      Only | Application      Permission | No | $Body = @{               Grant_Type = "client_credentials"            Scope           =  $Scope               client_Id = $clientID              client_secret       = $clientSecret       }      $authUri = https://login.chinacloudapi.cn/$tenantID/oauth2/v2.0/token      $TokenResponse      = Invoke-RestMethod -Uri $authUri -Method POST -Body $Body      $token=      $($TokenResponse.access_token) | User      Authenrication | Use Role and      Application Delegation Permission | Yes | Connect-MgGraph      -ClientId $clientId -TenantId  $tenantID -Scopes      "User.Read.All","User.read" -Environment China | Device code | Use Role and      Application Delegation Permission | Yes | Connect-MgGraph      -ClientId $clientId -TenantId  $tenantID -Scopes      "User.Read.All","User.read" -Environment China      -UseDeviceAuthentication
  | Required      permission type | User      Interactive required | Sample command
Application      Only | Application      Permission | No | $Body = @{               Grant_Type = "client_credentials"            Scope           =  $Scope               client_Id = $clientID              client_secret       = $clientSecret       }      $authUri = https://login.chinacloudapi.cn/$tenantID/oauth2/v2.0/token      $TokenResponse      = Invoke-RestMethod -Uri $authUri -Method POST -Body $Body      $token=      $($TokenResponse.access_token)
User      Authenrication | Use Role and      Application Delegation Permission | Yes | Connect-MgGraph      -ClientId $clientId -TenantId  $tenantID -Scopes      "User.Read.All","User.read" -Environment China
Device code | Use Role and      Application Delegation Permission | Yes | Connect-MgGraph      -ClientId $clientId -TenantId  $tenantID -Scopes      "User.Read.All","User.read" -Environment China      -UseDeviceAuthentication



</div>

<!--EndFragment-->
</body>

</html>
Issue Description#
Cannot use Microsoft Graph PS SDK in Mooncake.
Always hit error AADSTS700016, the specific application was not installed in your tenant.


 
 

Troubleshoot#
	1. Try to find the managed application(1st party application in this portal) [https://firstpartyportal.msidentity.com/](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Ffirstpartyportal.msidentity.com%2F&data=04%7C01%7CBing.Lin%40microsoft.com%7C754134fc26d5459f7e1408d9ef845197%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637804173893881136%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=nGqQB0aiYrkN4GaxAEcDo5qSKDq0LAkW6HJ5DEudKTw%3D&reserved=0)
	Not found.
	2. Compare with Public Azure:
	Ø Public Azure: this application was installed automatically in all tenants, and you can use the service principle to login SDK PS.
	Ø Mooncake: there is no this application installed, no way to use PS SDK for AAD totally.
 
	3. Find the application name in Public Azure and actually it is not a 1st party application at all!
	Get-AzureADApplication -Filter "AppId eq '14d82eec-204b-4c2f-b7e8-296a70dab67e'" 
	
	Get-azureAdserviceprincipal -Filter "AppId eq '[839858a7-cb51-4fcf-ad2f-222fe0d2d0d0](http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=839858a7-cb51-4fcf-ad2f-222fe0d2d0d0%27)' "
	
	
 

Solution#
	1. The Microsoft Graph PowerShell app registration is not a 1P appId.  It is created as a 3P appId.  There has been no appId provisioned into mooncake. Users should consider adding a special application registration for Mooncake..
	This effort will build upon the existing model used by GE - [microsoftgraph/microsoft-graph-explorer-v4#955](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fmicrosoftgraph%2Fmicrosoft-graph-explorer-v4%2Fpull%2F955&data=04%7C01%7CBing.Lin%40microsoft.com%7C754134fc26d5459f7e1408d9ef845197%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637804173893881136%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=FFk8KPgEPoCRasnEobcsXOCETvzDNitELXv8%2BilNk%2Bg%3D&reserved=0).
	 
	2. Steps:
	Ø Register an app in your tenant
	Ø Grant permission
	Ø Upload cert 
	Ø Install cert in your client
		 
	3. Two ways to complete login:
	· Connect-MgGraph -Scopes "User.Read.All" -ClientId "8ea6979f-b3d1-44bb-bdb2-5eac81fe8e0e" -TenantId "954ddad8-66d7-47a8-8f9f-1316152d9587" -Environment China -UseDeviceAuthentication 
	

	这样也可以：
	Connect-MgGraph -Scopes "User.Read.All" -ClientId "8ea6979f-b3d1-44bb-bdb2-5eac81fe8e0e" -TenantId "954ddad8-66d7-47a8-8f9f-1316152d9587" -Environment China
 
	· Or use cert to login silently.
	Connect-MgGraph -Environment China -AppId "8ea6979f-b3d1-44bb-bdb2-5eac81fe8e0e" -TenantId "954ddad8-66d7-47a8-8f9f-1316152d9587" -CertificateThumbprint "5AC15796AD7CCB6848B919ADE688126297229D59" -Debug
	get-mgcontext 
	
	
1. 关于Microsoft Graph支持的身份验证方式， 目前， 在Azure China Cloud中， 缺省的Graph Powersehll App并不存在，所以只能接受以下三类登录
 	Required permission type	User Interactive required	Sample command 
Application Only	Application Permission	No	$Body = @{
			    Grant_Type = "client_credentials"  
			    Scope      =  $Scope
			    client_Id = $clientID    
			    client_secret  = $clientSecret 
			}
			$authUri = [https://login.chinacloudapi.cn/$tenantID/oauth2/v2.0/token](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flogin.chinacloudapi.cn%2F%24tenantID%2Foauth2%2Fv2.0%2Ftoken&data=05%7C01%7CBing.Lin%40microsoft.com%7Ca51f709990b6416f893708da74f0d50e%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637950875086227969%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=FFQMPHmOhu54AMGYLzAuJWkacgm2OZWlEzL5ztnwKnI%3D&reserved=0)
			$TokenResponse = Invoke-RestMethod -Uri $authUri -Method POST -Body $Body
			$token= $($TokenResponse.access_token)
User Authenrication	Use Role and Application Delegation Permission	Yes	Connect-MgGraph -ClientId $clientId -TenantId  $tenantID -Scopes "User.Read.All","User.read" -Environment China
Device code	Use Role and Application Delegation Permission	Yes	Connect-MgGraph -ClientId $clientId -TenantId  $tenantID -Scopes "User.Read.All","User.read" -Environment China -UseDeviceAuthentication