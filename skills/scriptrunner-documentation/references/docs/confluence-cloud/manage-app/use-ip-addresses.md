# Use IP Addresses

- Platform: confluence-cloud
- Space: SR4CC
- Hierarchy: Manage App
- Doc ID: doc-sr4cc-19ead30d-cce3-4e1d-8511-b510a76fcaa7-27a428a3527f9455
- Source: https://docs.adaptavist.com/sr4cc/latest/manage-app/use-ip-addresses

Learn how to use ScriptRunner for Confluence Cloud's IP address to configure your firewall or network security settings.

You can use ScriptRunner for Confluence Cloud's IP addresses to configure your firewall or network security settings, allowing traffic from the app. This is essential for establishing a secure and reliable integration between your system and ScriptRunner for Confluence Cloud, particularly when the app needs to communicate with on-premises infrastructure or cloud services protected by a firewall.

## Important Information Regarding ScriptRunner and Network Security

-   CertainScriptRunner functionalities may be affected when operating within environments protected by firewalls or within corporate networks that enforce strict security protocols.
-   To ensure uninterrupted service and optimal performance, your network administrator may need to allowlist specific IP addresses used by ScriptRunner.
-   To request the current list of IP addresses, please submit a Support ticket via our [Adaptavist Product Support Portal](https://the-adaptavist-group-support.atlassian.net/servicedesk/customer/portal/18). Our Support team will promptly provide you with the necessary information and any additional guidance you may need.
-   Please note that access to our IP addresses for allowlisting is granted selectively, based on specific customer requirements and use cases. This approach helps us maintain the highest standards of service quality and network security across all customers.
-   Additionally, we reserve the right to update our hosting infrastructure or modify IP addresses as needed. In such cases, affected customers will be notified well in advance to allow sufficient time for any required adjustments.
-   Once you have requested the IP addresses from Support, you can consult [Atlassian's documentation](https://support.atlassian.com/security-and-access-policies/docs/specify-ip-addresses-for-product-access/) for instructions on how to allowlist IP addresses on Atlassian Cloud products. 📶 However, you should note that requests made to the Atlassian Cloud REST APIs using ScriptRunner's built-in HAPI and Groovy REST API clients bypass IP allowlisting, as per [Atlassian's documentation](https://support.atlassian.com/security-and-access-policies/docs/specify-ip-addresses-for-product-access/).
-   You should also update allowlists on any additional systems that have IP allowlisting configured to which your scripts need to make requests once the IP addresses have been issued to you by our Support team.
