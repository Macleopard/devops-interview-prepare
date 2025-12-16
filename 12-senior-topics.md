# Senior System Administrator - Продвинутые темы

## Оглавление

1. [Zabbix](#zabbix)
2. [SLA и High Availability](#sla-и-high-availability)
3. [Disaster Recovery](#disaster-recovery)
4. [Аутентификация: Kerberos и LDAP](#аутентификация-kerberos-и-ldap)
5. [Docker Swarm](#docker-swarm)
6. [Нагрузочное тестирование](#нагрузочное-тестирование)
7. [Security Auditing](#security-auditing)
8. [cron и планировщики](#cron-и-планировщики)

---

## Zabbix

### Вопрос 1: Объясните архитектуру Zabbix

**Ответ:**

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Zabbix Architecture                          │
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                      Zabbix Server                           │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │   │
│  │  │   Poller     │  │   Trapper    │  │  Alerter     │      │   │
│  │  │  (active)    │  │  (passive)   │  │              │      │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘      │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │   │
│  │  │ Preprocessor │  │   History    │  │ Escalation   │      │   │
│  │  │              │  │   Syncer     │  │ Manager      │      │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘      │   │
│  └───────────────────────────┬─────────────────────────────────┘   │
│                              │                                      │
│  ┌───────────────────────────▼─────────────────────────────────┐   │
│  │                      Database                                │   │
│  │               (PostgreSQL/MySQL/TimescaleDB)                │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│  ┌───────────────────────────▼─────────────────────────────────┐   │
│  │                    Zabbix Frontend                           │   │
│  │                      (PHP/nginx)                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         │                     │                     │
    ┌────▼────┐          ┌────▼────┐          ┌────▼────┐
    │  Agent  │          │  Agent  │          │  SNMP   │
    │ (Linux) │          │(Windows)│          │ Device  │
    └─────────┘          └─────────┘          └─────────┘
```

**Компоненты:**

| Компонент | Описание |
|-----------|----------|
| Zabbix Server | Ядро системы, сбор данных, триггеры, алерты |
| Zabbix Frontend | Web-интерфейс (PHP) |
| Database | Хранение конфигурации и истории |
| Zabbix Agent | Агент на хостах для сбора метрик |
| Zabbix Proxy | Промежуточный сервер для распределённого мониторинга |

**Типы сбора данных:**
- **Passive checks** - сервер опрашивает агента
- **Active checks** - агент отправляет данные на сервер
- **SNMP** - мониторинг сетевого оборудования
- **IPMI** - мониторинг hardware
- **JMX** - мониторинг Java приложений
- **HTTP checks** - проверка web-сервисов

**Ключевые моменты:**
- Zabbix хранит ВСЕ данные в БД (в отличие от Prometheus)
- TimescaleDB для высоконагруженных установок
- Proxy для удалённых площадок и снижения нагрузки

---

### Вопрос 2: Как настроить мониторинг хоста в Zabbix?

**Ответ:**

**1. Установка Zabbix Agent:**
```bash
# Debian/Ubuntu
wget https://repo.zabbix.com/zabbix/6.4/ubuntu/pool/main/z/zabbix-release/zabbix-release_6.4-1+ubuntu22.04_all.deb
dpkg -i zabbix-release_6.4-1+ubuntu22.04_all.deb
apt update
apt install zabbix-agent2

# RHEL/CentOS
rpm -Uvh https://repo.zabbix.com/zabbix/6.4/rhel/8/x86_64/zabbix-release-6.4-1.el8.noarch.rpm
dnf install zabbix-agent2
```

**2. Конфигурация агента:**
```ini
# /etc/zabbix/zabbix_agent2.conf

Server=192.168.1.10           # Zabbix Server IP (passive checks)
ServerActive=192.168.1.10     # Active checks
Hostname=webserver01          # Должен совпадать с именем в Zabbix
ListenPort=10050

# Логирование
LogFile=/var/log/zabbix/zabbix_agent2.log
LogFileSize=10

# TLS (опционально)
TLSConnect=psk
TLSAccept=psk
TLSPSKIdentity=webserver01
TLSPSKFile=/etc/zabbix/zabbix_agent2.psk

# User Parameters (кастомные метрики)
UserParameter=nginx.active,/usr/bin/curl -s http://localhost/nginx_status | grep Active | awk '{print $3}'
UserParameter=mysql.connections,/usr/bin/mysql -N -e "show status like 'Threads_connected'" | awk '{print $2}'
```

**3. Запуск агента:**
```bash
systemctl enable zabbix-agent2
systemctl start zabbix-agent2
systemctl status zabbix-agent2

# Проверка
zabbix_agent2 -t system.cpu.load[all,avg1]
```

**4. Добавление хоста в Zabbix UI:**
```
Configuration → Hosts → Create host
- Host name: webserver01
- Groups: Linux servers
- Interfaces: Agent (IP: 192.168.1.100, Port: 10050)
- Templates: Template OS Linux by Zabbix agent
```

**5. Шаблоны (Templates):**
```
Встроенные шаблоны:
- Template OS Linux by Zabbix agent
- Template App Nginx by Zabbix agent
- Template App PostgreSQL by Zabbix agent
- Template Net Cisco IOS SNMPv2
- Template Module Docker
```

**6. User Parameters для кастомных метрик:**
```bash
# /etc/zabbix/zabbix_agent2.d/custom.conf

# Количество процессов
UserParameter=proc.count[*],ps aux | grep -c $1

# Размер директории
UserParameter=dir.size[*],du -sb $1 | awk '{print $1}'

# Статус сервиса
UserParameter=service.status[*],systemctl is-active $1 | grep -c active

# Кастомный скрипт
UserParameter=app.health,/usr/local/bin/check_app_health.sh
```

**Ключевые моменты:**
- Hostname должен совпадать на агенте и в UI
- Используйте шаблоны для стандартизации
- User Parameters для специфических метрик
- TLS/PSK для безопасности

---

### Вопрос 3: Как настроить триггеры и алерты в Zabbix?

**Ответ:**

**Триггеры (Triggers):**

```
Синтаксис триггера:
{<host>:<key>.<function>(<parameters>)}<operator><constant>
```

**Примеры триггеров:**
```
# CPU выше 90% в течение 5 минут
{webserver01:system.cpu.load[all,avg5].avg(5m)}>4

# Память меньше 10% свободно
{webserver01:vm.memory.size[pavailable].last()}<10

# Диск заполнен более 90%
{webserver01:vfs.fs.size[/,pused].last()}>90

# Сервис не запущен
{webserver01:proc.num[nginx].last()}=0

# Нет данных 5 минут
{webserver01:agent.ping.nodata(5m)}=1

# HTTP код не 200
{webserver01:web.page.get[http://localhost/].last()}<>200

# Сравнение с предыдущим значением (рост на 50%)
{webserver01:net.if.in[eth0].change()}/
{webserver01:net.if.in[eth0].prev()}>0.5
```

**Severity levels:**
| Уровень | Цвет | Описание |
|---------|------|----------|
| Not classified | Серый | Неизвестно |
| Information | Голубой | Информация |
| Warning | Жёлтый | Предупреждение |
| Average | Оранжевый | Средняя проблема |
| High | Красный | Высокий приоритет |
| Disaster | Тёмно-красный | Катастрофа |

**Зависимости триггеров:**
```
Пример: Если сервер недоступен, не слать алерты о сервисах на нём

Host unreachable (parent)
    └── Nginx not running (depends on parent)
    └── PostgreSQL not running (depends on parent)
```

**Actions (действия):**
```
Configuration → Actions → Create action

Conditions:
- Trigger severity >= High
- Host group = Production

Operations:
1. Send message to "DevOps team" via Email
2. Remote command: systemctl restart nginx (recovery)

Recovery operations:
1. Send message "Problem resolved"
```

**Media types:**
```bash
# Email
Administration → Media types → Email
- SMTP server: smtp.example.com
- SMTP port: 587
- SMTP email: zabbix@example.com

# Telegram
# Script: /usr/lib/zabbix/alertscripts/telegram.sh
#!/bin/bash
BOT_TOKEN="your-token"
CHAT_ID="$1"
MESSAGE="$2"
curl -s -X POST "https://api.telegram.org/bot${BOT_TOKEN}/sendMessage" \
    -d chat_id="${CHAT_ID}" \
    -d text="${MESSAGE}" \
    -d parse_mode="HTML"

# Slack webhook
Administration → Media types → Slack
- Webhook URL: https://hooks.slack.com/services/xxx
```

**Escalations:**
```
Operations:
Step 1 (immediately): Send to On-call engineer
Step 2 (after 15 min): Send to Team Lead
Step 3 (after 30 min): Send to Manager
Step 4 (after 1 hour): Call via PagerDuty
```

**Ключевые моменты:**
- Используйте зависимости для предотвращения alert storm
- Настройте escalations для критичных систем
- Maintenance periods для плановых работ
- Tags для группировки алертов

---

### Вопрос 4: Как оптимизировать производительность Zabbix?

**Ответ:**

**1. Оптимизация базы данных:**
```sql
-- PostgreSQL
-- Увеличение shared_buffers
ALTER SYSTEM SET shared_buffers = '4GB';

-- Work memory
ALTER SYSTEM SET work_mem = '256MB';

-- Maintenance work memory
ALTER SYSTEM SET maintenance_work_mem = '1GB';

-- Effective cache size
ALTER SYSTEM SET effective_cache_size = '12GB';

-- Создание индексов
CREATE INDEX idx_history_clock ON history (clock);
CREATE INDEX idx_trends_clock ON trends (clock);

-- Партицирование с TimescaleDB
CREATE EXTENSION IF NOT EXISTS timescaledb;
SELECT create_hypertable('history', 'clock', chunk_time_interval => 86400);
SELECT create_hypertable('history_uint', 'clock', chunk_time_interval => 86400);
```

**2. Конфигурация Zabbix Server:**
```ini
# /etc/zabbix/zabbix_server.conf

# Кэширование
CacheSize=1G                    # Кэш конфигурации
HistoryCacheSize=512M           # Кэш истории
TrendCacheSize=256M             # Кэш трендов
ValueCacheSize=512M             # Кэш значений

# Процессы
StartPollers=20                 # Passive checks
StartPollersUnreachable=5       # Недоступные хосты
StartTrappers=10                # Trapper processes
StartPingers=5                  # ICMP pings
StartDiscoverers=3              # Discovery
StartHTTPPollers=5              # HTTP checks

# History/Trends
HousekeepingFrequency=1
MaxHousekeeperDelete=10000

# Логирование
LogSlowQueries=3000             # Логировать запросы > 3 сек
```

**3. Housekeeping (очистка старых данных):**
```
Administration → General → Housekeeping

History storage period:
- Numeric (float): 7d
- Character: 7d
- Log: 7d
- Numeric (unsigned): 7d
- Text: 7d

Trends storage period: 365d
```

**4. Использование Zabbix Proxy:**
```ini
# /etc/zabbix/zabbix_proxy.conf
Server=192.168.1.10
Hostname=proxy-datacenter2
DBName=/var/lib/zabbix/proxy.db   # SQLite для proxy
ProxyLocalBuffer=0
ProxyOfflineBuffer=1
ConfigFrequency=3600
DataSenderFrequency=1
```

```
Когда использовать Proxy:
- Удалённые площадки
- > 1000 хостов
- Разгрузка основного сервера
- NAT/firewall ограничения
```

**5. Оптимизация Items:**
```
- Увеличьте Update interval для некритичных метрик
- Используйте Dependent items для связанных метрик
- Preprocessing на стороне агента/proxy
- Calculated items вместо множества отдельных
```

**6. Мониторинг производительности Zabbix:**
```
Встроенные метрики:
- zabbix[process,poller,avg,busy]
- zabbix[wcache,history,pfree]
- zabbix[rcache,buffer,pfree]
- zabbix[queue]
- zabbix[requiredperformance]

Критерии:
- Queue < 10
- Process busy < 75%
- Cache pfree > 25%
```

**Ключевые моменты:**
- TimescaleDB для больших инсталляций
- Proxy для распределённого мониторинга
- Регулярная очистка (housekeeping)
- Мониторинг самого Zabbix

---

## SLA и High Availability

### Вопрос 5: Как обеспечить uptime 99.9% (SLA)?

**Ответ:**

**Расчёт допустимого downtime:**

| SLA | Допустимый downtime/год | Допустимый downtime/месяц |
|-----|------------------------|--------------------------|
| 99% | 3.65 дней | 7.31 часа |
| 99.9% | 8.76 часа | 43.83 минуты |
| 99.95% | 4.38 часа | 21.92 минуты |
| 99.99% | 52.6 минуты | 4.38 минуты |
| 99.999% | 5.26 минуты | 26.3 секунды |

**Компоненты HA-инфраструктуры:**

```
                        Internet
                           │
                    ┌──────▼──────┐
                    │    DNS      │
                    │ (Failover)  │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │                         │
        ┌─────▼─────┐             ┌─────▼─────┐
        │   LB 1    │◄──────────►│   LB 2    │
        │ (Active)  │  VRRP/     │ (Standby) │
        └─────┬─────┘ Keepalived └─────┬─────┘
              │                        │
     ┌────────┴────────┐      ┌───────┴────────┐
     │                 │      │                │
┌────▼────┐      ┌────▼────┐  │          ┌────▼────┐
│  App 1  │      │  App 2  │  │          │  App 3  │
└────┬────┘      └────┬────┘  │          └────┬────┘
     │                │       │               │
     └────────────────┼───────┴───────────────┘
                      │
         ┌────────────┴────────────┐
         │                         │
   ┌─────▼─────┐             ┌─────▼─────┐
   │   DB 1    │◄───────────►│   DB 2    │
   │ (Primary) │ Replication │ (Replica) │
   └───────────┘             └───────────┘
```

**1. Load Balancer HA (Keepalived + HAProxy):**
```bash
# /etc/keepalived/keepalived.conf (Master)
vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 100
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass secret
    }
    virtual_ipaddress {
        192.168.1.100/24
    }
    track_script {
        check_haproxy
    }
}

vrrp_script check_haproxy {
    script "killall -0 haproxy"
    interval 2
    weight 2
}
```

**2. Database HA (PostgreSQL + Patroni):**
```yaml
# /etc/patroni/patroni.yml
scope: postgres-cluster
name: pg-node1

restapi:
  listen: 0.0.0.0:8008
  connect_address: 192.168.1.11:8008

etcd:
  hosts: etcd1:2379,etcd2:2379,etcd3:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    postgresql:
      use_pg_rewind: true
      parameters:
        max_connections: 200
        shared_buffers: 2GB

postgresql:
  listen: 0.0.0.0:5432
  connect_address: 192.168.1.11:5432
  data_dir: /var/lib/postgresql/data
  pgpass: /tmp/pgpass
  authentication:
    replication:
      username: replicator
      password: secret
    superuser:
      username: postgres
      password: secret
```

**3. Application HA:**
```yaml
# Kubernetes Deployment с anti-affinity
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: myapp
            topologyKey: kubernetes.io/hostname
      containers:
      - name: app
        image: myapp:latest
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        readinessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 15
          periodSeconds: 20
```

**4. Health Checks:**
```nginx
# HAProxy health checks
backend app_servers
    option httpchk GET /health
    http-check expect status 200
    server app1 192.168.1.11:8080 check inter 5s fall 3 rise 2
    server app2 192.168.1.12:8080 check inter 5s fall 3 rise 2
    server app3 192.168.1.13:8080 check inter 5s fall 3 rise 2
```

**5. Метрики SLA:**
```promql
# Availability (Prometheus)
sum(rate(http_requests_total{status!~"5.."}[5m])) /
sum(rate(http_requests_total[5m])) * 100

# Error budget consumed
1 - (
  sum(rate(http_requests_total{status!~"5.."}[30d])) /
  sum(rate(http_requests_total[30d]))
) / (1 - 0.999)  # for 99.9% SLA

# MTTR (Mean Time To Recovery)
avg(changes(up{job="app"}[1h]) > 0)

# MTBF (Mean Time Between Failures)
# Отслеживается через incident management
```

**Checklist для 99.9% SLA:**
- [ ] Load balancer redundancy (active-passive или active-active)
- [ ] Database replication с автоматическим failover
- [ ] Минимум 3 instance приложения
- [ ] Multi-AZ или Multi-DC deployment
- [ ] Health checks на всех уровнях
- [ ] Automated failover < 30 сек
- [ ] Мониторинг и алертинг
- [ ] Runbooks для incident response
- [ ] Regular DR testing

**Ключевые моменты:**
- Устраняйте Single Points of Failure (SPOF)
- Автоматизируйте failover
- Тестируйте регулярно (Chaos Engineering)
- Документируйте процедуры восстановления

---

## Disaster Recovery

### Вопрос 6: Как организовать Disaster Recovery?

**Ответ:**

**RPO и RTO:**

| Метрика | Описание | Пример |
|---------|----------|--------|
| **RPO** (Recovery Point Objective) | Максимально допустимая потеря данных | 1 час = потеря данных за 1 час |
| **RTO** (Recovery Time Objective) | Максимальное время восстановления | 4 часа = система работает через 4 часа |

**DR Strategies:**

```
                Hot         Warm        Cold
              Standby     Standby     Standby
             ────────────────────────────────►
                │           │           │
    Cost        │  High     │  Medium   │  Low
                │           │           │
    RTO         │  Minutes  │  Hours    │  Days
                │           │           │
    RPO         │  Seconds  │  Hours    │  Day+
```

**1. Hot Standby (Active-Active):**
```yaml
# Географически распределённый кластер
# Kubernetes Federation или Istio Multi-cluster

apiVersion: networking.istio.io/v1alpha3
kind: ServiceEntry
metadata:
  name: app-remote
spec:
  hosts:
  - app.remote-dc.local
  location: MESH_EXTERNAL
  ports:
  - number: 80
    name: http
    protocol: HTTP
  endpoints:
  - address: 10.10.10.10
    locality: us-west/zone1
```

**2. Warm Standby:**
```bash
# PostgreSQL Streaming Replication
# Primary site
postgresql.conf:
  wal_level = replica
  max_wal_senders = 10
  synchronous_standby_names = 'standby1'

# DR site (standby)
recovery.conf:
  standby_mode = 'on'
  primary_conninfo = 'host=primary.example.com port=5432'
  trigger_file = '/tmp/failover.trigger'

# Failover script
#!/bin/bash
touch /tmp/failover.trigger
# Update DNS to point to DR site
aws route53 change-resource-record-sets --hosted-zone-id Z123 \
  --change-batch '{"Changes":[{"Action":"UPSERT","ResourceRecordSet":{"Name":"app.example.com","Type":"A","TTL":60,"ResourceRecords":[{"Value":"DR_IP"}]}}]}'
```

**3. Cold Standby:**
```bash
#!/bin/bash
# DR Recovery Script

# 1. Restore infrastructure (Terraform)
cd /dr/terraform
terraform init
terraform apply -auto-approve

# 2. Wait for instances
sleep 120

# 3. Restore latest backup
LATEST_BACKUP=$(aws s3 ls s3://backups/daily/ | sort | tail -1 | awk '{print $4}')
aws s3 cp s3://backups/daily/$LATEST_BACKUP /tmp/

# 4. Restore database
pg_restore -h dr-db.example.com -U postgres -d app /tmp/$LATEST_BACKUP

# 5. Deploy application
kubectl apply -f /dr/kubernetes/

# 6. Update DNS
aws route53 change-resource-record-sets ...

# 7. Notify team
curl -X POST "https://slack.com/api/chat.postMessage" \
  -d "channel=incidents" \
  -d "text=DR activated. ETA: 4 hours"
```

**DR Documentation (Runbook):**

```markdown
# Disaster Recovery Runbook

## Триггеры для активации DR:
1. Primary DC недоступен > 30 минут
2. Data corruption на primary
3. Решение руководства

## Контакты:
- On-call: +7-XXX-XXX-XXXX
- Руководитель: name@company.com

## Шаги восстановления:

### Step 1: Оценка ситуации (5 мин)
- [ ] Подтвердить недоступность primary
- [ ] Определить scope проблемы
- [ ] Уведомить stakeholders

### Step 2: Активация DR site (30 мин)
- [ ] Запустить DR instances (если cold)
- [ ] Проверить репликацию БД
- [ ] Promote standby БД в primary

### Step 3: Переключение трафика (15 мин)
- [ ] Обновить DNS записи (TTL: 60 сек)
- [ ] Переключить Load Balancer
- [ ] Проверить SSL сертификаты

### Step 4: Валидация (30 мин)
- [ ] Smoke tests
- [ ] Проверить критические функции
- [ ] Мониторинг ошибок

### Step 5: Коммуникация
- [ ] Status page обновлён
- [ ] Уведомление клиентам
- [ ] Post-mortem назначен

## Откат в primary:
(после восстановления primary DC)
```

**DR Testing:**
```bash
# Quarterly DR Test Checklist

## Preparation
- [ ] Schedule maintenance window
- [ ] Notify stakeholders
- [ ] Backup current state

## Test Steps
- [ ] Simulate primary failure
- [ ] Execute DR runbook
- [ ] Measure RTO (target: < 4h)
- [ ] Verify data integrity (RPO)
- [ ] Test critical user flows

## Results
- Actual RTO: ___ hours
- Data loss: ___ minutes
- Issues found:
  1. ___
  2. ___

## Follow-up
- [ ] Update runbook with lessons learned
- [ ] Fix identified issues
- [ ] Schedule next test
```

**Ключевые моменты:**
- Документируйте RPO/RTO и согласуйте с бизнесом
- Тестируйте DR минимум раз в квартал
- Автоматизируйте максимально
- DR site должен быть в другой географии

---

## Аутентификация: Kerberos и LDAP

### Вопрос 7: Объясните как работает Kerberos

**Ответ:**

**Архитектура Kerberos:**

```
┌─────────────────────────────────────────────────────────────────┐
│                     Kerberos Authentication                      │
│                                                                  │
│  ┌─────────┐                         ┌─────────────────────┐   │
│  │ Client  │                         │        KDC          │   │
│  │         │                         │  ┌───────────────┐  │   │
│  │         │    1. AS-REQ            │  │      AS       │  │   │
│  │         │────(username)──────────►│  │(Authentication│  │   │
│  │         │                         │  │   Service)    │  │   │
│  │         │◄───(TGT)───────────────│  └───────────────┘  │   │
│  │         │    2. AS-REP            │                     │   │
│  │         │                         │  ┌───────────────┐  │   │
│  │         │    3. TGS-REQ           │  │     TGS       │  │   │
│  │         │────(TGT, Service)──────►│  │(Ticket Granting│ │   │
│  │         │                         │  │   Service)    │  │   │
│  │         │◄───(Service Ticket)────│  └───────────────┘  │   │
│  │         │    4. TGS-REP           │                     │   │
│  └────┬────┘                         └─────────────────────┘   │
│       │                                                         │
│       │ 5. AP-REQ (Service Ticket)                             │
│       │                                                         │
│       ▼                                                         │
│  ┌─────────┐                                                   │
│  │ Service │                                                   │
│  │ Server  │                                                   │
│  └─────────┘                                                   │
└─────────────────────────────────────────────────────────────────┘
```

**Компоненты:**

| Компонент | Описание |
|-----------|----------|
| KDC | Key Distribution Center (AS + TGS) |
| TGT | Ticket Granting Ticket |
| Principal | Идентификатор (user/host@REALM) |
| Realm | Домен Kerberos (EXAMPLE.COM) |
| Keytab | Файл с ключами для сервисов |

**Настройка Kerberos Client (Linux):**
```bash
# Установка
apt install krb5-user krb5-config

# /etc/krb5.conf
[libdefaults]
    default_realm = EXAMPLE.COM
    dns_lookup_realm = false
    dns_lookup_kdc = true
    ticket_lifetime = 24h
    renew_lifetime = 7d

[realms]
    EXAMPLE.COM = {
        kdc = kdc1.example.com
        kdc = kdc2.example.com
        admin_server = kdc1.example.com
    }

[domain_realm]
    .example.com = EXAMPLE.COM
    example.com = EXAMPLE.COM

# Получение TGT
kinit username@EXAMPLE.COM

# Проверка билетов
klist

# Удаление билетов
kdestroy
```

**SSH с Kerberos:**
```bash
# /etc/ssh/sshd_config
GSSAPIAuthentication yes
GSSAPICleanupCredentials yes

# /etc/ssh/ssh_config
Host *.example.com
    GSSAPIAuthentication yes
    GSSAPIDelegateCredentials yes

# Подключение без пароля (если есть TGT)
ssh server.example.com
```

**Keytab для сервисов:**
```bash
# Создание keytab
kadmin -p admin/admin
> addprinc -randkey HTTP/webserver.example.com
> ktadd -k /etc/krb5.keytab HTTP/webserver.example.com

# Проверка keytab
klist -k /etc/krb5.keytab

# Использование в приложении
export KRB5_KTNAME=/etc/krb5.keytab
```

---

### Вопрос 8: Как настроить LDAP аутентификацию в Linux?

**Ответ:**

**Архитектура LDAP:**

```
┌─────────────────────────────────────────────────────────────┐
│                      LDAP Directory                          │
│                                                              │
│  dc=example,dc=com (Root)                                   │
│  │                                                           │
│  ├── ou=users                                               │
│  │   ├── uid=john,ou=users,dc=example,dc=com               │
│  │   ├── uid=jane,ou=users,dc=example,dc=com               │
│  │   └── ...                                                │
│  │                                                           │
│  ├── ou=groups                                              │
│  │   ├── cn=developers,ou=groups,dc=example,dc=com         │
│  │   ├── cn=admins,ou=groups,dc=example,dc=com             │
│  │   └── ...                                                │
│  │                                                           │
│  └── ou=services                                            │
│      └── cn=ldap-bind,ou=services,dc=example,dc=com        │
└─────────────────────────────────────────────────────────────┘
```

**Настройка SSSD (рекомендуется):**
```bash
# Установка
apt install sssd sssd-ldap sssd-tools libnss-sss libpam-sss

# /etc/sssd/sssd.conf
[sssd]
services = nss, pam, sudo
config_file_version = 2
domains = LDAP

[nss]
filter_users = root
filter_groups = root

[pam]

[domain/LDAP]
id_provider = ldap
auth_provider = ldap
chpass_provider = ldap
sudo_provider = ldap

ldap_uri = ldaps://ldap.example.com
ldap_search_base = dc=example,dc=com
ldap_default_bind_dn = cn=ldap-bind,ou=services,dc=example,dc=com
ldap_default_authtok_type = password
ldap_default_authtok = secret

ldap_user_search_base = ou=users,dc=example,dc=com
ldap_group_search_base = ou=groups,dc=example,dc=com

ldap_tls_reqcert = demand
ldap_tls_cacert = /etc/ssl/certs/ca-certificates.crt

# Mapping
ldap_user_object_class = inetOrgPerson
ldap_user_name = uid
ldap_user_uid_number = uidNumber
ldap_user_gid_number = gidNumber
ldap_user_home_directory = homeDirectory
ldap_user_shell = loginShell

ldap_group_object_class = posixGroup
ldap_group_name = cn
ldap_group_gid_number = gidNumber
ldap_group_member = memberUid

# Caching
cache_credentials = true
offline_credentials_expiration = 7

# Права
chmod 600 /etc/sssd/sssd.conf

# Запуск
systemctl enable sssd
systemctl start sssd
```

**NSS и PAM:**
```bash
# /etc/nsswitch.conf
passwd:         files sss
group:          files sss
shadow:         files sss
sudoers:        files sss

# Проверка
getent passwd john
getent group developers
id john
```

**Автоматическое создание home directory:**
```bash
# /etc/pam.d/common-session
session required pam_mkhomedir.so skel=/etc/skel umask=0077
```

**Sudo через LDAP:**
```ldif
# sudoers.ldif
dn: cn=developers,ou=sudoers,dc=example,dc=com
objectClass: sudoRole
cn: developers
sudoUser: %developers
sudoHost: ALL
sudoCommand: /usr/bin/docker, /usr/bin/systemctl restart app
```

**Тестирование:**
```bash
# Проверка подключения
ldapsearch -x -H ldaps://ldap.example.com \
    -D "cn=ldap-bind,ou=services,dc=example,dc=com" \
    -W -b "dc=example,dc=com" "(uid=john)"

# Проверка аутентификации
su - john

# Дебаг SSSD
sssctl domain-list
sssctl user-show john
journalctl -u sssd -f
```

**Ключевые моменты:**
- Используйте LDAPS (636) или StartTLS
- SSSD кэширует credentials для offline login
- Не храните bind password в открытом виде в production
- Ограничьте права bind account (только чтение)

---

## Docker Swarm

### Вопрос 9: Объясните архитектуру Docker Swarm

**Ответ:**

**Архитектура:**

```
┌─────────────────────────────────────────────────────────────────┐
│                      Docker Swarm Cluster                        │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                    Manager Nodes                         │  │
│   │  ┌─────────┐   ┌─────────┐   ┌─────────┐              │  │
│   │  │Manager 1│◄─►│Manager 2│◄─►│Manager 3│              │  │
│   │  │(Leader) │   │         │   │         │              │  │
│   │  └────┬────┘   └────┬────┘   └────┬────┘              │  │
│   │       │             │             │                    │  │
│   │       └─────────────┼─────────────┘                    │  │
│   │                     │ Raft Consensus                   │  │
│   └─────────────────────┼───────────────────────────────────┘  │
│                         │                                       │
│   ┌─────────────────────┼───────────────────────────────────┐  │
│   │                    Worker Nodes                          │  │
│   │  ┌─────────┐   ┌────▼────┐   ┌─────────┐              │  │
│   │  │Worker 1 │   │Worker 2 │   │Worker 3 │              │  │
│   │  │         │   │         │   │         │              │  │
│   │  │┌───┐┌───┐│  │┌───┐┌───┐│  │┌───┐┌───┐│              │  │
│   │  ││T1 ││T2 ││  ││T3 ││T4 ││  ││T5 ││T6 ││              │  │
│   │  │└───┘└───┘│  │└───┘└───┘│  │└───┘└───┘│              │  │
│   │  └─────────┘   └─────────┘   └─────────┘              │  │
│   └─────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

**Компоненты:**

| Компонент | Описание |
|-----------|----------|
| Manager | Управление кластером, scheduling, Raft consensus |
| Worker | Выполнение tasks (контейнеров) |
| Service | Декларативное описание приложения |
| Task | Единица работы (один контейнер) |
| Stack | Группа сервисов (как docker-compose) |

**Инициализация кластера:**
```bash
# На первом manager
docker swarm init --advertise-addr 192.168.1.10

# Получить токены
docker swarm join-token manager
docker swarm join-token worker

# Присоединить manager
docker swarm join --token SWMTKN-xxx 192.168.1.10:2377

# Присоединить worker
docker swarm join --token SWMTKN-yyy 192.168.1.10:2377

# Проверить
docker node ls
```

**Создание сервиса:**
```bash
# Простой сервис
docker service create \
    --name nginx \
    --replicas 3 \
    --publish 80:80 \
    nginx:latest

# С ограничениями ресурсов
docker service create \
    --name app \
    --replicas 5 \
    --limit-cpu 0.5 \
    --limit-memory 512M \
    --reserve-cpu 0.25 \
    --reserve-memory 256M \
    --publish 8080:8080 \
    myapp:latest

# С health check
docker service create \
    --name api \
    --replicas 3 \
    --health-cmd "curl -f http://localhost:8080/health || exit 1" \
    --health-interval 10s \
    --health-retries 3 \
    --health-timeout 5s \
    myapi:latest

# Управление сервисом
docker service ls
docker service ps nginx
docker service logs nginx
docker service scale nginx=5
docker service update --image nginx:1.25 nginx
docker service rm nginx
```

**Stack (docker-compose для Swarm):**
```yaml
# stack.yml
version: "3.8"

services:
  web:
    image: nginx:latest
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
      rollback_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
      placement:
        constraints:
          - node.role == worker
          - node.labels.zone == production
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
    ports:
      - "80:80"
    networks:
      - frontend

  api:
    image: myapi:latest
    deploy:
      replicas: 3
      placement:
        preferences:
          - spread: node.labels.zone
    environment:
      - DB_HOST=db
    secrets:
      - db_password
    configs:
      - source: api_config
        target: /etc/app/config.yml
    networks:
      - frontend
      - backend

  db:
    image: postgres:14
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.db == true
    volumes:
      - db_data:/var/lib/postgresql/data
    secrets:
      - db_password
    networks:
      - backend

networks:
  frontend:
    driver: overlay
  backend:
    driver: overlay
    internal: true

volumes:
  db_data:

secrets:
  db_password:
    external: true

configs:
  api_config:
    file: ./config.yml
```

```bash
# Deploy stack
docker stack deploy -c stack.yml myapp

# Управление
docker stack ls
docker stack services myapp
docker stack ps myapp
docker stack rm myapp
```

**Secrets и Configs:**
```bash
# Создание secret
echo "supersecret" | docker secret create db_password -
docker secret ls

# Создание config
docker config create api_config ./config.yml
docker config ls

# Использование в сервисе
docker service create \
    --name api \
    --secret db_password \
    --config source=api_config,target=/etc/app/config.yml \
    myapi:latest
```

**Networking:**
```bash
# Overlay network (multi-host)
docker network create --driver overlay --attachable mynetwork

# Ingress routing mesh
# Все ноды слушают published port и роутят на tasks

# Service discovery
# Сервисы доступны по имени внутри overlay network
# api:8080 -> resolved через embedded DNS
```

**Ключевые моменты:**
- Минимум 3 managers для production (Raft consensus)
- Manager тоже может быть worker (по умолчанию)
- Overlay networks для multi-host communication
- Secrets зашифрованы в Raft log

---

## Нагрузочное тестирование

### Вопрос 10: Какие инструменты используете для нагрузочного тестирования?

**Ответ:**

**Обзор инструментов:**

| Инструмент | Тип | Язык скриптов | Особенности |
|------------|-----|---------------|-------------|
| wrk | HTTP | Lua | Быстрый, простой |
| ab | HTTP | - | Встроенный в Apache |
| hey | HTTP | - | Замена ab, современный |
| k6 | HTTP/WS | JavaScript | Современный, CI-friendly |
| locust | HTTP/WS | Python | Масштабируемый, UI |
| JMeter | Multi-protocol | XML/Java | GUI, много протоколов |
| Gatling | HTTP | Scala | Высокая производительность |

**1. wrk (простые HTTP тесты):**
```bash
# Установка
apt install wrk

# Базовый тест
wrk -t12 -c400 -d30s http://localhost:8080/

# С Lua скриптом
# post.lua
wrk.method = "POST"
wrk.body   = '{"user": "test", "password": "123"}'
wrk.headers["Content-Type"] = "application/json"

wrk -t4 -c100 -d30s -s post.lua http://localhost:8080/api/login
```

**2. k6 (рекомендуется для CI/CD):**
```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 100 },   // Ramp up
    { duration: '5m', target: 100 },   // Stay
    { duration: '2m', target: 200 },   // Spike
    { duration: '5m', target: 200 },   // Stay
    { duration: '2m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],  // 95% requests < 500ms
    http_req_failed: ['rate<0.01'],    // Error rate < 1%
  },
};

export default function () {
  const res = http.get('http://localhost:8080/api/users');
  
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 200ms': (r) => r.timings.duration < 200,
  });
  
  sleep(1);
}

// POST с данными
export function createUser() {
  const payload = JSON.stringify({
    username: `user_${Date.now()}`,
    email: `test_${Date.now()}@example.com`,
  });

  const params = {
    headers: {
      'Content-Type': 'application/json',
      'Authorization': 'Bearer token',
    },
  };

  const res = http.post('http://localhost:8080/api/users', payload, params);
  check(res, { 'user created': (r) => r.status === 201 });
}
```

```bash
# Запуск
k6 run load-test.js

# С выводом в InfluxDB (для Grafana)
k6 run --out influxdb=http://localhost:8086/k6 load-test.js

# CI интеграция
k6 run --quiet --out json=results.json load-test.js
```

**3. Locust (Python, распределённое):**
```python
# locustfile.py
from locust import HttpUser, task, between

class WebsiteUser(HttpUser):
    wait_time = between(1, 5)
    
    def on_start(self):
        # Login
        self.client.post("/login", {
            "username": "test",
            "password": "secret"
        })
    
    @task(3)
    def view_items(self):
        self.client.get("/api/items")
    
    @task(1)
    def view_item(self):
        item_id = random.randint(1, 100)
        self.client.get(f"/api/items/{item_id}")
    
    @task(1)
    def create_item(self):
        self.client.post("/api/items", json={
            "name": f"Item {time.time()}",
            "price": random.randint(10, 100)
        })

# Distributed testing
class AdminUser(HttpUser):
    wait_time = between(5, 10)
    weight = 1  # 10% админов
    
    @task
    def admin_dashboard(self):
        self.client.get("/admin/dashboard")
```

```bash
# Запуск
locust -f locustfile.py --host=http://localhost:8080

# Headless
locust -f locustfile.py --host=http://localhost:8080 \
    --users 100 --spawn-rate 10 --run-time 5m \
    --headless --csv=results

# Distributed (master)
locust -f locustfile.py --master

# Distributed (workers)
locust -f locustfile.py --worker --master-host=192.168.1.10
```

**4. Анализ результатов:**
```bash
# Ключевые метрики:
# - RPS (Requests Per Second)
# - Latency (p50, p95, p99)
# - Error rate
# - Throughput (bytes/sec)

# k6 summary
     checks.........................: 99.00% ✓ 9900  ✗ 100
     data_received..................: 15 MB  500 kB/s
     data_sent......................: 1.2 MB 40 kB/s
     http_req_blocked...............: avg=1.2ms  p(95)=3ms
     http_req_duration..............: avg=45ms   p(95)=120ms
     http_req_failed................: 1.00%  ✓ 100   ✗ 9900
     http_reqs......................: 10000  333/s
     vus............................: 100    min=100  max=100
```

**5. CI/CD интеграция:**
```yaml
# .gitlab-ci.yml
load_test:
  stage: test
  image: grafana/k6
  script:
    - k6 run --quiet load-test.js
  only:
    - merge_requests
  allow_failure: true

# Jenkins Pipeline
stage('Load Test') {
    steps {
        sh 'docker run -v $PWD:/scripts grafana/k6 run /scripts/load-test.js'
    }
    post {
        always {
            archiveArtifacts artifacts: 'results.json'
        }
    }
}
```

**Ключевые моменты:**
- Тестируйте на staging, максимально похожем на production
- Определите baseline перед оптимизацией
- Тестируйте разные сценарии (спайки, sustained load)
- Интегрируйте в CI/CD

---

## Security Auditing

### Вопрос 11: Как проводить аудит безопасности Linux сервера?

**Ответ:**

**1. Lynis (автоматический аудит):**
```bash
# Установка
apt install lynis
# или
git clone https://github.com/CISOfy/lynis
cd lynis

# Запуск аудита
lynis audit system

# С отчётом
lynis audit system --report-file /var/log/lynis-report.dat

# Проверка конкретных категорий
lynis show groups
lynis audit system --tests-from-group "firewalls"
```

**2. Аудит пользователей и доступов:**
```bash
#!/bin/bash
# security-audit.sh

echo "=== Users with UID 0 ==="
awk -F: '($3 == 0) {print}' /etc/passwd

echo "=== Users without password ==="
awk -F: '($2 == "" || $2 == "*") {print $1}' /etc/shadow

echo "=== Users with login shell ==="
grep -v '/nologin\|/false' /etc/passwd

echo "=== Sudoers ==="
grep -v '^#' /etc/sudoers | grep -v '^$'
cat /etc/sudoers.d/* 2>/dev/null

echo "=== SSH authorized_keys ==="
for user in $(awk -F: '$7 !~ /nologin|false/ {print $1":"$6}' /etc/passwd); do
    username=$(echo $user | cut -d: -f1)
    homedir=$(echo $user | cut -d: -f2)
    if [ -f "$homedir/.ssh/authorized_keys" ]; then
        echo "User: $username"
        cat "$homedir/.ssh/authorized_keys"
    fi
done

echo "=== Failed SSH logins (last 24h) ==="
journalctl -u sshd --since "24 hours ago" | grep -i "failed\|invalid"
```

**3. Аудит файловой системы:**
```bash
#!/bin/bash
# fs-audit.sh

echo "=== SUID files ==="
find / -perm -4000 -type f 2>/dev/null

echo "=== SGID files ==="
find / -perm -2000 -type f 2>/dev/null

echo "=== World-writable files ==="
find / -perm -o+w -type f ! -path "/proc/*" ! -path "/sys/*" 2>/dev/null

echo "=== World-writable directories ==="
find / -perm -o+w -type d ! -path "/proc/*" ! -path "/sys/*" 2>/dev/null

echo "=== Files without owner ==="
find / -nouser -o -nogroup 2>/dev/null

echo "=== Files modified in last 24h ==="
find /etc -mtime -1 -type f

echo "=== Open ports ==="
ss -tulnp

echo "=== Running processes as root ==="
ps aux | awk '$1 == "root" {print}'
```

**4. Аудит конфигурации сервисов:**
```bash
#!/bin/bash
# services-audit.sh

echo "=== SSH Configuration ==="
sshd -T | grep -E "permitrootlogin|passwordauthentication|x11forwarding|permitemptypasswords"

echo "=== Firewall Status ==="
if command -v ufw &> /dev/null; then
    ufw status verbose
elif command -v firewall-cmd &> /dev/null; then
    firewall-cmd --list-all
else
    iptables -L -n -v
fi

echo "=== Listening Services ==="
ss -tulnp | awk 'NR>1 {print $1, $5, $7}'

echo "=== Enabled Services ==="
systemctl list-unit-files --state=enabled --type=service

echo "=== Kernel Security ==="
sysctl -a 2>/dev/null | grep -E "randomize_va_space|exec-shield|syn_cookies|ip_forward"
```

**5. Проверка CVE (уязвимостей):**
```bash
# Debian/Ubuntu
apt install debian-goodies
checkrestart  # Сервисы, требующие перезапуска после обновления

# Проверка на CVE
apt install debsecan
debsecan --suite bullseye --format detail

# RHEL/CentOS
yum updateinfo list security
yum updateinfo list cves

# Container scanning
trivy image nginx:latest
grype nginx:latest
```

**6. Audit daemon (auditd):**
```bash
# Установка
apt install auditd audispd-plugins

# /etc/audit/rules.d/audit.rules
# Мониторинг изменений passwd/shadow
-w /etc/passwd -p wa -k passwd_changes
-w /etc/shadow -p wa -k shadow_changes
-w /etc/sudoers -p wa -k sudoers_changes
-w /etc/ssh/sshd_config -p wa -k sshd_changes

# Мониторинг sudo
-w /usr/bin/sudo -p x -k sudo_usage
-w /usr/bin/su -p x -k su_usage

# Мониторинг системных вызовов
-a always,exit -F arch=b64 -S execve -k exec_commands

# Применить правила
augenrules --load
systemctl restart auditd

# Просмотр логов
ausearch -k passwd_changes
aureport --summary
aureport --auth
```

**7. Автоматизация с Ansible:**
```yaml
# security-audit.yml
---
- name: Security Audit
  hosts: all
  become: yes
  
  tasks:
    - name: Run Lynis audit
      shell: lynis audit system --quick --report-file /tmp/lynis-{{ inventory_hostname }}.dat
      register: lynis_result
      
    - name: Fetch Lynis report
      fetch:
        src: /tmp/lynis-{{ inventory_hostname }}.dat
        dest: ./audit-reports/
        flat: yes
        
    - name: Check for critical findings
      shell: grep -c "warning\|suggestion" /tmp/lynis-{{ inventory_hostname }}.dat
      register: findings
      
    - name: Notify if critical issues found
      debug:
        msg: "ATTENTION: {{ findings.stdout }} issues found on {{ inventory_hostname }}"
      when: findings.stdout | int > 10
```

**Checklist безопасности:**
- [ ] SSH: PermitRootLogin no, PasswordAuthentication no
- [ ] Firewall настроен и активен
- [ ] Нет лишних SUID/SGID файлов
- [ ] Регулярные обновления безопасности
- [ ] Audit logging включён
- [ ] Нет пользователей без пароля
- [ ] Минимальные привилегии для сервисов
- [ ] TLS/SSL для всех сервисов
- [ ] Backup encryption

**Ключевые моменты:**
- Регулярно запускайте аудит (cron/CI)
- Храните baseline для сравнения
- Автоматизируйте remediation где возможно
- Документируйте exceptions

---

## cron и планировщики

### Вопрос 12: Как работает cron и systemd timers?

**Ответ:**

**cron:**

```bash
# Редактирование crontab
crontab -e

# Формат:
# MIN HOUR DOM MON DOW COMMAND
# 0-59 0-23 1-31 1-12 0-7 command

# Примеры
* * * * *     # Каждую минуту
0 * * * *     # Каждый час
0 0 * * *     # Каждый день в полночь
0 0 * * 0     # Каждое воскресенье
0 0 1 * *     # Первое число месяца
*/15 * * * *  # Каждые 15 минут
0 9-17 * * 1-5  # 9-17 по будням

# Практические примеры
# Бекап каждую ночь в 2:00
0 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1

# Очистка логов каждое воскресенье
0 0 * * 0 find /var/log -name "*.log" -mtime +30 -delete

# Проверка места на диске каждые 5 минут
*/5 * * * * /usr/local/bin/check_disk.sh

# С переменными окружения
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/bin:/bin
MAILTO=admin@example.com

0 * * * * /scripts/hourly-job.sh
```

**Системные cron директории:**
```bash
/etc/crontab           # Системный crontab
/etc/cron.d/           # Дополнительные системные задания
/etc/cron.daily/       # Ежедневно
/etc/cron.hourly/      # Ежечасно
/etc/cron.weekly/      # Еженедельно
/etc/cron.monthly/     # Ежемесячно

# /etc/crontab
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root

# Запуск run-parts
17 *    * * *   root    cd / && run-parts --report /etc/cron.hourly
25 6    * * *   root    test -x /usr/sbin/anacron || run-parts --report /etc/cron.daily
```

**systemd timers (рекомендуется для новых задач):**

```ini
# /etc/systemd/system/backup.service
[Unit]
Description=Daily Backup
After=network-online.target

[Service]
Type=oneshot
User=root
ExecStart=/usr/local/bin/backup.sh
StandardOutput=journal
StandardError=journal

# /etc/systemd/system/backup.timer
[Unit]
Description=Run backup daily at 2am

[Timer]
OnCalendar=*-*-* 02:00:00
RandomizedDelaySec=1800
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
# Активация
systemctl daemon-reload
systemctl enable backup.timer
systemctl start backup.timer

# Проверка
systemctl list-timers
systemctl status backup.timer
journalctl -u backup.service

# Запуск вручную
systemctl start backup.service
```

**OnCalendar syntax:**
```
OnCalendar=minutely           # Каждую минуту
OnCalendar=hourly             # Каждый час
OnCalendar=daily              # Каждый день
OnCalendar=weekly             # Каждую неделю
OnCalendar=monthly            # Каждый месяц

OnCalendar=*-*-* 04:00:00     # Каждый день в 4:00
OnCalendar=Mon *-*-* 10:00:00 # Каждый понедельник в 10:00
OnCalendar=*-*-01 00:00:00    # Первое число месяца
OnCalendar=*-01,04,07,10-01   # 1 января, апреля, июля, октября

# Проверка синтаксиса
systemd-analyze calendar "Mon *-*-* 10:00:00"
```

**Преимущества systemd timers:**

| Особенность | cron | systemd timer |
|-------------|------|---------------|
| Логирование | Ручное | Автоматическое (journal) |
| Зависимости | Нет | After=, Requires= |
| Persistent | Нет | Да (если пропустил) |
| Random delay | Нет | RandomizedDelaySec |
| Resource limits | Нет | MemoryMax, CPUQuota |
| Debugging | Сложно | systemctl status |

**Пример с зависимостями:**
```ini
# /etc/systemd/system/app-cleanup.service
[Unit]
Description=Application Cleanup
After=postgresql.service
Requires=postgresql.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/app-cleanup.sh
```

**Мониторинг cron/timers:**
```bash
# Логи cron
tail -f /var/log/syslog | grep CRON
journalctl -u cron

# Логи systemd timer
journalctl -u backup.service -f

# Prometheus metrics (node_exporter)
# node_systemd_timer_last_trigger_seconds
```

**Ключевые моменты:**
- Для новых задач предпочитайте systemd timers
- Используйте MAILTO в cron для уведомлений
- RandomizedDelaySec предотвращает thundering herd
- Persistent=true для задач, которые не должны пропускаться

