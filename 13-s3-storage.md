# S3-совместимое хранилище - MinIO, Ceph

## Оглавление

1. [Обзор S3 API](#обзор-s3-api)
2. [MinIO](#minio)
3. [Ceph Object Storage](#ceph-object-storage)
4. [Разграничение прав доступа](#разграничение-прав-доступа)
5. [Интеграция с приложениями](#интеграция-с-приложениями)

---

## Обзор S3 API

### Вопрос 1: Что такое S3-совместимое хранилище?

**Ответ:**

**S3 (Simple Storage Service)** - объектное хранилище с REST API, изначально от AWS.

```
┌─────────────────────────────────────────────────────────────────┐
│                    S3 Object Storage                             │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      Buckets                             │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │   │
│  │  │   bucket-1  │  │   bucket-2  │  │   bucket-3  │     │   │
│  │  │             │  │             │  │             │     │   │
│  │  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │     │   │
│  │  │ │ object1 │ │  │ │ data/   │ │  │ │ logs/   │ │     │   │
│  │  │ │ object2 │ │  │ │  file1  │ │  │ │  app.log│ │     │   │
│  │  │ │ folder/ │ │  │ │  file2  │ │  │ │  err.log│ │     │   │
│  │  │ └─────────┘ │  │ └─────────┘ │  │ └─────────┘ │     │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  Access: Access Key + Secret Key + Endpoint                     │
└─────────────────────────────────────────────────────────────────┘
```

**Основные концепции:**

| Термин | Описание |
|--------|----------|
| **Bucket** | Контейнер для объектов (аналог директории верхнего уровня) |
| **Object** | Файл + метаданные |
| **Key** | Путь к объекту внутри bucket |
| **Access Key** | Идентификатор пользователя |
| **Secret Key** | Секретный ключ для подписи запросов |
| **Policy** | JSON с правилами доступа |

**S3-совместимые решения:**

| Решение | Описание | Когда использовать |
|---------|----------|-------------------|
| **AWS S3** | Облачный, оригинал | Public cloud |
| **MinIO** | Легковесный, простой | On-premise, dev/test, небольшие кластеры |
| **Ceph RGW** | Распределённый, масштабируемый | Большие кластеры, enterprise |
| **OpenStack Swift** | S3 через middleware | OpenStack инфраструктура |

---

## MinIO

### Вопрос 2: Как развернуть и настроить MinIO?

**Ответ:**

**Установка:**
```bash
# Binary
wget https://dl.min.io/server/minio/release/linux-amd64/minio
chmod +x minio
mv minio /usr/local/bin/

# Docker single node
docker run -d \
  --name minio \
  -p 9000:9000 \
  -p 9001:9001 \
  -v /data:/data \
  -e "MINIO_ROOT_USER=minioadmin" \
  -e "MINIO_ROOT_PASSWORD=minioadmin" \
  minio/minio server /data --console-address ":9001"
```

**Docker Compose (production-like):**
```yaml
version: '3.8'

services:
  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    ports:
      - "9000:9000"   # API
      - "9001:9001"   # Console
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: supersecretpassword
      MINIO_PROMETHEUS_AUTH_TYPE: public
    volumes:
      - minio_data:/data
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 30s
      timeout: 20s
      retries: 3

volumes:
  minio_data:
```

**Distributed MinIO (4 nodes):**
```bash
# На каждой ноде
export MINIO_ROOT_USER=minioadmin
export MINIO_ROOT_PASSWORD=supersecretpassword

minio server http://minio{1...4}.example.com/data{1...4}

# Docker Compose distributed
version: '3.8'

services:
  minio1:
    image: minio/minio
    command: server http://minio{1...4}/data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: supersecretpassword
    volumes:
      - data1:/data
    networks:
      - minio-net

  minio2:
    image: minio/minio
    command: server http://minio{1...4}/data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: supersecretpassword
    volumes:
      - data2:/data
    networks:
      - minio-net

  # ... minio3, minio4

  nginx:
    image: nginx
    ports:
      - "9000:9000"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - minio1
      - minio2
    networks:
      - minio-net

networks:
  minio-net:

volumes:
  data1:
  data2:
```

**MinIO Client (mc):**
```bash
# Установка
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
mv mc /usr/local/bin/

# Добавить alias
mc alias set myminio http://localhost:9000 minioadmin supersecretpassword

# Базовые операции
mc ls myminio/                      # Список buckets
mc mb myminio/mybucket              # Создать bucket
mc cp file.txt myminio/mybucket/    # Загрузить файл
mc cat myminio/mybucket/file.txt    # Прочитать файл
mc rm myminio/mybucket/file.txt     # Удалить файл
mc rm -r --force myminio/mybucket/  # Удалить bucket с содержимым

# Синхронизация
mc mirror /local/path myminio/mybucket
mc mirror --watch /local/path myminio/mybucket  # Continuous sync

# Информация
mc stat myminio/mybucket/file.txt
mc du myminio/mybucket
```

---

### Вопрос 3: Как настроить пользователей и права доступа в MinIO?

**Ответ:**

**Архитектура доступа MinIO:**

```
┌─────────────────────────────────────────────────────────────────┐
│                    MinIO IAM                                     │
│                                                                  │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐ │
│  │    Users    │    │   Groups    │    │      Policies       │ │
│  │             │    │             │    │                     │ │
│  │  user1 ─────┼────┼─► dev-team ─┼────┼─► readwrite-policy │ │
│  │  user2 ─────┼────┼─► dev-team  │    │                     │ │
│  │  user3 ─────┼────┼─► qa-team ──┼────┼─► readonly-policy  │ │
│  │             │    │             │    │                     │ │
│  └─────────────┘    └─────────────┘    └─────────────────────┘ │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Service Accounts                       │   │
│  │  app1-svc ─────────► policy-for-app1                    │   │
│  │  backup-svc ───────► backup-policy                      │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

**1. Создание пользователей:**
```bash
# Через mc
mc admin user add myminio newuser password123

# Список пользователей
mc admin user list myminio

# Информация о пользователе
mc admin user info myminio newuser

# Отключить пользователя
mc admin user disable myminio newuser

# Удалить пользователя
mc admin user remove myminio newuser
```

**2. Создание групп:**
```bash
# Создать группу
mc admin group add myminio developers user1 user2 user3

# Список групп
mc admin group list myminio

# Информация о группе
mc admin group info myminio developers

# Добавить пользователя в группу
mc admin group add myminio developers newuser

# Удалить пользователя из группы
mc admin group remove myminio developers user1
```

**3. Политики доступа (Policies):**

```bash
# Встроенные политики
mc admin policy list myminio
# - readonly
# - readwrite
# - diagnostics
# - writeonly

# Применить политику к пользователю
mc admin policy attach myminio readonly --user newuser

# Применить политику к группе
mc admin policy attach myminio readwrite --group developers

# Отвязать политику
mc admin policy detach myminio readonly --user newuser
```

**4. Создание кастомных политик:**

```json
// readonly-bucket.json - Только чтение конкретного bucket
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::mybucket",
        "arn:aws:s3:::mybucket/*"
      ]
    }
  ]
}
```

```json
// readwrite-prefix.json - Чтение/запись по префиксу
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::data-bucket",
        "arn:aws:s3:::data-bucket/user1/*"
      ],
      "Condition": {
        "StringLike": {
          "s3:prefix": ["user1/*"]
        }
      }
    }
  ]
}
```

```json
// deny-delete.json - Запрет удаления
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::*"
      ]
    },
    {
      "Effect": "Deny",
      "Action": [
        "s3:DeleteObject",
        "s3:DeleteBucket"
      ],
      "Resource": [
        "arn:aws:s3:::*"
      ]
    }
  ]
}
```

```json
// ip-restricted.json - Ограничение по IP
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:*"],
      "Resource": ["arn:aws:s3:::*"],
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": ["192.168.1.0/24", "10.0.0.0/8"]
        }
      }
    }
  ]
}
```

```bash
# Создать политику
mc admin policy create myminio readonly-bucket readonly-bucket.json

