# Мониторинг и логирование - Вопросы для собеседования

## ELK Stack (Elasticsearch, Logstash, Kibana)

### Вопрос 1: Объясните архитектуру ELK Stack

**Ответ:**

**ELK Stack** состоит из трёх основных компонентов:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Sources   │────►│  Logstash   │────►│Elasticsearch│
│ (logs, etc) │     │ (processing)│     │  (storage)  │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                                        ┌──────▼──────┐
                                        │   Kibana    │
                                        │   (UI)      │
                                        └─────────────┘
```

**1. Elasticsearch:**
- Распределённый поисковый движок на базе Apache Lucene
- Хранит и индексирует данные
- Предоставляет REST API для поиска
- Масштабируется горизонтально

**2. Logstash:**
- ETL (Extract, Transform, Load) инструмент
- Input → Filter → Output пайплайн
- Парсинг, обогащение, трансформация данных
- Множество плагинов

**3. Kibana:**
- Веб-интерфейс для визуализации
- Дашборды и графики
- Dev Tools для запросов к Elasticsearch
- Alerting (в платной версии или через ElastAlert)

**Современная архитектура (с Beats):**
```
┌─────────────┐
│  Filebeat   │──┐
└─────────────┘  │
┌─────────────┐  │     ┌─────────────┐     ┌─────────────┐
│ Metricbeat  │──┼────►│   Kafka     │────►│  Logstash   │
└─────────────┘  │     │ (optional)  │     └──────┬──────┘
┌─────────────┐  │     └─────────────┘            │
│  Heartbeat  │──┘                                ▼
└─────────────┘                           ┌─────────────┐
                                          │Elasticsearch│
                                          └──────┬──────┘
                                                 │
                                          ┌──────▼──────┐
                                          │   Kibana    │
                                          └─────────────┘
```

**Ключевые моменты:**
- Beats легковеснее Logstash для сбора данных
- Kafka используется как буфер при высокой нагрузке
- Elasticsearch требует много ресурсов (память, диск)

---

### Вопрос 2: Что такое индексы, шарды и реплики в Elasticsearch?

**Ответ:**

**Index (индекс):**
- Логическая группа документов
- Аналог "базы данных"
- Имеет настройки маппинга (схема)
- Пример: `logs-2024.01.15`

**Shard (шард):**
- Физическое разделение индекса
- Каждый шард - отдельный Lucene индекс
- Позволяет распределять данные между нодами
- Primary shard - оригинал, replica shard - копия

**Replica (реплика):**
- Копия primary shard
- Обеспечивает отказоустойчивость
- Увеличивает пропускную способность чтения

```
Index: logs-2024.01.15
├── Primary Shard 0 (Node A) ──► Replica 0 (Node B)
├── Primary Shard 1 (Node B) ──► Replica 1 (Node C)
└── Primary Shard 2 (Node C) ──► Replica 2 (Node A)
```

**Настройка при создании индекса:**
```json
PUT /logs-2024.01.15
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  }
}
```

**Рекомендации:**
- Размер шарда: 10-50 GB
- Количество шардов нельзя изменить после создания индекса
- Реплики можно добавить в любое время
- Формула: total_shards = primary_shards × (1 + replicas)

**Проверка состояния:**
```bash
# Здоровье кластера
curl -X GET "localhost:9200/_cluster/health?pretty"

# Информация о шардах
curl -X GET "localhost:9200/_cat/shards?v"

