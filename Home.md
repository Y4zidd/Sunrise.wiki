## What's Missing in Original README?

The original README files for Observatory, Sunrise, and Sunset only cover basic Docker setup. They don't include:

- ❌ **Network connectivity** between services
- ❌ **Domain & SSL setup** for production
- ❌ **Nginx configuration** for subdomain routing
- ❌ **Container communication** setup

## Our Solution

This wiki provides complete setup for:
- ✅ **Docker network** configuration
- ✅ **Nginx proxy** with wildcard SSL
- ✅ **Production-ready** deployment
- ✅ **Monitoring** integration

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

### Check Connectivity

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

#### 5. Container Status Check
```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Networks}}"
```

### Port Mapping Strategy
- Observatory: `3333:3333`
- Sunrise: `5147:443`, `5148:80`
- Sunset: `3090:3000`
- Uptime Kuma: `3001:3001`

---

### Download Config
Use our [nginx-example.conf](https://github.com/SunriseCommunity/Observatory/blob/master/nginx-example.conf)

### Setup Steps

#### 1. Copy Config
```bash
sudo cp nginx-example.conf /etc/nginx/sites-available/yourdomain.com
```

#### 2. Edit Config
Replace `yourdomain.com` with your actual domain

#### 3. Create Symlink
```bash
sudo ln -s /etc/nginx/sites-available/yourdomain.com /etc/nginx/sites-enabled/
```

#### 4. Test and Reload
```bash
sudo nginx -t
sudo systemctl reload nginx
```

### SSL Certificate Setup

#### Generate Wildcard Certificate
```bash
sudo certbot certonly --manual --preferred-challenges=dns -d yourdomain.com -d *.yourdomain.com
```

#### Follow DNS Challenge
1. Add TXT record: `_acme-challenge.yourdomain.com` → `[challenge_value]`
2. Wait for DNS propagation (5-30 minutes)
3. Press Enter to continue

#### Install Certificate
```bash
sudo certbot install --cert-name yourdomain.com-0001
```