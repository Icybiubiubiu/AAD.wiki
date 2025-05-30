Introduction
This guide provides initial instructions on troubleshooting iOS and macOS brokers and device registration scenarios. It includes steps for identifying common scenarios, collecting logs, and addressing known issues.

General Information
What are brokers?
Brokers are applications that facilitate secure communication between client applications and identity providers. They handle authentication requests, manage tokens, and ensure that security policies are enforced. On iOS and macOS, brokers like Microsoft Authenticator and Intune Company Portal play a crucial role in enabling Single Sign-On (SSO) and device compliance.

Device Registration and authentication
Device registration is the process of registering a device with an identity provider to enable secure access to corporate resources. This involves an exchange of a cryptographic keypair that gets stored in the backend of the identity provider. Identity provider issues back a deviceId and a certificate to the client. Client will use this cryptographic device identity during identity operations.

It’s important to highlight that device authentication must involve a cryptographic handshake (e.g. presenting a signed JWT, Client TLS handshake, etc), and not a presentation of a plaintext deviceId. Due to its cryptographic nature, device authentication that relies on Client TLS mechanism sometimes gets impacted by other processes that intervene with the TLS handshake, such as network proxies, antiviruses, etc.

To successfully complete device authentication, application needs to be supported.

The following apps are generally supported:

