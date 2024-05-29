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
### Environment, Exhibit, Panel
```mermaid
graph TD;
SetupFile--> |NEW Example data| ResourceModel;
ResourceModel-->resource.controller;
resource.controller-->resource.routes;
resource.routes--> |POST| createOne;
resource.routes--> |GET| getOne;
resource.routes--> |GET| getArray;
resource.routes--> |GET| getAll;
resource.routes--> |GET| getPage;
resource.routes--> |PUT| updateOne;
resource.routes--> |DELETE| deleteOne;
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