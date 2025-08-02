# 🌅 Sunrise Ecosystem Setup Wiki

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

---

## 📋 Table of Contents

1. [Prerequisites](##-prerequisites)
2. [Docker Network Setup](##-docker-network-setup)
3. [Nginx Configuration](##-nginx-configuration)
4. [Service Setup](##-service-setup)
5. [Network Topology](##-network-topology)
6. [Troubleshooting](##-troubleshooting)

---

## Prerequisites

### Required Software
- Docker & Docker Compose
- Nginx
- Domain with DNS access
- SSL certificate (Let's Encrypt)

### Domain Setup
- Wildcard A record: `*` → `YOUR_SERVER_IP`
- Main domain: `yourdomain.com`
- Subdomains: `osu.yourdomain.com`, `api.yourdomain.com`, etc.

---

## Docker Network Setup

### Problem
Original README doesn't include network configuration, so services can't communicate.

### Solution
Create shared network for all services.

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
  - sunrise-network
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

## Nginx Configuration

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

---

## Service Setup

### Order of Installation
1. Observatory (Beatmap Manager)
2. Sunrise (Backend)
3. Sunset (Frontend)
4. Uptime Kuma (Monitoring)

### Environment Variables

#### Sunrise/Sunrise.Server/appsettings.Production.json
```json
{
  "General": {
    "WebDomain": "yourdomain.com",
    "ObservatoryUrl": "observatory-observatory-1:3333"
  }
}
```

#### Sunset/.env.local
```bash
NEXT_PUBLIC_SERVER_DOMAIN=yourdomain.com
NEXT_PUBLIC_UPTIME_URL=https://uptime.yourdomain.com/status/sunrise
```

### Internal Communication

#### Sunrise Backend → Observatory
- **URL**: `observatory-observatory-1:3333`
- **Network**: `sunrise-network`
- **Status**: ✅ Connected

#### Sunset Frontend → Sunrise Backend
- **URL**: `api.yourdomain.com` (via nginx)
- **Network**: External via nginx proxy
- **Status**: ✅ Connected

#### Game Client → Sunrise Backend
- **URL**: `osu.yourdomain.com:5147` (HTTPS)
- **Network**: External via nginx proxy
- **Status**: ✅ Connected

---

## Troubleshooting

### Common Issues

#### 1. Container Communication Failed
**Error**: `observatory-observatory-1:3333: Resource temporarily unavailable`

**Solution**: Check network connectivity
```bash
docker network ls
docker network inspect sunrise-network
docker ps | grep observatory
```

#### 2. SSL Certificate Issues
**Error**: `SSL: no alternative certificate subject name matches`

**Solution**: Generate wildcard certificate
```bash
sudo certbot --nginx -d yourdomain.com -d *.yourdomain.com
```

#### 3. Port Conflicts
**Error**: `Port already in use`

**Solution**: Check port usage
```bash
sudo netstat -tlnp | grep :5147
sudo netstat -tlnp | grep :3333
```

#### 4. Nginx Configuration Error
**Error**: `nginx: configuration file test failed`

**Solution**: Check nginx config
```bash
sudo nginx -t
sudo tail -f /var/log/nginx/error.log
```

#### 5. Container Restart Loop
**Error**: Container keeps restarting

**Solution**: Check container logs
```bash
docker logs observatory-observatory-1
docker logs osu-sunrise-sunrise-1
docker logs osu-sunset-next-frontend-1
```

### Testing Commands

#### Test Network Connectivity
```bash
# Check if containers can reach each other
docker exec osu-sunrise-sunrise-1 ping observatory-observatory-1
docker exec osu-sunset-next-frontend-1 ping osu-sunrise-sunrise-1
```

#### Test SSL Certificates
```bash
# Test main domain
curl -I https://yourdomain.com

# Test subdomains
curl -I https://osu.yourdomain.com
curl -I https://api.yourdomain.com
curl -I https://uptime.yourdomain.com
```

#### Test Service Health
```bash
# Check all containers
docker ps

# Check specific service
docker logs osu-sunrise-sunrise-1 --tail 20
```

---

## Flow Explanation

### Game Client Connection
1. **Game client** connects to `osu.yourdomain.com:5147`
2. **Nginx** proxies to `localhost:5147` (Sunrise backend)
3. **Sunrise backend** processes game requests
4. **Sunrise backend** fetches beatmaps from `observatory-observatory-1:3333`

### Website Access
1. **User** visits `yourdomain.com`
2. **Nginx** proxies to `localhost:3090` (Sunset frontend)
3. **Sunset frontend** calls API at `api.yourdomain.com`
4. **Nginx** proxies API calls to `localhost:5147` (Sunrise backend)

### Monitoring
1. **User** visits `uptime.yourdomain.com`
2. **Nginx** proxies to `localhost:3001` (Uptime Kuma)
3. **Uptime Kuma** monitors all services

---

## Key Differences from Original README

| Aspect | Original README | Our Setup |
|--------|----------------|-----------|
| **Network** | No network config | Shared `sunrise-network` |
| **Port Mapping** | Standard ports | Custom ports (5147:443) |
| **SSL** | Not mentioned | Wildcard certificates |
| **Nginx** | Not mentioned | Reverse proxy setup |
| **Monitoring** | Not mentioned | Uptime Kuma integration |
| **Production** | Local only | Production-ready |

---

## Contributing

If you find issues or want to improve this documentation, please:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## License

This documentation is part of the Sunrise ecosystem and follows the same MIT license. 
