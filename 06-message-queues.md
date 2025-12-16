# Message Queues - Вопросы для собеседования

## Apache Kafka

### Вопрос 1: Объясните архитектуру Kafka

**Ответ:**

**Apache Kafka** - распределённая платформа потоковой обработки данных.

```
┌─────────────────────────────────────────────────────────────┐
│                     Kafka Cluster                           │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │  Broker 1   │  │  Broker 2   │  │  Broker 3   │          │
│  │             │  │             │  │             │          │
│  │ Partition 0 │  │ Partition 1 │  │ Partition 2 │          │
│  │  (leader)   │  │  (leader)   │  │  (leader)   │          │
│  │ Partition 1 │  │ Partition 2 │  │ Partition 0 │          │
│  │ (replica)   │  │ (replica)   │  │ (replica)   │          │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘          │
│         │                │                │                 │
│         └────────────────┼────────────────┘                 │
│                          │                                  │
│                   ┌──────▼──────┐                           │
│                   │  ZooKeeper  │ (или KRaft)               │
│                   │  Cluster    │                           │
│                   └─────────────┘                           │
└─────────────────────────────────────────────────────────────┘
         ▲                                    │
         │                                    ▼
┌────────┴────────┐                ┌─────────────────┐
│    Producers    │                │    Consumers    │
│                 │                │  (Consumer Group)│
└─────────────────┘                └─────────────────┘
```

**Основные компоненты:**

**1. Broker (сервер Kafka):**
- Хранит данные и обслуживает клиентов
- Кластер состоит из нескольких брокеров
- Один брокер - controller (координирует)

**2. Topic:**
- Категория/поток сообщений
- Разбит на partitions
- Сообщения append-only

**3. Partition:**
- Единица параллелизма
- Упорядоченная последовательность сообщений
- У каждого сообщения уникальный offset
- Leader и replicas для отказоустойчивости

**4. Producer:**
- Отправляет сообщения в topics
- Выбирает partition (round-robin или по ключу)

**5. Consumer:**
- Читает сообщения из topics
- Consumer Group - группа для параллельного чтения

**6. ZooKeeper/KRaft:**
- ZooKeeper (legacy) - хранит метаданные кластера
- KRaft (новый) - встроенный consensus без ZooKeeper

**Гарантии доставки:**
- `acks=0` - не ждать подтверждения (fastest, может потерять)
- `acks=1` - подтверждение от leader (default)
- `acks=all` - подтверждение от всех ISR (safest)

**Ключевые моменты:**
- Один partition = один consumer в группе
- Сообщения хранятся на диске (retention)
- High throughput за счёт sequential I/O
- Horizontal scaling через partitions

---

### Вопрос 2: Как работают Consumer Groups?

**Ответ:**

**Consumer Group** - группа consumers, которые совместно читают topic.

```
Topic: orders (6 partitions)
┌────────┬────────┬────────┬────────┬────────┬────────┐
│ P0     │ P1     │ P2     │ P3     │ P4     │ P5     │
└───┬────┴───┬────┴───┬────┴───┬────┴───┬────┴───┬────┘
    │        │        │        │        │        │
    ▼        ▼        ▼        ▼        ▼        ▼
┌─────────────────────────────────────────────────────┐
│              Consumer Group: order-processors        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐          │
│  │Consumer 1│  │Consumer 2│  │Consumer 3│          │
│  │ P0, P1   │  │ P2, P3   │  │ P4, P5   │          │
│  └──────────┘  └──────────┘  └──────────┘          │
└─────────────────────────────────────────────────────┘
```

**Правила:**
- Один partition читается только одним consumer в группе
- Consumer может читать несколько partitions
- Если consumers > partitions, лишние будут idle

**Rebalancing:**
Происходит когда:
- Consumer присоединяется или выходит
- Partitions добавляются
- Consumer "умирает" (heartbeat timeout)

**Offset management:**
```
Partition 0: [0][1][2][3][4][5][6][7][8][9]
                        ▲           ▲
                        │           │
               committed offset   current position
```

**Commit strategies:**
```java
// Auto-commit (default)
props.put("enable.auto.commit", "true");
props.put("auto.commit.interval.ms", "1000");

// Manual commit
props.put("enable.auto.commit", "false");
// В коде:
consumer.commitSync();  // Синхронный
consumer.commitAsync(); // Асинхронный
```

**Семантики доставки:**
- **At-most-once**: commit перед обработкой (можем потерять)
- **At-least-once**: commit после обработки (можем дублировать)
- **Exactly-once**: idempotent producer + transactions

**Kafka CLI:**
```bash
# Создать consumer group
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders --group order-processors

# Список групп
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list

# Детали группы
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group order-processors --describe

# Сбросить offsets
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group order-processors --topic orders \
  --reset-offsets --to-earliest --execute
```

**Ключевые моменты:**
- Количество consumers <= количество partitions для эффективности
- Offsets хранятся в internal topic __consumer_offsets
- Rebalancing может быть дорогим, минимизируйте его

---

### Вопрос 3: Как настроить и администрировать Kafka?

**Ответ:**

**Установка (Docker Compose):**
```yaml
version: '3.8'
services:
  zookeeper:
    image: confluentinc/cp-zookeeper:7.5.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000

  kafka:
    image: confluentinc/cp-kafka:7.5.0
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_LOG_RETENTION_HOURS: 168
      KAFKA_LOG_RETENTION_BYTES: 1073741824
```

**KRaft mode (без ZooKeeper):**
```yaml
services:
  kafka:
    image: confluentinc/cp-kafka:7.5.0
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      CLUSTER_ID: MkU3OEVBNTcwNTJENDM2Qk
```

