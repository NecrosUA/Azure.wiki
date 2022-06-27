# Motivation:
Using technologies similar to what we internally use.
* ASP.NET - Lifetime, services, API, Dependency Injection 
* JSON Serialization / Deserialization
* Databases
* Logging
* Web Frontend (Javascript, Vue, Bootstrap etc.)

# Tasks: 
## Create clean file structure:
This means that each endpoint has it's own folder. Controllers only do minimal call into handlers. Handlers have most of a business logic in them.
* Areas
  * EndpointA
    * ControllerA
    * HandlerA
  * EndpointB
    * ControllerB
    * HandlerB