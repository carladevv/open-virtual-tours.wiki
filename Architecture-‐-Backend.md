## Backend API
### Environment, Model and Panel resource endpoints
```mermaid
graph TD;
SetupFile--> |NEW Example data| ResourceModel;
ResourceModel-->resource.controller;
resource.controller-->resource.routes;
resource.routes--> |POST| createOne;
resource.routes--> |GET| getOne;
resource.routes--> |GET| getAll;
resource.routes--> |GET| getFiltered;
resource.routes--> |PUT| updateOne;
resource.routes--> |DELETE| deleteOne;
```
### User resource endpoints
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
### Config resource endpoints
```mermaid
graph TD;
SetupFile--> |NEW Singleton| ConfigModel;
ConfigModel-->config.controller;
config.controller-->config.routes;
config.routes--> |GET| getOne;
config.routes--> |PUT| updateOne;
```
### File upload