Explanation of the deployment in AWS and DigitalOcean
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