# Применить
mc admin policy attach myminio readonly-bucket --user reader-user
```

**5. Service Accounts (для приложений):**
```bash
# Создать service account для пользователя
mc admin user svcacct add myminio myuser

# Результат:
# Access Key: HXN4KQXK4E8F...
# Secret Key: gJWdRZ1Hl6X...

# С конкретной политикой
mc admin user svcacct add myminio myuser --policy app-policy.json

# Список service accounts
mc admin user svcacct list myminio myuser

# Удалить
mc admin user svcacct rm myminio HXN4KQXK4E8F...
```

**6. Bucket Policies (для публичного доступа):**
```bash
# Сделать bucket публичным (только чтение)
mc anonymous set download myminio/public-bucket

# Список объектов тоже публичный
mc anonymous set public myminio/public-bucket

# Убрать публичный доступ
mc anonymous set none myminio/public-bucket

# Кастомная bucket policy
mc anonymous set-json policy.json myminio/mybucket
```

```json
// public-prefix.json - Публичный доступ к префиксу
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {"AWS": ["*"]},
      "Action": ["s3:GetObject"],
      "Resource": ["arn:aws:s3:::mybucket/public/*"]
    }
  ]
}
```

---

### Вопрос 4: Как настроить сетевой доступ и безопасность в MinIO?

**Ответ:**

**1. TLS/SSL:**
```bash
# Генерация сертификатов
mkdir -p ~/.minio/certs
openssl req -new -x509 -days 365 -nodes \
    -out ~/.minio/certs/public.crt \
    -keyout ~/.minio/certs/private.key \
    -subj "/CN=minio.example.com"

