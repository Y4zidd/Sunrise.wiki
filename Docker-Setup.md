### Overview
This section covers how to set up network connectivity between services for production deployment.

### Network Configuration Files

#### Observatory/docker-compose.yml
```yaml
networks:
  container_network:
    external: true
    name: sunrise-network
```

#### Sunset/docker-compose.yml
```yaml
networks:
  default:
    external: true
    name: sunrise-network
```

#### Sunrise/docker-compose.yml
```yaml
# No network definition - uses default
# But containers can still communicate via host networking
```

### Step-by-Step Setup

#### 1. Create Network (Optional - auto-created)
```bash
docker network create sunrise-network
```

#### 2. Start Services
```bash
# Observatory
cd Observatory && docker compose up -d

# Sunrise  
cd Sunrise && docker compose up -d

# Sunset
cd Sunset && docker compose up -d
```

#### 3. Connect Uptime Kuma (Manual)
```bash
docker network connect sunrise-network uptime-kuma
```

### Check network

#### 1. Verify Network Setup
```bash
# List all networks
docker network ls

# Inspect sunrise-network
docker network inspect sunrise-network

# See which containers are connected
docker network inspect sunrise-network | grep -A 10 "Containers"
```

#### 2. Test Container Communication
```bash
# Test Sunrise → Observatory
docker exec osu-sunrise-sunrise-1 ping observatory-observatory-1

# Test Sunrise → MySQL
docker exec osu-sunrise-sunrise-1 ping mysql-sunrise-db-1

# Test Sunrise → Redis
docker exec osu-sunrise-sunrise-1 ping redis

# Test Sunset → Sunrise
docker exec osu-sunset-next-frontend-1 ping osu-sunrise-sunrise-1
```

#### 3. Test Service Endpoints
```bash
# Test Observatory API from Sunrise container
docker exec osu-sunrise-sunrise-1 curl -I http://observatory-observatory-1:3333

# Test MySQL connection from Sunrise container
docker exec osu-sunrise-sunrise-1 curl -I http://mysql-sunrise-db-1:3306

# Test Redis connection from Sunrise container
docker exec osu-sunrise-sunrise-1 redis-cli -h redis ping
```

#### 4. Check Container Logs for Connection Issues
```bash
# Check Sunrise logs for Observatory connection
docker logs osu-sunrise-sunrise-1 | grep -i "observatory"

# Check Sunrise logs for database connection
docker logs osu-sunrise-sunrise-1 | grep -i "database"

# Check Observatory logs
docker logs observatory-observatory-1 | grep -i "error"
```

### Port Mapping Strategy
- Observatory: `3333:3333`
- Sunrise: `5147:443`, `5148:80`
- Sunset: `3090:3000`
- Uptime Kuma: `3001:3001`

---