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