**Основные команды:**
```bash
# Topics
kafka-topics.sh --bootstrap-server localhost:9092 --list
kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic orders --partitions 6 --replication-factor 3
kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe --topic orders
kafka-topics.sh --bootstrap-server localhost:9092 \
  --delete --topic orders

# Увеличить partitions (нельзя уменьшить!)
kafka-topics.sh --bootstrap-server localhost:9092 \
  --alter --topic orders --partitions 12

# Producer
kafka-console-producer.sh --bootstrap-server localhost:9092 \
  --topic orders

# Consumer
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders --from-beginning

# Проверка ISR
kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe --under-replicated-partitions
```

**Важные конфигурации брокера:**
```properties
# server.properties
broker.id=1
listeners=PLAINTEXT://:9092
log.dirs=/var/lib/kafka/data
num.partitions=3
default.replication.factor=3
min.insync.replicas=2

# Retention
log.retention.hours=168
log.retention.bytes=-1
log.segment.bytes=1073741824

# Performance
num.network.threads=3
num.io.threads=8
socket.send.buffer.bytes=102400
socket.receive.buffer.bytes=102400
```

**Мониторинг метрик (JMX):**
```bash
# Включить JMX
export KAFKA_JMX_OPTS="-Dcom.sun.management.jmxremote \
  -Dcom.sun.management.jmxremote.port=9999 \
  -Dcom.sun.management.jmxremote.authenticate=false"

# Ключевые метрики:
# kafka.server:type=BrokerTopicMetrics,name=MessagesInPerSec
# kafka.server:type=BrokerTopicMetrics,name=BytesInPerSec
# kafka.server:type=ReplicaManager,name=UnderReplicatedPartitions
# kafka.consumer:type=consumer-fetch-manager-metrics,client-id=*,attribute=records-lag-max
```

**Prometheus JMX Exporter:**
```yaml
# kafka-jmx-exporter.yml
rules:
- pattern: kafka.server<type=(.+), name=(.+)><>Value
  name: kafka_server_$1_$2
  type: GAUGE
- pattern: kafka.server<type=(.+), name=(.+)PerSec><>Count
  name: kafka_server_$1_$2_total
  type: COUNTER
```

**Ключевые моменты:**
- Replication factor >= 3 для production
- min.insync.replicas = replication_factor - 1
- Мониторьте UnderReplicatedPartitions и consumer lag
- Используйте KRaft для новых установок

---

### Вопрос 4: Как обеспечить отказоустойчивость Kafka?

**Ответ:**

**1. Репликация:**
```
Topic: orders, replication-factor: 3
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  Broker 1   │  │  Broker 2   │  │  Broker 3   │
│  P0 (L)     │  │  P0 (F)     │  │  P0 (F)     │
│  P1 (F)     │  │  P1 (L)     │  │  P1 (F)     │
│  P2 (F)     │  │  P2 (F)     │  │  P2 (L)     │
└─────────────┘  └─────────────┘  └─────────────┘
L = Leader, F = Follower (replica)
```

**2. ISR (In-Sync Replicas):**
- Replicas, которые полностью синхронизированы с leader
- Настройка: `min.insync.replicas=2`
- Если ISR < min.insync.replicas, запись блокируется

**3. Producer настройки:**
```properties
acks=all
retries=2147483647
retry.backoff.ms=100
max.in.flight.requests.per.connection=5
enable.idempotence=true  # Для exactly-once
```

**4. Consumer настройки:**
```properties
enable.auto.commit=false
auto.offset.reset=earliest
session.timeout.ms=10000
heartbeat.interval.ms=3000
max.poll.interval.ms=300000
```

**5. Broker настройки:**
```properties
unclean.leader.election.enable=false  # Не выбирать out-of-sync replica
min.insync.replicas=2
default.replication.factor=3
```

**6. Мониторинг здоровья:**
```bash
# Under-replicated partitions (должно быть 0)
kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe --under-replicated-partitions

# Offline partitions (должно быть 0)
kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe --unavailable-partitions

# Consumer lag
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group mygroup --describe
```

**7. Disaster Recovery:**
```bash
# MirrorMaker 2 для репликации между кластерами
connect-mirror-maker.sh mm2.properties

# Backup topics
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders --from-beginning > orders-backup.txt
```

**Ключевые моменты:**
- Минимум 3 брокера для production
- acks=all + min.insync.replicas=2 для durability
- Мониторинг ISR и consumer lag критичен
- unclean.leader.election.enable=false предотвращает потерю данных

---

## RabbitMQ

### Вопрос 5: Объясните архитектуру RabbitMQ

**Ответ:**

**RabbitMQ** - message broker на основе протокола AMQP.

```
Producer ──► Exchange ──► Binding ──► Queue ──► Consumer
                │
                │ Routing Key
                ▼
        ┌───────────────────────────────────────────┐
        │                Exchange                    │
        │  ┌─────────┐ ┌─────────┐ ┌─────────┐     │
        │  │ Direct  │ │ Fanout  │ │ Topic   │     │
        │  └────┬────┘ └────┬────┘ └────┬────┘     │
        └───────┼───────────┼───────────┼──────────┘
                │           │           │
        ┌───────┴───┐   ┌───┴───┐   ┌───┴───────┐
        │  Queue A  │   │Queue B│   │  Queue C  │
        └───────────┘   └───────┘   └───────────┘
```

**Типы Exchange:**

**1. Direct:**
- Маршрутизация по точному совпадению routing key
```python
# Producer
channel.basic_publish(exchange='logs', routing_key='error', body='Error!')

# Consumer (binding)
channel.queue_bind(exchange='logs', queue='error_queue', routing_key='error')
```

**2. Fanout:**
- Отправляет во все привязанные очереди
- Routing key игнорируется
```python
channel.exchange_declare(exchange='events', exchange_type='fanout')
```

**3. Topic:**
- Маршрутизация по паттерну
- `*` - одно слово, `#` - ноль или более слов
```python
# routing_key: 'order.created.eu'
# Binding patterns:
# 'order.*.*' - match
# 'order.#' - match
# '*.created.*' - match
```

**4. Headers:**
- Маршрутизация по headers сообщения
- Routing key игнорируется

**Основные концепции:**

