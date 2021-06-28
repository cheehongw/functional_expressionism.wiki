## Backend application design

On the backend side, the NodeJS server exposes a set of API endpoints, using ExpressJS to handle routing. Internally, the application follows a layered design, separating the HTTP layer from the service layer and then the mongoDB clusters,

![Backend Architecture](https://www.coreycleary.me/_next/static/media/Express-REST-API-Struc.aa7ecaa0c41dbb7344c70665a5f5e259.png)

### HTTP Layer

Within the HTTP layer contains routers and controllers, each with their own purpose.

Type| What it does
----|-------------
Routers| Defines the API endpoints/routes an external caller can use to query the application, and routes each HTTP request to the appropriate controller.
Controllers| Receives the HTTP request object from the Routers, pull out relevant request params and perform relevant calls to services.

As our application is still rather simple, we have merged the controllers with the services. As we develop the application further, we will separate the concerns between the controller and services.

### Business Logic Layer

The business logic layer contains the logic of how we handle the parsed request. In our application, this contains the database models that are used to access the database. For now, our application contains 3 data models, which encapsulate the 3 types of data that we have: `Location` `Stall` and `Dish`

### Models