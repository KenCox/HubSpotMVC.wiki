# Creating a HubSpot Contact and Company from an ASP.NET MVC Site
[HubSpot](https://www.hubspot.com/) is a popular customer relations management (CRM) platform that offers a REST API for third-party integrations. Trouble is, HubSpot hasn't done a good job of guiding developers through a simple setup and integration scenario. This document provides the simplest steps to get a HubSpot account, create your API key and set up a barebones MVC/HubSpot integration.
## Create Your Developer Account and Test Hub
You can sign up for a free developer account on HubSpot. The developer account is limited in that you can work with the API to add Contacts to HubSpot but _you don't get the Marketing dashboard to see a list of those contacts with the HubSpot UI_. This was a very confusing waste of time. **What you need is the full-featured trial version of HubSpot**.
### Creating a Developer Account
1. Navigate to https://developers.hubspot.com/
1. In the upper right area, click Create an Account.
1. Fill in the developer account details (as shown in the image below) and click Start Building Apps:

![HubSpot Developer Account](https://github.com/KenCox/HubSpotMVC/blob/master/GistImages/createhubspotdevacct.png)

HubSpot announces that your account is ready and then shifts to the Development screen.

### Creating a HubSpot Test Hub
1. While still logged in to HubSpot with your developer account, click the **Testing** menu item at the top left area of the screen as shown in the following image:

![Testing Menu](https://github.com/KenCox/HubSpotMVC/blob/master/GistImages/hubspottest.png)

1. On the Testing page, near the bottom, click Start testing.
1. On the Create Test Hub ID pop-up, provide a test hub name (for example, hubspotmvc) and click Create as shown in the image below:

![Create Test Hub ID](https://github.com/KenCox/HubSpotMVC/blob/master/GistImages/hotspotcreatetesthug.png)

The Testing page displays a grid with the Test Hub you just created, as shown in the following image:

![Test Hub Created](https://github.com/KenCox/HubSpotMVC/blob/master/GistImages/hubspottestidcreate.png)

### Generate Your HubSpot API Key

1. Click the Profile and Preferences area in the top right of the screen:

![Profile and Preferences](https://github.com/KenCox/HubSpotMVC/blob/master/GistImages/hubspotintegrations.png)

1. Click Integrations.
2. On the Integrations screen click HubSpot API Key and then click Generate New Key:

![HubSpot API Key](https://github.com/KenCox/HubSpotMVC/blob/master/GistImages/hotspotgenerateAPIKey.png)

The new HAPIkey appears along with the API Key History as shown below:

![HubSport HAPIKey](https://github.com/KenCox/HubSpotMVC/blob/master/GistImages/hotspotgeneratedHAPIKey.png)

Copy the HAPIKey to a file and save it for use in a following step. **Do not publish your API key publicly**.

## Create an ASP.NET MVC Integration for HubSpot

Once you have a HubSpot Test Hub and API key, you can create an ASP.NET MVC application that inserts a contact and a company into the Test Hub. This topic uses a simple REST client to provide .NET bindings for the HubSpot CRM from https://github.com/dmitrybakaev/hubspot-rest-client

### Create an ASP.NET MVC Web Site

1. In Visual Studio 2015 or later, create a new ASP.NET Web Application named HubSpotIntegrationExample (File > New Project > ASP.NET Web Application) choosing the MVC template.

![Visual Studio MVC Web Application](https://github.com/KenCox/HubSpotMVC/blob/master/GistImages/visualstuidiowebapplication.png)

1. From GitHub, download the archive of the Visual Studio project from [dmitrybakaev/hubspot-rest-client](https://github.com/dmitrybakaev/hubspot-rest-client/archive/master.zip)
1. Unarchive the hubspot-rest-client to your local machine, retaining the folder structure.
1. In the Visual Studio HubSpotIntegrationExample solution, add the HubSpotRestClient project (Add > Existing Project).
1. In the Visual Studio HubSpotIntegrationExample project, add a reference to the HubSpotRestClient project.
1. Ensure that the solution builds. (You may need to use the Nuget Package Manager to adjust versions of some components.)
1. In the Visual Studio HubSpotIntegrationExample project, from the Controllers folder, open HomeController.cs in the editor.
1. Replace the existing Index() method with the following code:

`        public ActionResult Index()`

            `{`

            `var client = new HubSpotClient("bb23c39e-6585-4cf4-bae2-30c1be7dd07d");`

            `client.Add(new Company`
                `{`
                `name = "Ajax Corp Inc.",`
                `description = "Company description"`
                `});`
            `client.Add(new Contact`
                `{`
                `firstName = "Joe",`
                `lastname = "Schmoe",`
                `address = "123 No Street",`
                `city = "Somecity",`
                `state = "YourOwnState",`
                `zip = "123456",`
                `company = "Ajax Corp Inc.",`
                `email = "joe@ajaxcorpinc.net",`
                `phone = "(705) 555-1212",`
                `website = "https://github.com/dmitrybakaev/hubspot-rest-client"`
                `});`
            `return View();`
            `}`


![Add Reference](https://github.com/KenCox/HubSpotMVC/blob/master/GistImages/HubSpotIntegrationExamplereference.png)

![Marketing Hub](https://github.com/KenCox/HubSpotMVC/blob/master/GistImages/hubspotmarketinggetstarted.png)
, asking you to create your first application as shown in the image below.


![HubSpot Create First Application](https://github.com/KenCox/HubSpotMVC/blob/master/GistImages/hubspotcreatefirstapplication.png)

1. On the Welcome To HubSpot screen click Continue With This Users as shown in the image below:

![HubSpot Continue With User](https://github.com/KenCox/HubSpotMVC/blob/master/GistImages/hubspotcontinuewithuser.png)

### Creating Your First Application

1. On the Applications window, click Create Application. In the pop-up window (shown below), fill in the App name and click Create.

![HubSpot Create App](https://github.com/KenCox/HubSpotMVC/blob/master/GistImages/hubspotmvcintegration.png)


 
## Generate Your HubSpot API Key (HAPIkey)
A HAPIkeys allows your MVC site to use the HubSpot APIs. In this case, we use the Contact and Company API

