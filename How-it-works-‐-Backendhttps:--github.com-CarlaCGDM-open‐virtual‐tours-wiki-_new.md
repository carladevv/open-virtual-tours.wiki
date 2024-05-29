## Structure and dependencies
The backend of the application holds a basic Node.js REST API built with [express](https://www.npmjs.com/package/express) that connects to a MongoDB database through [mongoose](https://www.npmjs.com/package/mongoose). It includes secure authentication through [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) and handles Same-Origin Policy and file upload through the [cors](https://www.npmjs.com/package/cors) and [multer](https://www.npmjs.com/package/multer) packages.
```mermaid
---
title: Backend API
---
graph TD;
id1[(MongoDB)] <-->|mongoose| id2[NodeJSApp]
express-->id2[NodeJSApp];
cors-->id2[NodeJSApp];
multer-->id2[NodeJSApp];
jsonwebtoken-->id2[NodeJSApp];
id2[NodeJSApp]<-->|POST, GET, PUT, DELETE| HTTPRequest;
```
## DB Resources
The MongoDB database holds all the information regarding the tour's environment as well as the 3D models and image panels on storage and on display. Additionally, it stores user data and contains a 'configuration' singleton object with the information that will be displayed on the tour's welcome page. 
```mermaid
---
title: ER diagram
---
erDiagram
    CONFIG
    CONFIG {
string authorName
        string authorEmail
        string title
        string description
        string theme
    }
    ENVIRONMENT }o--o{ PANEL : contains
ENVIRONMENT  }o--o{  MODEL : contains
ENVIRONMENT  }o--||  USER : contains
USER  }o--||  ROLE : contains
    ENVIRONMENT {
        string name
string description
boolean isSelected
        string modelURL
string imgURL
string pathURL
string modelAuthor
string modelLicense
USER uploadedBy
array[EXHIBIT] exhibitSlots
array[PANEL] panelSlots
timestamp createdAt
timestamp updatedAt
    }
    PANEL {
        string name
        string description
string imgURL
string imgAuthor
string imgLicense
timestamp createdAt
timestamp updatedAt
    }
MODEL {
        string name
        string description
string modelURL
string imgURL
string modelAuthor
string modelLicense
timestamp createdAt
timestamp updatedAt
    }
USER {
        string username
        string email
string password
array[ROLE] roles
timestamp createdAt
timestamp updatedAt
    }
ROLE {
        string name
timestamp createdAt
timestamp updatedAt
    }
```
## API Endpoints
The API offers all the endpoints that are needed for the end users to be able to view the tour as well as for the admin and editor users to login/logout, create new users and edit the contents of the tour and the containing website as they see fit. 
### Environment, Model, Panel
```mermaid
---
title: Environment, Model and Panel resource endpoints
---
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
---
title: User and Auth resource endpoints
---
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
---
title: Config resource endpoints
---
graph TD;
SetupFile--> |NEW Singleton| ConfigModel;
ConfigModel-->config.controller;
config.controller-->config.routes;
config.routes--> |GET| getOne;
config.routes--> |PUT| updateOne;
```