# Информация об индексах
curl -X GET "localhost:9200/_cat/indices?v"
```

**Статусы кластера:**
- `green` - все шарды назначены
- `yellow` - primary шарды OK, но не все реплики назначены
- `red` - есть недоступные primary шарды

**Ключевые моменты:**
- Слишком много шардов = оверхед на управление
- Слишком мало шардов = ограничение масштабирования
- Минимум 3 ноды для полноценной репликации

---

### Вопрос 3: Как настроить Index Lifecycle Management (ILM)?

**Ответ:**

**ILM** автоматизирует управление жизненным циклом индексов.

**Фазы жизненного цикла:**
1. **Hot** - активная запись и поиск
2. **Warm** - только чтение, меньше ресурсов
3. **Cold** - редкий доступ, минимум ресурсов
4. **Frozen** - архив, очень редкий доступ
5. **Delete** - удаление

**Пример ILM политики:**
```json
PUT _ilm/policy/logs-policy
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_size": "50gb",
            "max_age": "1d",
            "max_docs": 100000000
          },
          "set_priority": {
            "priority": 100
          }
        }
      },
      "warm": {
        "min_age": "7d",
        "actions": {
          "shrink": {
            "number_of_shards": 1
          },
          "forcemerge": {
            "max_num_segments": 1
          },
          "set_priority": {
            "priority": 50
          }
        }
      },
      "cold": {
        "min_age": "30d",
        "actions": {
          "set_priority": {
            "priority": 0
          },
          "allocate": {
            "require": {
              "data": "cold"
            }
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

**Применение политики к индексу:**
```json
PUT _index_template/logs-template
{
  "index_patterns": ["logs-*"],
  "template": {
    "settings": {
      "index.lifecycle.name": "logs-policy",
      "index.lifecycle.rollover_alias": "logs"
    }
  }
}
```

**Создание начального индекса с алиасом:**
```json
PUT logs-000001
{
  "aliases": {
    "logs": {
      "is_write_index": true
    }
  }
}
```

**Проверка:**
```bash
# Статус ILM
GET logs-*/_ilm/explain

# Политики
GET _ilm/policy
```

**Ключевые моменты:**
- Rollover создаёт новый индекс автоматически
- Используйте алиасы для записи
- Настраивайте node attributes для hot/warm/cold архитектуры

---

### Вопрос 4: Как настроить Logstash pipeline?

**Ответ:**

**Структура pipeline:**
```
input {
  # Источники данных
}

filter {
  # Обработка данных
}

output {
  # Назначение данных
}
```

**Пример полного pipeline:**
```ruby
# /etc/logstash/conf.d/nginx.conf

input {
  beats {
    port => 5044
    ssl => true
    ssl_certificate => "/etc/logstash/certs/logstash.crt"
    ssl_key => "/etc/logstash/certs/logstash.key"
  }
}

filter {
  # Парсинг nginx access логов
  if [fields][log_type] == "nginx-access" {
    grok {
      match => { 
        "message" => '%{IPORHOST:client_ip} - %{DATA:user} \[%{HTTPDATE:timestamp}\] "%{WORD:method} %{DATA:request} HTTP/%{NUMBER:http_version}" %{NUMBER:response_code} %{NUMBER:bytes} "%{DATA:referrer}" "%{DATA:user_agent}"'
      }
    }
    
    date {
      match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
      target => "@timestamp"
    }
    
    geoip {
      source => "client_ip"
      target => "geoip"
    }
    
    useragent {
      source => "user_agent"
      target => "ua"
    }
    
    mutate {
      convert => {
        "response_code" => "integer"
        "bytes" => "integer"
      }
      remove_field => ["message", "timestamp"]
    }
  }
  
  # Парсинг JSON логов
  if [fields][log_type] == "app-json" {
    json {
      source => "message"
    }
  }
}

output {
  elasticsearch {
    hosts => ["https://elasticsearch:9200"]
    index => "logs-%{[fields][log_type]}-%{+YYYY.MM.dd}"
    user => "elastic"
    password => "${ES_PASSWORD}"
    ssl => true
    cacert => "/etc/logstash/certs/ca.crt"
  }
  
  # Для отладки
  # stdout { codec => rubydebug }
}
```

**Полезные filter плагины:**
- `grok` - парсинг неструктурированного текста
- `json` - парсинг JSON
- `date` - парсинг дат
- `mutate` - изменение полей
- `geoip` - геолокация по IP
- `drop` - удаление событий
- `clone` - дублирование событий

**Тестирование pipeline:**
```bash
# Проверка конфигурации
/usr/share/logstash/bin/logstash --config.test_and_exit -f /etc/logstash/conf.d/

# Запуск с отладкой
/usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/nginx.conf --log.level debug
```

**Ключевые моменты:**
- Используйте условия if для разных типов логов
- grok patterns можно тестировать на grokdebug.herokuapp.com
- Не забывайте про error handling

---

### Вопрос 5: Чем отличаются Filebeat, Fluentd и Fluent Bit?

**Ответ:**

| Характеристика | Filebeat | Fluentd | Fluent Bit |
|----------------|----------|---------|------------|
| Язык | Go | Ruby + C | C |
| Память | ~30-50 MB | ~100-200 MB | ~1-5 MB |
| Назначение | Сбор логов | Агрегация, обработка | Сбор логов, лёгкая обработка |
| Экосистема | Elastic Stack | CNCF | CNCF |
| Буферизация | Да | Да (мощная) | Да |
| Плагины | Много | Очень много | Меньше, но достаточно |

**Filebeat:**
```yaml
# filebeat.yml
filebeat.inputs:
- type: log
  enabled: true
  paths:
    - /var/log/nginx/*.log
  fields:
    log_type: nginx
  multiline:
    pattern: '^\d{4}-\d{2}-\d{2}'
    negate: true
    match: after

output.elasticsearch:
  hosts: ["elasticsearch:9200"]
  index: "nginx-%{+yyyy.MM.dd}"

# Или отправка в Logstash
output.logstash:
  hosts: ["logstash:5044"]
```

**Fluentd:**
```ruby
# fluent.conf
<source>
  @type tail
  path /var/log/nginx/*.log
  pos_file /var/log/td-agent/nginx.pos
  tag nginx.access
  <parse>
    @type nginx
  </parse>
</source>

<filter nginx.**>
  @type record_transformer
  <record>
    hostname ${hostname}
  </record>
</filter>

<match nginx.**>
  @type elasticsearch
  host elasticsearch
  port 9200
  index_name nginx
  logstash_format true
  <buffer>
    @type file
    path /var/log/td-agent/buffer/nginx
    flush_interval 5s
  </buffer>
</match>
```

**Fluent Bit:**
```ini
# fluent-bit.conf
[SERVICE]
    Flush        5
    Daemon       Off
    Log_Level    info
    Parsers_File parsers.conf

[INPUT]
    Name         tail
    Path         /var/log/containers/*.log
    Parser       docker
    Tag          kube.*
    Mem_Buf_Limit 5MB

[FILTER]
    Name         kubernetes
    Match        kube.*
    Merge_Log    On
    K8S-Logging.Parser On

[OUTPUT]
    Name         es
    Match        *
    Host         elasticsearch
    Port         9200
    Index        kubernetes
    Logstash_Format On
```

**Рекомендации:**
- **Filebeat** - если используете ELK Stack
- **Fluent Bit** - для Kubernetes (минимальные ресурсы)
- **Fluentd** - для сложной обработки и агрегации

**Ключевые моменты:**
- Fluent Bit часто используется как сборщик, Fluentd как агрегатор
- Filebeat интегрирован с Elasticsearch модулями
- Все три поддерживают множество output destinations

---

## Prometheus и VictoriaMetrics

### Вопрос 6: Объясните архитектуру Prometheus

**Ответ:**

**Prometheus** - система мониторинга и alerting, основанная на pull-модели.

```
┌─────────────────────────────────────────────────────────────┐
│                     Prometheus Server                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │  Retrieval  │  │    TSDB     │  │    HTTP     │         │
│  │   (scrape)  │  │  (storage)  │  │   Server    │         │
│  └──────┬──────┘  └─────────────┘  └──────┬──────┘         │
│         │                                  │                 │
└─────────┼──────────────────────────────────┼─────────────────┘
          │                                  │
    ┌─────▼─────┐                    ┌───────▼───────┐
    │  Targets  │                    │    Grafana    │
    │ exporters │                    │  Alertmanager │
    └───────────┘                    └───────────────┘
```

**Компоненты:**

**1. Prometheus Server:**
- Scrapes targets по HTTP
- Хранит данные в TSDB (Time Series Database)
- Выполняет PromQL запросы
- Отправляет alerts в Alertmanager

**2. Exporters - источники метрик:**
- Node Exporter - метрики ОС
- cAdvisor - метрики контейнеров
- Application exporters (MySQL, PostgreSQL, etc.)

**3. Alertmanager:**
- Группировка alerts
- Маршрутизация (email, Slack, PagerDuty)
- Silencing и inhibition

**4. Pushgateway (опционально):**
- Для short-lived jobs
- Push вместо pull

**Конфигурация Prometheus:**
```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
  - static_configs:
    - targets:
      - alertmanager:9093

rule_files:
  - "/etc/prometheus/rules/*.yml"

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
    - targets: ['localhost:9090']
    
  - job_name: 'node'
    static_configs:
    - targets: ['node1:9100', 'node2:9100']
    
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
    - role: pod
    relabel_configs:
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
      action: keep
      regex: true
```

**Ключевые моменты:**
- Pull-based модель (Prometheus ходит к targets)
- Time series идентифицируются metric name + labels
- Retention по умолчанию 15 дней
- Для long-term storage используйте remote_write

---

### Вопрос 7: Напишите примеры PromQL запросов

**Ответ:**

**Базовые запросы:**

```promql
# Текущее значение метрики
node_cpu_seconds_total

# С фильтрацией по labels
node_cpu_seconds_total{mode="idle", instance="node1:9100"}

# Регулярные выражения
node_cpu_seconds_total{mode=~"idle|iowait"}
node_cpu_seconds_total{mode!~"idle"}
```

**Функции агрегации:**

```promql
# Сумма по всем instances
sum(node_cpu_seconds_total)

# Группировка
sum by (instance) (rate(node_cpu_seconds_total[5m]))

# Среднее без определённого label
avg without (cpu) (rate(node_cpu_seconds_total[5m]))
```

**Rate и irate:**

```promql
# Rate - средняя скорость за период (сглаженная)
rate(http_requests_total[5m])

# irate - мгновенная скорость (последние 2 точки)
irate(http_requests_total[5m])
```

**Практические примеры:**

```promql
# CPU usage в процентах
100 - (avg by (instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage в процентах
100 * (1 - ((node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)))

# Disk usage в процентах
100 - ((node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100)

# HTTP request rate per second
sum(rate(http_requests_total[5m])) by (handler)

# Error rate
sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) * 100

# 95th percentile latency
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

# Top 5 pods by memory
topk(5, container_memory_usage_bytes{container!=""})
```

**Операторы:**

```promql
# Арифметические
node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes

# Сравнение
http_requests_total > 100

# Логические
node_filesystem_avail_bytes < 1e9 and node_filesystem_size_bytes > 0
```

**Функции:**

```promql
# Изменение за период
increase(http_requests_total[1h])

# Предсказание (линейная регрессия)
predict_linear(node_filesystem_avail_bytes[1h], 4*3600)

# Абсолютное значение
abs(delta(temperature_celsius[1h]))

# Округление
round(memory_usage_bytes / 1024 / 1024)
```

**Ключевые моменты:**
- `rate()` для counters (всегда растущие метрики)
- `[5m]` - range vector за последние 5 минут
- `by` - группировка, `without` - исключение labels

---

### Вопрос 8: Что такое VictoriaMetrics и чем она лучше Prometheus?

**Ответ:**

**VictoriaMetrics** - высокопроизводительная time series database, совместимая с Prometheus.

**Преимущества над Prometheus:**

| Характеристика | Prometheus | VictoriaMetrics |
|----------------|------------|-----------------|
| Сжатие данных | ~1.3 bytes/point | ~0.4 bytes/point |
| Скорость записи | Средняя | Высокая |
| Скорость запросов | Средняя | Высокая |
| Кластеризация | Нет (нужен Thanos) | Встроенная |
| Downsampling | Нет | Встроенный |
| Long-term storage | Ограничен | Оптимизирован |

**Архитектура:**

**Single-node:**
```bash
# Запуск
./victoria-metrics \
  -storageDataPath=/data \
  -retentionPeriod=12 \  # месяцев
  -httpListenAddr=:8428
```

**Cluster mode:**
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  vminsert   │     │  vminsert   │     │  vminsert   │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
       ┌───────────────────┼───────────────────┐
       │                   │                   │
┌──────▼──────┐     ┌──────▼──────┐     ┌──────▼──────┐
│  vmstorage  │     │  vmstorage  │     │  vmstorage  │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
       ┌───────────────────┼───────────────────┐
       │                   │                   │
┌──────▼──────┐     ┌──────▼──────┐     ┌──────▼──────┐
│  vmselect   │     │  vmselect   │     │  vmselect   │
└─────────────┘     └─────────────┘     └─────────────┘
```

**Конфигурация Prometheus для remote_write:**
```yaml
# prometheus.yml
remote_write:
  - url: http://victoriametrics:8428/api/v1/write
```

**vmagent - альтернатива Prometheus для сбора:**
```yaml
# vmagent.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node'
    static_configs:
    - targets: ['node1:9100']

remoteWrite:
  - url: http://victoriametrics:8428/api/v1/write
```

**Дополнительные компоненты:**
- **vmalert** - alerting (замена Prometheus rules)
- **vmagent** - сбор метрик (легче Prometheus)
- **vmauth** - аутентификация и роутинг
- **vmbackup/vmrestore** - бекапы

**Запросы (MetricsQL - расширение PromQL):**
```promql
# Стандартные PromQL запросы работают
rate(http_requests_total[5m])

# Дополнительные возможности MetricsQL
# Rollup functions
rollup_rate(http_requests_total[1h])

# Range в rate автоматически
rate(http_requests_total)  # без [5m]

# WITH expressions
WITH (
  commonFilters = {job="api", env="prod"}
) 
rate(http_requests_total{commonFilters}[5m])
```

**Ключевые моменты:**
- Drop-in replacement для Prometheus remote storage
- Значительно меньше потребление ресурсов
- Лучше для long-term storage
- Полностью совместима с Grafana

---

### Вопрос 9: Что такое Thanos и для чего используется?

**Ответ:**

**Thanos** - расширение Prometheus для:
- Long-term storage (S3, GCS, Azure Blob)
- Global query view (федерация кластеров)
- High availability
- Downsampling

**Архитектура:**

```
┌─────────────────┐     ┌─────────────────┐
│   Prometheus    │     │   Prometheus    │
│   + Sidecar     │     │   + Sidecar     │
└────────┬────────┘     └────────┬────────┘
         │                       │
         │    ┌──────────────────┤
         │    │                  │
         ▼    ▼                  ▼
    ┌─────────────┐      ┌─────────────┐
    │   Querier   │      │   Store     │
    │   (query)   │◄─────│  Gateway    │
    └──────┬──────┘      └──────┬──────┘
           │                    │
           │              ┌─────▼─────┐
           │              │ Object    │
           │              │ Storage   │
           │              │ (S3/GCS)  │
           │              └───────────┘
           ▼
    ┌─────────────┐
    │   Grafana   │
    └─────────────┘
```

**Компоненты:**

**1. Sidecar:**
- Запускается рядом с Prometheus
- Загружает блоки в object storage
- Отвечает на запросы от Querier

```yaml
# Deployment с Sidecar
containers:
- name: prometheus
  image: prom/prometheus
  args:
  - --storage.tsdb.min-block-duration=2h
  - --storage.tsdb.max-block-duration=2h
- name: thanos-sidecar
  image: quay.io/thanos/thanos
  args:
  - sidecar
  - --tsdb.path=/prometheus
  - --objstore.config-file=/etc/thanos/bucket.yml
```

**2. Store Gateway:**
- Предоставляет доступ к данным в object storage
- Кэширует index и chunks

**3. Querier:**
- Единая точка запросов
- Дедупликация данных
- Поддерживает PromQL

**4. Compactor:**
- Downsampling (5m, 1h)
- Compaction блоков
- Retention

**5. Ruler:**
- Recording rules
- Alerting rules
- Загружает результаты в object storage

**bucket.yml пример (S3):**
```yaml
type: S3
config:
  bucket: thanos-metrics
  endpoint: s3.amazonaws.com
  region: eu-west-1
  access_key: xxx
  secret_key: xxx
```

**Grafana datasource:**
```yaml
datasources:
- name: Thanos
  type: prometheus
  url: http://thanos-querier:9090
```

**Ключевые моменты:**
- Sidecar не влияет на работу Prometheus
- Object storage дешевле локального
- Downsampling экономит место для старых данных
- Querier умеет дедуплицировать данные из нескольких Prometheus

---

## Grafana

### Вопрос 10: Как настроить alerting в Grafana?

**Ответ:**

**Grafana Alerting** (начиная с v8.0) - unified alerting system.

**Компоненты:**
1. Alert Rules - условия срабатывания
2. Contact Points - куда отправлять (email, Slack, etc.)
3. Notification Policies - маршрутизация alerts
4. Silences - временное отключение

**Создание Alert Rule через UI:**
1. Dashboard → Panel → Alert tab
2. Или Alerting → Alert rules → New alert rule

**Alert Rule через Provisioning:**
```yaml
# /etc/grafana/provisioning/alerting/alerts.yml
apiVersion: 1

groups:
  - orgId: 1
    name: HighCPUUsage
    folder: Infrastructure
    interval: 1m
    rules:
      - uid: cpu-alert-001
        title: High CPU Usage
        condition: B
        data:
          - refId: A
            relativeTimeRange:
              from: 300
              to: 0
            datasourceUid: prometheus
            model:
              expr: 100 - (avg by (instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
              refId: A
          - refId: B
            relativeTimeRange:
              from: 300
              to: 0
            datasourceUid: __expr__
            model:
              conditions:
                - evaluator:
                    params:
                      - 80
                    type: gt
                  operator:
                    type: and
                  query:
                    params:
                      - A
                  reducer:
                    type: avg
              refId: B
              type: classic_conditions
        for: 5m
        annotations:
          summary: "CPU usage is above 80%"
          description: "Instance {{ $labels.instance }} has CPU usage of {{ $values.A }}%"
        labels:
          severity: warning
```

**Contact Points:**
```yaml
# /etc/grafana/provisioning/alerting/contactpoints.yml
apiVersion: 1

contactPoints:
  - orgId: 1
    name: slack-alerts
    receivers:
      - uid: slack-receiver
        type: slack
        settings:
          url: https://hooks.slack.com/services/xxx/yyy/zzz
          recipient: "#alerts"
          title: |
            {{ template "slack.title" . }}
          text: |
            {{ template "slack.text" . }}
```

**Notification Policies:**
```yaml
# /etc/grafana/provisioning/alerting/policies.yml
apiVersion: 1

policies:
  - orgId: 1
    receiver: slack-alerts
    group_by: ['alertname', 'severity']
    group_wait: 30s
    group_interval: 5m
    repeat_interval: 4h
    routes:
      - receiver: pagerduty-critical
        match:
          severity: critical
        continue: false
      - receiver: slack-alerts
        match:
          severity: warning
```

**Состояния алертов:**
- `Normal` - условие не выполняется
- `Pending` - условие выполняется, ждём `for` период
- `Firing` - алерт активен
- `No Data` - нет данных
- `Error` - ошибка выполнения

**Ключевые моменты:**
- `for` - сколько времени условие должно быть true
- `group_by` - группировка алертов
- Используйте provisioning для version control
- Можно мигрировать с Alertmanager

---

### Вопрос 11: Как импортировать/экспортировать дашборды в Grafana?

**Ответ:**

**Способы управления дашбордами:**

**1. Через UI:**
```
# Экспорт
Dashboard → Settings (gear icon) → JSON Model → Copy
или
Dashboard → Share → Export → Save to file

# Импорт
+ → Import → Upload JSON file
или
Paste JSON
```

**2. Через API:**
```bash
# Экспорт дашборда
curl -H "Authorization: Bearer $GRAFANA_API_KEY" \
  "http://grafana:3000/api/dashboards/uid/xxx" | jq '.dashboard' > dashboard.json

# Импорт дашборда
curl -X POST \
  -H "Authorization: Bearer $GRAFANA_API_KEY" \
  -H "Content-Type: application/json" \
  -d @dashboard.json \
  "http://grafana:3000/api/dashboards/db"
```

**3. Provisioning (рекомендуется для GitOps):**
```yaml
# /etc/grafana/provisioning/dashboards/default.yml
apiVersion: 1

providers:
  - name: 'default'
    orgId: 1
    folder: 'Provisioned'
    folderUid: ''
    type: file
    disableDeletion: true
    updateIntervalSeconds: 30
    allowUiUpdates: false
    options:
      path: /var/lib/grafana/dashboards
```

Затем положить JSON файлы дашбордов в `/var/lib/grafana/dashboards/`

**4. Terraform:**
```hcl
resource "grafana_dashboard" "node_exporter" {
  config_json = file("dashboards/node-exporter.json")
  folder      = grafana_folder.infrastructure.id
}
```

**5. Готовые дашборды из Grafana.com:**
```
# Импорт по ID
+ → Import → Dashboard ID: 1860 (Node Exporter Full)
```

**Популярные дашборды:**
- Node Exporter Full: ID 1860
- Kubernetes cluster: ID 6417
- NGINX: ID 12708
- PostgreSQL: ID 9628

**Provisioning datasources:**
```yaml
# /etc/grafana/provisioning/datasources/default.yml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
    
  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
```

**Ключевые моменты:**
- Provisioning - best practice для production
- JSON модель содержит всю конфигурацию дашборда
- Используйте variables в дашбордах для гибкости
- `disableDeletion: true` защищает от случайного удаления

---

## OpenTelemetry

### Вопрос 12: Что такое OpenTelemetry и для чего используется?

**Ответ:**

**OpenTelemetry (OTel)** - open-source observability framework для сбора телеметрии: traces, metrics, logs.

**Три столпа observability:**
1. **Traces** - путь запроса через систему
2. **Metrics** - числовые измерения (counters, gauges, histograms)
3. **Logs** - текстовые записи событий

**Архитектура:**

```
┌──────────────────────────────────────────────────────────────┐
│                      Application                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │    SDK      │  │    SDK      │  │    SDK      │          │
│  │  (traces)   │  │  (metrics)  │  │   (logs)    │          │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘          │
│         └────────────────┼────────────────┘                  │
└──────────────────────────┼───────────────────────────────────┘
                           │
                    OTLP Protocol
                           │
                    ┌──────▼──────┐
                    │  OTel       │
                    │ Collector   │
                    └──────┬──────┘
                           │
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
   ┌──────────┐     ┌──────────┐     ┌──────────┐
   │  Jaeger  │     │Prometheus│     │   Loki   │
   │ (traces) │     │(metrics) │     │  (logs)  │
   └──────────┘     └──────────┘     └──────────┘
```

**Основные концепции traces:**

```
Trace (весь запрос)
├── Span A: HTTP GET /api/users (root span)
│   ├── Span B: Database Query
│   │   └── Span C: Connection Pool
│   └── Span D: External API Call
└── Attributes: user_id, request_id, etc.
```

**OTel Collector конфигурация:**
```yaml
# otel-collector.yml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
  
  prometheus:
    config:
      scrape_configs:
        - job_name: 'otel-collector'
          static_configs:
            - targets: ['localhost:8888']

processors:
  batch:
    timeout: 1s
    send_batch_size: 1024
  
  memory_limiter:
    check_interval: 1s
    limit_mib: 1000
    spike_limit_mib: 200

exporters:
  otlp:
    endpoint: jaeger:4317
    tls:
      insecure: true
  
  prometheus:
    endpoint: 0.0.0.0:8889
  
  loki:
    endpoint: http://loki:3100/loki/api/v1/push

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp]
    
    metrics:
      receivers: [otlp, prometheus]
      processors: [memory_limiter, batch]
      exporters: [prometheus]
    
    logs:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [loki]
```

**Инструментация Python приложения:**
```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

# Setup
provider = TracerProvider()
processor = BatchSpanProcessor(OTLPSpanExporter(endpoint="otel-collector:4317"))
provider.add_span_processor(processor)
trace.set_tracer_provider(provider)

tracer = trace.get_tracer(__name__)

# Usage
with tracer.start_as_current_span("my-operation") as span:
    span.set_attribute("user.id", user_id)
    # ... do work ...
```

**Auto-instrumentation:**
```bash
# Python
pip install opentelemetry-distro opentelemetry-exporter-otlp
opentelemetry-bootstrap -a install
opentelemetry-instrument python app.py

# Java
java -javaagent:opentelemetry-javaagent.jar -jar app.jar
```

**Ключевые моменты:**
- OTLP - стандартный протокол OpenTelemetry
- Collector - центральный компонент для обработки и маршрутизации
- Auto-instrumentation упрощает внедрение
- Интегрируется с существующими backends (Jaeger, Zipkin, Prometheus)

---

### Вопрос 13: Как настроить сбор логов в Kubernetes с помощью Fluent Bit и OpenSearch?

**Ответ:**

**Архитектура:**
```
┌─────────────────────────────────────────────────────────────┐
│                     Kubernetes Cluster                       │
│                                                              │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐                       │
│  │  Pod 1  │ │  Pod 2  │ │  Pod 3  │                       │
│  └────┬────┘ └────┬────┘ └────┬────┘                       │
│       │           │           │                             │
│       ▼           ▼           ▼                             │
│   /var/log/containers/*.log                                 │
│       │                                                     │
│       ▼                                                     │
│  ┌─────────────────────────────────────┐                   │
│  │       Fluent Bit (DaemonSet)        │                   │
│  │  - Read logs                         │                   │
│  │  - Parse JSON                        │                   │
│  │  - Add K8s metadata                  │                   │
│  └────────────────┬────────────────────┘                   │
│                   │                                         │
└───────────────────┼─────────────────────────────────────────┘
                    │
                    ▼
           ┌────────────────┐
           │   OpenSearch   │
           │    Cluster     │
           └───────┬────────┘
                   │
                   ▼
           ┌────────────────┐
           │  OpenSearch    │
           │  Dashboards    │
           └────────────────┘
```

**Fluent Bit ConfigMap:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluent-bit-config
  namespace: logging
data:
  fluent-bit.conf: |
    [SERVICE]
        Flush         5
        Log_Level     info
        Daemon        off
        Parsers_File  parsers.conf
        HTTP_Server   On
        HTTP_Listen   0.0.0.0
        HTTP_Port     2020

    [INPUT]
        Name              tail
        Tag               kube.*
        Path              /var/log/containers/*.log
        Parser            docker
        DB                /var/log/flb_kube.db
        Mem_Buf_Limit     50MB
        Skip_Long_Lines   On
        Refresh_Interval  10

    [FILTER]
        Name                kubernetes
        Match               kube.*
        Kube_URL            https://kubernetes.default.svc:443
        Kube_CA_File        /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        Kube_Token_File     /var/run/secrets/kubernetes.io/serviceaccount/token
        Merge_Log           On
        K8S-Logging.Parser  On
        K8S-Logging.Exclude On

    [FILTER]
        Name          nest
        Match         kube.*
        Operation     lift
        Nested_under  kubernetes
        Add_prefix    kubernetes_

    [OUTPUT]
        Name            opensearch
        Match           kube.*
        Host            opensearch
        Port            9200
        HTTP_User       admin
        HTTP_Passwd     ${OPENSEARCH_PASSWORD}
        Index           kubernetes-logs
        Type            _doc
        Logstash_Format On
        Logstash_Prefix kubernetes
        Suppress_Type_Name On
        tls             On
        tls.verify      Off

  parsers.conf: |
    [PARSER]
        Name        docker
        Format      json
        Time_Key    time
        Time_Format %Y-%m-%dT%H:%M:%S.%L
        Time_Keep   On

    [PARSER]
        Name        json
        Format      json
        Time_Key    timestamp
        Time_Format %Y-%m-%dT%H:%M:%S.%L
```

**Fluent Bit DaemonSet:**
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluent-bit
  namespace: logging
spec:
  selector:
    matchLabels:
      app: fluent-bit
  template:
    metadata:
      labels:
        app: fluent-bit
    spec:
      serviceAccountName: fluent-bit
      containers:
      - name: fluent-bit
        image: fluent/fluent-bit:2.1
        env:
        - name: OPENSEARCH_PASSWORD
          valueFrom:
            secretKeyRef:
              name: opensearch-credentials
              key: password
        volumeMounts:
        - name: varlog
          mountPath: /var/log
        - name: varlibdockercontainers
          mountPath: /var/lib/docker/containers
          readOnly: true
        - name: config
          mountPath: /fluent-bit/etc/
        resources:
          limits:
            memory: 200Mi
          requests:
            cpu: 100m
            memory: 100Mi
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
      - name: config
        configMap:
          name: fluent-bit-config
      tolerations:
      - operator: Exists
```

**ServiceAccount и RBAC:**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: fluent-bit
  namespace: logging
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: fluent-bit
rules:
- apiGroups: [""]
  resources: ["namespaces", "pods"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: fluent-bit
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: fluent-bit
subjects:
- kind: ServiceAccount
  name: fluent-bit
  namespace: logging
```

**Ключевые моменты:**
- Fluent Bit запускается как DaemonSet на каждой ноде
- Kubernetes filter добавляет metadata (namespace, pod, labels)
- `Merge_Log: On` парсит JSON из поля log
- OpenSearch - fork Elasticsearch, используйте его для новых инсталляций

---

### Вопрос 14: Как настроить алерты на основе логов?

**Ответ:**

**Варианты:**

**1. ElastAlert (для Elasticsearch/OpenSearch):**

```yaml
# elastalert_config.yaml
rules_folder: /opt/elastalert/rules
run_every:
  minutes: 1
buffer_time:
  minutes: 15
es_host: elasticsearch
es_port: 9200

# rule.yaml
name: High Error Rate
type: frequency
index: kubernetes-*
num_events: 100
timeframe:
  minutes: 5
filter:
- query:
    query_string:
      query: "level:error"
alert:
- "slack"
slack_webhook_url: "https://hooks.slack.com/services/xxx"
slack_channel_override: "#alerts"
```

**2. Grafana Loki + Alerting:**

```yaml
# Loki rule
groups:
  - name: error-alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate({namespace="production"} |= "error" [5m])) by (app) > 10
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate in {{ $labels.app }}"
```

**3. Prometheus + Loki (через recording rules):**

```yaml
# Promtail отправляет метрики в Prometheus
- job_name: loki
  static_configs:
  - targets: ['loki:3100']
    labels:
      job: loki

# Prometheus alert rule
- alert: LogErrorSpike
  expr: sum(increase(loki_log_messages_total{level="error"}[5m])) > 100
  for: 2m
  labels:
    severity: warning
```

**4. OpenSearch Alerting (встроенный):**

```json
// Создание монитора через API
PUT _plugins/_alerting/monitors/1
{
  "type": "monitor",
  "name": "Error Log Alert",
  "enabled": true,
  "schedule": {
    "period": {
      "interval": 1,
      "unit": "MINUTES"
    }
  },
  "inputs": [{
    "search": {
      "indices": ["kubernetes-*"],
      "query": {
        "size": 0,
        "query": {
          "bool": {
            "filter": [
              {"range": {"@timestamp": {"gte": "now-5m"}}},
              {"match": {"level": "error"}}
            ]
          }
        }
      }
    }
  }],
  "triggers": [{
    "name": "High error count",
    "severity": "1",
    "condition": {
      "script": {
        "source": "ctx.results[0].hits.total.value > 100",
        "lang": "painless"
      }
    },
    "actions": [{
      "name": "Slack notification",
      "destination_id": "slack-dest-id",
      "message_template": {
        "source": "High error rate detected: {{ctx.results[0].hits.total.value}} errors in last 5 minutes"
      }
    }]
  }]
}
```

**5. Fluentd + Prometheus (метрики из логов):**

```ruby
# fluent.conf
<filter kubernetes.**>
  @type prometheus
  <metric>
    name log_messages_total
    type counter
    desc Total number of log messages
    <labels>
      level ${level}
      namespace ${kubernetes_namespace}
      app ${kubernetes_labels_app}
    </labels>
  </metric>
</filter>
```

**Ключевые моменты:**
- Алерты на логах требуют больше ресурсов, чем на метриках
- Используйте метрики из логов где возможно
- ElastAlert - популярное решение для ELK
- OpenSearch имеет встроенный alerting

---

### Вопрос 15: Как организовать мониторинг Kubernetes кластера?

**Ответ:**

**Полный стек мониторинга:**

```
┌─────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                        │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Node Exporter│  │   cAdvisor   │  │kube-state-   │      │
│  │ (DaemonSet)  │  │ (встроен в  │  │  metrics     │      │
│  │              │  │  kubelet)   │  │              │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                  │               │
│         └─────────────────┼──────────────────┘               │
│                           │                                  │
│                    ┌──────▼───────┐                         │
│                    │  Prometheus  │                         │
│                    │  (или VM)    │                         │
│                    └──────┬───────┘                         │
│                           │                                  │
│                    ┌──────▼───────┐                         │
│                    │   Grafana    │                         │
│                    └──────┬───────┘                         │
│                           │                                  │
│                    ┌──────▼───────┐                         │
│                    │ Alertmanager │                         │
│                    └──────────────┘                         │
└─────────────────────────────────────────────────────────────┘
```

**Что мониторить:**

**1. Уровень кластера:**
- Состояние нод (Ready/NotReady)
- Ресурсы кластера (CPU, Memory, Pods capacity)
- etcd метрики
- API server latency

**2. Уровень нод:**
- CPU, Memory, Disk usage
- Network I/O
- Disk I/O
- Load average

**3. Уровень подов/контейнеров:**
- CPU/Memory requests vs usage
- Restart count
- Container states
- OOM kills

**4. Уровень приложений:**
- HTTP latency (p50, p95, p99)
- Error rate
- Request rate
- Business metrics

**kube-prometheus-stack (Helm):**
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm install kube-prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=50Gi
```

**Включает:**
- Prometheus Operator
- Prometheus
- Alertmanager
- Grafana с дашбордами
- Node Exporter
- kube-state-metrics
- Готовые PrometheusRules

**Ключевые алерты:**

```yaml
# Пример PrometheusRule
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: kubernetes-alerts
spec:
  groups:
  - name: kubernetes
    rules:
    - alert: KubernetesNodeNotReady
      expr: kube_node_status_condition{condition="Ready",status="true"} == 0
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "Node {{ $labels.node }} is not ready"
    
    - alert: KubernetesPodCrashLooping
      expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Pod {{ $labels.namespace }}/{{ $labels.pod }} is crash looping"
    
    - alert: KubernetesMemoryPressure
      expr: kube_node_status_condition{condition="MemoryPressure",status="true"} == 1
      for: 5m
      labels:
        severity: critical
    
    - alert: KubernetesPodNotHealthy
      expr: |
        sum by (namespace, pod) (
          kube_pod_status_phase{phase=~"Pending|Unknown|Failed"}
        ) > 0
      for: 15m
      labels:
        severity: warning
```

**Ключевые моменты:**
- kube-prometheus-stack - стандарт de facto
- Prometheus Operator упрощает управление
- ServiceMonitor для автоматического discovery
- Используйте federation или remote_write для multi-cluster

---

### Вопрос 16: Как подключить сбор метрик к приложению на Bare Metal и в Kubernetes?

**Ответ:**

**Общий принцип:**
Приложение должно экспортировать метрики в формате Prometheus (текстовый формат или OpenMetrics) на HTTP endpoint (обычно `/metrics`).

```
┌─────────────────────────────────────────────────────────────┐
│                      Application                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Prometheus Client Library                           │   │
│  │  - Counter, Gauge, Histogram, Summary               │   │
│  └──────────────────────────┬──────────────────────────┘   │
│                              │                               │
│                       GET /metrics                          │
│                              │                               │
│  ┌──────────────────────────▼──────────────────────────┐   │
│  │  HTTP Endpoint :8080/metrics                        │   │
│  │                                                      │   │
│  │  # HELP http_requests_total Total HTTP requests      │   │
│  │  # TYPE http_requests_total counter                  │   │
│  │  http_requests_total{method="GET",status="200"} 1234 │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## Инструментация приложений

**Python (prometheus_client):**
```python
from prometheus_client import Counter, Histogram, Gauge, start_http_server
import time

# Определяем метрики
REQUEST_COUNT = Counter(
    'http_requests_total', 
    'Total HTTP requests',
    ['method', 'endpoint', 'status']
)

REQUEST_LATENCY = Histogram(
    'http_request_duration_seconds',
    'HTTP request latency',
    ['method', 'endpoint'],
    buckets=[0.01, 0.05, 0.1, 0.5, 1.0, 5.0]
)

ACTIVE_CONNECTIONS = Gauge(
    'active_connections',
    'Number of active connections'
)

# Использование
@app.route('/api/users')
def get_users():
    start = time.time()
    ACTIVE_CONNECTIONS.inc()
    try:
        # ... business logic ...
        REQUEST_COUNT.labels(method='GET', endpoint='/api/users', status='200').inc()
        return users
    finally:
        ACTIVE_CONNECTIONS.dec()
        REQUEST_LATENCY.labels(method='GET', endpoint='/api/users').observe(time.time() - start)

# Запуск metrics server на отдельном порту
if __name__ == '__main__':
    start_http_server(8000)  # /metrics на порту 8000
    app.run(port=5000)
```

**Java (Micrometer + Spring Boot):**
```java
// build.gradle
implementation 'io.micrometer:micrometer-registry-prometheus'
implementation 'org.springframework.boot:spring-boot-starter-actuator'

// application.yml
management:
  endpoints:
    web:
      exposure:
        include: prometheus,health,info
  metrics:
    tags:
      application: ${spring.application.name}

// Custom metrics
@Component
public class OrderMetrics {
    private final Counter ordersCreated;
    private final Timer orderProcessingTime;
    
    public OrderMetrics(MeterRegistry registry) {
        this.ordersCreated = Counter.builder("orders_created_total")
            .description("Total orders created")
            .tag("type", "online")
            .register(registry);
            
        this.orderProcessingTime = Timer.builder("order_processing_seconds")
            .description("Order processing time")
            .publishPercentiles(0.5, 0.95, 0.99)
            .register(registry);
    }
    
    public void recordOrder(Runnable orderLogic) {
        orderProcessingTime.record(orderLogic);
        ordersCreated.increment();
    }
}
```

**Go (prometheus/client_golang):**
```go
package main

import (
    "net/http"
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
    httpRequestsTotal = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "http_requests_total",
            Help: "Total number of HTTP requests",
        },
        []string{"method", "path", "status"},
    )
    
    httpRequestDuration = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTP request duration",
            Buckets: prometheus.DefBuckets,
        },
        []string{"method", "path"},
    )
)

func init() {
    prometheus.MustRegister(httpRequestsTotal)
    prometheus.MustRegister(httpRequestDuration)
}

func main() {
    // Metrics endpoint
    http.Handle("/metrics", promhttp.Handler())
    
    // Application endpoints
    http.HandleFunc("/api/users", instrumentHandler(usersHandler))
    
    http.ListenAndServe(":8080", nil)
}

func instrumentHandler(handler http.HandlerFunc) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        timer := prometheus.NewTimer(httpRequestDuration.WithLabelValues(r.Method, r.URL.Path))
        defer timer.ObserveDuration()
        
        handler(w, r)
        httpRequestsTotal.WithLabelValues(r.Method, r.URL.Path, "200").Inc()
    }
}
```

**Node.js (prom-client):**
```javascript
const express = require('express');
const client = require('prom-client');

// Включить default метрики (CPU, memory, etc.)
client.collectDefaultMetrics({ prefix: 'app_' });

// Custom метрики
const httpRequestCounter = new client.Counter({
    name: 'http_requests_total',
    help: 'Total HTTP requests',
    labelNames: ['method', 'path', 'status']
});

const httpRequestDuration = new client.Histogram({
    name: 'http_request_duration_seconds',
    help: 'HTTP request duration',
    labelNames: ['method', 'path'],
    buckets: [0.01, 0.05, 0.1, 0.5, 1, 5]
});

const app = express();

// Middleware для метрик
app.use((req, res, next) => {
    const end = httpRequestDuration.startTimer({ method: req.method, path: req.path });
    res.on('finish', () => {
        end();
        httpRequestCounter.inc({ method: req.method, path: req.path, status: res.statusCode });
    });
    next();
});

// Metrics endpoint
app.get('/metrics', async (req, res) => {
    res.set('Content-Type', client.register.contentType);
    res.end(await client.register.metrics());
});

app.listen(3000);
```

---

## Сбор метрик на Bare Metal

**Prometheus конфигурация (static_configs):**
```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  # Prometheus сам себя
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
  
  # Node Exporter на серверах
  - job_name: 'node'
    static_configs:
      - targets:
        - 'server1.example.com:9100'
        - 'server2.example.com:9100'
        - 'server3.example.com:9100'
        labels:
          env: production
          dc: dc1
  
  # Ваше приложение
  - job_name: 'myapp'
    static_configs:
      - targets:
        - 'app1.example.com:8000'
        - 'app2.example.com:8000'
        labels:
          app: myapp
          env: production
    
    # Если metrics на другом пути
    metrics_path: /actuator/prometheus
    
    # Basic auth если нужно
    basic_auth:
      username: prometheus
      password_file: /etc/prometheus/password
```

**File-based service discovery (для динамических таргетов):**
```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'dynamic-apps'
    file_sd_configs:
      - files:
        - '/etc/prometheus/targets/*.json'
        refresh_interval: 30s
```

```json
// /etc/prometheus/targets/apps.json
[
  {
    "targets": ["app1:8000", "app2:8000"],
    "labels": {
      "app": "myapp",
      "env": "production"
    }
  },
  {
    "targets": ["api1:8080", "api2:8080"],
    "labels": {
      "app": "api-gateway",
      "env": "production"
    }
  }
]
```

**Consul service discovery:**
```yaml
scrape_configs:
  - job_name: 'consul-services'
    consul_sd_configs:
      - server: 'consul.example.com:8500'
        services: ['myapp', 'api-gateway']
    
    relabel_configs:
      - source_labels: [__meta_consul_service]
        target_label: service
      - source_labels: [__meta_consul_dc]
        target_label: datacenter
      - source_labels: [__meta_consul_tags]
        regex: .*,env=([^,]+),.*
        target_label: env
```

**DNS service discovery:**
```yaml
scrape_configs:
  - job_name: 'dns-discovery'
    dns_sd_configs:
      - names:
        - 'myapp.service.consul'
        - 'api.service.consul'
        type: 'A'
        port: 8000
```

---

## Сбор метрик в Kubernetes

**Способ 1: Annotations-based discovery**

Добавьте аннотации к Pod/Deployment:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  template:
    metadata:
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8000"
        prometheus.io/path: "/metrics"
    spec:
      containers:
      - name: myapp
        image: myapp:latest
        ports:
        - name: metrics
          containerPort: 8000
```

Prometheus конфигурация для kubernetes_sd:
```yaml
scrape_configs:
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    
    relabel_configs:
      # Scrape только поды с аннотацией prometheus.io/scrape=true
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      
      # Использовать порт из аннотации
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        target_label: __address__
        regex: (.+)
        replacement: ${1}
      
      # Использовать путь из аннотации
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)
      
      # Добавить labels из metadata
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
      - source_labels: [__meta_kubernetes_pod_label_app]
        target_label: app
```

**Способ 2: ServiceMonitor (Prometheus Operator)**

Это рекомендуемый способ при использовании kube-prometheus-stack:

```yaml
# Сначала создаём Service для приложения
apiVersion: v1
kind: Service
metadata:
  name: myapp
  labels:
    app: myapp
spec:
  selector:
    app: myapp
  ports:
  - name: http
    port: 8080
  - name: metrics  # Порт для метрик
    port: 8000
---
# ServiceMonitor описывает как scrape'ить сервис
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: myapp
  namespace: monitoring  # Обычно в том же namespace где Prometheus
  labels:
    release: kube-prometheus  # Label для матчинга с Prometheus
spec:
  selector:
    matchLabels:
      app: myapp  # Selector для Service
  namespaceSelector:
    matchNames:
      - production
      - staging
    # или для всех namespace:
    # any: true
  endpoints:
  - port: metrics  # Имя порта в Service
    path: /metrics
    interval: 15s
    scrapeTimeout: 10s
    
    # Если нужен TLS
    scheme: https
    tlsConfig:
      insecureSkipVerify: true
    
    # Если нужна авторизация
    bearerTokenFile: /var/run/secrets/kubernetes.io/serviceaccount/token
    
    # Relabeling
    relabelings:
    - sourceLabels: [__meta_kubernetes_pod_label_version]
      targetLabel: version
    
    # Metric relabeling
    metricRelabelings:
    - sourceLabels: [__name__]
      regex: 'go_.*'
      action: drop
```

**Способ 3: PodMonitor (без Service)**

Когда не хотите создавать Service:
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: myapp
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: myapp
  namespaceSelector:
    matchNames:
      - production
  podMetricsEndpoints:
  - port: metrics
    path: /metrics
    interval: 15s
```

**Проверка что Prometheus видит таргеты:**
```bash
# Через UI
# http://prometheus:9090/targets

# Через API
curl http://prometheus:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, instance: .labels.instance, health: .health}'

# В Kubernetes с port-forward
kubectl port-forward -n monitoring svc/prometheus-operated 9090:9090
```

---

## Сравнение подходов

| Подход | Bare Metal | Kubernetes | Плюсы | Минусы |
|--------|------------|------------|-------|--------|
| static_configs | ✅ | ❌ | Простой | Ручное обновление |
| file_sd | ✅ | ❌ | Динамический | Нужен механизм обновления файлов |
| Consul SD | ✅ | ✅ | Service mesh интеграция | Зависимость от Consul |
| Annotations | ❌ | ✅ | Простой, без CRD | Меньше контроля |
| ServiceMonitor | ❌ | ✅ | GitOps, гибкий | Нужен Prometheus Operator |
| PodMonitor | ❌ | ✅ | Без Service | Нужен Prometheus Operator |

---

## Best Practices

**1. Именование метрик:**
```
# Хорошо
http_requests_total
http_request_duration_seconds
database_connections_active

# Плохо
requests
latency
db_conn
```

**2. Используйте labels осмысленно:**
```python
# Хорошо - низкая кардинальность
REQUEST_COUNT.labels(method='GET', status='200', endpoint='/api/users')

# Плохо - высокая кардинальность (user_id создаст миллионы time series!)
REQUEST_COUNT.labels(method='GET', user_id='12345')
```

**3. Отдельный порт для метрик:**
```yaml
# Рекомендуется - метрики на отдельном порту
ports:
- name: http
  containerPort: 8080
- name: metrics
  containerPort: 8000  # Только для Prometheus
```

**4. Liveness/Readiness vs Metrics:**
```yaml
# Metrics endpoint НЕ должен быть readiness probe
# Он может быть медленным при высокой нагрузке
readinessProbe:
  httpGet:
    path: /health
    port: 8080
# Metrics на отдельном порту
```

**Ключевые моменты:**
- Используйте client libraries для вашего языка
- ServiceMonitor - лучший выбор для Kubernetes с Prometheus Operator
- Annotations подход - простой, но менее гибкий
- Метрики на отдельном порту - best practice
- Следите за кардинальностью labels

