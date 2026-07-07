# Day 8: Docker Compose Basics

## What Learned

Discovered YAML - clean, readable format using key-value pairs instead of cluttered JSON syntax. Spaces matter, tabs break everything.

## Key Actions Taken

**Created docker-compose.yml** with multiple services defined in YAML format.

**Configured Networking** - services automatically connected via service names, no manual network creation needed.

**Set Environment Variables** - database credentials and connection strings configured without hardcoding.

**Mapped Ports** - exposed 8080:80 for web, 3306:3306 for database.

**Used Volumes** - enabled data persistence even after container restarts.

**Executed docker-compose up** - started all services with single command instead of running separate docker run commands.

**Ran docker-compose down** - stopped and removed all containers cleanly.

## Examples Used

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"

  db:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: root
    volumes:
      - mysql-data:/var/lib/mysql
    ports:
      - "3306:3306"

volumes:
  mysql-data:
```

## Benefits Realized

Eliminated manually executing multiple docker commands. Entire stack now launches with single command. Services networked automatically. Configuration centralized in one YAML file. Easy cleanup with down command. Reproducible across any environment.
