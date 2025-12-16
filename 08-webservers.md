# Веб-серверы и прокси - Вопросы для собеседования

## Nginx

### Вопрос 1: Объясните архитектуру Nginx

**Ответ:**

**Nginx** использует событийно-ориентированную асинхронную архитектуру.

```
                    ┌─────────────────────────────────────┐
                    │           Master Process            │
                    │  - читает конфигурацию              │
                    │  - управляет worker processes       │
                    │  - bind to ports                    │
                    └───────────────┬─────────────────────┘
                                    │
            ┌───────────────────────┼───────────────────────┐
            │                       │                       │
    ┌───────▼───────┐       ┌───────▼───────┐       ┌───────▼───────┐
    │    Worker 1   │       │    Worker 2   │       │    Worker 3   │
    │  - event loop │       │  - event loop │       │  - event loop │
    │  - handles    │       │  - handles    │       │  - handles    │
    │    connections│       │    connections│       │    connections│
    └───────────────┘       └───────────────┘       └───────────────┘
```

**Сравнение с Apache:**
| Nginx | Apache |
|-------|--------|
| Event-driven | Process/Thread per connection |
| Асинхронный | Синхронный |
| Меньше памяти | Больше памяти |
| Статика - отлично | Статика - хорошо |
| Reverse proxy - отлично | .htaccess - удобно |

**Структура конфигурации:**
```nginx
# /etc/nginx/nginx.conf

# Main context
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;

# Events context
events {
    worker_connections 1024;
    use epoll;  # Linux
    multi_accept on;
}

# HTTP context
http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    # Logging
    access_log /var/log/nginx/access.log;
    
    # Optimization
    sendfile on;
    tcp_nopush on;
    keepalive_timeout 65;
    
    # Gzip
    gzip on;
    gzip_types text/plain application/json;
    
    # Virtual hosts
    include /etc/nginx/conf.d/*.conf;
    
    # Server context
    server {
        listen 80;
        server_name example.com;
        
        # Location context
        location / {
            root /var/www/html;
            index index.html;
        }
    }
}
```

**Ключевые моменты:**
- worker_processes = количество CPU cores
- worker_connections × worker_processes = max connections
- Директивы наследуются сверху вниз
- location обрабатывается по приоритету

---

### Вопрос 2: Как настроить Nginx как reverse proxy?

**Ответ:**

**Базовый reverse proxy:**
```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://backend:3000;
        proxy_http_version 1.1;
        
        # Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket support
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}
```

**Load balancing:**
```nginx
upstream backend {
    # Методы балансировки:
    # (default) round-robin
    # least_conn - к наименее загруженному
    # ip_hash - sticky sessions по IP
    # hash $request_uri consistent - по URI
    
    least_conn;
    
    server backend1:3000 weight=3;
    server backend2:3000 weight=2;
    server backend3:3000 backup;  # Только если остальные недоступны
    
    # Health checks (Nginx Plus или модуль)
    # health_check interval=5s;
    
    keepalive 32;  # Persistent connections к backend
}

server {
    listen 80;
    
    location / {
        proxy_pass http://backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

**SSL termination:**
```nginx
server {
    listen 443 ssl http2;
    server_name example.com;
    
    ssl_certificate /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;
    
    # SSL настройки
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    
    # HSTS
    add_header Strict-Transport-Security "max-age=31536000" always;
    
    location / {
        proxy_pass http://backend;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name example.com;
    return 301 https://$server_name$request_uri;
}
```

**Rate limiting:**
```nginx
http {
    # Определение зоны
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
    limit_conn_zone $binary_remote_addr zone=conn_limit:10m;

    server {
        location /api/ {
            limit_req zone=api_limit burst=20 nodelay;
            limit_conn conn_limit 10;
            
            proxy_pass http://backend;
        }
    }
}
```

**Ключевые моменты:**
- Всегда устанавливайте X-Forwarded-* headers
- keepalive для upstream экономит connections
- SSL termination на Nginx снижает нагрузку на backend

---

### Вопрос 3: Как настроить кэширование в Nginx?

**Ответ:**

**Proxy caching:**
```nginx
http {
    # Определение кэша
    proxy_cache_path /var/cache/nginx 
        levels=1:2 
        keys_zone=my_cache:10m 
        max_size=10g 
        inactive=60m 
        use_temp_path=off;

    server {
        location / {
            proxy_pass http://backend;
            
            # Включить кэш
            proxy_cache my_cache;
            proxy_cache_key $scheme$proxy_host$request_uri;
            
            # Время кэширования по статусу
            proxy_cache_valid 200 302 10m;
            proxy_cache_valid 404 1m;
            proxy_cache_valid any 5m;
            
            # Использовать stale cache при ошибках
            proxy_cache_use_stale error timeout updating http_500 http_502 http_503;
            
            # Background update
            proxy_cache_background_update on;
            proxy_cache_lock on;
            
            # Headers для debug
            add_header X-Cache-Status $upstream_cache_status;
        }
        
        # Не кэшировать API
        location /api/ {
            proxy_pass http://backend;
            proxy_cache off;
        }
    }
}
```

**Static files caching:**
```nginx
server {
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|woff2)$ {
        root /var/www/static;
        
        expires 30d;
        add_header Cache-Control "public, immutable";
        
        # Отключить access log для статики
        access_log off;
    }
}
```

**Microcaching для динамики:**
```nginx
proxy_cache_path /var/cache/nginx/micro levels=1:2 keys_zone=micro:1m max_size=100m;

