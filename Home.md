Welcome to the Dynamics CRM Integration Plugin for Confluence wiki!

# Preparing Microsoft Dynamics CRM instance

Before using the plugin, any DCRM instance you want to extract data from must be properly configured to interact with the plugin. If you're not responsible for your DCRM instance, please contact your IT support.

First, you must have installed Microsoft Dynamics CRM for client access over the Internet, or an Internet-facing Deployment (IFD). Consult official Microsoft documentation for details on this process. 

Second, in order for your Confluence instance to be able to access data from your DCRM instance, the Dynamics CRM Integration plugin makes use of [Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS). For this to work, the domain serving your DCRM instance must send the appropriate headers. To configure this, log on to the server where your DCRM instance is running and access the **Internet Information Services (IIS) Manager**, select your Microsoft Dynamics CRM in Sites, and click _HTTP Response Headers_ in the IIS tab. Add the two following headers:

* **Access-Control-Allow-Credentials** value: true
* **Access-Control-Allow-Origin** value: http(s)://\<your Confluence domain\>

That's it, if you have any trouble with this section you should consult the official Microsoft documentation for Dynamics CRM, since in-depth installation and configuration of DCRM is really outside the scope of this guide.

# Plugin Installation and Configuration

Simply download the plugin JAR and install it to Confluence using the Universal Plugin Manager. After installation, you can access the plugin configuration page by clicking the "Configure" button on the Universal Plugin Manager or by navigating to http(s)://\<your Confluence instance URL\>/plugins/servlet/identitycrm/admin.

In this page, simply enter the URL to your Organization Root in DCRM (which could be something like https://ServerName.DomainName.com/OrganizationName/) and the plugin will attempt to validate the URL. If it's a valid URL, the browser should launch a pop-up prompting you for your DCRM user credentials. At this moment, you're not actually required to enter valid credentials, the plugin will accept the URL and save the settings independent of the success of this authentication. This happens because the plugin is only analyzing the header of the response to determine if the DCRM instance is returning the necessary headers for [Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS), as mentioned in the previous section.

# Using the plugin

After installing and succesfully setting up the plugin, you're ready to display DCRM data in any Confluence Page. 
When editing a page, simply select Insert \> Other Macros, search for "Dynamics CRM Integration", enter the name to search for in all DCRM accounts in the **Account** field (select the **Match** checkbox if you want a single account returned that matches exactly the name provided) and choose what information you want
displayed in the **Information** drop-down menu. 

![Maco Window](https://marketplace-cdn.atlassian.com/files/images/5387329b-08f2-45cd-9727-7f4503ccddab.png)

When you finish editing the page, you will be prompted for your user credential (as well as any user accessing that same page) and a table with the requested information will be displayed.

# Future Work

Have any suggestions or criticism? Do not hesitate to get in contact with us at the email provided in the Atlassian Marketplace support page for the plugin!