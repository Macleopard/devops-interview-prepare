# Базы данных - Вопросы для собеседования

## PostgreSQL

### Вопрос 1: Объясните архитектуру PostgreSQL

**Ответ:**

**PostgreSQL** использует процессную модель (process-per-connection).

```
┌─────────────────────────────────────────────────────────────┐
│                     PostgreSQL Server                        │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   Postmaster                         │   │
│  │              (главный процесс)                       │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│     ┌─────────────────────┼─────────────────────────┐      │
│     │                     │                         │      │
│     ▼                     ▼                         ▼      │
│  ┌────────┐          ┌────────┐               ┌────────┐  │
│  │Backend │          │Backend │               │ BG     │  │
│  │Process │          │Process │               │Workers │  │
│  │(conn 1)│          │(conn 2)│               │        │  │
│  └────────┘          └────────┘               └────────┘  │
│                                                              │
│  Background Workers:                                        │
│  - WAL Writer                                               │
│  - Checkpointer                                             │
│  - Autovacuum                                               │
│  - Stats Collector                                          │
│  - Background Writer                                        │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  Shared Memory                       │   │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────────┐  │   │
│  │  │Shared Buff │ │  WAL Buff  │ │ Lock Tables    │  │   │
│  │  │  (cache)   │ │            │ │                │  │   │
│  │  └────────────┘ └────────────┘ └────────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
                              │
                   ┌──────────┴──────────┐
                   │                     │
            ┌──────▼──────┐       ┌──────▼──────┐
            │  Data Files │       │  WAL Files  │
            │  (tables,   │       │ (write-ahead│
            │   indexes)  │       │    log)     │
            └─────────────┘       └─────────────┘
```

**Компоненты:**

**Postmaster:**
- Главный процесс
- Слушает connections
- Форкает backend процессы

**Backend Process:**
- Один на каждое соединение
- Выполняет запросы
- Изолирован от других

**Shared Buffers:**
- Кэш страниц данных
- Общий для всех процессов
- Размер: ~25% RAM

**WAL (Write-Ahead Log):**
- Журнал транзакций
- Обеспечивает durability
- Используется для репликации

**Background Workers:**
- WAL Writer - записывает WAL на диск
- Checkpointer - сбрасывает dirty pages
- Autovacuum - очистка мёртвых строк
- Background Writer - предварительная запись

**Ключевые моменты:**
- Process-per-connection (не threads)
- MVCC для конкурентного доступа
- WAL для crash recovery
- Shared buffers для производительности

---

### Вопрос 2: Как настроить репликацию PostgreSQL?

**Ответ:**

**Типы репликации:**
1. **Streaming Replication** - асинхронная/синхронная
2. **Logical Replication** - на уровне SQL

**Streaming Replication (Primary):**
```ini
# postgresql.conf
listen_addresses = '*'
wal_level = replica
max_wal_senders = 10
max_replication_slots = 10
hot_standby = on

# Для синхронной репликации
synchronous_commit = on
synchronous_standby_names = 'replica1'
```

```ini
# pg_hba.conf
host replication replicator 192.168.1.0/24 md5
```

```sql
-- Создать пользователя для репликации
CREATE USER replicator WITH REPLICATION ENCRYPTED PASSWORD 'password';

-- Создать replication slot (опционально, но рекомендуется)
SELECT pg_create_physical_replication_slot('replica1_slot');
```

**Streaming Replication (Replica):**
```bash
# Остановить PostgreSQL
systemctl stop postgresql

# Очистить data directory
rm -rf /var/lib/postgresql/data/*

# Создать base backup
pg_basebackup -h primary -D /var/lib/postgresql/data -U replicator -P -R -S replica1_slot

# -R создаёт standby.signal и postgresql.auto.conf
```

```ini
# postgresql.auto.conf (создаётся автоматически с -R)
primary_conninfo = 'host=primary port=5432 user=replicator password=password'
primary_slot_name = 'replica1_slot'
```

**Проверка репликации:**
```sql
-- На Primary
SELECT * FROM pg_stat_replication;

-- На Replica
SELECT pg_is_in_recovery();
SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn();
```

**Logical Replication:**
```sql
-- На Publisher
ALTER SYSTEM SET wal_level = logical;
-- Перезапуск PostgreSQL

CREATE PUBLICATION my_pub FOR TABLE users, orders;
-- или для всех таблиц
CREATE PUBLICATION my_pub FOR ALL TABLES;

-- На Subscriber
CREATE SUBSCRIPTION my_sub
  CONNECTION 'host=publisher dbname=mydb user=replicator password=password'
  PUBLICATION my_pub;
```

**Failover (ручной):**
```bash
# На реплике
pg_ctl promote -D /var/lib/postgresql/data

# Или
touch /var/lib/postgresql/data/failover.signal  # PostgreSQL 12+
```

