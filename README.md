# Traefik Infrastructure Configuration

This repository contains the Traefik reverse proxy configuration for WebMeteor infrastructure.

## Overview

Traefik serves as the main reverse proxy and load balancer for:
- **Staging environment**: staging.webmeteor.in, staging-api.webmeteor.in
- **Production environment**: www.webmeteor.in, api.webmeteor.in
- **Customer sites**: *.webmeteor.in

## Architecture

```
Internet (port 80/443)
         ↓
    Traefik:80/443
         ↓
   Docker Containers
   (auto-discovered via labels)
```

## Files

- `docker-compose.yaml` - Traefik container configuration
- `traefik.yaml` - Traefik routing and SSL configuration
- `acme.json` - Let's Encrypt HTTP challenge certificates (gitignored)
- `acme-dns.json` - Let's Encrypt DNS challenge certificates (gitignored)

## Setup

### Prerequisites

- Docker & Docker Compose installed
- Domain `webmeteor.in` with wildcard DNS (`*.webmeteor.in`) pointing to VM
- Port 80 and 443 accessible from internet

### Installation

```bash
# Clone this repository
git clone <repo-url>
cd traefik

# Create SSL certificate files
touch acme.json acme-dns.json
chmod 600 acme.json acme-dns.json

# Create traefik-public network
docker network create traefik-public

# Start Traefik
docker compose up -d
```

### Verify

```bash
# Check container is running
docker ps | grep traefik

# View logs
docker logs traefik

# Test dashboard (localhost only)
curl http://localhost:8080/api/overview
```

## Configuration

### Traefik Dashboard

- **URL**: http://traefik.webmeteor.in:8080/dashboard/
- **Access**: Currently insecure (for testing), should be secured in production

### SSL Certificates

#### HTTP Challenge (Default)
For individual domains, Traefik automatically requests certificates using Let's Encrypt HTTP challenge.

#### DNS Challenge (For Wildcards)
For wildcard certificates (`*.webmeteor.in`), configure DNS challenge with your provider.

## How Applications Connect

Applications must:
1. Join the `traefik-public` network
2. Add Traefik labels for routing

Example `docker-compose.yaml`:

```yaml
services:
  www:
    image: myapp:latest
    networks:
      - default
      - traefik-public
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.myapp.rule=Host(`myapp.webmeteor.in`)"
      - "traefik.http.routers.myapp.entrypoints=http"
      - "traefik.http.services.myapp.loadbalancer.server.port=80"

networks:
  traefik-public:
    external: true
```

## Maintenance

### View Logs
```bash
docker logs traefik
docker logs -f traefik  # Follow
```

### Restart
```bash
docker compose restart
```

### Update Traefik
```bash
docker compose pull
docker compose down
docker compose up -d
```

## Security Notes

- **SSL Certificates**: `acme.json` and `acme-dns.json` are gitignored (contain private keys)
- **Dashboard**: Currently insecure, should add authentication for production
- **Permissions**: Certificate files must have `chmod 600`

## Troubleshooting

### Container not routing
1. Verify container is on `traefik-public` network
2. Check labels: `docker inspect <container> | grep -A 10 Labels`
3. View Traefik routers: `curl http://localhost:8080/api/http/routers | jq`

### SSL not working
1. Verify port 80/443 accessible from internet
2. Check Let's Encrypt rate limits
3. View ACME logs: `docker logs traefik | grep acme`

## Related Documentation

- [WebMeteor Platform](https://github.com/ghbot-progalaxyelabs/ghbot-fullstack)
- [Traefik Official Docs](https://doc.traefik.io/traefik/)
- [Let's Encrypt](https://letsencrypt.org/)

## Backup & Restore

### Backup
```bash
tar -czf traefik-backup-$(date +%Y%m%d).tar.gz \
  docker-compose.yaml \
  traefik.yaml \
  acme.json \
  acme-dns.json
```

### Restore
```bash
tar -xzf traefik-backup-YYYYMMDD.tar.gz
chmod 600 acme.json acme-dns.json
docker compose up -d
```

## License

MIT License - See main WebMeteor repository for details.
