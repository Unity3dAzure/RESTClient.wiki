RESTClient for Unity samples:

* [Azure Function HTTP Trigger for Unity](https://github.com/Unity3dAzure/RESTClient/wiki/Sample-usage)

## How to use RESTClient to make client for a REST API
Check out samples:
* [Azure App Services for Unity](https://github.com/Unity3dAzure/AppServices)  
* [Azure Storage Services for Unity](https://github.com/Unity3dAzure/StorageServices)  

## How App Services for Unity uses RESTClient
The App Service client uses [ZumoClient](https://github.com/Unity3dAzure/AppServices/blob/master/ZumoClient.cs) -
 which is a subclass of [RestClient](https://github.com/Unity3dAzure/RESTClient/blob/master/RestClient.cs) which handles server certificate validation. (`ZumoClient` exists as a reusable class to provide core App Services to other Azure services. For example Azure Functions will leverage a subset of App Services.)
The Table service uses [ZumoRequest](https://github.com/Unity3dAzure/AppServices/blob/master/http/ZumoRequest.cs) - which is a subclass of [RestRequest](https://github.com/Unity3dAzure/RESTClient/blob/master/http/RestRequest.cs) with common App Service headers and authentication methods to handle the async REST API calls. 