**Queue:**
- Хранилище сообщений
- FIFO (если нет приоритетов)
- Durable - переживает рестарт

**Binding:**
- Связь между exchange и queue
- Определяется routing key или headers

**Message acknowledgment:**
```python
# Auto-ack (опасно)
channel.basic_consume(queue='tasks', auto_ack=True)

# Manual ack (рекомендуется)
def callback(ch, method, properties, body):
    process_message(body)
    ch.basic_ack(delivery_tag=method.delivery_tag)

channel.basic_consume(queue='tasks', on_message_callback=callback)
```

**Ключевые моменты:**
- Exchange не хранит сообщения
- Queue может быть durable или transient
- Manual ack для надёжности
- Один consumer на очередь гарантирует порядок

---

### Вопрос 6: Как настроить кластер RabbitMQ?

**Ответ:**

**Типы кластеризации:**

**1. Classic clustering:**
- Очереди на одной ноде
- Metadata реплицируется

**2. Quorum queues (рекомендуется):**
- Raft consensus
- Данные реплицируются
- Автоматический failover

**3. Mirrored queues (deprecated):**
- Заменены на Quorum queues

**Docker Compose кластер:**
```yaml
version: '3.8'
services:
  rabbitmq1:
    image: rabbitmq:3.12-management
    hostname: rabbitmq1
    environment:
      - RABBITMQ_ERLANG_COOKIE=SECRETCOOKIE
      - RABBITMQ_DEFAULT_USER=admin
      - RABBITMQ_DEFAULT_PASS=admin
    ports:
      - "5672:5672"
      - "15672:15672"

  rabbitmq2:
    image: rabbitmq:3.12-management
    hostname: rabbitmq2
    environment:
      - RABBITMQ_ERLANG_COOKIE=SECRETCOOKIE
    depends_on:
      - rabbitmq1
    command: >
      bash -c "
        sleep 10 &&
        rabbitmq-server -detached &&
        rabbitmqctl stop_app &&
        rabbitmqctl join_cluster rabbit@rabbitmq1 &&
        rabbitmqctl start_app &&
        tail -f /var/log/rabbitmq/rabbit@rabbitmq2.log
      "

  rabbitmq3:
    image: rabbitmq:3.12-management
    hostname: rabbitmq3
    environment:
      - RABBITMQ_ERLANG_COOKIE=SECRETCOOKIE
    depends_on:
      - rabbitmq1
    command: >
      bash -c "
        sleep 15 &&
        rabbitmq-server -detached &&
        rabbitmqctl stop_app &&
        rabbitmqctl join_cluster rabbit@rabbitmq1 &&
        rabbitmqctl start_app &&
        tail -f /var/log/rabbitmq/rabbit@rabbitmq3.log
      "
```

**Quorum queue:**
```python
import pika

connection = pika.BlockingConnection(pika.ConnectionParameters('localhost'))
channel = connection.channel()

# Создать quorum queue
channel.queue_declare(
    queue='tasks',
    durable=True,
    arguments={
        'x-queue-type': 'quorum'
    }
)
```

**Policies для HA:**
```bash
# Через CLI
rabbitmqctl set_policy ha-all "^ha\." \
  '{"ha-mode":"all","ha-sync-mode":"automatic"}' \
  --priority 1 --apply-to queues

# Для quorum queues (рекомендуется вместо ha policy)
rabbitmqctl set_policy quorum "^quorum\." \
  '{"queue-type":"quorum"}' \
  --priority 1 --apply-to queues
```

**Мониторинг кластера:**
```bash
# Статус кластера
rabbitmqctl cluster_status

# Список очередей
rabbitmqctl list_queues name messages consumers

# Health check
rabbitmq-diagnostics check_running
rabbitmq-diagnostics check_local_alarms
```

**Ключевые моменты:**
- Erlang cookie должен быть одинаковым на всех нодах
- Quorum queues для production
- Минимум 3 ноды для кворума
- Используйте HAProxy или внутренний балансировщик

---

### Вопрос 7: Как обеспечить надёжную доставку сообщений в RabbitMQ?

**Ответ:**

**1. Persistent messages:**
```python
channel.basic_publish(
    exchange='',
    routing_key='tasks',
    body='message',
    properties=pika.BasicProperties(
        delivery_mode=pika.spec.PERSISTENT_DELIVERY_MODE  # 2
    )
)
```

**2. Durable queue:**
```python
channel.queue_declare(queue='tasks', durable=True)
```

**3. Publisher confirms:**
```python
# Включить confirms
channel.confirm_delivery()

# Синхронная отправка
try:
    channel.basic_publish(
        exchange='',
        routing_key='tasks',
        body='message',
        mandatory=True
    )
    print("Message published")
except pika.exceptions.UnroutableError:
    print("Message was not routed")
```

**4. Consumer acknowledgments:**
```python
def callback(ch, method, properties, body):
    try:
        process_message(body)
        ch.basic_ack(delivery_tag=method.delivery_tag)
    except Exception:
        # Requeue message
        ch.basic_nack(delivery_tag=method.delivery_tag, requeue=True)

channel.basic_consume(queue='tasks', on_message_callback=callback)
```

**5. Prefetch (QoS):**
```python
# Обрабатывать по одному сообщению
channel.basic_qos(prefetch_count=1)
```

**6. Dead Letter Exchange (DLX):**
```python
# Создать DLX
channel.exchange_declare(exchange='dlx', exchange_type='direct')
channel.queue_declare(queue='dlq')
channel.queue_bind(exchange='dlx', queue='dlq', routing_key='failed')

# Основная очередь с DLX
channel.queue_declare(
    queue='tasks',
    arguments={
        'x-dead-letter-exchange': 'dlx',
        'x-dead-letter-routing-key': 'failed',
        'x-message-ttl': 60000  # 60 секунд
    }
)
```

