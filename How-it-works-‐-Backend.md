The backend of the application consists of a Node.js server and a MongoDB database. 
```mermaid
graph TD;
Mongoose-->NodeJSApp;
MongoDBDatabase-->Mongoose;
express-->NodeJSApp;
cors-->NodeJSApp;
morgan-->NodeJSApp;
NodeJSApp-->DockerContainer;
```