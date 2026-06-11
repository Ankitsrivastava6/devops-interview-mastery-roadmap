# Docker Quick Reference

## Container Operations
```
docker run nginx                    # Run container
docker run -d nginx                 # Detached (background)
docker run -p 8080:80 nginx         # Port mapping
docker run -v /host:/container nginx # Volume mount
docker run --name myapp nginx       # Name container
docker run -e VAR=value nginx       # Environment variable

docker ps                           # Running containers
docker ps -a                        # All containers
docker stop <id>                    # Stop
docker start <id>                   # Start stopped
docker restart <id>                 # Restart
docker rm <id>                      # Remove
docker logs -f <id>                 # Follow logs
docker exec -it <id> bash           # Execute in running
docker stats                        # Resource usage
```

## Image Operations
```
docker images                       # List images
docker pull nginx:alpine            # Download (use specific tag!)
docker build -t myapp:1.0 .         # Build from Dockerfile
docker rmi <image>                  # Remove image
docker image prune                  # Remove unused
```

## Networks & Volumes
```
docker network ls                   # List networks
docker network create mynet         # Create network
docker volume ls                    # List volumes
docker volume create myvol          # Create volume
```

## Docker Compose
```
docker-compose up -d                # Start all services
docker-compose down                 # Stop and remove
docker-compose logs -f              # Follow logs
docker-compose ps                   # List services
docker-compose build                # Build images
```

## Security Best Practices
```
# Run as non-root
RUN adduser --disabled-password appuser
USER appuser

# Use specific tags (not latest)
FROM nginx:1.25-alpine    # ✅ Good
FROM nginx:latest         # ❌ Bad

# Minimal base images
FROM node:18-alpine       # ✅ Smaller, fewer packages
FROM node:18              # ❌ Larger attack surface

# Resource limits at runtime
docker run --memory="512m" --cpus="1.0" nginx
```

## Multi-Stage Build Example
```
# Stage 1: Build
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production (smaller)
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
RUN npm install --production
USER node
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

## Memory Hooks
- **Image** = Recipe (read-only blueprint)
- **Container** = Cooked meal (running instance)
- **Volume** = External hard drive (persistent storage)
- **VM** = Whole house (heavy, isolated)
- **Container** = Apartment (lightweight, shared OS)

## Common Issues
```
Container won't start:
  docker logs <id>                  # Check logs
  docker inspect <id>               # Check config

Out of disk space:
  docker system prune -a            # Clean everything
  docker volume prune               # Clean volumes

Permission denied:
  - Check volume mounts
  - Run as correct user
  - Check file permissions
```

## Production Checklist
- [ ] Specific image tags (not latest)
- [ ] Non-root user
- [ ] Resource limits set
- [ ] Health checks configured
- [ ] Volumes for persistent data
- [ ] No secrets in images
- [ ] Security scan completed