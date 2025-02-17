To deploy the application we use the main branch from which we build to the cloud through the pipeline file.

To develop the application locally we need to change a few things to make sure we can still launch it locally. We need to externalize all the relevant variable names to two different .env files that we can swap (.env and .env_dev). We need to create two different docker-compose files that we can launch with different commands, then the rest is handled automatically by the application. In the Dockerfiles we specify a production environment and a development environment.

# The development environment
I'll be using Docker, docker-compose and VSCode (with the [dev-containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension) in UNIX
## 1. Cloning the project
First we need to clone the project to our local computer through VSCode.
## 2. Docker permissions
To allow the dev-containers extension to see our running containers, we need to be able to [run docker commands from a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user).
## 3. Running the containers
Making sure we have Docker and docker-compose installed, we run `docker compose -f compose-dev.yaml up --build`. 
## 4. Seeing your containers in VSCode
We need to switch the context in the dev-containers extension to "default". We can check docker is using the default context in the terminal with the command `docker context show`.
## 5. Developing inside the containers
Follow [this guide](https://code.visualstudio.com/docs/devcontainers/containers).
