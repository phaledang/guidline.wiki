# Using sharepoint graph api to get page content
## 1.1	Steps to get page content:
This API is used to get page content [https://graph.microsoft.com/v1.0/sites/{{site_id}}/pages/{{page_id}}](https://graph.microsoft.com/v1.0/sites/%7b%7bsite_id%7d%7d/pages/%7b%7bpage_id%7d%7d) 
So, to get the page content, follow steps are needed:
•	Get site id
•	Get page ids
•	Get page content
### 1.1.1	Get site id
To get site id, use this api
[https://graph.microsoft.com/v1.0/sites/{{ternant-name}}.sharepoint.com:/sites/{{site-name}}/](https://graph.microsoft.com/v1.0/sites/%7b%7bternant-name%7d%7d.sharepoint.com:/sites/%7b%7bsite-name%7d%7d/)

### 1.1.2	Get page ids
Call pages api to get api then filter the expected pages
 [https://graph.microsoft.com/v1.0/sites/{{site_id}}/pages](https://graph.microsoft.com/v1.0/sites/%7b%7bsite_id%7d%7d/pages)  

### 1.1.3	 Get page content 
Use the pages/{page_id} to get the content. Normally the content is in description field but please check on other cases
Could you ?$select=Description to get only Description field
 [https://graph.microsoft.com/v1.0/sites/{{site_id}}/pages/{{page_id}}?$select=Description](https://graph.microsoft.com/v1.0/sites/%7b%7bsite_id%7d%7d/pages/%7b%7bpage_id%7d%7d?$select=Description)

## Test the api in postman
### 2.1	To test with imported postman files
* Import the postman file and env
* Replace the token value in the environment
* Login to https://developer.microsoft.com/en-us/graph/graph-explorer
* Try a SharePoint api sample
* Click access token to copy the token
<img src="https://github.com/user-attachments/assets/3b223f33-51ab-4fbd-af44-db3dcd6af9c9" width="480">
































