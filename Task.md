# Motivation:
Using technologies similar to what we internally use.
* ASP.NET - Lifetime, services, API, Dependency Injection 
* JSON Serialization / Deserialization
* Databases
* Logging
* Web Frontend (Javascript, Vue, Bootstrap etc.)

# Tasks: 
## Create clean file structure:  
This means that each endpoint has it's own folder.  
Controllers only do minimal call into handlers. Handlers have most of a business logic in them.  
Whole project should be written in C# 10 / .NET 6  
If you are unsure Microsoft repository for ASPNET has nearly perfect file structure, naming, etc..  
Endpoint structure should look like this:    
* Areas
  * EndpointA
    * ControllerA
    * HandlerA
    * Models, Helpers...
  * EndpointB
    * ControllerB
    * HandlerB
    * ...  
## Create actual storage for users:
Active Directory, where user can register and login.  
https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-overview

## Create page where user can fill up information about his car and then get a car insurance based on information provided (older the car more expensive it gets etc.)
Page with information about the car (Type, brand, model, year made, crashed, last service etc.)  
Save this insurance contract to some for of storage (maybe use one already used for profile picture?) and connect it with the user in some form.  
User then should be able to open page and see his insurance contract and edit some information about it.  
He should be able to add additional insurance as bonus (insurance of the front windows for example).  
He should see what he should be paying per-month.  
Create internal business logic that scores each brand based on how easy it is to repair and then based on that calculate cost of the insurance (for example Skoda or Volkswagen would be cheapest to repair but Rolls-Royce would be expensive)  
This means that you have to have some sort of car brand enum to show to user and to keep in the storage (for example so that insurance company knows how many of each brand is insured)  
  
If creating new Database:  
Add database of your choosing. Try [Azure Table Storage](https://docs.microsoft.com/en-us/azure/storage/tables/table-storage-overview)  
Data storage tools. (Try [data table library](https://docs.microsoft.com/en-us/dotnet/api/overview/azure/data.tables-readme-pre))  