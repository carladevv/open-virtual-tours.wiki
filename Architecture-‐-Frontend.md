React.js frontend explanation.
```mermaid
graph TD;
three-js-->react-three/fiber;
react-three/fiber-->ReactJSApp;
react-router-dom-->ReactJSApp;
axios-->ReactJSApp;
ReactJSApp-->StaticHTMLBuild;
StaticHTMLBuild-->NginXServer;
SSLCert-->NginXServer;
NginXServer-->RestAPI;
RestAPI-->NginXServer;
```