**7. Message TTL и Queue TTL:**
```python
# Per-message TTL
properties = pika.BasicProperties(expiration='60000')  # 60 секунд

# Per-queue TTL
channel.queue_declare(
    queue='tasks',
    arguments={
        'x-message-ttl': 60000,
        'x-expires': 3600000  # Очередь удалится через час без consumers
    }
)
```

**Паттерн retry с DLX:**
```
┌──────────┐    reject     ┌─────────┐    TTL      ┌──────────┐
│  Main    │ ──────────►   │  Retry  │ ────────►   │  Main    │
│  Queue   │               │  Queue  │             │  Queue   │
└──────────┘               │  (DLX)  │             └──────────┘
                           └─────────┘
```

**Ключевые моменты:**
- delivery_mode=2 + durable queue для персистентности
- Publisher confirms для гарантии записи
- Manual ack для гарантии обработки
- DLX для обработки failed messages

---

### Вопрос 8: Сравните Kafka и RabbitMQ

**Ответ:**

| Характеристика | Kafka | RabbitMQ |
|----------------|-------|----------|
| Модель | Log-based pub/sub | Message broker (AMQP) |
| Хранение | Append-only log | Queue |
| Порядок | В рамках partition | В рамках queue |
| Consumer model | Pull | Push (с pull возможностью) |
| Replay | Да (по offset) | Нет (сообщение удаляется) |
| Throughput | Очень высокий (миллионы/сек) | Высокий (тысячи/сек) |
| Latency | Выше | Ниже |
| Routing | По partition key | Гибкий (exchanges) |
| Масштабирование | Горизонтальное | Вертикальное + clustering |

**Когда Kafka:**
- Event streaming и реплей событий
- Высокий throughput (логи, метрики)
- Event sourcing
- Долгосрочное хранение
- Streaming processing (Kafka Streams, ksqlDB)

**Когда RabbitMQ:**
- Традиционный message queue
- Сложная маршрутизация (routing keys, headers)
- RPC patterns
- Низкая latency важнее throughput
- Разнообразные протоколы (AMQP, MQTT, STOMP)

**Пример use case - Order processing:**

**RabbitMQ:**
```
Order API ──► Exchange ──► [Order Queue] ──► Order Service
                  │
                  └──► [Notification Queue] ──► Email Service
```
- Сообщение обработано и удалено
- Прямая маршрутизация

**Kafka:**
```
Order API ──► [orders topic] ──► Order Service
                   │
                   └──► Analytics Service (replay possible)
                   │
                   └──► Audit Service (long-term storage)
```
- Сообщение сохраняется (retention)
- Множество consumers читают независимо
- Можно переиграть историю

**Ключевые моменты:**
- Kafka для event streaming, RabbitMQ для task queues
- Kafka хранит данные, RabbitMQ доставляет
- RabbitMQ проще для простых сценариев
- Kafka масштабируется лучше

---

### Вопрос 9: Как мониторить message queues?

**Ответ:**

**Kafka мониторинг:**

**Ключевые метрики:**
```
# Брокер
kafka.server:type=BrokerTopicMetrics,name=MessagesInPerSec
kafka.server:type=BrokerTopicMetrics,name=BytesInPerSec
kafka.server:type=BrokerTopicMetrics,name=BytesOutPerSec
kafka.server:type=ReplicaManager,name=UnderReplicatedPartitions

# Producer
kafka.producer:type=producer-metrics,client-id=*,attribute=record-send-rate
kafka.producer:type=producer-metrics,client-id=*,attribute=request-latency-avg

# Consumer
kafka.consumer:type=consumer-fetch-manager-metrics,client-id=*,attribute=records-lag-max
kafka.consumer:type=consumer-fetch-manager-metrics,client-id=*,attribute=fetch-rate
```

**Prometheus + Grafana:**
```yaml
# docker-compose.yml
services:
  kafka-exporter:
    image: danielqsj/kafka-exporter
    command:
      - --kafka.server=kafka:9092
    ports:
      - "9308:9308"
```

**Consumer lag monitoring:**
```bash
# Burrow (LinkedIn)
docker run -d \
  -v /path/to/burrow.toml:/etc/burrow/burrow.toml \
  linkedin/burrow

# Или через kafka-consumer-groups
watch -n 5 'kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group mygroup --describe'
```

**RabbitMQ мониторинг:**

**Management UI:**
- http://localhost:15672
- Встроенная статистика

**Prometheus plugin:**
```bash
# Включить
rabbitmq-plugins enable rabbitmq_prometheus

# Метрики на :15692/metrics
```

**Ключевые метрики:**
```
# Очереди
rabbitmq_queue_messages
rabbitmq_queue_messages_ready
rabbitmq_queue_messages_unacknowledged
rabbitmq_queue_consumers

# Connections
rabbitmq_connections
rabbitmq_channels

# Resources
rabbitmq_process_resident_memory_bytes
rabbitmq_disk_space_available_bytes
```

**Алерты:**
```yaml
# Prometheus alerting rules
groups:
- name: kafka
  rules:
  - alert: KafkaConsumerLag
    expr: kafka_consumergroup_lag > 1000
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High consumer lag"

- name: rabbitmq
  rules:
  - alert: RabbitMQQueueDepth
    expr: rabbitmq_queue_messages > 10000
    for: 5m
    labels:
      severity: warning
```

**Ключевые моменты:**
- Consumer lag - главная метрика для Kafka
- Queue depth - главная метрика для RabbitMQ
- Мониторьте disk space и memory
- Настройте алерты на UnderReplicatedPartitions (Kafka)

---

### Вопрос 10: Как обработать poison messages?

**Ответ:**

**Poison message** - сообщение, которое невозможно обработать и вызывает постоянные ошибки.