**Patroni для автоматического failover:**
```yaml
# patroni.yml
scope: postgres-cluster
name: node1

restapi:
  listen: 0.0.0.0:8008

etcd:
  hosts: etcd1:2379,etcd2:2379,etcd3:2379

bootstrap:
  dcs:
    postgresql:
      parameters:
        max_connections: 100

postgresql:
  listen: 0.0.0.0:5432
  data_dir: /var/lib/postgresql/data
  authentication:
    replication:
      username: replicator
      password: password
```

**Ключевые моменты:**
- Streaming для hot standby и failover
- Logical для selective replication
- Replication slots предотвращают потерю WAL
- Patroni/Stolon для автоматического failover

---

### Вопрос 3: Как делать бекапы PostgreSQL?

**Ответ:**

**1. pg_dump (логический бекап):**
```bash
# Бекап одной базы
pg_dump -h localhost -U postgres mydb > mydb.sql
pg_dump -h localhost -U postgres -Fc mydb > mydb.dump  # Custom format

# С компрессией
pg_dump -h localhost -U postgres mydb | gzip > mydb.sql.gz

# Только схема
pg_dump -h localhost -U postgres --schema-only mydb > schema.sql

# Только данные
pg_dump -h localhost -U postgres --data-only mydb > data.sql

# Конкретные таблицы
pg_dump -h localhost -U postgres -t users -t orders mydb > tables.sql
```

**2. pg_dumpall (все базы):**
```bash
pg_dumpall -h localhost -U postgres > all_databases.sql

# Только roles и tablespaces
pg_dumpall -h localhost -U postgres --globals-only > globals.sql
```

**3. pg_restore:**
```bash
# Из custom format
pg_restore -h localhost -U postgres -d mydb mydb.dump

# С созданием базы
pg_restore -h localhost -U postgres -C -d postgres mydb.dump

# Параллельный restore
pg_restore -h localhost -U postgres -d mydb -j 4 mydb.dump

# Только определённые таблицы
pg_restore -h localhost -U postgres -d mydb -t users mydb.dump
```

**4. pg_basebackup (физический бекап):**
```bash
# Полный бекап
pg_basebackup -h localhost -U replicator -D /backup/base -Fp -Xs -P

# С компрессией
pg_basebackup -h localhost -U replicator -D /backup/base -Ft -z -P

# Опции:
# -Fp - plain format (директория)
# -Ft - tar format
# -Xs - stream WAL
# -z - gzip компрессия
# -P - progress
```

**5. Continuous Archiving (PITR):**
```ini
# postgresql.conf
archive_mode = on
archive_command = 'cp %p /archive/%f'
# или с rsync
archive_command = 'rsync -a %p backup-server:/archive/%f'
```

**Recovery с PITR:**
```ini
# postgresql.conf или recovery.conf (до v12)
restore_command = 'cp /archive/%f %p'
recovery_target_time = '2024-01-15 14:30:00'
# или
recovery_target_lsn = '0/1234567'
```

```bash
# Создать signal файл
touch /var/lib/postgresql/data/recovery.signal
```

**6. Автоматизация (cron):**
```bash
# /etc/cron.d/pg_backup
0 2 * * * postgres pg_dump -Fc mydb > /backup/mydb_$(date +\%Y\%m\%d).dump
0 3 * * 0 postgres pg_dumpall > /backup/all_$(date +\%Y\%m\%d).sql

# Ротация (удалить старше 7 дней)
0 4 * * * find /backup -name "*.dump" -mtime +7 -delete
```

**7. pgBackRest (production tool):**
```ini
# /etc/pgbackrest/pgbackrest.conf
[global]
repo1-path=/backup
repo1-retention-full=2

[mydb]
pg1-path=/var/lib/postgresql/data
```

```bash
# Full backup
pgbackrest --stanza=mydb backup --type=full

# Incremental
pgbackrest --stanza=mydb backup --type=incr

# Restore
pgbackrest --stanza=mydb restore
```

**Ключевые моменты:**
- pg_dump для логических бекапов (переносимые)
- pg_basebackup для физических бекапов (быстрее)
- PITR для point-in-time recovery
- pgBackRest для enterprise решения

---

### Вопрос 4: Как оптимизировать производительность PostgreSQL?

**Ответ:**

**1. Основные параметры:**
```ini
# postgresql.conf

# Memory
shared_buffers = 4GB          # 25% RAM
effective_cache_size = 12GB   # 75% RAM
work_mem = 256MB              # Для сортировок
maintenance_work_mem = 1GB    # Для VACUUM, CREATE INDEX

# WAL
wal_buffers = 64MB
checkpoint_completion_target = 0.9
max_wal_size = 4GB
min_wal_size = 1GB

# Connections
max_connections = 200

# Planner
random_page_cost = 1.1        # Для SSD
effective_io_concurrency = 200 # Для SSD

# Parallel queries
max_parallel_workers_per_gather = 4
max_parallel_workers = 8
```

**2. Анализ запросов:**
```sql
-- Включить статистику
ALTER SYSTEM SET shared_preload_libraries = 'pg_stat_statements';
-- Перезапуск

-- Создать extension
CREATE EXTENSION pg_stat_statements;

-- Топ запросов по времени
SELECT query, calls, total_exec_time, mean_exec_time
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;

-- EXPLAIN ANALYZE
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) 
SELECT * FROM users WHERE email = 'test@example.com';
```

