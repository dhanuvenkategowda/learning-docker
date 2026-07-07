# Day 5 — Dockerfile deep-dive

- COPY vs ADD: COPY copies files/dirs from the build context into the image; ADD does the same but also supports remote URLs and auto-extracts local tar archives (prefer `COPY` unless you need `ADD`).
	- Build (uses COPY/ADD in Dockerfile): `docker build -t myapp:latest .`  - Simple: Build the image from the Dockerfile and tag it `myapp:latest`.
	- Verify copied files: `docker run --rm myapp:latest ls -la /app`  - Simple: Run the image and list files in `/app`.

- CMD vs ENTRYPOINT: `CMD` defines default runtime arguments (overridable by `docker run`), `ENTRYPOINT` sets the executable; combine `ENTRYPOINT` + `CMD` to set a fixed command with default args.
	- Run using CMD defaults: `docker run --rm myimage`  - Simple: Start the container using its default command.
	- Override CMD by passing args: `docker run --rm myimage arg1 arg2`  - Simple: Start the container and replace the default command arguments.
	- Override ENTRYPOINT: `docker run --rm --entrypoint /bin/sh myimage -c 'echo hello'`  - Simple: Replace the container's entry program to run a custom shell command.

- WORKDIR: sets the working directory for subsequent instructions and the default working dir at container start; it is created if missing.
	- Show WORKDIR inside container: `docker run --rm myimage pwd`
	- Show WORKDIR inside container: `docker run --rm myimage pwd`  - Simple: Print the container's default working directory.
	- Override at runtime: `docker run --rm -w /other myimage pwd`  - Simple: Temporarily use `/other` as the working directory for this run.

- ENV: sets environment variables during build and makes them available at runtime; do not store secrets in `ENV`.
	- Build-time ENV baked into image: `docker build -t myimage .`
	- Build-time ENV baked into image: `docker build -t myimage .`  - Simple: Build the image; `ENV` values in the Dockerfile become defaults inside the image.
	- Set/override at runtime: `docker run --rm -e MYVAR=value myimage`  - Simple: Set or change an environment variable for this run.
	- Use env file: `docker run --rm --env-file .env myimage`  - Simple: Load environment variables from a `.env` file when running.

- EXPOSE: documents the ports the container listens on (for users and tooling); it does not publish ports by itself.
	- Dockerfile: `EXPOSE 80`
	- Dockerfile: `EXPOSE 80`  - Simple: Declare the container listens on port 80 (informational).
	- Publish a port: `docker run --rm -p 8080:80 myimage` (host:container)  - Simple: Make the container's port 80 available on host port 8080.

- ARG: defines build-time variables available during `docker build`; they are not persisted to the runtime container unless also set with `ENV`.
	- Use a build arg: `docker build --build-arg APP_VERSION=1.2.3 -t myimage .`
	- Use a build arg: `docker build --build-arg APP_VERSION=1.2.3 -t myimage .`  - Simple: Give the build a value (like a version) that is used only during the build.
	- `ARG` is not available at `docker run` unless explicitly stored in `ENV`.  - Simple: Build-only values are not available when the container runs unless you save them as environment variables.

	---

	**Short Dockerfile snippets (very short) — each followed by a one-line simple meaning**

	- COPY:
	```dockerfile
	FROM alpine:latest
	WORKDIR /app
	COPY . /app
	```
	Simple: Copy the current folder into `/app` inside the image.

	- ADD (shows tar auto-extract):
	```dockerfile
	FROM alpine:latest
	ADD archive.tar.gz /app/
	```
	Simple: Add and auto-extract a tar file into `/app`.

	- ENTRYPOINT + CMD:
	```dockerfile
	FROM python:3.11-slim
	WORKDIR /app
	COPY app.py /app/
	ENTRYPOINT ["python","app.py"]
	CMD ["--help"]
	```
	Simple: `ENTRYPOINT` sets the program, `CMD` gives default args you can change.

	- WORKDIR:
	```dockerfile
	FROM node:20-alpine
	WORKDIR /usr/src/app
	COPY package.json .
	```
	Simple: Set the folder where commands run and files are placed.

	- ENV:
	```dockerfile
	FROM nginx:alpine
	ENV APP_ENV=production
	```
	Simple: Set a default environment variable inside the image.

	- EXPOSE:
	```dockerfile
	FROM nginx:alpine
	EXPOSE 80
	```
	Simple: Tell others the container listens on port 80.

	- ARG:
	```dockerfile
	FROM alpine
	ARG APP_VERSION=1.0
	RUN echo "Building version $APP_VERSION"
	```
	Simple: Provide a value used only while building the image.

