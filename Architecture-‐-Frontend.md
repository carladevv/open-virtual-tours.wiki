React.js frontend explanation.
```mermaid
graph TD;
three-js--> |react-three/fiber| ReactJSApp;
react-router-dom-->ReactJSApp;
axios-->ReactJSApp;
ReactJSApp-->StaticHTMLBuild;
StaticHTMLBuild-->NginXServer;
SSLCert-->NginXServer;
NginXServer<--> |HTTP requests| RestAPI;
```

### File upload
React.js frontend explanation.

```mermaid
graph TD;
UploadModelFileForm --> FileUploadAPI.uploadModel;
UploadModelFileForm --> FileUploadAPI.uploadEnvironment;
UploadModelFileForm --> | generated thumbnail image| FileUploadAPI.uploadImage;
FileUploadAPI.uploadImage--> |imageURL| CreateEnvironmentResourceForm;
FileUploadAPI.uploadEnvironment --> |modelURL| CreateEnvironmentResourceForm;
FileUploadAPI.uploadModel --> |modelURL| CreateModelResourceForm;
CreateModelResourceForm --> |userInput + modelURL/imageURL| ModelAPI.createOne;
CreateEnvironmentResourceForm --> |userInput + modelURL/imageURL + extractedMarkerData| EnvironmentAPI.createOne;
UploadIMGFileForm --> |imageURL| CreatePanelResourceForm;
CreatePanelResourceForm --> |userInput + imageURL| PanelAPI.createOne;
FileUploadAPI.uploadImage--> |imageURL| CreateModelResourceForm;
```

```mermaid
graph TD;
userInputData-->load3DModel-->takeModelSnapshot-->confirm;
```