**RabbitMQ - Dead Letter Exchange:**
```python
# Настройка
channel.exchange_declare(exchange='dlx', exchange_type='direct')
channel.queue_declare(queue='failed_messages')
channel.queue_bind(exchange='dlx', queue='failed_messages', routing_key='failed')

# Основная очередь
channel.queue_declare(
    queue='tasks',
    arguments={
        'x-dead-letter-exchange': 'dlx',
        'x-dead-letter-routing-key': 'failed'
    }
)

# Обработка с retry counter
def callback(ch, method, properties, body):
    retry_count = properties.headers.get('x-retry-count', 0) if properties.headers else 0
    
    try:
        process_message(body)
        ch.basic_ack(delivery_tag=method.delivery_tag)
    except Exception as e:
        if retry_count < 3:
            # Переотправить с увеличенным счётчиком
            ch.basic_publish(
                exchange='',
                routing_key='tasks',
                body=body,
                properties=pika.BasicProperties(
                    headers={'x-retry-count': retry_count + 1}
                )
            )
            ch.basic_ack(delivery_tag=method.delivery_tag)
        else:
            # Отправить в DLQ
            ch.basic_nack(delivery_tag=method.delivery_tag, requeue=False)
```

**Kafka - отдельный topic для ошибок:**
```python
from confluent_kafka import Consumer, Producer

consumer = Consumer({
    'bootstrap.servers': 'localhost:9092',
    'group.id': 'mygroup',
    'auto.offset.reset': 'earliest',
    'enable.auto.commit': False
})

dlq_producer = Producer({'bootstrap.servers': 'localhost:9092'})

consumer.subscribe(['tasks'])

while True:
    msg = consumer.poll(1.0)
    if msg is None:
        continue
    
    try:
        process_message(msg.value())
        consumer.commit(msg)
    except Exception as e:
        # Отправить в DLQ
        dlq_producer.produce(
            topic='tasks.dlq',
            value=msg.value(),
            headers={'error': str(e), 'original_topic': msg.topic()}
        )
        dlq_producer.flush()
        consumer.commit(msg)
```

**Паттерн Retry Queue с exponential backoff:**
```
                    ┌──────────────┐
                    │ Main Queue   │
                    └───────┬──────┘
                            │ fail
                            ▼
                    ┌──────────────┐
                    │ Retry 1 (1s) │
                    └───────┬──────┘
                            │ fail
                            ▼
                    ┌──────────────┐
                    │ Retry 2 (5s) │
                    └───────┬──────┘
                            │ fail
                            ▼
                    ┌──────────────┐
                    │ Retry 3 (30s)│
                    └───────┬──────┘
                            │ fail
                            ▼
                    ┌──────────────┐
                    │ Dead Letter  │
                    │    Queue     │
                    └──────────────┘
```

**Обработка DLQ:**
```python
# Инструмент для просмотра и переигрывания
def replay_dlq_messages(source_queue, target_queue, filter_func=None):
    # Читаем из DLQ
    for msg in get_messages(source_queue):
        if filter_func is None or filter_func(msg):
            # Переотправляем в основную очередь
            publish_message(target_queue, msg)
            # Помечаем как обработанное в DLQ
            ack_message(msg)
```

**Ключевые моменты:**
- Всегда настраивайте DLQ
- Логируйте причину ошибки
- Имейте инструмент для анализа и replay DLQ
- Используйте exponential backoff для retry
- Устанавливайте максимальное количество попыток

---

## Бэкапирование и восстановление Kafka

### Вопрос 11: Как организовать бэкапирование Kafka?

**Ответ:**

**Что нужно бэкапить:**

```
┌─────────────────────────────────────────────────────────────────┐
│                    Kafka Backup Components                       │
│                                                                  │
│  1. Данные топиков (log segments):                              │
│     /var/lib/kafka/data/<topic>-<partition>/                    │
│     ├── 00000000000000000000.log                                │
│     ├── 00000000000000000000.index                              │
│     ├── 00000000000000000000.timeindex                          │
│     └── ...                                                      │
│                                                                  │
│  2. Метаданные ZooKeeper/KRaft:                                 │
│     - Конфигурации топиков                                      │
│     - ACL                                                       │
│     - Consumer offsets                                          │
│     - Cluster metadata                                          │
│                                                                  │
│  3. Конфигурация:                                               │
│     /etc/kafka/server.properties                                │
│     /etc/kafka/zookeeper.properties                             │
└─────────────────────────────────────────────────────────────────┘
```

**Стратегии бэкапирования:**

| Стратегия | Описание | RPO | Сложность |
|-----------|----------|-----|-----------|
| **MirrorMaker 2** | Репликация в другой кластер | Минуты | Средняя |
| **Log segments copy** | Копирование файлов данных | Часы | Низкая |
| **Consumer-based** | Вычитывание и сохранение | Зависит | Высокая |
| **Confluent Replicator** | Enterprise решение | Минуты | Низкая |

---

### Вопрос 12: Как использовать MirrorMaker 2 для бэкапирования?

**Ответ:**

**MirrorMaker 2** — официальный инструмент репликации Kafka (на базе Kafka Connect).

**Архитектура:**
```
┌─────────────────────────────────────────────────────────────────┐
│                    MirrorMaker 2 Architecture                    │
│                                                                  │
│  Source Cluster                    Target Cluster (Backup)      │
│  ┌─────────────────┐              ┌─────────────────┐          │
│  │   Broker 1      │              │   Broker 1      │          │
│  │   Broker 2      │              │   Broker 2      │          │
│  │   Broker 3      │              │   Broker 3      │          │
│  │                 │              │                 │          │
│  │  orders         │──────────────│  source.orders  │          │
│  │  payments       │  MirrorMaker │  source.payments│          │
│  │  users          │      2       │  source.users   │          │
│  └─────────────────┘              └─────────────────┘          │
│                                                                  │
│  Что реплицируется:                                             │
│  ✓ Сообщения                                                    │
│  ✓ Consumer offsets                                             │
│  ✓ Topic configurations                                         │
│  ✓ ACLs (опционально)                                          │
└─────────────────────────────────────────────────────────────────┘
```

**Конфигурация MirrorMaker 2:**