**3. Индексы:**
```sql
-- B-tree (default)
CREATE INDEX idx_users_email ON users(email);

-- Partial index
CREATE INDEX idx_active_users ON users(email) WHERE active = true;

-- Covering index (include)
CREATE INDEX idx_users_email_name ON users(email) INCLUDE (name);

-- GIN для JSONB
CREATE INDEX idx_data_gin ON documents USING GIN(data);

-- GiST для геоданных
CREATE INDEX idx_location ON places USING GIST(location);

-- Проверка использования индексов
SELECT indexrelname, idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY idx_scan;

-- Неиспользуемые индексы
SELECT indexrelname FROM pg_stat_user_indexes 
WHERE idx_scan = 0;
```

**4. VACUUM и ANALYZE:**
```sql
-- Ручной vacuum
VACUUM ANALYZE users;
VACUUM FULL users;  -- Пересоздаёт таблицу (блокирует!)

-- Настройки autovacuum
ALTER TABLE users SET (
    autovacuum_vacuum_scale_factor = 0.1,
    autovacuum_analyze_scale_factor = 0.05
);

-- Проверить bloat
SELECT schemaname, tablename, 
       pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

**5. Connection pooling (PgBouncer):**
```ini
# pgbouncer.ini
[databases]
mydb = host=localhost dbname=mydb

[pgbouncer]
listen_port = 6432
listen_addr = *
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 20
```

**6. Партиционирование:**
```sql
-- Range partitioning
CREATE TABLE events (
    id SERIAL,
    created_at TIMESTAMP,
    data JSONB
) PARTITION BY RANGE (created_at);

CREATE TABLE events_2024_01 PARTITION OF events
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE events_2024_02 PARTITION OF events
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
```

**Ключевые моменты:**
- shared_buffers ~25% RAM
- pg_stat_statements для анализа
- Индексы для WHERE и JOIN
- PgBouncer для connection pooling
- Партиционирование для больших таблиц

---

## MariaDB

### Вопрос 5: Чем MariaDB отличается от MySQL?

**Ответ:**

**MariaDB** - форк MySQL, созданный после покупки MySQL компанией Oracle.

| Характеристика | MariaDB | MySQL |
|----------------|---------|-------|
| Лицензия | GPL v2 | GPL v2 + проприетарная |
| Storage engines | Aria, ColumnStore, Spider | InnoDB, NDB |
| JSON | Да | Да (с 5.7) |
| Threads | Thread pool | Enterprise только |
| Encryption | Да | Enterprise |
| Совместимость | MySQL compatible | - |

**Уникальные возможности MariaDB:**

**1. Storage Engines:**
- **Aria** - crash-safe MyISAM замена
- **ColumnStore** - аналитика (columnar)
- **Spider** - sharding
- **Galera** - синхронная репликация

**2. Features:**
- Sequences (CREATE SEQUENCE)
- Invisible columns
- JSON таблицы
- Temporal tables (system versioning)

**Проверка версии:**
```sql
SELECT VERSION();
-- MariaDB: 10.11.2-MariaDB
-- MySQL: 8.0.32
```

**System versioning:**
```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100)
) WITH SYSTEM VERSIONING;

-- Запрос исторических данных
SELECT * FROM users FOR SYSTEM_TIME AS OF '2024-01-01';
```

**Ключевые моменты:**
- Полная совместимость с MySQL (drop-in replacement)
- Более открытая разработка
- Некоторые enterprise фичи MySQL бесплатны
- Galera Cluster для HA

---

### Вопрос 6: Как настроить репликацию MariaDB/MySQL?

**Ответ:**

**Master-Slave репликация:**

**На Master:**
```ini
# /etc/mysql/mariadb.conf.d/50-server.cnf
[mysqld]
server-id = 1
log_bin = /var/log/mysql/mysql-bin
binlog_format = ROW
binlog_do_db = mydb  # Опционально, конкретные базы
```

```sql
-- Создать пользователя для репликации
CREATE USER 'replicator'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'replicator'@'%';
FLUSH PRIVILEGES;

-- Получить позицию
SHOW MASTER STATUS;
-- +------------------+----------+
-- | File             | Position |
-- +------------------+----------+
-- | mysql-bin.000001 | 785      |
-- +------------------+----------+
```

**На Slave:**
```ini
# /etc/mysql/mariadb.conf.d/50-server.cnf
[mysqld]
server-id = 2
relay_log = /var/log/mysql/mysql-relay-bin
read_only = 1
```

```sql
-- Настроить репликацию
CHANGE MASTER TO
    MASTER_HOST='master-host',
    MASTER_USER='replicator',
    MASTER_PASSWORD='password',
    MASTER_LOG_FILE='mysql-bin.000001',
    MASTER_LOG_POS=785;

-- Запустить репликацию
START SLAVE;