# MinIO автоматически использует сертификаты из ~/.minio/certs/
minio server /data

# Или явно указать
minio server /data \
    --certs-dir /etc/minio/certs

# Docker с TLS
docker run -d \
    -v /path/to/certs:/root/.minio/certs \
    -v /data:/data \
    minio/minio server /data
```

**2. Ограничение доступа по сети (с помощью reverse proxy):**
```nginx
# nginx.conf
upstream minio {
    server minio1:9000;
    server minio2:9000;
    server minio3:9000;
}

server {
    listen 443 ssl;
    server_name s3.example.com;
    
    ssl_certificate /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;
    
    # Ограничение по IP
    allow 192.168.1.0/24;
    allow 10.0.0.0/8;
    deny all;
    
    # Rate limiting
    limit_req_zone $binary_remote_addr zone=minio:10m rate=100r/s;
    limit_req zone=minio burst=200 nodelay;
    
    location / {
        proxy_pass http://minio;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # For large uploads
        client_max_body_size 0;
        proxy_buffering off;
    }
}
```

**3. LDAP/AD интеграция:**
```yaml
# docker-compose с LDAP
services:
  minio:
    image: minio/minio
    environment:
      MINIO_ROOT_USER: admin
      MINIO_ROOT_PASSWORD: password
      MINIO_IDENTITY_LDAP_SERVER_ADDR: ldap.example.com:636
      MINIO_IDENTITY_LDAP_LOOKUP_BIND_DN: cn=admin,dc=example,dc=com
      MINIO_IDENTITY_LDAP_LOOKUP_BIND_PASSWORD: ldappassword
      MINIO_IDENTITY_LDAP_USER_DN_SEARCH_BASE_DN: ou=users,dc=example,dc=com
      MINIO_IDENTITY_LDAP_USER_DN_SEARCH_FILTER: (uid=%s)
      MINIO_IDENTITY_LDAP_GROUP_SEARCH_BASE_DN: ou=groups,dc=example,dc=com
      MINIO_IDENTITY_LDAP_GROUP_SEARCH_FILTER: (&(objectclass=groupOfNames)(member=%d))
      MINIO_IDENTITY_LDAP_TLS_SKIP_VERIFY: "on"
```

**4. Audit logging:**
```bash
# Включить audit log
mc admin config set myminio audit_webhook endpoint="http://audit-logger:8080/audit"

# Или через переменные окружения
MINIO_AUDIT_WEBHOOK_ENABLE=on
MINIO_AUDIT_WEBHOOK_ENDPOINT=http://audit-logger:8080/audit

