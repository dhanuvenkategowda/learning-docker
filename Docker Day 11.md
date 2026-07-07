# Day 11 - Image Optimization

## Multi-stage Builds
- Reduce image size by building in one stage and copying artifacts to final stage
- Commands:
  ```bash
  FROM node:18 AS builder
  WORKDIR /app
  COPY . .
  RUN npm install && npm run build
  
  FROM node:18-alpine
  COPY --from=builder /app/dist ./dist
  CMD ["node", "dist/server.js"]
  ```

## Slim Base Images
- Use lightweight base images like alpine, slim, or distroless to minimize image size
- Commands:
  ```bash
  docker build -f Dockerfile -t app:slim .        # Build with slim base
  docker images | grep app                        # Compare image sizes
  ```

## .dockerignore
- Exclude unnecessary files from build context to speed up builds
- Example:
  ```
  node_modules
  .git
  .env
  dist/
  ```

## Layer Caching
- Order Dockerfile commands to maximize cache hits and reduce rebuild time
- Best practice: Place frequently changing commands at the end, stable commands at the beginning
