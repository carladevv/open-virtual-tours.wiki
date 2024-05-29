## General structure
The backend of the application consists of a Node.js express server and a MongoDB database.
```mermaid
graph TD;
id1[(MongoDB)] <-->|mongoose| id2[NodeJSApp]
express-->id2[NodeJSApp];
cors-->id2[NodeJSApp];
morgan-->id2[NodeJSApp];
jsonwebtoken-->id2[NodeJSApp];
id2[NodeJSApp]<-->HTTPRequest;
```
mongoose: Makes DB connection and requests to MongoDB easier.

express: Allows us to turn our node.js app into a server.

cors: Handles same origin policy for browser requests.

morgan: Handles file upload.

jsonwebtoken: Allows us to secure routes and offer authentication.
## Data structure
The data is structured like this:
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
```mermaid
graph TD;
ExhibitModel-->exhibit.controller;
exhibit.controller-->createOne;
exhibit.controller-->getOne;
exhibit.controller-->getArray;
exhibit.controller-->getAll;
exhibit.controller-->getPage;
exhibit.controller-->updateOne;
exhibit.controller-->deleteOne;
```
```mermaid
graph TD;
UserModel-->user.controller;
user.controller-->getOne;
user.controller-->getAll;
APISecret-->auth.controller;
UserModel-->auth.controller;
RoleModel-->auth.controller;
auth.controller-->signUp;
auth.controller-->signIn;
```