-- Проверить статус
SHOW SLAVE STATUS\G
-- Slave_IO_Running: Yes
-- Slave_SQL_Running: Yes
```

**GTID репликация (рекомендуется):**
```ini
# Master и Slave
[mysqld]
gtid_strict_mode = 1
log_slave_updates = 1
```

```sql
-- На Slave
CHANGE MASTER TO
    MASTER_HOST='master-host',
    MASTER_USER='replicator',
    MASTER_PASSWORD='password',
    MASTER_USE_GTID=slave_pos;
```

**Galera Cluster (синхронная):**
```ini
# /etc/mysql/mariadb.conf.d/60-galera.cnf
[mysqld]
binlog_format = ROW
default_storage_engine = InnoDB
innodb_autoinc_lock_mode = 2
innodb_doublewrite = 1

# Galera settings
wsrep_on = ON
wsrep_provider = /usr/lib/galera/libgalera_smm.so
wsrep_cluster_name = "my_cluster"
wsrep_cluster_address = "gcomm://node1,node2,node3"
wsrep_node_address = "node1"
wsrep_node_name = "node1"
wsrep_sst_method = mariabackup
wsrep_sst_auth = "sstuser:password"
```

```bash
# Запуск первой ноды
galera_new_cluster

# Запуск остальных
systemctl start mariadb
```

**Проверка Galera:**
```sql
SHOW STATUS LIKE 'wsrep_%';
-- wsrep_cluster_size: 3
-- wsrep_cluster_status: Primary
-- wsrep_connected: ON
-- wsrep_ready: ON
```

**Ключевые моменты:**
- GTID упрощает failover
- ROW format binlog для репликации
- Galera для синхронной multi-master
- mariabackup для SST (State Snapshot Transfer)

---

### Вопрос 7: Как делать бекапы MariaDB/MySQL?

**Ответ:**

**1. mysqldump (логический):**
```bash
# Одна база
mysqldump -u root -p mydb > mydb.sql

# Все базы
mysqldump -u root -p --all-databases > all.sql

# С сжатием
mysqldump -u root -p mydb | gzip > mydb.sql.gz

# Consistent backup с lock
mysqldump -u root -p --single-transaction --routines --triggers mydb > mydb.sql

# Для репликации
mysqldump -u root -p --single-transaction --master-data=2 mydb > mydb.sql
```

**2. mariabackup/xtrabackup (физический):**
```bash
# Full backup
mariabackup --backup --target-dir=/backup/full -u root -p

# Prepare backup
mariabackup --prepare --target-dir=/backup/full

