# Day 10 - Registries

## Docker Hub
- Public registry for sharing Docker images globally
- Commands:
  ```bash
  docker login                          # Login to Docker Hub
  docker push username/image:tag        # Push image to Docker Hub
  docker pull username/image:tag        # Pull image from Docker Hub
  ```

## Azure Container Registry (ACR)
- Microsoft's private registry for secure Azure integration
- Commands:
  ```bash
  az acr login --name <registry-name>   # Login to ACR
  docker tag image:tag <registry>.azurecr.io/image:tag  # Tag image for ACR
  docker push <registry>.azurecr.io/image:tag           # Push to ACR
  ```
