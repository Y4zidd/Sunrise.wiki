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

## Additional Features

This setup adds production-ready features:

| Feature | Description |
|---------|-------------|
| **Network** | Shared `sunrise-network` for container communication |
| **Port Mapping** | Custom ports (5147:443) for flexibility |
| **SSL** | Wildcard certificates for all subdomains |
| **Nginx** | Reverse proxy with subdomain routing |
| **Monitoring** | Uptime Kuma integration for server monitoring |
| **Production** | Domain-based setup with proper SSL |

---