# Restore
systemctl stop mariadb
rm -rf /var/lib/mysql/*
mariabackup --copy-back --target-dir=/backup/full
chown -R mysql:mysql /var/lib/mysql
systemctl start mariadb
```

**Incremental backup:**
```bash
# Full backup
mariabackup --backup --target-dir=/backup/full -u root -p

# Incremental
mariabackup --backup --target-dir=/backup/inc1 \
    --incremental-basedir=/backup/full -u root -p

# Prepare
mariabackup --prepare --target-dir=/backup/full
mariabackup --prepare --target-dir=/backup/full \
    --incremental-dir=/backup/inc1
```

**3. Автоматизация:**
```bash
#!/bin/bash
# /usr/local/bin/mysql_backup.sh

BACKUP_DIR=/backup/mysql
DATE=$(date +%Y%m%d_%H%M%S)
MYSQL_USER=backup
MYSQL_PASSWORD=password

# Daily full backup
mariabackup --backup --target-dir=$BACKUP_DIR/full_$DATE \
    --user=$MYSQL_USER --password=$MYSQL_PASSWORD

# Compress
tar -czf $BACKUP_DIR/full_$DATE.tar.gz -C $BACKUP_DIR full_$DATE
rm -rf $BACKUP_DIR/full_$DATE

# Cleanup (keep 7 days)
find $BACKUP_DIR -name "full_*.tar.gz" -mtime +7 -delete
```

**4. Point-in-Time Recovery:**
```bash
# Найти нужный binlog
mysqlbinlog --start-datetime="2024-01-15 10:00:00" \
    --stop-datetime="2024-01-15 14:30:00" \
    /var/log/mysql/mysql-bin.000001 > recovery.sql

# Восстановить
mysql -u root -p < recovery.sql
```

**Ключевые моменты:**
- mysqldump для небольших баз
- mariabackup для больших баз (быстрее)
- `--single-transaction` для consistent backup InnoDB
- Binlog для PITR

---

### Вопрос 8: Основные команды администрирования баз данных

**Ответ:**

**PostgreSQL:**
```sql
-- Пользователи
CREATE USER myuser WITH PASSWORD 'password';
ALTER USER myuser WITH SUPERUSER;
DROP USER myuser;

-- Базы данных
CREATE DATABASE mydb OWNER myuser;
DROP DATABASE mydb;
ALTER DATABASE mydb RENAME TO newdb;

-- Права
GRANT ALL PRIVILEGES ON DATABASE mydb TO myuser;
GRANT SELECT, INSERT ON TABLE users TO myuser;
REVOKE ALL ON TABLE users FROM myuser;

-- Размеры
SELECT pg_size_pretty(pg_database_size('mydb'));
SELECT pg_size_pretty(pg_table_size('users'));
SELECT pg_size_pretty(pg_total_relation_size('users')); -- с индексами

-- Активные соединения
SELECT * FROM pg_stat_activity;
SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname = 'mydb';

-- Блокировки
SELECT * FROM pg_locks;
SELECT * FROM pg_stat_activity WHERE wait_event IS NOT NULL;

-- Таблицы
\dt              -- Список таблиц
\d users         -- Структура таблицы
\di              -- Индексы
\df              -- Функции
```

**MariaDB/MySQL:**
```sql
-- Пользователи
CREATE USER 'myuser'@'%' IDENTIFIED BY 'password';
ALTER USER 'myuser'@'%' IDENTIFIED BY 'newpassword';
DROP USER 'myuser'@'%';

-- Базы данных
CREATE DATABASE mydb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
DROP DATABASE mydb;

-- Права
GRANT ALL PRIVILEGES ON mydb.* TO 'myuser'@'%';
GRANT SELECT, INSERT ON mydb.users TO 'myuser'@'%';
REVOKE ALL PRIVILEGES ON mydb.* FROM 'myuser'@'%';
FLUSH PRIVILEGES;

-- Размеры
SELECT 
    table_schema AS 'Database',
    ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS 'Size (MB)'
FROM information_schema.tables
GROUP BY table_schema;

-- Активные соединения
SHOW PROCESSLIST;
KILL 12345;  -- По ID

-- Блокировки
SHOW ENGINE INNODB STATUS\G
SELECT * FROM information_schema.INNODB_LOCKS;

-- Таблицы
SHOW TABLES;
DESCRIBE users;
SHOW CREATE TABLE users;
SHOW INDEX FROM users;
```

**Общие операции:**
```sql
-- Импорт SQL
psql -U postgres -d mydb -f dump.sql          -- PostgreSQL
mysql -u root -p mydb < dump.sql              -- MySQL

-- Копирование таблицы
CREATE TABLE users_backup AS SELECT * FROM users;

-- Truncate (быстрое удаление)
TRUNCATE TABLE logs;

-- Анализ таблицы
ANALYZE users;                                 -- PostgreSQL
ANALYZE TABLE users;                           -- MySQL

-- Repair (MySQL)
REPAIR TABLE users;

-- Reindex (PostgreSQL)
REINDEX TABLE users;
REINDEX DATABASE mydb;
```

**Ключевые моменты:**
- GRANT/REVOKE для управления доступом
- pg_stat_activity / SHOW PROCESSLIST для мониторинга
- VACUUM/OPTIMIZE для обслуживания
- Regular ANALYZE для актуальной статистики

---

### Вопрос 9: Как диагностировать проблемы с подключением к базе данных?

**Ответ:**

**Типичные ошибки и решения:**

**1. Connection refused**
```bash
# Проверить что сервис запущен
systemctl status postgresql
systemctl status mariadb

# Проверить порт
ss -tlnp | grep 5432   # PostgreSQL
ss -tlnp | grep 3306   # MySQL/MariaDB

# Проверить listen_addresses (PostgreSQL)
grep listen_addresses /etc/postgresql/*/main/postgresql.conf
# Должно быть '*' или конкретный IP, не 'localhost'

# Проверить bind-address (MySQL)
grep bind-address /etc/mysql/mariadb.conf.d/*.cnf
```

**2. Authentication failed**
```bash
# PostgreSQL - проверить pg_hba.conf
cat /etc/postgresql/*/main/pg_hba.conf

# Типичные записи:
# TYPE  DATABASE  USER  ADDRESS       METHOD
# local all       all                 peer      # Локальные через Unix socket
# host  all       all   0.0.0.0/0     md5       # Удалённые с паролем
# host  all       all   192.168.1.0/24 scram-sha-256

# После изменения pg_hba.conf
systemctl reload postgresql

# MySQL - проверить пользователя
mysql -u root -p -e "SELECT user, host FROM mysql.user;"
```

**3. Too many connections**
```sql
-- PostgreSQL
SHOW max_connections;
SELECT count(*) FROM pg_stat_activity;

-- Увеличить лимит
ALTER SYSTEM SET max_connections = 200;
-- Перезапуск требуется

-- MySQL
SHOW VARIABLES LIKE 'max_connections';
SHOW STATUS LIKE 'Threads_connected';

-- Увеличить на лету
SET GLOBAL max_connections = 200;
```

**4. Timeout / Slow connection**
```bash
# Проверить DNS
time nslookup db-server.example.com

# Проверить сеть
ping db-server.example.com
telnet db-server.example.com 5432

# PostgreSQL - timeout настройки
# postgresql.conf
tcp_keepalives_idle = 60
tcp_keepalives_interval = 10
tcp_keepalives_count = 6
```

**5. SSL/TLS проблемы**
```bash
# PostgreSQL - проверить SSL
psql "host=server dbname=mydb user=myuser sslmode=require"

