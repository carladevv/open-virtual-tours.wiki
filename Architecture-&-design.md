## Structure and dependencies
The backend of the application consists of a basic Node.js REST API built with [express](https://www.npmjs.com/package/express) that connects to a MongoDB database through [mongoose](https://www.npmjs.com/package/mongoose). It includes secure authentication through [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) and handles Same-Origin Policy and file upload through the [cors](https://www.npmjs.com/package/cors) and [multer](https://www.npmjs.com/package/multer) packages.

The frontend of the application consists of a React.js single page application that uses the Three.js library through react-three/fiber and react-router-dom to navigate between the main tour and the admin section of the website. The application is built and hosted through an nginx server.
```mermaid
graph TD;
id1[(MongoDB)] <-->|mongoose| id2[NodeJSApp]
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
    DockerCompose--> |github actions runner| VPSInstance;
    StaticIP-->VPSInstance;
```
### NginX
### Github actions
### Docker & Docker Compose
### AWS