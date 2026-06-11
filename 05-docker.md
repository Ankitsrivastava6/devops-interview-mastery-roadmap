# Docker Interview Mastery

## Core Concepts

**Q1: What is the difference between a container and a virtual machine?**

**Answer:**
```
Virtual Machine:
- Runs full operating system
- Heavy resource usage (GBs of RAM/disk)
- Slow to start (minutes)
- Complete isolation
- Example: VMware, VirtualBox, Hyper-V

Container:
- Shares host OS kernel
- Lightweight (MBs of overhead)
- Fast startup (seconds)
- Process-level isolation
- Example: Docker containers

Key difference: VM virtualizes hardware, container virtualizes OS processes.

I use containers for application deployment because they are faster and use fewer resources.
```

**Memory Hook:** "VM = whole house, Container = apartment in building"

---

**Q2: What is the difference between an image and a container?**

**Answer:**
```
Docker Image:
- Read-only template
- Blueprint for creating containers
- Contains application code, dependencies, configuration
- Stored in registry (Docker Hub, Azure Container Registry)
- Example: nginx:latest, ubuntu:20.04

Docker Container:
- Running instance of an image
- Has writable layer on top
- Isolated application environment
- Can be started, stopped, deleted
- Created from image with: docker run

Relationship:
One image → Many containers
Like: Recipe → Many cakes baked from it
```

---

**Q3: Explain Dockerfile instructions.**

**Answer:**
```
Key Dockerfile instructions:

FROM
- Base image to start from
- Example: FROM ubuntu:20.04

RUN
- Execute command during build
- Creates new image layer
- Example: RUN apt-get update && apt-get install -y nginx

COPY
- Copy files from host to image
- Example: COPY . /app

ADD
- Like COPY but with extra features (URL download, extraction)
- Prefer COPY for simple file copying

WORKDIR
- Set working directory
- Example: WORKDIR /app

ENV
- Set environment variables
- Example: ENV NODE_ENV=production

EXPOSE
- Document which port the app listens on
- Example: EXPOSE 80

CMD
- Default command when container starts
- Only one CMD per Dockerfile
- Example: CMD ["nginx", "-g", "daemon off;"]

ENTRYPOINT
- Configures container as executable
- Often used with CMD

Order matters: Put less-changing instructions first for better caching.
```

---

## Volumes

**Q4: What are Docker volumes?**

**Answer:**
```
Docker volumes provide persistent storage for containers.

Why needed:
- Container data is lost when container is removed
- Need to persist databases, logs, uploads

Types:

1. Named Volumes
```
docker volume create mydata
docker run -v mydata:/data nginx
```
- Managed by Docker
- Stored in /var/lib/docker/volumes/

2. Bind Mounts
```
docker run -v /host/path:/container/path nginx
```
- Maps host directory to container
- Useful for development (live editing)

3. tmpfs Mounts
- Stored in memory, not disk
- Temporary data only

I use named volumes for production databases and bind mounts for development.
```

---

## Networks

**Q5: Explain Docker networking.**

**Answer:**
```
Docker network types:

1. bridge (default)
- Containers on same host communicate via bridge
- Default for docker run
- Containers get IPs like 172.17.0.x

2. host
- Container shares host's network stack
- No network isolation
- Useful for performance-critical apps

3. none
- No networking
- Completely isolated

4. overlay
- Multi-host networking
- Used with Docker Swarm or Kubernetes

5. macvlan
- Assign MAC address to container
- Appears as physical device on network

Creating custom network:
```
docker network create mynetwork
docker run --network=mynetwork nginx
docker run --network=mynetwork --name db mysql
```
Containers on same network can communicate by container name.
```

---

## Multi-Stage Builds

**Q6: What are multi-stage builds?**

**Answer:**
```
Multi-stage builds allow using multiple FROM statements in one Dockerfile.

Purpose:
- Reduce final image size
- Separate build environment from runtime environment

Example for Node.js app:
```
# Stage 1: Build
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY package*.json ./
RUN npm install --production
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

Benefits:
- Final image only contains production code
- No build tools in final image (smaller, more secure)
- Build dependencies not included in production image
```

---

## Docker Compose

**Q7: What is Docker Compose?**

**Answer:**
```
Docker Compose defines and runs multi-container applications using YAML file.

Use cases:
- Applications with multiple services (web + database + cache)
- Development environments
- Testing setups
- CI/CD pipelines

Example docker-compose.yml:
```
version: '3.8'
services:
  web:
    build: .
    ports:
      - "80:80"
    depends_on:
      - db
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: secret
    volumes:
      - db_data:/var/lib/mysql
volumes:
  db_data:
```

Commands:
```
docker-compose up -d      # Start all services
docker-compose down       # Stop and remove
docker-compose logs       # View logs
docker-compose ps         # List services
```
```

---

## Security Best Practices

**Q8: How do you secure Docker containers?**

**Answer:**
```
Security best practices:

1. Use minimal base images
   - alpine or distroless instead of ubuntu
   - Fewer packages = smaller attack surface

2. Run as non-root user
```
RUN adduser --disabled-password appuser
USER appuser
```

3. Scan images for vulnerabilities
```
docker scan myimage
trivy image myimage
```

4. Use specific image tags, not 'latest'
   FROM nginx:1.25-alpine  # Good
   FROM nginx:latest       # Bad

5. Limit container capabilities
```
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE nginx
```