```properties
# mm2.properties

# Кластеры
clusters = source, target
source.bootstrap.servers = kafka-source-1:9092,kafka-source-2:9092
target.bootstrap.servers = kafka-backup-1:9092,kafka-backup-2:9092

# Репликация source -> target
source->target.enabled = true
source->target.topics = orders, payments, users, .*-events
# Или все топики: source->target.topics = .*

# Исключить системные топики
source->target.topics.exclude = __consumer_offsets, __transaction_state, connect-.*

# Репликация конфигураций топиков
sync.topic.configs.enabled = true
sync.topic.acls.enabled = true

# Репликация consumer offsets (для failover)
source->target.emit.checkpoints.enabled = true
source->target.emit.heartbeats.enabled = true
checkpoints.topic.replication.factor = 3
heartbeats.topic.replication.factor = 3

# Replication factor для реплицированных топиков
replication.factor = 3

# Настройки производительности
tasks.max = 4
offset.lag.max = 100

# Refresh интервалы
refresh.topics.interval.seconds = 60
refresh.groups.interval.seconds = 60
```

**Запуск MirrorMaker 2:**

```bash
# Standalone mode
connect-mirror-maker.sh mm2.properties

# Distributed mode (как Kafka Connect)
# 1. Запустить Kafka Connect кластер
# 2. Добавить MirrorMaker connectors через REST API

curl -X POST http://connect:8083/connectors \
  -H "Content-Type: application/json" \
  -d '{
    "name": "mirror-source-to-target",
    "config": {
      "connector.class": "org.apache.kafka.connect.mirror.MirrorSourceConnector",
      "source.cluster.alias": "source",
      "target.cluster.alias": "target",
      "source.cluster.bootstrap.servers": "kafka-source:9092",
      "target.cluster.bootstrap.servers": "kafka-backup:9092",
      "topics": "orders,payments,users",
      "tasks.max": "4"
    }
  }'
```

**Docker Compose для MirrorMaker 2:**

```yaml
version: '3.8'

services:
  mirrormaker:
    image: apache/kafka:3.6.0
    command: >
      /opt/kafka/bin/connect-mirror-maker.sh 
      /opt/kafka/config/mm2.properties
    volumes:
      - ./mm2.properties:/opt/kafka/config/mm2.properties
    environment:
      KAFKA_HEAP_OPTS: "-Xms512m -Xmx2g"
    depends_on:
      - kafka-source
      - kafka-backup
```

**Мониторинг MirrorMaker 2:**

```bash
# Проверка лага репликации
kafka-consumer-groups.sh \
    --bootstrap-server kafka-backup:9092 \
    --describe \
    --group mirrormaker2-cluster

# Метрики (JMX/Prometheus)
# kafka.connect.mirror:type=MirrorSourceConnector
# - record-count
# - replication-latency-ms-avg
# - record-age-ms-avg

# Проверка heartbeats
kafka-console-consumer.sh \
    --bootstrap-server kafka-backup:9092 \
    --topic heartbeats \
    --from-beginning
```

---

### Вопрос 13: Как делать бэкап через копирование log segments?

**Ответ:**

**Простой способ** — копирование файлов данных.

**1. Определение директорий:**
```bash
# В server.properties
log.dirs=/var/lib/kafka/data

# Структура
/var/lib/kafka/data/
├── orders-0/
│   ├── 00000000000000000000.log
│   ├── 00000000000000000000.index
│   ├── 00000000000000000000.timeindex
│   └── leader-epoch-checkpoint
├── orders-1/
├── payments-0/
├── __consumer_offsets-0/
└── ...
```

**2. Скрипт бэкапа:**

```bash
#!/bin/bash
# kafka-backup.sh

KAFKA_DATA_DIR="/var/lib/kafka/data"
BACKUP_DIR="/backup/kafka"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_PATH="${BACKUP_DIR}/${DATE}"

# Создать директорию бэкапа
mkdir -p "${BACKUP_PATH}"

# Список топиков для бэкапа (исключить системные)
TOPICS=$(ls -d ${KAFKA_DATA_DIR}/*-* | grep -v __consumer_offsets | grep -v __transaction)

for topic_partition in ${TOPICS}; do
    topic_name=$(basename ${topic_partition})
    echo "Backing up: ${topic_name}"
    
    # Копирование с сохранением атрибутов
    rsync -av --progress \
        "${topic_partition}/" \
        "${BACKUP_PATH}/${topic_name}/"
done

# Бэкап конфигурации
cp -r /etc/kafka "${BACKUP_PATH}/config"

# Сжатие
cd "${BACKUP_DIR}"
tar -czvf "kafka-backup-${DATE}.tar.gz" "${DATE}"
rm -rf "${DATE}"

# Удаление старых бэкапов (старше 7 дней)
find "${BACKUP_DIR}" -name "*.tar.gz" -mtime +7 -delete

echo "Backup completed: kafka-backup-${DATE}.tar.gz"
```

**3. Бэкап в S3/MinIO:**

```bash
#!/bin/bash
# kafka-backup-s3.sh

KAFKA_DATA_DIR="/var/lib/kafka/data"
S3_BUCKET="s3://kafka-backups"
DATE=$(date +%Y%m%d_%H%M%S)

# Для каждого топика
for topic_dir in $(ls -d ${KAFKA_DATA_DIR}/*-* | grep -v __ ); do
    topic=$(basename ${topic_dir})
    
    # Синхронизация в S3
    aws s3 sync "${topic_dir}" "${S3_BUCKET}/${DATE}/${topic}/" \
        --exclude "*.tmp" \
        --exclude "*.deleted"
done

# Бэкап конфигурации
aws s3 cp /etc/kafka/server.properties "${S3_BUCKET}/${DATE}/config/"

echo "Backup completed to ${S3_BUCKET}/${DATE}"
```

**4. Использование BorgBackup:**

