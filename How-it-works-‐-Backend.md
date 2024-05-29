The backend of the application consists of a Node.js server and a MongoDB database. 
```mermaid
graph TD;
mongoose-->NodeJSApp;
MongoDBDatabase-->mongoose;
express-->NodeJSApp;
cors-->NodeJSApp;
morgan-->NodeJSApp;
NodeJSApp-->HTTPResponse;
```