# Формат audit log
{
  "version": "1",
  "deploymentid": "...",
  "time": "2024-01-15T10:30:00Z",
  "event": "s3:ObjectCreated:Put",
  "trigger": "s3",
  "api": {
    "name": "PutObject",
    "bucket": "mybucket",
    "object": "myfile.txt",
    "status": "OK"
  },
  "remotehost": "192.168.1.100",
  "requestID": "...",
  "userAgent": "MinIO (linux; amd64) minio-go/v7.0.0",
  "requestClaims": {
    "accessKey": "myuser"
  }
}
```

---

## Ceph Object Storage

### Вопрос 5: Как настроить Ceph RGW (RADOS Gateway)?

**Ответ:**

**Архитектура Ceph RGW:**

```
┌─────────────────────────────────────────────────────────────────┐
│                    Ceph Object Storage                           │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   RADOS Gateway (RGW)                    │   │
│  │                    (S3/Swift API)                        │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │   │
│  │  │   RGW 1     │  │   RGW 2     │  │   RGW 3     │     │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘     │   │
│  └──────────────────────────┬──────────────────────────────┘   │
│                              │                                   │
│  ┌──────────────────────────┴──────────────────────────────┐   │
│  │                      RADOS Cluster                       │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │   │
│  │  │  OSD 1  │  │  OSD 2  │  │  OSD 3  │  │  OSD N  │   │   │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘   │   │
│  │                                                          │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐                 │   │
│  │  │  MON 1  │  │  MON 2  │  │  MON 3  │                 │   │
│  │  └─────────┘  └─────────┘  └─────────┘                 │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

**Установка RGW:**
```bash
# cephadm (рекомендуется)
ceph orch apply rgw myrgw --placement="3 node1 node2 node3" --port=8080

# Проверка
ceph orch ls | grep rgw
ceph orch ps | grep rgw

# Создание пользователя
radosgw-admin user create --uid=myuser --display-name="My User"

# Результат:
{
    "user_id": "myuser",
    "display_name": "My User",
    "keys": [
        {
            "access_key": "ABCDEFGHIJK...",
            "secret_key": "xyzabc123..."
        }
    ]
}
```

**Управление пользователями:**
```bash
# Создать пользователя
radosgw-admin user create --uid=newuser --display-name="New User"

# Создать с конкретными ключами
radosgw-admin user create --uid=appuser \
    --display-name="App User" \
    --access-key="MYACCESSKEY" \
    --secret-key="MYSECRETKEY"

# Информация о пользователе
radosgw-admin user info --uid=myuser

# Список пользователей
radosgw-admin user list

# Изменить пользователя
radosgw-admin user modify --uid=myuser --display-name="Updated Name"

# Добавить ключ
radosgw-admin key create --uid=myuser

# Удалить ключ
radosgw-admin key rm --uid=myuser --access-key=OLDKEY

# Удалить пользователя
radosgw-admin user rm --uid=myuser
```

---

### Вопрос 6: Как настроить права доступа в Ceph RGW?

**Ответ:**

**1. Caps (Capabilities) для административного доступа:**
```bash
# Capabilities для пользователя
radosgw-admin caps add --uid=admin --caps="users=*"
radosgw-admin caps add --uid=admin --caps="buckets=*"
radosgw-admin caps add --uid=admin --caps="metadata=*"
radosgw-admin caps add --uid=admin --caps="usage=*"
radosgw-admin caps add --uid=admin --caps="zone=*"

# Просмотр caps
radosgw-admin user info --uid=admin

# Удаление caps
radosgw-admin caps rm --uid=admin --caps="users=*"

# Типы caps:
# users=read,write,* - управление пользователями
# buckets=read,write,* - управление buckets
# metadata=read,write,* - доступ к метаданным
# usage=read,write,* - статистика использования
# zone=read,write,* - управление зонами
```

**2. Bucket Policies:**
```bash
# Создать bucket
radosgw-admin bucket create --bucket=mybucket --owner=myuser

# Применить policy
s3cmd setpolicy policy.json s3://mybucket

# Или через radosgw-admin
radosgw-admin bucket policy --bucket=mybucket --policy-file=policy.json
```

