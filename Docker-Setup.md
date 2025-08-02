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

### Port Mapping Strategy
- Observatory: `3333:3333`
- Sunrise: `5147:443`, `5148:80`
- Sunset: `3090:3000`
- Uptime Kuma: `3001:3001`

---