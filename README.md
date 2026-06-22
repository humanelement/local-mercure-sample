# Local Mercure Example with Docker
## Introduction
This is the local mercure example with docker.

## How to run
Just run this:
```
docker-compose up
```

## Basic information

Default Hub information:
- Hub URL: `http://localhost:8081/.well-known/mercure`
- Hub subscriber secret: `MySecret`
- Hub publisher secret: `MySecret`
- Anonymous mode is enabled, will allow all the origins.

### Port
- Default is `8081`. 
- Change: navigate to `docker-compose.yml`, find `services => mercure => ports` and replace with new port number (e.g: `9091:80`)

### Secret Key
- Default is `MySecret`. 
- Change: navigate to `Caddyfile` and update `publisher_jwt` or `subscriber_jwt` to any value you want.


## Kubernetes (Helm)

A Helm chart is available at `helm/mercure/` for deploying to Kubernetes.

### Install

```bash
helm install mercure ./helm/mercure
```

### Override values

```bash
helm install mercure ./helm/mercure \
  --set mercure.publisherJwtSecret=StrongSecret \
  --set mercure.subscriberJwtSecret=StrongSecret \
  --set mercure.debug=false \
  --set mercure.demo=false \
  --set mercure.anonymous=false
```

### Configuration

| Value | Default | Description |
|-------|---------|-------------|
| `mercure.debug` | `true` | Enable Caddy debug mode |
| `mercure.demo` | `true` | Enable the demo UI |
| `mercure.publisherJwtSecret` | `MySecret` | JWT secret for publishers |
| `mercure.subscriberJwtSecret` | `MySecret` | JWT secret for subscribers |
| `mercure.corsOrigins` | `*` | Allowed CORS origins |
| `mercure.publishOrigins` | `*` | Allowed publish origins |
| `mercure.anonymous` | `true` | Allow anonymous subscribers |
| `service.type` | `ClusterIP` | Kubernetes service type |
| `service.port` | `80` | Service port |

## Production
For security reason, please follow:
- complicate the secret key.
- turn off anonymous mode.
- Specify cors_origins & publish_origins.
