# PHASE 1 - DOCKER FOUNDATIONS



## Day 4 — First Dockerfile

Focus on writing a Dockerfile, building an image, and deploying a container to EC2.

- Containerization Fundamentals
  - Packages apps and deps into portable containers.
  - Shares host kernel; isolates filesystem and processes.
  - Lighter than VMs; enables fast scaling.
  - Ensures consistent environments across stages.

- Understanding the Dockerfile Structure
  - Dockerfile = declarative infra; builds layered images.
  - `FROM node:20`, `WORKDIR /app`, `COPY app.js .`
  - `EXPOSE 3000`; `CMD ["node","app.js"]` sets startup.
  - Layers make builds reproducible.

- Image Building and Layer Caching
  - `docker build -t my-node-app .` produces an image.
  - Each instruction creates a layer; cache speeds rebuilds.
  - Images are immutable, taggable, and pushable.

- Container Runtime and Networking
  - Run: `docker run -d -p 3000:3000 my-node-app`.
  - `-d` detached; `-p` maps host ⇄ container ports.
  - Port mapping + security enables external access.

- AWS EC2 Integration and Security Configuration
  - Deployed to EC2; security groups block inbound by default.
  - Add TCP/3000 rule to allow access.
  - Public access needs host networking + Docker port mapping.

- Container Lifecycle and Ephemeral Design
  - Containers are ephemeral: create, run, destroy quickly.
  - Persistent state requires external storage (volumes/databases).
  - Ephemeral design enables easy horizontal scaling.

- Verification and End-to-End Testing
  - Confirm app reachable at `http://PUBLIC_IP:3000`.
  - Confirm network path: client → security group → host → container.
  - Validate Dockerfile, image, runtime, and networking together.

- Key Principles and Cloud-Native Architecture
  - Docker fixes "works on my machine" by packaging environments.
  - Images run the same across local, test, and prod.
  - Dockerfile = declarative infra; images = immutable; containers = ephemeral.
  - These patterns enable portability, scalability, and consistency.
