# Troubleshooting Guide

This document contains common commands and procedures for troubleshooting the infrastructure stack, especially GitLab running in Docker.

---

# Check Container Status

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

Using Docker Compose:

```bash
docker compose ps
```

---

# View GitLab Logs

Show all logs:

```bash
docker logs gitlab
```

Last 100 lines:

```bash
docker logs --tail 100 gitlab
```

Follow logs in real time:

```bash
docker logs -f gitlab
```

---

# Check GitLab Services

```bash
docker exec -it gitlab gitlab-ctl status
```

---

# View Logs for Individual Services

### PostgreSQL

```bash
docker exec -it gitlab gitlab-ctl tail postgresql
```

### Redis

```bash
docker exec -it gitlab gitlab-ctl tail redis
```

### Puma

```bash
docker exec -it gitlab gitlab-ctl tail puma
```

### Sidekiq

```bash
docker exec -it gitlab gitlab-ctl tail sidekiq
```

### Nginx

```bash
docker exec -it gitlab gitlab-ctl tail nginx
```

---

# Check Container Health

```bash
docker inspect --format='{{json .State.Health}}' gitlab | jq
```

---

# Enter the Container

```bash
docker exec -it gitlab bash
```

---

# Reconfigure GitLab

```bash
docker exec -it gitlab gitlab-ctl reconfigure
```

---

# Restart GitLab

Restart internal services:

```bash
docker exec -it gitlab gitlab-ctl restart
```

Restart the container:

```bash
docker restart gitlab
```

---

# Verify Directory Permissions

```bash
ls -lah gitlab
ls -lah gitlab/config
ls -lah gitlab/log
ls -lah gitlab/data
```

---

# Fix Permission Issues

```bash
sudo chown -R 1000:1000 gitlab/data
sudo chmod -R 755 gitlab/data

sudo chown -R 1000:1000 gitlab/log
sudo chmod -R 755 gitlab/log

sudo chmod -R 755 gitlab/config
```

If ownership needs to be reset to the current user:

```bash
sudo chown -R $(id -u):$(id -g) gitlab
```

---

# Check Disk Space

```bash
df -h
```

Check inode usage:

```bash
df -i
```

---

# Inspect Docker Volumes

```bash
docker volume ls
```

```bash
docker volume inspect <volume_name>
```

---

# Docker Cleanup

Remove stopped containers:

```bash
docker container prune
```

Remove unused images:

```bash
docker image prune -a
```

Remove all unused Docker resources:

```bash
docker system prune -a
```

---

# Test GitLab HTTP Endpoint

```bash
curl http://localhost
```

or

```bash
curl http://localhost:8080
```

---

# Monitor Resource Usage

```bash
docker stats
```

---

# Docker Compose Logs

All services:

```bash
docker compose logs
```

GitLab only:

```bash
docker compose logs gitlab
```

---

# Common Issues

## 502 Bad Gateway

Possible causes:

- Puma is not running
- PostgreSQL is down
- Redis is down
- File permission issues

Check service status:

```bash
docker exec -it gitlab gitlab-ctl status
```

---

## Permission Denied

Typical errors:

```
Permission denied
could not open pg_control
Unable to create data directory
redis.socket: Permission denied
```

Solution:

```bash
sudo chown -R 1000:1000 gitlab/data
sudo chmod -R 755 gitlab/data

docker restart gitlab
```

---

## PostgreSQL Fails to Start

Check logs:

```bash
docker exec -it gitlab gitlab-ctl tail postgresql
```

---

## Redis Fails to Start

Check logs:

```bash
docker exec -it gitlab gitlab-ctl tail redis
```

---

# GitLab Environment Information

```bash
docker exec gitlab gitlab-rake gitlab:env:info
```

---

# Database Migrations

```bash
docker exec -it gitlab gitlab-rake db:migrate
```

---

# GitLab Health Check

```bash
docker exec -it gitlab gitlab-rake gitlab:check SANITIZE=true
```

---

# Restart the Entire Infrastructure Stack

```bash
docker compose down
docker compose up -d
```