```json
// bucket-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSpecificUser",
      "Effect": "Allow",
      "Principal": {"AWS": ["arn:aws:iam:::user/otheruser"]},
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": ["arn:aws:s3:::mybucket/*"]
    },
    {
      "Sid": "DenyDeleteForEveryone",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:DeleteObject",
      "Resource": ["arn:aws:s3:::mybucket/protected/*"]
    }
  ]
}
```

**3. Квоты:**
```bash
# Квота на пользователя
radosgw-admin quota set --uid=myuser --quota-scope=user \
    --max-size=10G \
    --max-objects=100000

# Включить квоту
radosgw-admin quota enable --uid=myuser --quota-scope=user

# Квота на bucket
radosgw-admin quota set --uid=myuser --quota-scope=bucket \
    --max-size=5G \
    --max-objects=50000

radosgw-admin quota enable --uid=myuser --quota-scope=bucket

# Проверить квоты
radosgw-admin user info --uid=myuser

# Глобальные квоты
# В ceph.conf:
[client.rgw]
rgw_user_default_quota_max_size = 10737418240  # 10GB
rgw_user_default_quota_max_objects = 100000
rgw_bucket_default_quota_max_size = 5368709120  # 5GB
```

**4. Subusers (подпользователи):**
```bash
# Создать subuser для приложения
radosgw-admin subuser create --uid=myuser --subuser=myuser:app --access=full

# Типы доступа: read, write, readwrite, full

# Создать ключ для subuser
radosgw-admin key create --subuser=myuser:app --key-type=s3

# Использование: access_key = myuser:app, secret_key = ...

# Удалить subuser
radosgw-admin subuser rm --uid=myuser --subuser=myuser:app
```

**5. Multi-tenancy:**
```bash
# Создать пользователя в tenant
radosgw-admin user create --tenant=company1 --uid=user1 --display-name="User 1"

# Bucket изолирован в tenant
# Доступ: company1$user1 / secretkey

# Примеры endpoint:
# company1.s3.example.com (virtual-hosted style)
# s3.example.com/company1$bucket (path style)

# Конфигурация RGW для multi-tenancy
[client.rgw.gateway]
rgw_resolve_cname = true
rgw_dns_name = s3.example.com
```

---

## Разграничение прав доступа

### Вопрос 7: Как организовать разграничение доступа по проектам/командам?

**Ответ:**

**Пример архитектуры:**

```
┌─────────────────────────────────────────────────────────────────┐
│                   Multi-team S3 Access                           │
│                                                                  │
│  Team A (dev-team-a)           Team B (dev-team-b)             │
│  ├── bucket-a-dev              ├── bucket-b-dev                │
│  ├── bucket-a-staging          ├── bucket-b-staging            │
│  └── bucket-a-prod (readonly)  └── bucket-b-prod (readonly)    │
│                                                                  │
│  Shared buckets:                                                │
│  ├── shared-data (readonly for all)                            │
│  └── shared-logs (write for all, read for ops)                 │
│                                                                  │
│  Ops Team:                                                      │
│  └── Full access to everything                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Реализация в MinIO:**

```bash
#!/bin/bash
# setup-teams.sh

# 1. Создать buckets
mc mb myminio/team-a-dev
mc mb myminio/team-a-staging
mc mb myminio/team-a-prod
mc mb myminio/team-b-dev
mc mb myminio/team-b-staging
mc mb myminio/team-b-prod
mc mb myminio/shared-data
mc mb myminio/shared-logs

# 2. Создать группы
mc admin group add myminio team-a
mc admin group add myminio team-b
mc admin group add myminio ops

# 3. Создать политики
```

```json
// team-a-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:*"],
      "Resource": [
        "arn:aws:s3:::team-a-dev",
        "arn:aws:s3:::team-a-dev/*",
        "arn:aws:s3:::team-a-staging",
        "arn:aws:s3:::team-a-staging/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::team-a-prod",
        "arn:aws:s3:::team-a-prod/*",
        "arn:aws:s3:::shared-data",
        "arn:aws:s3:::shared-data/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject"],
      "Resource": [
        "arn:aws:s3:::shared-logs/team-a/*"
      ]
    }
  ]
}
```

```json
// ops-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:*"],
      "Resource": ["arn:aws:s3:::*"]
    }
  ]
}
```

```bash
# 4. Применить политики
mc admin policy create myminio team-a-policy team-a-policy.json
mc admin policy create myminio team-b-policy team-b-policy.json
mc admin policy create myminio ops-policy ops-policy.json

