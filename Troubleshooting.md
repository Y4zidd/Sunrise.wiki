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