# Проверить сертификаты
openssl s_client -connect server:5432 -starttls postgres

# MySQL
mysql -h server -u user -p --ssl-mode=REQUIRED
```

**Скрипт диагностики:**
```bash
#!/bin/bash
# db_check.sh

DB_HOST=$1
DB_PORT=${2:-5432}

echo "=== Checking $DB_HOST:$DB_PORT ==="

# DNS
echo "DNS resolution:"
host $DB_HOST

# Port
echo -e "\nPort check:"
nc -zv $DB_HOST $DB_PORT 2>&1

# PostgreSQL connection
echo -e "\nPostgreSQL connection:"
PGPASSWORD=password psql -h $DB_HOST -p $DB_PORT -U postgres -c "SELECT version();" 2>&1

echo "=== Done ==="
```

**Ключевые моменты:**
- Проверяйте listen_addresses/bind-address
- pg_hba.conf контролирует аутентификацию в PostgreSQL
- max_connections часто недостаточен под нагрузкой
- Используйте connection pooling (PgBouncer)

---

### Вопрос 10: Что такое ACID и как базы данных его обеспечивают?

**Ответ:**

**ACID** - свойства транзакций, гарантирующие надёжность:

```
┌─────────────────────────────────────────────────────────────┐
│                         ACID                                 │
│                                                              │
│  A - Atomicity (Атомарность)                                │
│      Транзакция либо выполняется полностью, либо не         │
│      выполняется вовсе                                       │
│                                                              │
│  C - Consistency (Согласованность)                          │
│      БД переходит из одного согласованного состояния        │
│      в другое                                                │
│                                                              │
│  I - Isolation (Изоляция)                                   │
│      Параллельные транзакции не влияют друг на друга        │
│                                                              │
│  D - Durability (Долговечность)                             │
│      После commit данные сохраняются даже при сбое          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Как реализуется:**

**Atomicity:**
```sql
-- Через транзакции
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;

-- Если ошибка - ROLLBACK
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
-- Ошибка здесь
ROLLBACK;  -- Отмена всех изменений
```

**Consistency:**
```sql
-- Через constraints
CREATE TABLE accounts (
    id SERIAL PRIMARY KEY,
    balance DECIMAL(10,2) CHECK (balance >= 0),  -- Не может быть отрицательным
    user_id INT REFERENCES users(id)              -- Foreign key
);

-- Через triggers
CREATE TRIGGER check_balance
BEFORE UPDATE ON accounts
FOR EACH ROW
EXECUTE FUNCTION validate_balance();
```

**Isolation (уровни изоляции):**
```sql
-- PostgreSQL
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;      -- Default
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

-- MySQL
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;     -- Default
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

| Уровень | Dirty Read | Non-repeatable Read | Phantom Read |
|---------|------------|---------------------|--------------|
| READ UNCOMMITTED | Да | Да | Да |
| READ COMMITTED | Нет | Да | Да |
| REPEATABLE READ | Нет | Нет | Да (MySQL: Нет) |
| SERIALIZABLE | Нет | Нет | Нет |

**Durability:**
```ini
# PostgreSQL - WAL обеспечивает durability
fsync = on                    # Синхронная запись на диск
synchronous_commit = on       # Ждать записи WAL
wal_sync_method = fdatasync   # Метод синхронизации

# MySQL
innodb_flush_log_at_trx_commit = 1  # Flush на каждый commit
sync_binlog = 1                      # Синхронный binlog
```

**Ключевые моменты:**
- ACID критичен для финансовых систем
- WAL/Redo log обеспечивает durability
- Уровень изоляции влияет на производительность
- SERIALIZABLE - самый строгий, но медленный

---

### Вопрос 11: Как мониторить производительность базы данных?

**Ответ:**

**PostgreSQL мониторинг:**

```sql
-- 1. Активные запросы
SELECT pid, now() - pg_stat_activity.query_start AS duration, query, state
FROM pg_stat_activity
WHERE (now() - pg_stat_activity.query_start) > interval '5 seconds'
  AND state != 'idle';

-- 2. Медленные запросы (pg_stat_statements)
SELECT query, calls, total_exec_time/1000 as total_sec,
       mean_exec_time/1000 as mean_sec, rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;

-- 3. Статистика таблиц
SELECT schemaname, relname, seq_scan, idx_scan,
       n_tup_ins, n_tup_upd, n_tup_del,
       n_live_tup, n_dead_tup,
       last_vacuum, last_autovacuum
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;

-- 4. Индексы - использование
SELECT indexrelname, idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;

-- 5. Блокировки
SELECT blocked_locks.pid AS blocked_pid,
       blocked_activity.usename AS blocked_user,
       blocking_locks.pid AS blocking_pid,
       blocking_activity.usename AS blocking_user,
       blocked_activity.query AS blocked_statement