mc admin policy attach myminio team-a-policy --group team-a
mc admin policy attach myminio team-b-policy --group team-b
mc admin policy attach myminio ops-policy --group ops

# 5. Создать пользователей и добавить в группы
mc admin user add myminio alice password123
mc admin user add myminio bob password123
mc admin user add myminio charlie password123

mc admin group add myminio team-a alice
mc admin group add myminio team-b bob
mc admin group add myminio ops charlie

# 6. Service accounts для приложений
mc admin user svcacct add myminio alice --name app-team-a --policy team-a-policy.json
```

---

### Вопрос 8: Как ограничить подключения по IP/сети?

**Ответ:**

**1. Policy с условием IP:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:*"],
      "Resource": ["arn:aws:s3:::*"],
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": [
            "192.168.1.0/24",
            "10.0.0.0/8",
            "172.16.0.0/12"
          ]
        }
      }
    },
    {
      "Effect": "Deny",
      "Action": ["s3:*"],
      "Resource": ["arn:aws:s3:::*"],
      "Condition": {
        "NotIpAddress": {
          "aws:SourceIp": [
            "192.168.1.0/24",
            "10.0.0.0/8",
            "172.16.0.0/12"
          ]
        }
      }
    }
  ]
}
```

**2. Network Level (firewall):**
```bash
# iptables
iptables -A INPUT -p tcp --dport 9000 -s 192.168.1.0/24 -j ACCEPT
iptables -A INPUT -p tcp --dport 9000 -s 10.0.0.0/8 -j ACCEPT
iptables -A INPUT -p tcp --dport 9000 -j DROP

# firewalld
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port protocol="tcp" port="9000" accept'
firewall-cmd --reload
```

**3. Nginx с ограничением:**
```nginx
# Разные политики для разных сетей
map $remote_addr $allowed_network {
    ~^192\.168\.1\. "internal";
    ~^10\. "internal";
    default "external";
}

server {
    listen 443 ssl;
    server_name s3.example.com;
    
    # Блокировать внешний доступ
    if ($allowed_network = "external") {
        return 403;
    }
    
    # Или разные backend для разных сетей
    location / {
        if ($allowed_network = "internal") {
            proxy_pass http://minio-internal;
        }
        # External users get read-only bucket
        proxy_pass http://minio-readonly;
    }
}
```

**4. VPC/Network Policies в Kubernetes:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: minio-network-policy
  namespace: storage
spec:
  podSelector:
    matchLabels:
      app: minio
  policyTypes:
  - Ingress
  ingress:
  - from:
    # Разрешить из namespace backend
    - namespaceSelector:
        matchLabels:
          name: backend
    # Разрешить из конкретных подов
    - podSelector:
        matchLabels:
          access: minio-allowed
    ports:
    - protocol: TCP
      port: 9000
```

---

## Интеграция с приложениями

### Вопрос 9: Как подключить S3 из приложений?

**Ответ:**

**Python (boto3):**
```python
import boto3
from botocore.config import Config

# Подключение к MinIO/Ceph
s3_client = boto3.client(
    's3',
    endpoint_url='http://minio:9000',
    aws_access_key_id='myaccesskey',
    aws_secret_access_key='mysecretkey',
    config=Config(
        signature_version='s3v4',
        s3={'addressing_style': 'path'}
    )
)

# Операции
# Создать bucket
s3_client.create_bucket(Bucket='mybucket')

# Загрузить файл
s3_client.upload_file('local_file.txt', 'mybucket', 'remote_file.txt')

# Скачать файл
s3_client.download_file('mybucket', 'remote_file.txt', 'downloaded.txt')

# Получить presigned URL (временная ссылка)
url = s3_client.generate_presigned_url(
    'get_object',
    Params={'Bucket': 'mybucket', 'Key': 'file.txt'},
    ExpiresIn=3600  # 1 hour
)

