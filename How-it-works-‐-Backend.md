## General structure
The backend of the application consists of a Node.js express server and a MongoDB database.
```mermaid
graph TD;
id1[(MongoDB)] <-->|mongoose| id2[NodeJSApp]
express-->id2[NodeJSApp];
cors-->id2[NodeJSApp];
morgan-->id2[NodeJSApp];
jsonwebtoken-->id2[NodeJSApp];
id2[NodeJSApp]<-->|POST, GET, PUT, DELETE| HTTPRequest;
```
mongoose: Makes DB connection and requests to MongoDB easier.

express: Allows us to turn our node.js app into a server.

cors: Handles same origin policy for browser requests.

morgan: Handles file upload.

jsonwebtoken: Allows us to secure routes and offer authentication.
## Data structure
ER Diagram
## API Endpoints
The endpoints of the application for each resource.
### Environment
```mermaid
graph TD;
EnvironmentModel-->environment.controller;
environment.controller-->environment.routes;
environment.routes--> |POST| createOne;
environment.routes--> |GET| getOne;
environment.routes--> |GET| getAll;
environment.routes--> |GET| getPage;
environment.routes--> |PUT| updateOne;
environment.routes--> |DELETE| deleteOne;
```
### Exhibit
```mermaid
graph TD;
ExhibitModel-->exhibit.controller;
exhibit.controller-->exhibit.routes;
exhibit.routes--> |POST| createOne;
exhibit.routes--> |GET| getOne;
exhibit.routes--> |GET| getArray;
exhibit.routes--> |GET| getAll;
exhibit.routes--> |GET| getPage;
exhibit.routes--> |PUT| updateOne;
exhibit.routes--> |DELETE| deleteOne;
```
### Panel
```mermaid
graph TD;
PanelModel-->panel.controller;
panel.controller-->panel.routes;
panel.routes--> |POST| createOne;
panel.routes--> |GET| getOne;
panel.routes--> |GET| getArray;
panel.routes--> |GET| getAll;
panel.routes--> |GET| getPage;
panel.routes--> |PUT| updateOne;
panel.routes--> |DELETE| deleteOne;
```
### User
```mermaid
graph TD;
SetupFile--> |NEW Superuser| UserModel;
SetupFile--> |NEW Admin, Editor| RoleModel;
UserModel-->user.controller;
user.controller-->user.routes;
user.routes--> |GET| getOne;
user.routes--> |GET| getAll;
user.routes--> |POST| createOne;
UserModel-->auth.controller;
RoleModel-->auth.controller;
APISecret-->auth.controller;
auth.controller-->auth.routes;
auth.routes--> |POST| signUp;
signUp-->createOne;
auth.routes--> |POST| signIn;
```
### Config
```mermaid
graph TD;
SetupFile--> |NEW Singleton| ConfigModel;
ConfigModel-->config.controller;
config.controller-->config.routes;
config.routes--> |GET| getOne;
config.routes--> |PUT| updateOne;
```