FROM pg_catalog.pg_locks blocked_locks
JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid
JOIN pg_catalog.pg_locks blocking_locks ON blocking_locks.locktype = blocked_locks.locktype
JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_activity.pid = blocking_locks.pid
WHERE NOT blocked_locks.granted;

-- 6. Cache hit ratio (должен быть > 99%)
SELECT 
    sum(heap_blks_read) as heap_read,
    sum(heap_blks_hit)  as heap_hit,
    sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read)) as ratio
FROM pg_statio_user_tables;
```

**MySQL/MariaDB мониторинг:**

```sql
-- 1. Активные запросы
SHOW FULL PROCESSLIST;

-- 2. Статус InnoDB
SHOW ENGINE INNODB STATUS\G

-- 3. Глобальный статус
SHOW GLOBAL STATUS LIKE 'Threads%';
SHOW GLOBAL STATUS LIKE 'Connections';
SHOW GLOBAL STATUS LIKE 'Slow_queries';
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool%';

-- 4. Buffer pool hit ratio (должен быть > 99%)
SELECT 
    (1 - (Innodb_buffer_pool_reads / Innodb_buffer_pool_read_requests)) * 100 AS hit_ratio
FROM (
    SELECT 
        VARIABLE_VALUE AS Innodb_buffer_pool_reads
    FROM information_schema.GLOBAL_STATUS 
    WHERE VARIABLE_NAME = 'Innodb_buffer_pool_reads'
) AS reads,
(
    SELECT 
        VARIABLE_VALUE AS Innodb_buffer_pool_read_requests
    FROM information_schema.GLOBAL_STATUS 
    WHERE VARIABLE_NAME = 'Innodb_buffer_pool_read_requests'
) AS requests;

-- 5. Slow query log
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 2;
SET GLOBAL slow_query_log_file = '/var/log/mysql/slow.log';
```

**Prometheus + Grafana:**

```yaml
# PostgreSQL Exporter
docker run -d --name postgres_exporter \
  -e DATA_SOURCE_NAME="postgresql://user:pass@postgres:5432/db?sslmode=disable" \
  -p 9187:9187 \
  quay.io/prometheuscommunity/postgres-exporter

# MySQL Exporter
docker run -d --name mysql_exporter \
  -e DATA_SOURCE_NAME="user:pass@(mysql:3306)/" \
  -p 9104:9104 \
  prom/mysqld-exporter
```

**Ключевые метрики:**
- Connections (active, idle, waiting)
- Query time (avg, p95, p99)
- Cache/Buffer hit ratio (> 99%)
- Replication lag
- Disk I/O
- Dead tuples / Table bloat

**Ключевые моменты:**
- pg_stat_statements - must have для PostgreSQL
- Cache hit ratio должен быть > 99%
- Следите за dead tuples (нужен vacuum)
- Grafana dashboards: 9628 (PostgreSQL), 7362 (MySQL)

---

### Вопрос 12: В чём разница между SQL и NoSQL базами данных?

**Ответ:**

```
┌─────────────────────────────────────────────────────────────┐
│                    SQL vs NoSQL                              │
│                                                              │
│  SQL (Relational)           NoSQL (Non-relational)          │
│  ┌─────────────────┐        ┌─────────────────┐             │
│  │ Таблицы         │        │ Documents       │ (MongoDB)   │
│  │ Строки/колонки  │        │ Key-Value       │ (Redis)     │
│  │ Схема           │        │ Wide-column     │ (Cassandra) │
│  │ ACID            │        │ Graph           │ (Neo4j)     │
│  └─────────────────┘        └─────────────────┘             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

| Характеристика | SQL | NoSQL |
|----------------|-----|-------|
| Схема | Фиксированная | Гибкая/без схемы |
| Масштабирование | Вертикальное | Горизонтальное |
| Транзакции | ACID | BASE (eventual consistency) |
| Запросы | SQL | Специфичные API |
| Joins | Да | Обычно нет |
| Примеры | PostgreSQL, MySQL | MongoDB, Redis, Cassandra |

**Когда использовать SQL:**
- Сложные связи между данными
- Нужны транзакции (финансы)
- Структура данных известна заранее
- Сложные аналитические запросы

**Когда использовать NoSQL:**
- Большие объёмы неструктурированных данных
- Высокая нагрузка на запись
- Горизонтальное масштабирование
- Гибкая схема (прототипирование)

**Примеры использования:**

```javascript
// MongoDB (Document)
db.users.insertOne({
    name: "John",
    email: "john@example.com",
    orders: [
        { product: "Laptop", price: 1000 },
        { product: "Mouse", price: 50 }
    ]
});

// Redis (Key-Value)
SET user:1:session "abc123"
EXPIRE user:1:session 3600
GET user:1:session
```

```sql
-- PostgreSQL с JSONB (лучшее из двух миров)
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    metadata JSONB
);

INSERT INTO users (name, metadata) 
VALUES ('John', '{"preferences": {"theme": "dark"}}');

SELECT * FROM users 
WHERE metadata @> '{"preferences": {"theme": "dark"}}';
```