server {
    location / {
        proxy_pass http://backend;
        proxy_cache micro;
        proxy_cache_valid 200 1s;  # Кэш на 1 секунду
        proxy_cache_use_stale updating;
        proxy_cache_background_update on;
    }
}
```

**$upstream_cache_status значения:**
- `MISS` - не найден в кэше
- `HIT` - из кэша
- `EXPIRED` - кэш истёк, запрошен новый
- `STALE` - устаревший кэш (backend недоступен)
- `UPDATING` - идёт обновление в фоне
- `BYPASS` - кэш обойдён

**Ключевые моменты:**
- keys_zone хранится в памяти
- max_size - максимум на диске
- proxy_cache_lock предотвращает cache stampede
- Используйте X-Cache-Status для отладки

---

## HAProxy

### Вопрос 4: Объясните архитектуру HAProxy

**Ответ:**

**HAProxy** - высокопроизводительный TCP/HTTP балансировщик.

```
                    Client Requests
                           │
                           ▼
                    ┌─────────────┐
                    │  Frontend   │  (принимает соединения)
                    │  *:80/*:443 │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │   ACLs &    │  (правила маршрутизации)
                    │   Rules     │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼──────┐ ┌───▼────┐ ┌─────▼─────┐
       │  Backend    │ │Backend │ │  Backend  │
       │  web_servers│ │api_srv │ │ static    │
       └──────┬──────┘ └───┬────┘ └─────┬─────┘
              │            │            │
         ┌────┴────┐   ┌───┴───┐   ┌────┴────┐
         │ Server  │   │Server │   │ Server  │
         │  pool   │   │ pool  │   │  pool   │
         └─────────┘   └───────┘   └─────────┘
```

**Режимы работы:**
- **TCP (Layer 4)** - балансировка по TCP
- **HTTP (Layer 7)** - балансировка по HTTP

**Базовая конфигурация:**
```haproxy
# /etc/haproxy/haproxy.cfg

global
    log /dev/log local0
    maxconn 50000
    user haproxy
    group haproxy
    daemon
    
    # SSL
    ssl-default-bind-ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256
    ssl-default-bind-options no-sslv3 no-tlsv10 no-tlsv11
    
    # Stats socket для управления
    stats socket /var/run/haproxy.sock mode 660 level admin

defaults
    log global
    mode http
    option httplog
    option dontlognull
    timeout connect 5000
    timeout client 50000
    timeout server 50000
    
    # Retry
    retries 3
    option redispatch

frontend http_front
    bind *:80
    bind *:443 ssl crt /etc/haproxy/certs/
    
    # Redirect HTTP to HTTPS
    http-request redirect scheme https unless { ssl_fc }
    
    # ACLs
    acl is_api path_beg /api
    acl is_static path_beg /static
    
    # Routing
    use_backend api_backend if is_api
    use_backend static_backend if is_static
    default_backend web_backend

backend web_backend
    balance roundrobin
    option httpchk GET /health
    http-check expect status 200
    
    server web1 192.168.1.10:8080 check
    server web2 192.168.1.11:8080 check
    server web3 192.168.1.12:8080 check backup

backend api_backend
    balance leastconn
    option httpchk GET /api/health
    
    server api1 192.168.1.20:3000 check weight 2
    server api2 192.168.1.21:3000 check weight 1

backend static_backend
    balance uri
    server static1 192.168.1.30:80 check
    server static2 192.168.1.31:80 check

# Stats page
listen stats
    bind *:8404
    stats enable
    stats uri /stats
    stats refresh 10s
    stats admin if LOCALHOST
```

**Ключевые моменты:**
- Frontend принимает соединения
- Backend содержит серверы
- ACL для маршрутизации
- Stats page для мониторинга

---

### Вопрос 5: Как настроить health checks в HAProxy?

**Ответ:**

**HTTP health checks:**
```haproxy
backend api
    option httpchk GET /health HTTP/1.1\r\nHost:\ localhost
    http-check expect status 200
    
    # Или проверка content
    http-check expect string "OK"
    
    server api1 10.0.0.1:8080 check inter 5s fall 3 rise 2
    # inter - интервал проверки
    # fall - сколько неудач для down
    # rise - сколько успехов для up
```

**TCP health check:**
```haproxy
backend db
    mode tcp
    option tcp-check
    tcp-check connect
    tcp-check send PING\r\n
    tcp-check expect string +PONG
    
    server redis1 10.0.0.10:6379 check
```

**MySQL health check:**
```haproxy
backend mysql
    mode tcp
    option mysql-check user haproxy
    
    server mysql1 10.0.0.20:3306 check
    server mysql2 10.0.0.21:3306 check backup
```

**External check (скрипт):**
```haproxy
backend custom
    option external-check
    external-check path "/usr/bin:/bin"
    external-check command /etc/haproxy/check.sh
    
    server srv1 10.0.0.1:80 check
```

**Advanced HTTP checks (HAProxy 2.2+):**
```haproxy
backend api
    option httpchk
    http-check connect
    http-check send meth GET uri /health ver HTTP/1.1 hdr Host localhost
    http-check expect status 200
    http-check expect header Content-Type eq "application/json"
    
    server api1 10.0.0.1:8080 check
```

**Agent checks (внешний агент):**
```haproxy
backend dynamic
    server srv1 10.0.0.1:80 check agent-check agent-port 5555 agent-inter 2s
    # Агент отвечает: "up", "down", "drain", или вес "50%"
```

**Ключевые моменты:**
- HTTP checks для веб-сервисов
- TCP checks для баз данных
- `fall` и `rise` для предотвращения flapping
- Agent checks для динамического управления

---

### Вопрос 6: Как настроить sticky sessions?

**Ответ:**

**Source IP hash:**
```haproxy
backend web
    balance source
    hash-type consistent
    server web1 10.0.0.1:80 check
    server web2 10.0.0.2:80 check
```

**Cookie-based (рекомендуется):**
```haproxy
backend web
    balance roundrobin
    cookie SERVERID insert indirect nocache
    server web1 10.0.0.1:80 check cookie s1
    server web2 10.0.0.2:80 check cookie s2
```

**Cookie options:**
- `insert` - HAProxy создаёт cookie
- `prefix` - добавляет prefix к существующему cookie
- `indirect` - не передаёт cookie серверу
- `nocache` - добавляет Cache-Control: private

**Stick tables:**
```haproxy
backend web
    balance roundrobin
    
    # Stick table
    stick-table type ip size 100k expire 30m
    stick on src
    
    server web1 10.0.0.1:80 check
    server web2 10.0.0.2:80 check
```

**По HTTP header:**
```haproxy
backend api
    balance roundrobin
    
    stick-table type string len 32 size 100k expire 30m
    stick on req.hdr(X-Session-ID)
    
    server api1 10.0.0.1:8080 check
    server api2 10.0.0.2:8080 check
```

**Ключевые моменты:**
- Cookie - наиболее надёжный метод
- Source IP не работает за NAT
- Stick tables для сложных сценариев

---

## Kong API Gateway

### Вопрос 7: Объясните архитектуру Kong

**Ответ:**

**Kong** - API Gateway на базе Nginx/OpenResty.

```
                         Client
                            │
                            ▼
                    ┌───────────────┐
                    │   Kong Proxy  │ :8000/:8443
                    │  (Data Plane) │
                    └───────┬───────┘
                            │
                    ┌───────▼───────┐
                    │    Plugins    │
                    │ (auth, rate   │
                    │  limit, etc)  │
                    └───────┬───────┘
                            │
                    ┌───────▼───────┐
                    │   Upstream    │
                    │   Services    │
                    └───────────────┘
                    
    ┌───────────────────────────────────────────┐
    │              Kong Admin API               │ :8001
    │  ┌─────────┐  ┌─────────┐  ┌─────────┐  │
    │  │Services │  │ Routes  │  │Consumers│  │
    │  └─────────┘  └─────────┘  └─────────┘  │
    └───────────────────────────────────────────┘
                         │
                    ┌────▼────┐
                    │PostgreSQL│ (или Cassandra)
                    │   DB     │
                    └──────────┘
```

**Основные концепции:**

**Service** - upstream API:
```bash
curl -X POST http://kong:8001/services \
  -d name=users-api \
  -d url=http://users-service:8080
```

**Route** - маршрут к Service:
```bash
curl -X POST http://kong:8001/services/users-api/routes \
  -d 'paths[]=/users' \
  -d 'methods[]=GET' \
  -d 'methods[]=POST'
```

**Plugin** - middleware:
```bash
# Rate limiting
curl -X POST http://kong:8001/services/users-api/plugins \
  -d name=rate-limiting \
  -d config.minute=100 \
  -d config.policy=local

# JWT authentication
curl -X POST http://kong:8001/services/users-api/plugins \
  -d name=jwt
```

**Consumer** - пользователь API:
```bash
curl -X POST http://kong:8001/consumers \
  -d username=my-app

# Создать credentials
curl -X POST http://kong:8001/consumers/my-app/jwt \
  -d algorithm=HS256 \
  -d secret=my-secret
```

**Docker Compose:**
```yaml
version: '3.8'
services:
  kong-database:
    image: postgres:15
    environment:
      POSTGRES_USER: kong
      POSTGRES_DB: kong
      POSTGRES_PASSWORD: kong

  kong-migrations:
    image: kong:3.4
    command: kong migrations bootstrap
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: kong-database
      KONG_PG_PASSWORD: kong
    depends_on:
      - kong-database

  kong:
    image: kong:3.4
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: kong-database
      KONG_PG_PASSWORD: kong
      KONG_PROXY_ACCESS_LOG: /dev/stdout
      KONG_ADMIN_ACCESS_LOG: /dev/stdout
      KONG_PROXY_ERROR_LOG: /dev/stderr
      KONG_ADMIN_ERROR_LOG: /dev/stderr
      KONG_ADMIN_LISTEN: 0.0.0.0:8001
    ports:
      - "8000:8000"  # Proxy
      - "8443:8443"  # Proxy SSL
      - "8001:8001"  # Admin API
    depends_on:
      - kong-migrations
```

**Ключевые моменты:**
- Declarative config через YAML или Admin API
- Множество плагинов (auth, rate limiting, logging)
- Поддержка DB-less mode для Kubernetes
- Kong Ingress Controller для K8s

---

### Вопрос 8: Какие популярные плагины Kong вы знаете?

**Ответ:**

**Authentication:**
```bash
# API Key
curl -X POST http://kong:8001/services/api/plugins \
  -d name=key-auth

# JWT
curl -X POST http://kong:8001/services/api/plugins \
  -d name=jwt \
  -d config.claims_to_verify=exp

# OAuth 2.0
curl -X POST http://kong:8001/services/api/plugins \
  -d name=oauth2 \
  -d config.enable_authorization_code=true

# Basic Auth
curl -X POST http://kong:8001/services/api/plugins \
  -d name=basic-auth
```

**Security:**
```bash
# Rate Limiting
curl -X POST http://kong:8001/services/api/plugins \
  -d name=rate-limiting \
  -d config.minute=100 \
  -d config.hour=10000 \
  -d config.policy=redis \
  -d config.redis_host=redis

# IP Restriction
curl -X POST http://kong:8001/services/api/plugins \
  -d name=ip-restriction \
  -d 'config.allow=10.0.0.0/8'

# CORS
curl -X POST http://kong:8001/services/api/plugins \
  -d name=cors \
  -d 'config.origins=https://example.com' \
  -d config.credentials=true

# Bot Detection
curl -X POST http://kong:8001/services/api/plugins \
  -d name=bot-detection
```

**Traffic Control:**
```bash
# Request Termination
curl -X POST http://kong:8001/services/api/plugins \
  -d name=request-termination \
  -d config.status_code=503 \
  -d config.message="Service temporarily unavailable"

# Request Size Limiting
curl -X POST http://kong:8001/services/api/plugins \
  -d name=request-size-limiting \
  -d config.allowed_payload_size=10

# Proxy Caching
curl -X POST http://kong:8001/services/api/plugins \
  -d name=proxy-cache \
  -d config.strategy=memory \
  -d config.content_type=application/json
```

**Transformations:**
```bash
# Request Transformer
curl -X POST http://kong:8001/services/api/plugins \
  -d name=request-transformer \
  -d 'config.add.headers=X-Custom:value' \
  -d 'config.remove.headers=X-Remove'

# Response Transformer
curl -X POST http://kong:8001/services/api/plugins \
  -d name=response-transformer \
  -d 'config.add.headers=X-Response:value'
```

**Logging:**
```bash
# HTTP Log
curl -X POST http://kong:8001/services/api/plugins \
  -d name=http-log \
  -d config.http_endpoint=http://logstash:8080

# File Log
curl -X POST http://kong:8001/services/api/plugins \
  -d name=file-log \
  -d config.path=/var/log/kong/api.log

# Prometheus
curl -X POST http://kong:8001/plugins \
  -d name=prometheus
```

**Declarative config (kong.yml):**
```yaml
_format_version: "3.0"

services:
  - name: users-api
    url: http://users-service:8080
    routes:
      - name: users-route
        paths:
          - /users
    plugins:
      - name: rate-limiting
        config:
          minute: 100
      - name: jwt

consumers:
  - username: my-app
    jwt_secrets:
      - algorithm: HS256
        secret: my-secret
```

**Ключевые моменты:**
- Плагины можно применять на уровне service, route или глобально
- Rate limiting с Redis для распределённого режима
- Prometheus plugin для метрик
- Declarative config для GitOps

---

### Вопрос 9: Сравните Nginx, HAProxy и Kong

**Ответ:**

| Характеристика | Nginx | HAProxy | Kong |
|----------------|-------|---------|------|
| Основное назначение | Web server + reverse proxy | Load balancer | API Gateway |
| Производительность | Отличная | Отличная | Хорошая |
| L4 балансировка | Да | Да | Через stream |
| L7 балансировка | Да | Да | Да |
| API Management | Нет | Нет | Да |
| Plugins/Modules | Ограничено | Нет | Много |
| Config | Файл | Файл | API + DB |
| Health checks | Базовые | Продвинутые | Продвинутые |
| Rate limiting | Модуль | Stick tables | Плагин |
| Authentication | Базовый | Нет | Много методов |
| Цена | Бесплатно | Бесплатно | Open source + Enterprise |

**Когда использовать:**

**Nginx:**
- Статический контент
- Simple reverse proxy
- SSL termination
- Web server

**HAProxy:**
- High-performance load balancing
- TCP балансировка (databases)
- Health checks критичны
- Zero-downtime deployments

**Kong:**
- API Gateway функционал
- Authentication/Authorization
- Rate limiting
- API versioning
- Developer portal

**Комбинированное использование:**
```
Internet ──► Nginx (SSL) ──► Kong (API) ──► HAProxy (LB) ──► Services
                               │
                               └──► Services (direct)
```

**Или в Kubernetes:**
```
Internet ──► Nginx Ingress ──► Kong (API Gateway) ──► Services
```

**Ключевые моменты:**
- Nginx для всего понемногу
- HAProxy для сложной балансировки
- Kong когда нужен API Gateway
- Часто используются вместе


