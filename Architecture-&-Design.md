## Structure and dependencies
The backend of the application consists of a basic Node.js REST API built with [express](https://www.npmjs.com/package/express) that connects to a MongoDB database through [mongoose](https://www.npmjs.com/package/mongoose). It includes secure authentication through [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) and handles Same-Origin Policy and file upload through the [cors](https://www.npmjs.com/package/cors) and [multer](https://www.npmjs.com/package/multer) packages.

The frontend of the application consists of a React.js single page application that uses the Three.js library through react-three/fiber and react-router-dom to navigate between the main tour and the admin section of the website. The application is built and hosted through an nginx server.
```mermaid
graph TD;
id1[(MongoDB)] <-->|mongoose pkg| id2[NodeJSApp]
express--> id2[NodeJSApp];
cors--> id2[NodeJSApp];
multer-->id2[NodeJSApp];
jsonwebtoken-->id2[NodeJSApp];
three-js--> |react-three/fiber| ReactJSApp;
react-router-dom-->ReactJSApp;
axios-->ReactJSApp;
ReactJSApp--> |Static HTML build| NginXServer;
SSLCert-->NginXServer;
NginXServer<--> |HTTP requests| id2[NodeJSApp];
```
## Database
### ER diagram
```mermaid
erDiagram
    CONFIG }o--||  ENVIRONMENT : contains
    CONFIG {
        string contactEmail

        string themeURL
        string tourTitle
        string tourDescription
        ENVIRONMENT tourEnvironment
    }
    ENVIRONMENT }o--o{ PANEL : contains
ENVIRONMENT  }o--o{  MODEL : contains
USER  }o--||  ROLE : contains
    ENVIRONMENT {
        string name
string description
        string modelURL
string imgURL
string author
string license

arr[MODEL] modelSlots
arr[PANEL] panelSlots
    }
    PANEL {
        string name
        string description
string imgURL
string imgAuthor
string imgLicense
    }
MODEL {
        string name
        string description
string modelURL
string imgURL
string modelAuthor
string modelLicense
    }
USER {
        string username
        string email
string password
arr[ROLE] roles
    }
ROLE {
        string name
    }
```
## Backend API
### Environment, Model and Panel resource endpoints
```mermaid
graph TD;
SetupFile--> |NEW Example data| ResourceModel;
ResourceModel-->resource.controller;
resource.controller-->resource.routes;
resource.routes--> |POST| createOne;
resource.routes--> |GET| getOne;
resource.routes--> |GET| getArray;
resource.routes--> |GET| getAll;
resource.routes--> |GET| getSearch;
resource.routes--> |GET| getSorted;
resource.routes--> |GET| getPage;
resource.routes--> |PUT| updateOne;
resource.routes--> |DELETE| deleteOne;
```
### User endpoints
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
### Config endpoints
```mermaid
graph TD;
SetupFile--> |NEW Singleton| ConfigModel;
ConfigModel-->config.controller;
config.controller-->config.routes;
config.routes--> |GET| getOne;
config.routes--> |PUT| updateOne;
```
### File upload
## Frontend
### API layer
### Admin page
### Login system
### Parsing GLTF files
### 
## Deployment
```mermaid
graph TD;
    ReactApp-->NginxServer;
    SSLCertificate-->NginxServer;
    NginxServer--> |Dockerfile| DockerCompose;
    NodeJSServer--> |Dockerfile| DockerCompose;
    DBVolume-->MongoDB;
    MongoDB--> |Dockerfile| DockerCompose;
    DockerCompose--> |github actions runner| AWSEC2Instance;
    ElasticIP-->AWSEC2Instance;
```
### NginX
### Github actions
### Docker & Docker Compose
### AWS