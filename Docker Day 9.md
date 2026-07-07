# Multi-Container Docker Compose Project

## Web Service
- Serves as the primary service handling incoming requests and application logic
- Depends on Redis for caching and Postgres for persistent data storage

## Redis Service
- Provides in-memory caching layer to improve application performance and reduce database queries
- Operates independently within Docker network and accessible through service discovery

## Postgres Service
- Relational database storing persistent application data with ACID compliance
- Communicates through defined network connections and ensures reliable data persistence

## Service Dependencies
- Web service requires both Redis and Postgres running before full functionality, creating a dependency chain
- Docker Compose orchestrates networking and service discovery for seamless inter-service communication