**Ключевые моменты:**
- Нет "лучшего" решения - зависит от задачи
- PostgreSQL с JSONB - часто компромисс
- NoSQL не означает "без SQL" в современных системах
- Многие используют polyglot persistence (несколько БД)

---

### Вопрос 13: Как решить проблему N+1 запросов?

**Ответ:**

**Проблема N+1:**
```python
# Плохо - N+1 запросов
users = User.objects.all()  # 1 запрос
for user in users:
    print(user.orders.all())  # N запросов (по одному на пользователя)
```

```sql
-- Выполняется:
SELECT * FROM users;                         -- 1 запрос
SELECT * FROM orders WHERE user_id = 1;      -- +
SELECT * FROM orders WHERE user_id = 2;      -- +
SELECT * FROM orders WHERE user_id = 3;      -- + N запросов
...
```

**Решения:**

**1. JOIN (eager loading):**
```sql
-- Один запрос с JOIN
SELECT u.*, o.*
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;
```

```python
# Django
users = User.objects.select_related('profile').all()
users = User.objects.prefetch_related('orders').all()

# SQLAlchemy
users = session.query(User).options(joinedload(User.orders)).all()
```

**2. Batch loading:**
```sql
-- Вместо N запросов - 2 запроса
SELECT * FROM users;
SELECT * FROM orders WHERE user_id IN (1, 2, 3, ...);
```

```python
# Django prefetch_related делает это автоматически
users = User.objects.prefetch_related('orders').all()
```

**3. Subquery:**
```sql
SELECT u.*, 
       (SELECT COUNT(*) FROM orders WHERE user_id = u.id) as order_count
FROM users u;
```

**Как обнаружить N+1:**
```python
# Django Debug Toolbar
# Показывает количество запросов на странице

# PostgreSQL
log_statement = 'all'
log_min_duration_statement = 0

# Анализ
grep "SELECT.*FROM orders" /var/log/postgresql/postgresql.log | wc -l
```

**Ключевые моменты:**
- N+1 - одна из самых частых проблем производительности
- Используйте `select_related` / `prefetch_related` (Django)
- Используйте `joinedload` / `subqueryload` (SQLAlchemy)
- Мониторьте количество запросов в development

---

### Вопрос 14: Что такое Database Sharding?

**Ответ:**

**Sharding** - горизонтальное разделение данных между несколькими серверами.

```
┌─────────────────────────────────────────────────────────────┐
│                      Без Sharding                            │
│                                                              │
│                    ┌─────────────┐                          │
│                    │  Database   │                          │
│                    │  All Data   │                          │
│                    │  (10TB)     │                          │
│                    └─────────────┘                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                      С Sharding                              │
│                                                              │
│    ┌─────────┐    ┌─────────┐    ┌─────────┐               │
│    │ Shard 1 │    │ Shard 2 │    │ Shard 3 │               │
│    │ Users   │    │ Users   │    │ Users   │               │
│    │ A-H     │    │ I-P     │    │ Q-Z     │               │
│    │ (3.3TB) │    │ (3.3TB) │    │ (3.3TB) │               │
│    └─────────┘    └─────────┘    └─────────┘               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Стратегии шардирования:**

**1. Range-based:**
```sql
-- Shard 1: users с id 1-1000000
-- Shard 2: users с id 1000001-2000000
-- Shard 3: users с id 2000001-3000000

-- Проблема: неравномерное распределение
```

**2. Hash-based:**
```python
shard_id = hash(user_id) % num_shards

# Пример:
# user_id=12345 -> hash(12345) % 3 = 1 -> Shard 1
# user_id=67890 -> hash(67890) % 3 = 2 -> Shard 2
```

**3. Directory-based:**
```sql
-- Отдельная таблица маппинга
CREATE TABLE shard_mapping (
    entity_id INT PRIMARY KEY,
    shard_id INT
);

SELECT shard_id FROM shard_mapping WHERE entity_id = 12345;
```

**4. Geographic:**
```
-- Shard EU: европейские пользователи
-- Shard US: американские пользователи
-- Shard ASIA: азиатские пользователи
```

**Реализации:**

**PostgreSQL с Citus:**
```sql
-- Citus extension
CREATE EXTENSION citus;

-- Создать распределённую таблицу
SELECT create_distributed_table('orders', 'customer_id');

-- Запросы автоматически распределяются
SELECT * FROM orders WHERE customer_id = 123;
```

**Vitess (для MySQL):**
```yaml
# vschema.json
{
  "sharded": true,
  "vindexes": {
    "hash": {
      "type": "hash"
    }
  },
  "tables": {
    "users": {
      "column_vindexes": [{
        "column": "id",
        "name": "hash"
      }]
    }
  }
}
```

**Проблемы шардирования:**
- Cross-shard joins (очень дорогие)
- Distributed transactions
- Resharding (изменение количества шардов)
- Операционная сложность

**Ключевые моменты:**
- Sharding - последнее средство оптимизации
- Сначала: индексы, кэширование, read replicas
- Hash-based обычно даёт лучшее распределение
- Cross-shard операции медленные


