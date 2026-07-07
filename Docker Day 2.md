## Day 2 Report: Docker Core CLI Commands

### 1. Overview
This report covers the Day 2 Docker CLI topics:
- `docker pull`
- `docker run`
- `docker ps`
- `docker stop`
- `docker rm`
- `docker logs`
- `docker exec`

It also includes:
- interactive Ubuntu container practice
- image size comparison: Ubuntu vs Alpine vs BusyBox

---

### 2. Core CLI Commands

#### `docker pull`
- Downloads an image from Docker Hub or another registry.
- Example:
  ```bash
  docker pull ubuntu:24.04
  ```
- Use it to ensure the image is available locally before running a container.

#### `docker run`
- Creates and starts a new container from an image.
- Syntax:
  ```bash
  docker run [options] image [command] [args]
  ```
- Example:
  ```bash
  docker run -it ubuntu:24.04 bash
  ```


#### `docker ps`
- Lists currently running containers.
- Example:
  ```bash
  docker ps
  ```
- Show all containers, including stopped ones:
  ```bash
  docker ps -a
  ```

#### `docker stop`
- Stops a running container gracefully.
- Example:
  ```bash
  docker stop ubuntu-shell
  ```

#### `docker rm`
- Removes a stopped container.
- Example:
  ```bash
  docker rm ubuntu-shell
  ```

#### `docker logs`
- Displays logs from a container.
- Example:
  ```bash
  docker logs ubuntu-shell
  ```

#### `docker exec`
- Runs a command inside an existing running container.
- Example:
  ```bash
  docker exec -it ubuntu-shell bash
  ```
- Useful for debugging or inspecting a running container.

---

### 3. Practical Exercise: Ubuntu Container Interactively

Steps:
1. Pull Ubuntu:
   ```bash
   docker pull ubuntu:24.04
   ```
2. Run interactively:
   ```bash
   docker run -it ubuntu:24.04 bash
   ```
3. Verify inside the container:
   ```bash
   uname -a
   ls /
   cat /etc/os-release
   ```
4. Exit:
   ```bash
   exit
   ```

This shows how to launch a container and use an interactive shell.

---

### 4. Image Size Comparison


- Ubuntu is larger but more feature-complete.
- Alpine is much smaller and good for lean containers.
- BusyBox is the smallest, ideal for simple command-based containers.

---



### 5. Recommended Commands

```bash
docker pull ubuntu:24.04
docker run -it --name ubuntu-shell ubuntu:24.04 bash
docker ps
docker logs ubuntu-shell
docker exec -it ubuntu-shell bash
docker stop ubuntu-shell
docker rm ubuntu-shell
```

---

### 6. Summary
- Core Docker CLI commands allow image and container lifecycle management.
- Interactive Ubuntu practice helps build confidence with containers.
- Image sizes demonstrate tradeoffs between compatibility (`ubuntu`) and minimalism (`alpine`, `busybox`).