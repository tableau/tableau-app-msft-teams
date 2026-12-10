[![Tableau Supported](https://img.shields.io/badge/Support%20Level-Tableau%20Supported-53bd92.svg)](https://www.tableau.com/support-levels-it-and-developer-tools)
# Setup Guide

## Prerequisites

In order to use the Tableau App for Microsoft Office, you need a few things:

* **Tableau Cloud** or **Tableau Server** \- You will need to be an admin on your Tableau Cloud site or Tableau Server.  We use [connected apps](https://help.tableau.com/current/online/en-us/connected\_apps\_direct.htm) to provide a single-sign on experience, so you will need a Tableau admin to set that up.  If using Tableau Server, there are some additional considerations:
  * Tableau Server must be running version 2023.1 or newer.  
  * The Tableau app communicates with Tableau Server via REST API calls.  If your Tableau Server is behind a firewall, you must provide access from the Tableau teams app (```tableau-ms-teams-prod-gycea7csh5hsbfh5.a02.azurefd.net```).  If you require IP ranges for allow-listing incoming HTTP requests, please add the below CIDR blocks to your allow-list:
    ```
    4.152.0.0/15
    20.2.0.0/16
    ```
  * The Tableau app uses the Embedding API to embed interactive dashboards from Tableau Server.  So your end users will need to be able to access Tableau Server in the same way they access Microsoft Teams.  The specific requirements will vary depending on your implementation of Microsoft Teams, for example if users must be on the VPN to use Teams then their Tableau access needs to match that.  Or if they access Teams through the public internet, then Tableau would also need to be accessible through the public internet.  Keep in mind Teams also has mobile apps, so the users may try and access Tableau Server from their mobile devices as well.
* **Microsoft E365 Subscription** \- The Tableau app is built to work within Microsoft Teams, so you will need an [E365 subscription](https://www.microsoft.com/en-us/microsoft-365/products-apps-services).  Depending on your organization’s [policies](https://learn.microsoft.com/en-us/microsoftteams/app-policies), you may also need to be an E365 admin in order to install the app.  
* **Microsoft Teams and/or Office** \- In order to use the Tableau app, you will need access to Microsoft Teams and/or Office.  You can use either the [Desktop app](https://www.microsoft.com/en-us/microsoft-teams/download-app) or login to M365 using your [web browser](https://teams.microsoft.com/).  
* **User mappings** \- The end users of the Tableau app will already be licensed for Microsoft Teams/Office, but they will also need licenses for Tableau.  Additionally, the end users' Entra profiles (used by Teams) must contain an attribute that matches the user's Tableau username (for single-sign on)

# Step 1: Install the app for Office

## Tableau Server

Legacy Office add-ins use an XML manifest for installation.  Since this is a non-standard installation path, there are a few extra steps to complete the installation.  

### Step 1.1: Get the Tableau App manifest

Download the legacy xml manifest file `manifest.xml` from [this repository](https://raw.githubusercontent.com/tableau/tableau-app-msft-teams/refs/heads/tbinns/legacy-xml-office-addin/appManifest/manifest.xml).  Before we can use it though, we’ll have to make some edits.  Open up the manifest.xml file in a text edit.  Search the manifest.json file for all occurrences of ```https://online.tableau.com```.  Replace this with the hostname of your Tableau Server environment.  For example, if your Tableau Server is found at ```https://analytics.company.com``` then you would use ```https://analytics.company.com``` as the new value.  There should be one occurrences that need to be changed:

* ```<AppDomains>```

Optionally, you may change the app's name to Tableau Cloud or Tableau Server depending on which platform you are using.  This can be done in the following places:

* ```<DisplayName>```
* ```<bt:ShortStrings>```
    
Save the changes, and it is ready to install

### Step 1.2: Install the Tableau App for Office

Open the [Microsoft 365 Admin Center](https://admin.cloud.microsoft/) and navigate to the **Settings -> Integrated Apps** tab.  Click the **Upload Custom Apps** button.

![Manage office addins](/public/images/image56.png)

Choose ```Office Add-in with an XML manifest``` as the App Type, and upload the xml file from step 1.1.  Next, specify which users/groups should have access to the addin.

![Upload office addin](/public/images/image57.png)

Accept the required permissions[^1], and click the **Finish Deployment** button to complete the installation[^2].   

# Step 2: Configure the app to work with your Tableau site(s)

## First time setup

After installing the app for the first time, users will see the Tableau icon in the ribbon of Word, Powerpoint, and Excel.  Assuming no sites have already been configured for your azure tenant tenant, you will see a landing page that prompts you to enter some authentication details. 

If you are using Tableau Server and want to use the [default site](https://help.tableau.com/current/server/en-us/sites_intro.htm#the-default-site), leave the site name input field blank.
![Ininital setup](/public/images/image8.png)
Use the below documentation to create a direct trust connected app in Tableau, and enter those details into this form.  

[Tableau Cloud: Create Direct Trust Connected App](https://help.tableau.com/current/online/en-us/connected\_apps\_direct.htm\#create-a-connected-app)

[Tableau Server: Create a Direct Trust Connected App](https://help.tableau.com/current/server/en-us/connected_apps_direct.htm)

When you click the **Add Site Config** button, the Tableau app will verify your connected app details actually work before saving them.  It uses the connected app details to create a JWT and tries to authenticate to the Tableau site using an attribute of your Microsoft Entra user profile.  
![Entra Profile image](/public/images/entra-user-profile.png)

There are a few options for the User Mapping Attribute.

#### Attributes from the Microsoft Teams SDK:
* [Preferred_Username](https://learn.microsoft.com/en-us/microsoftteams/platform/tabs/how-to/authentication/tab-sso-code#:~:text=user%27s%20display%20name.-,preferred_username,-%3A%20The%20app%20user%27s): The Teams user's email address, from the Teams SDK. In some cases, this value can differ from the email defined in Microsoft Entra.
* [User Principal Name](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/plan-connect-userprincipalname#what-is-userprincipalname): This is the primary way users login to Microsoft Entra

#### Attributes from the user's Microsoft Entra profile:
* [Primary Email](https://learn.microsoft.com/en-us/graph/api/resources/user?view=graph-rest-1.0#properties:~:text=%24select.-,mail,-String): This corresponds to the ```user.mail``` attribute, and represents the user's Email address 
* [Mail Nickname](https://learn.microsoft.com/en-us/graph/api/resources/user?view=graph-rest-1.0#properties:~:text=%24select.-,mailNickname,-String): This corresponds to the ```user.mailNickname``` attribute, and represents an alias for th user.
* [Employee ID](https://learn.microsoft.com/en-us/graph/api/resources/user?view=graph-rest-1.0#properties:~:text=a%20user.-,employeeId,-String): This corresponds to the ```user.employeeId``` attribute, and represents an employee identifier assigned by the organization.
* <a href="https://learn.microsoft.com/en-us/graph/api/resources/user?view=graph-rest-1.0#properties:~:text=on%20null%20values).-,onPremisesDistinguishedName,-String">On-premise Distinguished Name</a>: This corresponds to the ```user.onPremiseDistinguishedName``` attribute, and represents the distinguished name (DN) synced from an on-premise Active Directory. 
* <a href="https://learn.microsoft.com/en-us/graph/api/resources/user?view=graph-rest-1.0#properties:~:text=on%20null%20values).-,onPremisesUserPrincipalName,-String">On-premise user principal name</a>: This corresponds to the ```user.onPremiseUserPrincipalName``` attribute, and respresents the userPrincipalName synced from an on-premise Active Directory.
* <a href="https://learn.microsoft.com/en-us/graph/api/resources/user?view=graph-rest-1.0#properties:~:text=%2C%20le).-,onPremisesSamAccountName,-String">On-premise SAM Account Name</a>: This corresponds to the ```user.onPremiseSamAccountName``` attribute, and represents the samAccountName synced from an on-premise Active Directory.
* [Extension Attribute X](https://learn.microsoft.com/en-us/graph/extensibility-overview?tabs=http): Microsoft Entra allows adding up to 15 [extra attributes](https://learn.microsoft.com/en-us/graph/extensibility-overview?tabs=http#extension-attributes) to a user's Entra profile.  These options are there for when your Tableau username does not exist anywhere else in Microsoft Entra.  You can use an extension attribute to store the Tableau username for each Entra user, and then select this option in the Teams app.

If the Tableau authentication API call fails OR returns your Tableau user role as something other than Server/Site Admin, it won’t let you continue.  This is to ensure only a valid Tableau admin is creating the connection.  Don’t forget to enable the connected app in Tableau, otherwise the connectivity test will fail.

In general, we recommend not specifying an allow-list of domain because it applies only to the Embedding API.  REST API calls (used for authenticating, getting view/metric metadata, and preview images) will not respect the domain allow list.  If you really want to specify some domains to allow-list within the connected app, use the domains listed below:
```
tableau-ms-teams-prod-gycea7csh5hsbfh5.a02.azurefd.net
teams.microsoft.com
*.teams.microsoft.com
teams.cloud.microsoft
*.teams.cloud.microsoft
*.sharepoint.com
```
The first domain is where our app service is hosted, the next 4 cover Microsoft Teams, and the last one covers Word, PowerPoint, and Excel files (since they are stored in SharePoint).  You may need to specify additional domains, if you are using the app in other platforms (outlook, m365, etc).  Microsoft provides a list of domains for their platforms [here](https://learn.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges?view=o365-worldwide#microsoft-teams).  

Click on the below image, to watch our getting started [video](https://www.youtube.com/watch?v=nsa123RgCO0) on YouTube:

[![Getting Started with the Tableau app for Microsoft Teams](https://img.youtube.com/vi/nsa123RgCO0/0.jpg)](https://www.youtube.com/watch?v=nsa123RgCO0)


## Managing your sites

Once your app has been configured for 1 or more sites, you can always get back to the site manager by using the **Configuration** tab within the Personal App.  This page verifies that you are a Tableau admin, and then shows a list of any connected apps already setup.  You can add or delete connected apps using this page.  We’ve limited the app to just a single connected app per Teams tenant \+ Tableau site.

![manage sites](/public/images/image2.png)



# Notes
[^1]:  Note that the privilege level for this addon's permissions will appear as **high**.  This is due to the ```Document.ReadWrite.User``` permission, which allows us to read and write to a user's files.  This is required to insert and update Tableau images.
[^2]:  Note that the deployment of Office addins can take some time (usually 10-15 minutes, but [up to 72 hours](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/centralized-deployment-faq?view=o365-worldwide#how-long-does-it-take-for-add-ins-to-show-up-for-all-users-)) before appearing for end users.  This also applies to updating/removing Office addins.  