```bash
#!/bin/bash
# kafka-backup-borg.sh

export BORG_REPO="/backup/kafka-borg"
export BORG_PASSPHRASE="your-passphrase"

# Инициализация (первый раз)
# borg init --encryption=repokey ${BORG_REPO}

# Создание бэкапа
borg create \
    --verbose \
    --stats \
    --compression zstd,3 \
    --exclude '/var/lib/kafka/data/__*' \
    "${BORG_REPO}::kafka-{now}" \
    /var/lib/kafka/data \
    /etc/kafka

# Retention
borg prune \
    --keep-hourly 24 \
    --keep-daily 7 \
    --keep-weekly 4 \
    ${BORG_REPO}
```

**Важно:** При копировании log segments нужно учитывать:
- Бэкап при остановленном брокере или низкой нагрузке
- Консистентность данных (active segments могут меняться)
- Consumer offsets бэкапятся отдельно

---

### Вопрос 14: Как экспортировать данные из топиков для бэкапа?

**Ответ:**

**Consumer-based backup** — вычитывание сообщений и сохранение.

**1. kafka-console-consumer:**

```bash
# Экспорт в файл
kafka-console-consumer.sh \
    --bootstrap-server kafka:9092 \
    --topic orders \
    --from-beginning \
    --timeout-ms 30000 \
    --property print.key=true \
    --property print.timestamp=true \
    > orders-backup-$(date +%Y%m%d).txt

# Формат: timestamp\tkey\tvalue
```

**2. kafkacat/kcat (быстрее):**

```bash
# Экспорт в JSON
kcat -b kafka:9092 \
    -t orders \
    -C \
    -e \
    -f '{"timestamp":%T,"key":"%k","value":%s}\n' \
    > orders-backup.json

# С метаданными
kcat -b kafka:9092 \
    -t orders \
    -C \
    -e \
    -J \
    > orders-backup-full.json

# Экспорт нескольких топиков
for topic in orders payments users; do
    kcat -b kafka:9092 -t $topic -C -e -J > ${topic}-backup.json
done
```

**3. Python скрипт с Avro:**

```python
#!/usr/bin/env python3
# kafka-backup.py

from kafka import KafkaConsumer
from confluent_kafka import Consumer
from confluent_kafka.avro import AvroConsumer
import json
import gzip
from datetime import datetime

def backup_topic(topic, bootstrap_servers, output_file, schema_registry=None):
    """Бэкап топика в файл"""
    
    if schema_registry:
        # Для Avro
        consumer = AvroConsumer({
            'bootstrap.servers': bootstrap_servers,
            'group.id': f'backup-{topic}-{datetime.now().timestamp()}',
            'auto.offset.reset': 'earliest',
            'schema.registry.url': schema_registry
        })
    else:
        consumer = Consumer({
            'bootstrap.servers': bootstrap_servers,
            'group.id': f'backup-{topic}-{datetime.now().timestamp()}',
            'auto.offset.reset': 'earliest'
        })
    
    consumer.subscribe([topic])
    
    with gzip.open(output_file, 'wt') as f:
        count = 0
        empty_polls = 0
        
        while empty_polls < 10:
            msg = consumer.poll(1.0)
            
            if msg is None:
                empty_polls += 1
                continue
            
            if msg.error():
                print(f"Error: {msg.error()}")
                continue
            
            empty_polls = 0
            
            record = {
                'topic': msg.topic(),
                'partition': msg.partition(),
                'offset': msg.offset(),
                'timestamp': msg.timestamp()[1],
                'key': msg.key().decode('utf-8') if msg.key() else None,
                'value': msg.value() if isinstance(msg.value(), dict) 
                         else json.loads(msg.value().decode('utf-8'))
            }
            
            f.write(json.dumps(record) + '\n')
            count += 1
            
            if count % 10000 == 0:
                print(f"Exported {count} messages")
    
    consumer.close()
    print(f"Backup completed: {count} messages to {output_file}")

# Использование
backup_topic(
    topic='orders',
    bootstrap_servers='kafka:9092',
    output_file=f'orders-backup-{datetime.now().strftime("%Y%m%d")}.json.gz',
    schema_registry='http://schema-registry:8081'  # опционально
)
```

**4. Kafka Connect для бэкапа в S3:**

```json
{
  "name": "s3-backup-connector",
  "config": {
    "connector.class": "io.confluent.connect.s3.S3SinkConnector",
    "tasks.max": "4",
    "topics": "orders,payments,users",
    "s3.bucket.name": "kafka-backups",
    "s3.region": "us-east-1",
    "storage.class": "io.confluent.connect.s3.storage.S3Storage",
    "format.class": "io.confluent.connect.s3.format.json.JsonFormat",
    "partitioner.class": "io.confluent.connect.storage.partitioner.TimeBasedPartitioner",
    "path.format": "'year'=YYYY/'month'=MM/'day'=dd/'hour'=HH",
    "partition.duration.ms": "3600000",
    "rotate.interval.ms": "600000",
    "flush.size": "10000",
    "timezone": "UTC"
  }
}
```

---

### Вопрос 15: Как восстановить Kafka из бэкапа?

**Ответ:**

**1. Восстановление из MirrorMaker 2 (failover):**

```bash
# На backup кластере топики имеют префикс source.*
# Нужно переключить клиентов на backup кластер

# Проверка consumer offsets (синхронизированы через checkpoints)
kafka-consumer-groups.sh \
    --bootstrap-server kafka-backup:9092 \
    --describe \
    --group my-consumer-group

# Опция 1: Клиенты подключаются к source.* топикам
# bootstrap.servers=kafka-backup:9092
# topics=source.orders

# Опция 2: Переименовать топики (ReplicatorTool)
# Или создать alias через Kafka Streams
```

**2. Восстановление из log segments:**