# Список объектов
response = s3_client.list_objects_v2(Bucket='mybucket', Prefix='folder/')
for obj in response.get('Contents', []):
    print(obj['Key'], obj['Size'])
```

**Go:**
```go
package main

import (
    "github.com/minio/minio-go/v7"
    "github.com/minio/minio-go/v7/pkg/credentials"
)

func main() {
    // Подключение
    client, err := minio.New("minio:9000", &minio.Options{
        Creds:  credentials.NewStaticV4("accesskey", "secretkey", ""),
        Secure: false,
    })
    if err != nil {
        log.Fatal(err)
    }

    // Загрузить файл
    _, err = client.FPutObject(ctx, "mybucket", "remote.txt", "local.txt", minio.PutObjectOptions{})
    
    // Скачать файл
    err = client.FGetObject(ctx, "mybucket", "remote.txt", "downloaded.txt", minio.GetObjectOptions{})
    
    // Presigned URL
    url, err := client.PresignedGetObject(ctx, "mybucket", "file.txt", time.Hour, nil)
}
```

**Java:**
```java
import software.amazon.awssdk.auth.credentials.AwsBasicCredentials;
import software.amazon.awssdk.auth.credentials.StaticCredentialsProvider;
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.s3.S3Client;
import software.amazon.awssdk.services.s3.model.*;

public class S3Example {
    public static void main(String[] args) {
        // Подключение
        S3Client s3 = S3Client.builder()
            .endpointOverride(URI.create("http://minio:9000"))
            .credentialsProvider(StaticCredentialsProvider.create(
                AwsBasicCredentials.create("accesskey", "secretkey")))
            .region(Region.US_EAST_1)
            .forcePathStyle(true)
            .build();

        // Загрузить файл
        s3.putObject(
            PutObjectRequest.builder().bucket("mybucket").key("file.txt").build(),
            Path.of("local.txt"));

        // Скачать файл
        s3.getObject(
            GetObjectRequest.builder().bucket("mybucket").key("file.txt").build(),
            Path.of("downloaded.txt"));
    }
}
```

**Kubernetes Secret для credentials:**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: s3-credentials
type: Opaque
stringData:
  AWS_ACCESS_KEY_ID: myaccesskey
  AWS_SECRET_ACCESS_KEY: mysecretkey
  AWS_ENDPOINT_URL: http://minio.storage.svc:9000

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  template:
    spec:
      containers:
      - name: app
        image: myapp:latest
        envFrom:
        - secretRef:
            name: s3-credentials
```

---

### Вопрос 10: Типичные сценарии использования S3

**Ответ:**

| Сценарий | Настройка | Пример |
|----------|-----------|--------|
| **Backup** | Versioning, Lifecycle | Автоудаление старых версий через 30 дней |
| **Static website** | Public read, Index document | `mc anonymous set download` |
| **Data Lake** | Large buckets, Prefixes | `data/year=2024/month=01/` |
| **Application storage** | Service accounts, IAM | Отдельный credentials для каждого app |
| **Log aggregation** | Append-only policy | Deny delete, allow put |
| **CI/CD artifacts** | Lifecycle rules | Удаление через 7 дней |

**Lifecycle rules:**
```json
{
  "Rules": [
    {
      "ID": "expire-old-versions",
      "Status": "Enabled",
      "Filter": {"Prefix": ""},
      "NoncurrentVersionExpiration": {
        "NoncurrentDays": 30
      }
    },
    {
      "ID": "expire-temp-files",
      "Status": "Enabled",
      "Filter": {"Prefix": "tmp/"},
      "Expiration": {
        "Days": 1
      }
    }
  ]
}
```

```bash
# Применить lifecycle
mc ilm import myminio/mybucket < lifecycle.json

# Просмотр
mc ilm export myminio/mybucket
```

---

## Ключевые моменты

1. **MinIO** - простой, быстрый, для небольших deployment
2. **Ceph RGW** - масштабируемый, для enterprise
3. **Policies** - основной механизм разграничения прав
4. **Service Accounts** - для приложений, не для людей
5. **TLS обязателен** для production
6. **Bucket policies** для cross-account/public access
7. **Quotas** для контроля ресурсов
8. **Audit logging** для compliance

