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
UploadFileForm --> |modelURL, imageURL| CreateEnvironmentResourceForm;
UploadFileForm --> |modelURL, imageURL| CreateModelResourceForm;
CreateModelResourceForm --> |userInput + modelURL/imageURL| ModelAPI.createOne;
CreateEnvironmentResourceForm --> |userInput + modelURL/imageURL + extractedMarkerData| EnvironmentAPI.createOne;
```