6. Read-only filesystem
```
docker run --read-only nginx
```

7. Resource limits
```
docker run --memory="512m" --cpus="1.0" nginx
```

8. Secrets management
   - Never bake secrets into images
   - Use Docker secrets or external secret managers
```

---

## Common Docker Commands

```
# Container operations
docker run <image>                    # Run container
docker run -d <image>                 # Run in background (detached)
docker run -p 8080:80 <image>         # Port mapping
docker run -v /host:/container <image> # Volume mount
docker run --name mycontainer <image> # Name the container
docker run -e VAR=value <image>       # Environment variable
docker run --rm <image>               # Remove after exit
docker run -it <image> /bin/bash      # Interactive with bash

docker ps                             # List running containers
docker ps -a                          # List all containers
docker stop <container>               # Stop container
docker start <container>              # Start stopped container
docker restart <container>            # Restart container
docker rm <container>                 # Remove container
docker rm -f <container>              # Force remove
docker logs <container>               # View logs
docker logs -f <container>            # Follow logs
docker exec -it <container> bash      # Execute command in running container
docker inspect <container>            # Inspect container details
docker stats                          # Resource usage stats

# Image operations
docker images                         # List images
docker pull <image>                   # Download image
docker push <image>                   # Push to registry
docker build -t myimage .             # Build image from Dockerfile
docker build -t myimage:1.0 .         # Tag with version
docker rmi <image>                    # Remove image
docker rmi -f <image>                 # Force remove
docker image prune                    # Remove unused images
docker system prune                   # Remove everything unused

# Network operations
docker network ls                     # List networks
docker network create mynet           # Create network
docker network connect mynet container # Connect container to network
docker network inspect mynet          # Inspect network

# Volume operations
docker volume ls                      # List volumes
docker volume create myvol            # Create volume
docker volume rm myvol                # Remove volume
docker volume prune                   # Remove unused volumes

# Docker Compose
docker-compose up                     # Start services
docker-compose up -d                  # Start in background
docker-compose down                   # Stop and remove
docker-compose ps                     # List services
docker-compose logs                   # View logs
docker-compose logs -f                # Follow logs
docker-compose build                  # Build images
docker-compose pull                   # Pull images
docker-compose restart                # Restart services
```

---

## Production Scenarios

**Scenario: Container keeps crashing in production**

**Answer:**
```
Investigation steps:

1. Check container status:
```
docker ps -a
docker inspect <container-id>
```

2. Check logs:
```
docker logs <container-id>
docker logs --tail 100 -f <container-id>
```

3. Check resource usage:
```
docker stats
```

4. Common causes:
   - Application error (check logs)
   - Out of memory (increase memory limit)
   - Missing environment variables
   - Database connection failure
   - Health check misconfiguration

5. Debug with shell access:
```
docker exec -it <container-id> /bin/sh
```

6. Check restart policy:
```
docker inspect --format='{{.HostConfig.RestartPolicy}}' <container-id>
```
```

---

**Scenario: "How do you update a running container without downtime?"**

**Answer:**
```
Method 1: Using Docker Compose with rolling update
```
docker-compose up -d --no-deps --scale web=2 web
docker-compose up -d --no-deps --scale web=3 web
docker-compose up -d --no-deps --scale web=2 web  # Remove old
```

Method 2: Blue-green deployment
1. Run new container with new image
2. Test new container
3. Switch load balancer to new container
4. Stop old container

Method 3: Using orchestration (Kubernetes/Docker Swarm)
- Built-in rolling update support
- Health checks before traffic routing
- Automatic rollback on failure

Method 4: For single container (last resort)
```
docker pull newimage
docker stop oldcontainer
docker rm oldcontainer
docker run -d --name newcontainer newimage
```
This has downtime.

Best practice: Use orchestration for zero-downtime deployments.
```

---

**Scenario: "Database container data is lost after container restart."**

**Answer:**
```
Root cause: Container data is ephemeral by default.

Solutions:

1. Use Docker volumes (recommended):
```
docker run -v db_data:/var/lib/mysql mysql:8.0
```
Or in docker-compose:
```
volumes:
  - db_data:/var/lib/mysql
volumes:
  db_data:
```

2. Use bind mounts (for development):
```
docker run -v /host/mysql-data:/var/lib/mysql mysql:8.0
```

3. Backup before removing container:
```
docker exec container mysqldump -u root -p dbname > backup.sql
```

4. Prevent accidental removal:
   - Always use volumes for databases
   - Document volume usage
   - Use docker-compose for consistent setup

Prevention:
- Always use volumes or bind mounts for stateful data
- Document which containers need persistent storage
- Regular backup procedures
- Never use --rm flag with database containers
```

---

## Dockerfile Best Practices

```
1. Use specific base image tags
   FROM node:18-alpine    # Good
   FROM node:latest       # Bad

2. Combine RUN commands to reduce layers
   RUN apt-get update && apt-get install -y package

3. Order instructions by change frequency
   - Least changing first (FROM, install packages)
   - Most changing last (copy application code)

4. Use .dockerignore
   node_modules
   .git
   *.log

5. Don't run as root in production
   RUN adduser --disabled-password appuser
   USER appuser

6. Use multi-stage builds for smaller images

7. Expose only necessary ports

8. Set resource limits at runtime, not in Dockerfile

Example optimized Dockerfile:
```
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
USER node
EXPOSE 3000
CMD ["node", "index.js"]
```
```