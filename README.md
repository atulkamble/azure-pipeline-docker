# Minimal Docker app and Azure Pipelines example

This repository contains a minimal Node.js web app packaged in Docker and an `azure-pipelines.yml` pipeline that builds and pushes the Docker image.

Files included:
- `app/index.js` - minimal Express app
- `package.json` - app dependencies and start script
- `Dockerfile` - builds the image
- `.dockerignore` - ignores node_modules and logs
- `azure-pipelines.yml` - pipeline that builds and pushes image

Setup
1. Create a service connection in Azure DevOps for Docker Hub or Azure Container Registry (ACR). For ACR use `Azure Container Registry` connection; for Docker Hub use a Docker registry connection.
2. In the pipeline, set the variable `imageRegistry` to your registry (e.g., `myregistry.azurecr.io` or `docker.io/youruser`) and `imageRepository` to the repo name (e.g., `myapp`). If using Docker Hub and a namespace, include it (`youruser/myapp`).
3. Optionally set `imageTag` variable (defaults to build id) or leave blank to use the build number.

Local test

Build locally:

```bash
docker build -t myapp:local .
```

Run locally:

```bash
docker run -p 3000:3000 myapp:local
# then open http://localhost:3000
```

Queue the pipeline

Push this repo to your Azure DevOps project and use the `azure-pipelines.yml` to create a new pipeline pointing to this repository.
