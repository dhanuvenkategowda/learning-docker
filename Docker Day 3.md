## Day 3: Images vs Containers

### 1. Docker Images
- A Docker image is a lightweight, immutable, read-only template.
- It contains the application code, runtime, libraries, dependencies, and filesystem.
- Images are built from a `Dockerfile` using layers.
- Each layer represents a filesystem change (add file, install package, set environment).
- Layers are stacked and shared between images to save space.

### 2. Image Layers
- Layers are generated from each `RUN`, `COPY`, `ADD`, and other Dockerfile instructions.
- Docker uses a layered filesystem:
  - base layer
  - intermediate layers
  - final layer
- When an image is updated, only changed layers are created again.
- Layers are cached, which speeds up rebuilds.
- Shared layers across images reduce disk usage.

### 3. Docker Tags
- Tags are human-readable aliases for image IDs.
- Syntax: `repository:tag` (example: `ubuntu:latest`, `ubuntu:22.04`).
- If no tag is specified, Docker uses `:latest` by default.
- Tags help manage versions and deploy specific image versions.
- Example:
  - `docker build -t ubuntu:1.0 .`
  - `docker tag ubuntu:1.0 registry.example.com/ubuntu:1.0`

### 4. docker images
- `docker images` lists local images.
- Output columns:
  - `REPOSITORY`
  - `TAG`
  - `IMAGE ID`
  - `CREATED`
  - `SIZE`
- Useful to verify which images exist locally before running or removing them.

### 5. docker rmi
- `docker rmi` removes one or more local images.
- Example: `docker rmi ubuntu:1.0`
- If an image is used by a container, Docker may refuse removal unless the container is removed first.
- Use `docker images -a` to see all images, then delete unused ones to reclaim disk space.
- Removing an image deletes its tag reference and may free layer storage if no other image uses the same layer.

### 6. Image Registries
- An image registry stores and distributes Docker images.
- Common registries:
  - Docker Hub
  - GitHub Container Registry
  - Azure Container Registry
  - AWS Elastic Container Registry
  - Google Container Registry
- You `push` images to registries and `pull` images from registries.
- Example:
  - `docker login`
  - `docker push myregistry/ubuntu:1.0`
  - `docker pull myregistry/ubuntu:1.0`

### 7. Images vs Containers
- Image:
  - Static blueprint
  - Read-only
  - Built once, reused many times
- Container:
  - Running instance of an image
  - Writable layer on top of image layers
  - Starts, stops, and can be removed
- Multiple containers can run from the same image simultaneously.
- Containers are ephemeral; images are persistent.

### 8. Practical Workflow
1. Create `Dockerfile`
2. Build image:
   - `docker build -t ubuntu:latest .`
3. List images:
   - `docker images`
4. Run container:
   - `docker run -d --name ubuntu-container ubuntu:latest`
5. Remove unused images:
   - `docker rmi ubuntu:latest`
6. Push to registry:
   - `docker tag ubuntu:latest myregistry/ubuntu:latest`
   - `docker push myregistry/ubuntu:latest`

### 9. Key Takeaways
- Images are the packaged app; containers are running instances.
- Layers make Docker efficient and cache-friendly.
- Tags identify specific image versions.
- `docker images` inspects local image inventory.
- `docker rmi` cleans up unused images.
- Registries share images across teams and environments.