Apps integrated with MSAL libraries and capable of calling a platform broker
Browsers listed in [this list](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-conditions#supported-browsers) 
Other apps might be supported in more advanced scenarios, such as when SSO extension is enabled in the Browser SSO mode, but those are generally more nuanced
Device management, also known as MDM
Device management, also known as Mobile Device Management (MDM), involves installing a configuration profile on devices. This profile grants the MDM backend control over the device, such as the ability to push apps, enforce system updates, and ensure compliance. On Apple devices, MDM implementation is separate from our apps and fully controlled by Apple. The MDM app's role is to initiate the download of the configuration profile to the device, which can also occur through a browser experience (known as web enrollment). Once the profile is installed, the integration occurs between the MDM server and the MDM agent managed by Apple, and our client-side code doesn’t play much of a role in that process.

Device compliance
To ensure that a device used to access corporate data is compliant, tenant admins can enforce this through a conditional access policy. To comply with such a policy, the user will need to make their device MDM-managed and create an Entra ID registration. After that, the MDM backend needs to be notified about the Entra ID registration (also known as linking).

For Intune, this process involves an app, such as Company Portal or Microsoft Authenticator, sending a signed blob of data to the MDM backend. This blob is signed with Entra ID device registration keys. The Company Portal app is generally involved in this process when the user uses the app to download the initial configuration profile. For scenarios where the Company Portal isn’t involved, such as web enrollment or automated device enrollment (ADE), the process is orchestrated by the SSO extension inside the Microsoft Authenticator app. This is also known as JIT-registration (just-in-time registration).

For third-party MDMs on iOS devices, this process involves invoking the broker app to request an access token with a deviceId claim. To achieve this, third-party MDMs typically use our MSAL libraries and pass a special "claims request parameter" that either ensures the deviceId of an existing Entra ID device registration is returned in the resulting token or initiates a new registration before the token is returned. The broker orchestrates this registration. The third-party MDM client then sends this token to its backend to complete the linking process.

The process is very similar on macOS, except that device registration occurs before token acquisition through a special invocation command of the Company Portal app, whose sole purpose is to perform Entra ID device registration. After this, the token is retrieved through MSAL with a deviceId claim and sent to the MDM backend to complete the linking process.

Once linking is completed, the third-party MDM reports device compliance by sending a signal from its backend to the Intune partner compliance API, which then reports compliance to Entra ID on the backend.

Supported scenarios
Brokers
On iOS, there’s a managed and un-managed broker.

Unmanaged broker will only be used for interactive requests. All communication happens using iOS URL schemes and broker response is encrypted. Broker will return a refresh token back to the app and app will use that refresh token by itself silently until it’s no longer usable, at which point, it will come back to the broker interactively.
Managed broker is only available on MDM-managed devices. It’s called Entra ID SSO extension. It relies on the Apple Enterprise SSO feature and admin needs to enable it in their MDM profile. In case of a managed broker, it also supports silent token operations, so all token requests should be going through the broker on MDM-managed devices.
For macOS, we presently support only a managed broker, specifically the Entra ID SSO extension. This functions similarly to the iOS SSO extension and does not return a refresh token to the application.
The Apple engineering team is developing an alternative method to invoke the broker, available on unmanaged Mac devices. This new method, called XPC, will function similarly to the SSO extension but without relying on the SSO extension mechanism. It is expected to be released in the first half of 2025. However, it will not support advanced scenarios such as Platform SSO, which enables you to log in to a Mac machine using your Entra ID credentials.
Native and Browser SSO requests
Managed iOS and Mac brokers (SSO extension) support 2 modes: operation mode and Browser SSO mode

Operation mode:

Native apps, such as desktop or mobile apps like Outlook, use MSAL or OneAuth/MSAL libraries to call broker via operation APIs. These APIs clearly define all necessary request parameters for the broker to return a specific access token or fail. Thus, most of the processing happens on the client side.

A few notes about the operation API mode:

If broker doesn’t have a PRT yet for a requested account, broker will always acquire a PRT.
If a PRT is invalid or doesn’t have sufficient claims, when broker operates in the operation API mode, it will prompt user for additional sign-in or MFA operation and will attempt to upgrade the PRT with those additional claims.
Supported apps:

Apps integrated with OneAuth/MSAL or MSAL Obj-C
Browser SSO mode:

Browser apps and those not integrated with MSAL or OneAuth MSAL use Browser SSO APIs. In Browser SSO mode, the broker provides a temporary SSO artifact that is not linked to any particular app or token. The app uses this SSO artifact as a header, and Entra ID will verify it. If accepted, Entra ID will issue a specific artifact for the web or non-MSAL app. Most of the processing logic in this case occurs on the server side.

A few notes about the Browser SSO mode:

If broker doesn’t have any PRT yet, broker will prompt user to acquire their first PRT unless this has been disabled (browser_sso_interaction_enabled=0). Broker will not prompt for second or third PRT in this mode. If user selects a different account in the browser, there’ll be no SSO.
Maximum of 3 PRTs are supported.
For three scenarios, if the Primary Refresh Token (PRT) is not sufficient, the broker will prompt the user for additional actions before proceeding. This allows the user to continue enjoying Single Sign-On (SSO) between the browser and native apps. This process is called Browser PRT recovery and is currently supported for the following scenarios: (1) when the PRT is invalid due to a password change, (2) when additional Multi-Factor Authentication (MFA) is needed, (3) or when the PRT is invalid due to a sign-in frequency policy. For other scenarios, such as the requirement to use a phishing-resistant MFA through the Authentication Strengths policy, PRT recovery is not currently supported, and the user will need to complete the interruption separately in the browser and for native apps.
Supported apps:

For Safari, no additional configuration is needed to enable Browser SSO
For Chrome, user needs to install a [Chrome extension](https://chromewebstore.google.com/detail/microsoft-single-sign-on/ppnbnpeolgkicgegkbkbjmhlideopiji?hl=en)  in Chrome
For Edge, user needs to sign into their Edge profile
For custom native apps not using MSAL libraries, the admin must add them to the SSO extension bundleId allow-list to mark them as trusted. This is documented [here](https://learn.microsoft.com/en-us/entra/identity-platform/apple-sso-plugin#enable-sso-for-specific-apps) 
General SSO extension pre-requisites:

SSO extension relies on Apple’s Extensible SSO implementation. There’re multiple pre-requisites for it to work properly, including successful associated domain validation. There’s a separate very detailed troubleshooting guide available here about the same, which includes ways to validate customer’s [network setup](https://learn.microsoft.com/en-us/entra/identity/devices/troubleshoot-mac-sso-extension-plugin?tabs=flowchart-ios) 
Browser SSO functions through Apple's use of SSO extension in the low-level CFNetwork APIs. However, some apps don't utilize CFNetwork APIs for their network or web views and therefore won't support Browser SSO mode (e.g. Chrome on Mac needs a separate extension).
Unmanaged scenarios

Unmanaged iOS broker currently only supports operation APIs. This means that when device is not managed, all browsers or apps that don’t integrate with MSAL or OneAuth/MSAL will be not able to call broker, or consume artifacts, like device identity or SSO headers from the broker.

The future unmanaged Mac broker will support both operation and Browser SSO APIs. However, users will need a browser extension for Chrome and Safari. Edge will be able to directly use it, but users must sign into their Edge profile.

Platform SSO
On macOS devices, users can bridge the gap between their local Mac device login and Entra ID login when the SSO extension is enabled and configured with an additional Platform SSO setup. A separate, comprehensive Troubleshooting guide for Platform SSO is available here: https://supportability.visualstudio.com/AzureAD/_wiki/wikis/AzureAD/1220619/MacOS-Platform-SSO-Extension

Broker apps
Microsoft Authenticator is the broker app on iOS
Microsoft Company Portal is the broker app on Mac
Device registration
iOS:

Device registration can be done by:

Company portal app during Intune device enrollment
Microsoft Authenticator app during sign-in as a pre-requisite for Intune app protection policies
Microsoft Authenticator app during sign-in as a request by 3rd party MDM to link with Entra ID for device compliance updates
Microsoft Authenticator app during first sign-in as part of the shared device mode setup
Microsoft Authenticator app during Phone sign-in setup as a pre-requisite
Manually by the end user in the Microsoft Authenticator app settings
Maximum device registration number:

Supports multiple. 1 registration per tenant. No support for guest registrations, it always happens in the home tenant.
Hardware binding:

Currently device registration keys are stored in the iOS keychain. Those don’t migrate to a different device and they are protected at rest, but not hardware-backed.
By Q3 CY25, iOS will be using hardware backed registrations for all customers both at rest and in runtime. Those keys will be backed by Apple Secure Enclave.
Join types:

Always Workplace Join/Entra ID registered
macOS:

Device registration can be done by:

Company portal app during Intune device enrollment
Company portal app as a request by 3rd party MDM to with Entra ID for device compliance updates
SSO extension as part of the Platform SSO device registration
Maximum device registration number:

Always maximum 1. If new tenant is registered, old one will be removed. No support for guest registrations, it always happens in the home tenant.
Hardware binding:

On any non-PSSO devices, currently device registration keys are stored in the Mac login keychain. Those migrate to a different device, and they are not hardware-backed.
By Q3 CY25, Mac will be using hardware backed registrations for all customers both at rest and in runtime. Those keys will be backed by Apple Secure Enclave.
PSSO-registrations are hardware backed by Apple Secure Enclave and keys are managed by Apple.
Join types:

PSSO devices are Entra Joined
All other devices are Workplace Join/Entra registered
Collecting logs
Collect SSO Extension logs - iOS

The end-user can send the iOS SSO extension logs from the Microsoft Authenticator app by following these steps:

Open the Microsoft Authenticator app
Tap the menu option (looks like a hamburger) in the upper left.
Tap the Send feedback option.
Tap the Having trouble option.
Tap the View diagnostic section.
Tap Send to upload the logs to Support. This provides the user with an Incident ID, which they must provide to the support engineer.
Support engineers with an Incident ID can retrieve the logs in Azure Support Center.
Navigate to Sign-Ins
Select Authenticator App Logs
enter the customer's Incident ID and click Run.
SSO extension logs will be in the MicrosoftAuthenticatorSSOExtensionLogs file. Non SSO extension broker logs will be in the MicrosoftAuthenticatorLogs file.

Collect SSO Extension logs – MacOS

All activity related to device registration and user sign-in is captured within the SSOExtension*.log files. These can be collected multiple ways:

Using Company Portal

Launch Company Portal (no need to sign in).
From the menu select Company Portal > Settings > Advanced logging and place a check next to Turn on advanced logging.
From the menu bar select Help > Save diagnostic report. NOTE: In MacOS, the application menu bar is decoupled from the app itself. The menu bar that appears at the top of the desktop becomes the menu bar for the active application.
Now that the trace has been sent, from the menu select Company Portal > Settings > Advanced logging and uncheck next to Turn on advanced logging.
Save the Company Portal Log to place of your choice (for example: Desktop).
Have the customer upload the logs to the case.
Extract the Company Portal.zip file and open the SSOExtension.log file with any text editor.
Collect Chromes's Microsoft Single Sign On Extension logs – MacOS

Confirm SSO-Extension is enabled (please refer to the SSO-Extension guideline)

Confirm Microsoft Single Sign On is extensions is installed: https://chromewebstore.google.com/detail/microsoft-single-sign-on/ppnbnpeolgkicgegkbkbjmhlideopiji?hl=en 

Go to "/Library/Google/Chrome/NativeMessagingHosts/", open com.microsoft.browsercore.json file, make sure the "path" is pointing the BrowserCore inside Company Portal app. (for example: "path": "/Applications/Company Portal.app/Contents/Resources/BrowserCore")
If the path is wrong, re-install the CP.

Collect BrowserCore app logs: open "Console" app, select your Mac in Devices list, start streaming. In Search, input "BrowserCore". Change filter from "Any" to "Process". Make sure "info" messages are ON: Action -> Include Info Messages

Collect browser logs: Chrome -> Developer Mode -> Console

Capture decrypted network trace for [login.microsoft.com](http://login.microsoft.com/)  in .har format (you can use Fiddler or Charles). 4.4 Record video. After the repro, save all logs/network trace/video recording and send to us.

Understanding logs
Covered in this guide: https://supportability.visualstudio.com/AzureAD/_wiki/wikis/AzureAD/1220619/MacOS-Platform-SSO-Extension?anchor=understand-structure-of-sso-extension-logs