Our Project uses the Model-View-controller (MVC) architectural pattern, to ensure a clear separation of concerns, which improves testability, maintainability and organizing code.

## Main directories:
*  routes Defines the API endpoints  and attach them to the specific controller,(such as userRoutes.js)
*  models: this directory contains files that interacts with the database stored in mysql,(such as: userModel.js).
*  controllers:acts a bridge between models and routes, handles user requests from routes, and interacts with models to retrieve the db. (such as userController.js).

When a client makes a request to an API endpoint defined in the routes, the request is handled by a specific function in the controllers. The controller then interacts with the models to fetch or modify data in the MySQL database. Finally, the controller sends a response back to the client."