```bash
#!/bin/bash
# kafka-restore.sh

BACKUP_FILE="kafka-backup-20240115.tar.gz"
KAFKA_DATA_DIR="/var/lib/kafka/data"
RESTORE_TOPICS="orders payments users"

# Остановить Kafka брокер
systemctl stop kafka

# Распаковать бэкап
tar -xzf ${BACKUP_FILE} -C /tmp/kafka-restore

# Восстановить выбранные топики
for topic in ${RESTORE_TOPICS}; do
    # Удалить существующие данные топика
    rm -rf ${KAFKA_DATA_DIR}/${topic}-*
    
    # Скопировать из бэкапа
    cp -r /tmp/kafka-restore/*/${topic}-* ${KAFKA_DATA_DIR}/
done

# Восстановить конфигурацию (опционально)
# cp /tmp/kafka-restore/*/config/* /etc/kafka/

# Исправить права
chown -R kafka:kafka ${KAFKA_DATA_DIR}

# Запустить Kafka
systemctl start kafka

# Дождаться восстановления
sleep 30

# Проверить топики
kafka-topics.sh --bootstrap-server localhost:9092 --list
kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic orders

# Очистка
rm -rf /tmp/kafka-restore
```

**3. Восстановление из JSON/export файлов:**

```python
#!/usr/bin/env python3
# kafka-restore.py

from kafka import KafkaProducer
import json
import gzip

def restore_topic(input_file, bootstrap_servers, target_topic=None):
    """Восстановление топика из файла бэкапа"""
    
    producer = KafkaProducer(
        bootstrap_servers=bootstrap_servers,
        key_serializer=lambda k: k.encode('utf-8') if k else None,
        value_serializer=lambda v: json.dumps(v).encode('utf-8'),
        acks='all',
        retries=3
    )
    
    count = 0
    open_func = gzip.open if input_file.endswith('.gz') else open
    
    with open_func(input_file, 'rt') as f:
        for line in f:
            record = json.loads(line.strip())
            
            topic = target_topic or record.get('topic')
            key = record.get('key')
            value = record.get('value')
            
            producer.send(topic, key=key, value=value)
            count += 1
            
            if count % 10000 == 0:
                producer.flush()
                print(f"Restored {count} messages")
    
    producer.flush()
    producer.close()
    print(f"Restore completed: {count} messages to {topic}")

# Использование
restore_topic(
    input_file='orders-backup-20240115.json.gz',
    bootstrap_servers='kafka:9092',
    target_topic='orders'  # или None чтобы использовать оригинальный
)
```

**4. Восстановление consumer offsets:**

```bash
# Экспорт offsets из backup кластера
kafka-consumer-groups.sh \
    --bootstrap-server kafka-backup:9092 \
    --group my-consumer-group \
    --describe \
    --all-groups \
    > consumer-offsets.txt

# Сброс offsets на production кластере
kafka-consumer-groups.sh \
    --bootstrap-server kafka-prod:9092 \
    --group my-consumer-group \
    --topic orders \
    --reset-offsets \
    --to-offset 1000000 \
    --execute

# Или к определённому времени
kafka-consumer-groups.sh \
    --bootstrap-server kafka-prod:9092 \
    --group my-consumer-group \
    --all-topics \
    --reset-offsets \
    --to-datetime 2024-01-15T00:00:00.000 \
    --execute
```

**5. Restore script для S3:**

```bash
#!/bin/bash
# kafka-restore-s3.sh

S3_BUCKET="s3://kafka-backups"
BACKUP_DATE="20240115"
KAFKA_DATA_DIR="/var/lib/kafka/data"
TOPICS="orders payments users"

# Остановить Kafka
systemctl stop kafka

for topic in ${TOPICS}; do
    echo "Restoring ${topic}..."
    
    # Удалить существующие данные
    rm -rf ${KAFKA_DATA_DIR}/${topic}-*
    
    # Скачать из S3
    aws s3 sync "${S3_BUCKET}/${BACKUP_DATE}/${topic}-0" "${KAFKA_DATA_DIR}/${topic}-0/"
    aws s3 sync "${S3_BUCKET}/${BACKUP_DATE}/${topic}-1" "${KAFKA_DATA_DIR}/${topic}-1/"
    # ... для всех партиций
done

# Права
chown -R kafka:kafka ${KAFKA_DATA_DIR}

# Запустить Kafka
systemctl start kafka
```

---

### Вопрос 16: Какие best practices для бэкапирования Kafka?

**Ответ:**

**1. Стратегия бэкапирования:**

| Сценарий | Рекомендация |
|----------|--------------|
| DR (Disaster Recovery) | MirrorMaker 2 в другой DC |
| Архивирование | Kafka Connect → S3 |
| Point-in-time restore | Log segments + consumer offsets |
| Compliance | Kafka Connect → cold storage |

**2. Checklist:**

```
□ Определить RPO/RTO
□ Выбрать стратегию бэкапирования
□ Настроить мониторинг лага репликации
□ Регулярно тестировать восстановление
□ Бэкапить:
  □ Данные топиков
  □ Consumer offsets
  □ Конфигурации топиков
  □ ACL
  □ Schema Registry (если используется)
□ Документировать процедуру восстановления
```

**3. Мониторинг бэкапов:**

```yaml
# Prometheus alerts
groups:
- name: kafka-backup
  rules:
  - alert: KafkaMirrorMakerLagHigh
    expr: kafka_consumer_group_lag{group=~"mirrormaker.*"} > 10000
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "MirrorMaker lag is high"
      
  - alert: KafkaBackupJobFailed
    expr: backup_job_last_success_timestamp < (time() - 86400)
    for: 1h
    labels:
      severity: critical
    annotations:
      summary: "Kafka backup hasn't run in 24 hours"
```

**4. Retention vs Backup:**

```properties
# Не путать retention с backup!

# Retention - как долго хранить в Kafka
log.retention.hours=168  # 7 дней
log.retention.bytes=-1

# Это НЕ бэкап! После retention данные удаляются.
# Бэкап нужен для:
# - DR (кластер недоступен)
# - Случайное удаление топика
# - Compliance/audit
# - Миграция
```

**Ключевые моменты:**
- MirrorMaker 2 — лучший вариант для DR
- Регулярно тестируйте restore процедуру
- Бэкапьте Schema Registry отдельно
- Consumer offsets критичны для восстановления
- Мониторьте лаг репликации


