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