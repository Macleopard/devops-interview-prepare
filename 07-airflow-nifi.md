# Apache Airflow и NiFi - Вопросы для собеседования

## Apache Airflow

### Вопрос 1: Объясните архитектуру Apache Airflow

**Ответ:**

**Apache Airflow** - платформа для программирования, планирования и мониторинга workflows.

```
┌─────────────────────────────────────────────────────────────┐
│                       Airflow                                │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    Web Server                        │   │
│  │                  (Flask UI)                          │   │
│  └──────────────────────────┬──────────────────────────┘   │
│                              │                               │
│  ┌──────────────────────────┴──────────────────────────┐   │
│  │                    Scheduler                         │   │
│  │     (парсит DAGs, планирует tasks)                   │   │
│  └──────────────────────────┬──────────────────────────┘   │
│                              │                               │
│              ┌───────────────┼───────────────┐              │
│              ▼               ▼               ▼              │
│        ┌─────────┐    ┌─────────┐    ┌─────────┐          │
│        │ Worker 1│    │ Worker 2│    │ Worker 3│          │
│        │(Celery/ │    │(Celery/ │    │(Celery/ │          │
│        │ K8s)    │    │ K8s)    │    │ K8s)    │          │
│        └─────────┘    └─────────┘    └─────────┘          │
│                                                              │
│  ┌─────────────┐                    ┌─────────────────┐    │
│  │  Metadata   │                    │  Message Broker │    │
│  │  Database   │                    │  (Redis/RabbitMQ)│   │
│  │ (PostgreSQL)│                    └─────────────────┘    │
│  └─────────────┘                                            │
└─────────────────────────────────────────────────────────────┘
```

**Компоненты:**

**1. Scheduler:**
- Мониторит DAG директорию
- Планирует задачи согласно расписанию
- Отправляет задачи на выполнение

**2. Web Server:**
- UI для мониторинга
- REST API
- Управление DAGs

**3. Executor:**
- `SequentialExecutor` - последовательно, для dev
- `LocalExecutor` - параллельно на одной машине
- `CeleryExecutor` - распределённый через Celery
- `KubernetesExecutor` - pod для каждой задачи

**4. Workers:**
- Выполняют задачи
- При CeleryExecutor - отдельные процессы

**5. Metadata Database:**
- Хранит состояние DAGs и tasks
- PostgreSQL или MySQL для production

**6. Message Broker:**
- Redis или RabbitMQ
- Для CeleryExecutor

**Ключевые концепции:**
- **DAG** - Directed Acyclic Graph (workflow)
- **Task** - единица работы
- **Operator** - шаблон для задачи
- **XCom** - обмен данными между задачами

**Ключевые моменты:**
- Scheduler - критический компонент (можно HA)
- Metadata DB - single point of truth
- Workers масштабируются горизонтально

---

### Вопрос 2: Как написать DAG в Airflow?

**Ответ:**

**Базовая структура DAG:**
```python
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.operators.bash import BashOperator

# Default arguments для всех tasks
default_args = {
    'owner': 'airflow',
    'depends_on_past': False,
    'email': ['alerts@example.com'],
    'email_on_failure': True,
    'email_on_retry': False,
    'retries': 3,
    'retry_delay': timedelta(minutes=5),
}

# Определение DAG
with DAG(
    dag_id='my_data_pipeline',
    default_args=default_args,
    description='ETL pipeline example',
    schedule_interval='0 6 * * *',  # Каждый день в 6:00
    start_date=datetime(2024, 1, 1),
    catchup=False,
    tags=['etl', 'production'],
) as dag:

    # Task 1: Extract
    def extract_data(**context):
        # context содержит информацию о запуске
        execution_date = context['execution_date']
        print(f"Extracting data for {execution_date}")
        data = {'records': 100}
        return data  # Возвращаемое значение сохраняется в XCom

    extract = PythonOperator(
        task_id='extract',
        python_callable=extract_data,
    )

    # Task 2: Transform
    def transform_data(**context):
        # Получение данных из предыдущей задачи
        ti = context['task_instance']
        data = ti.xcom_pull(task_ids='extract')
        print(f"Transforming {data['records']} records")
        return {'processed': data['records'] * 2}

    transform = PythonOperator(
        task_id='transform',
        python_callable=transform_data,
    )

    # Task 3: Load (Bash)
    load = BashOperator(
        task_id='load',
        bash_command='echo "Loading data to warehouse"',
    )

    # Task 4: Notify
    notify = BashOperator(
        task_id='notify',
        bash_command='echo "Pipeline completed"',
        trigger_rule='all_done',  # Выполнится даже при ошибках
    )

    # Зависимости
    extract >> transform >> load >> notify
```

**TaskFlow API (Airflow 2.0+):**
```python
from airflow.decorators import dag, task
from datetime import datetime

@dag(
    dag_id='taskflow_example',
    schedule_interval='@daily',
    start_date=datetime(2024, 1, 1),
    catchup=False,
)
def my_dag():

    @task
    def extract():
        return {'records': [1, 2, 3]}

    @task
    def transform(data: dict):
        return {'processed': [x * 2 for x in data['records']]}

    @task
    def load(data: dict):
        print(f"Loading {data}")

    # Автоматические зависимости через передачу данных
    raw_data = extract()
    transformed = transform(raw_data)
    load(transformed)

# Инстанциирование DAG
dag_instance = my_dag()
```

**Популярные операторы:**
```python
from airflow.operators.python import PythonOperator, BranchPythonOperator
from airflow.operators.bash import BashOperator
from airflow.operators.email import EmailOperator
from airflow.operators.dummy import DummyOperator
from airflow.providers.postgres.operators.postgres import PostgresOperator
from airflow.providers.http.operators.http import SimpleHttpOperator
from airflow.providers.ssh.operators.ssh import SSHOperator

# SQL
run_sql = PostgresOperator(
    task_id='run_sql',
    postgres_conn_id='my_postgres',
    sql='SELECT * FROM table',
)

# HTTP
call_api = SimpleHttpOperator(
    task_id='call_api',
    http_conn_id='my_api',
    endpoint='/api/data',
    method='GET',
)

# Branch
def choose_branch(**context):
    if context['execution_date'].weekday() < 5:
        return 'weekday_task'
    return 'weekend_task'

branch = BranchPythonOperator(
    task_id='branch',
    python_callable=choose_branch,
)
```

**Trigger Rules:**
- `all_success` (default) - все upstream успешны
- `all_failed` - все upstream упали
- `all_done` - все upstream завершились
- `one_success` - хотя бы один успешен
- `one_failed` - хотя бы один упал
- `none_failed` - ни один не упал (skipped OK)

**Ключевые моменты:**
- Используйте TaskFlow API для нового кода
- XCom для небольших данных (< 48KB по умолчанию)
- Для больших данных - внешнее хранилище (S3, GCS)
- `catchup=False` чтобы не запускать все пропущенные runs

---

### Вопрос 3: Как администрировать Airflow в production?

**Ответ:**

**Установка через Docker Compose:**
```yaml
version: '3.8'

x-airflow-common:
  &airflow-common
  image: apache/airflow:2.7.0
  environment:
    &airflow-common-env
    AIRFLOW__CORE__EXECUTOR: CeleryExecutor
    AIRFLOW__DATABASE__SQL_ALCHEMY_CONN: postgresql+psycopg2://airflow:airflow@postgres/airflow
    AIRFLOW__CELERY__RESULT_BACKEND: db+postgresql://airflow:airflow@postgres/airflow
    AIRFLOW__CELERY__BROKER_URL: redis://:@redis:6379/0
    AIRFLOW__CORE__FERNET_KEY: ''
    AIRFLOW__CORE__DAGS_ARE_PAUSED_AT_CREATION: 'true'
    AIRFLOW__CORE__LOAD_EXAMPLES: 'false'
    AIRFLOW__API__AUTH_BACKENDS: 'airflow.api.auth.backend.basic_auth'
  volumes:
    - ./dags:/opt/airflow/dags
    - ./logs:/opt/airflow/logs
    - ./plugins:/opt/airflow/plugins

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_USER: airflow
      POSTGRES_PASSWORD: airflow
      POSTGRES_DB: airflow
    volumes:
      - postgres-db-volume:/var/lib/postgresql/data

  redis:
    image: redis:7

  airflow-webserver:
    <<: *airflow-common
    command: webserver
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD", "curl", "--fail", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 5
    depends_on:
      - postgres
      - redis

  airflow-scheduler:
    <<: *airflow-common
    command: scheduler
    healthcheck:
      test: ["CMD-SHELL", 'airflow jobs check --job-type SchedulerJob --hostname "$${HOSTNAME}"']
      interval: 30s
      timeout: 10s
      retries: 5

  airflow-worker:
    <<: *airflow-common
    command: celery worker
    healthcheck:
      test:
        - "CMD-SHELL"
        - 'celery --app airflow.executors.celery_executor.app inspect ping -d "celery@$${HOSTNAME}"'
      interval: 30s
      timeout: 10s
      retries: 5

  airflow-init:
    <<: *airflow-common
    entrypoint: /bin/bash
    command:
      - -c
      - |
        airflow db init
        airflow users create \
          --username admin \
          --password admin \
          --firstname Admin \
          --lastname User \
          --role Admin \
          --email admin@example.com

volumes:
  postgres-db-volume:
```

**Helm для Kubernetes:**
```bash
helm repo add apache-airflow https://airflow.apache.org
helm install airflow apache-airflow/airflow \
  --namespace airflow \
  --create-namespace \
  --set executor=KubernetesExecutor \
  --set postgresql.enabled=true \
  --set redis.enabled=false
```

**Важные конфигурации:**
```ini
# airflow.cfg или environment variables

# Core
[core]
executor = CeleryExecutor
parallelism = 32
dag_concurrency = 16
max_active_runs_per_dag = 16

# Scheduler
[scheduler]
parsing_processes = 2
min_file_process_interval = 30

# Celery
[celery]
worker_concurrency = 16

# Webserver
[webserver]
workers = 4
web_server_worker_timeout = 120
```

**CLI команды:**
```bash
# DAG управление
airflow dags list
airflow dags trigger my_dag
airflow dags pause my_dag
airflow dags unpause my_dag

# Task
airflow tasks test my_dag my_task 2024-01-01
airflow tasks run my_dag my_task 2024-01-01

# Database
airflow db init
airflow db upgrade

# Users
airflow users create --username admin --password admin --role Admin --email admin@example.com
airflow users list

# Connections
airflow connections add my_postgres \
  --conn-type postgres \
  --conn-host localhost \
  --conn-login user \
  --conn-password pass \
  --conn-port 5432 \
  --conn-schema mydb

# Variables
airflow variables set my_var my_value
airflow variables get my_var
```

**Мониторинг:**
```python
# StatsD для метрик
[metrics]
statsd_on = True
statsd_host = localhost
statsd_port = 8125
statsd_prefix = airflow

# Prometheus
# Используйте airflow-exporter
```

**Ключевые моменты:**
- CeleryExecutor для распределённого выполнения
- KubernetesExecutor для динамических ресурсов
- HA scheduler с Airflow 2.0+
- Мониторинг task duration и queue times

---

### Вопрос 4: Как обрабатывать ошибки и retry в Airflow?

**Ответ:**

**Retry configuration:**
```python
default_args = {
    'retries': 3,
    'retry_delay': timedelta(minutes=5),
    'retry_exponential_backoff': True,
    'max_retry_delay': timedelta(minutes=30),
}

# На уровне task
task = PythonOperator(
    task_id='my_task',
    python_callable=my_function,
    retries=5,
    retry_delay=timedelta(seconds=30),
)
```

**Callbacks:**
```python
def on_failure_callback(context):
    dag_id = context['dag'].dag_id
    task_id = context['task'].task_id
    execution_date = context['execution_date']
    exception = context['exception']
    
    # Отправить alert
    send_slack_alert(f"Task {task_id} in {dag_id} failed: {exception}")

def on_success_callback(context):
    print("Task succeeded!")

def on_retry_callback(context):
    print(f"Retrying task, attempt {context['ti'].try_number}")

with DAG(
    dag_id='error_handling_dag',
    on_failure_callback=on_failure_callback,  # DAG level
    default_args=default_args,
) as dag:

    task = PythonOperator(
        task_id='my_task',
        python_callable=my_function,
        on_failure_callback=on_failure_callback,  # Task level
        on_success_callback=on_success_callback,
        on_retry_callback=on_retry_callback,
    )
```

**SLA monitoring:**
```python
from airflow.models import DAG
from datetime import timedelta

with DAG(
    dag_id='sla_dag',
    sla_miss_callback=sla_miss_alert,
) as dag:

    task = PythonOperator(
        task_id='critical_task',
        python_callable=my_function,
        sla=timedelta(hours=2),  # Должен завершиться за 2 часа
    )
```

**Graceful failure с trigger_rule:**
```python
extract = PythonOperator(task_id='extract', ...)
transform = PythonOperator(task_id='transform', ...)
load = PythonOperator(task_id='load', ...)

# Всегда выполняется для cleanup
cleanup = PythonOperator(
    task_id='cleanup',
    python_callable=cleanup_function,
    trigger_rule='all_done',  # Независимо от статуса upstream
)

extract >> transform >> load >> cleanup
```

**Custom exception handling:**
```python
from airflow.exceptions import AirflowException, AirflowSkipException

def my_task(**context):
    try:
        result = call_api()
        if not result:
            raise AirflowSkipException("No data to process")
        return result
    except ConnectionError as e:
        raise AirflowException(f"API connection failed: {e}")
```

**Ключевые моменты:**
- Используйте callbacks для alerting
- `trigger_rule='all_done'` для cleanup tasks
- SLA для критичных по времени задач
- Exponential backoff для внешних API

---

## Apache NiFi

### Вопрос 5: Объясните архитектуру Apache NiFi

**Ответ:**

**Apache NiFi** - платформа для автоматизации потоков данных.

```
┌─────────────────────────────────────────────────────────────┐
│                        NiFi Node                             │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    Web Server                        │   │
│  │                   (UI & REST API)                    │   │
│  └──────────────────────────┬──────────────────────────┘   │
│                              │                               │
│  ┌──────────────────────────┴──────────────────────────┐   │
│  │                   Flow Controller                    │   │
│  │            (Управляет процессорами)                  │   │
│  └──────────────────────────┬──────────────────────────┘   │
│                              │                               │
│  ┌──────────────────────────┴──────────────────────────┐   │
│  │                     Processors                       │   │
│  │  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐   │   │
│  │  │GetFile │──│SplitText│──│EvaluateJ│──│PutKafka│   │   │
│  │  └────────┘  └────────┘  │sonPath  │  └────────┘   │   │
│  │                          └────────┘                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐    │
│  │ FlowFile    │  │ Provenance  │  │  Content        │    │
│  │ Repository  │  │ Repository  │  │  Repository     │    │
│  │(метаданные) │  │(история)    │  │  (данные)       │    │
│  └─────────────┘  └─────────────┘  └─────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

**Основные концепции:**

**1. FlowFile:**
- Единица данных в NiFi
- Атрибуты (метаданные) + контент (данные)
- Не изменяется, создаются новые версии

**2. Processor:**
- Компонент обработки данных
- Source, transformation, destination
- Более 300 встроенных процессоров

**3. Connection:**
- Связь между процессорами
- Queue для FlowFiles
- Backpressure настройки

**4. Process Group:**
- Группировка процессоров
- Повторное использование
- Input/Output ports

**5. Controller Services:**
- Общие ресурсы (DB connections, SSL contexts)
- Используются несколькими процессорами

**Repositories:**
- **FlowFile Repository** - атрибуты и состояние
- **Content Repository** - фактические данные
- **Provenance Repository** - история изменений

**Ключевые моменты:**
- Visual dataflow programming
- Back pressure и prioritization
- Data provenance для отслеживания
- Guaranteed delivery

---

### Вопрос 6: Как создать dataflow в NiFi?

**Ответ:**

**Типичный ETL flow:**
```
[GetFile] ──► [SplitRecord] ──► [EvaluateJsonPath] ──► [UpdateAttribute] ──► [PutDatabaseRecord]
                                                            │
                                                            ▼
                                                      [LogAttribute] (debug)
```

**Популярные процессоры:**

**Source:**
- `GetFile` - читать файлы
- `GetSFTP` - SFTP
- `ConsumeKafka` - Kafka consumer
- `ListenHTTP` - HTTP endpoint
- `QueryDatabaseTable` - SQL query

**Transform:**
- `SplitRecord` - разбить на записи
- `EvaluateJsonPath` - извлечь поля из JSON
- `JoltTransformJSON` - трансформация JSON
- `ConvertRecord` - конвертация форматов
- `UpdateAttribute` - изменить атрибуты
- `RouteOnAttribute` - маршрутизация

**Destination:**
- `PutFile` - записать файл
- `PutSFTP` - SFTP
- `PublishKafka` - Kafka producer
- `PutDatabaseRecord` - в базу данных
- `PutS3Object` - AWS S3

**Пример конфигурации через REST API:**
```bash
# Получить root process group
curl -X GET http://localhost:8080/nifi-api/flow/process-groups/root

# Создать процессор
curl -X POST http://localhost:8080/nifi-api/process-groups/{id}/processors \
  -H 'Content-Type: application/json' \
  -d '{
    "revision": {"version": 0},
    "component": {
      "type": "org.apache.nifi.processors.standard.GetFile",
      "name": "Get Input Files",
      "config": {
        "properties": {
          "Input Directory": "/data/input",
          "File Filter": ".*\\.json"
        }
      }
    }
  }'

# Запустить процессор
curl -X PUT http://localhost:8080/nifi-api/processors/{id}/run-status \
  -H 'Content-Type: application/json' \
  -d '{"revision": {"version": 1}, "state": "RUNNING"}'
```

**Expression Language:**
```
# Атрибуты FlowFile
${filename}
${uuid}
${fileSize}

# Функции
${filename:substringBefore('.')}
${now():format('yyyy-MM-dd')}
${field1:equals('value'):ifElse('yes', 'no')}
```

**Record-based processing:**
```
Controller Services:
- JsonTreeReader
- JsonRecordSetWriter

Processor (ConvertRecord):
- Record Reader: JsonTreeReader
- Record Writer: JsonRecordSetWriter
```

**Ключевые моменты:**
- Используйте Record processors для структурированных данных
- Controller Services для переиспользования конфигураций
- Process Groups для модульности
- Expression Language для динамических значений

---

### Вопрос 7: Как настроить NiFi кластер?

**Ответ:**

**Архитектура кластера:**
```
                    ┌─────────────────┐
                    │   ZooKeeper     │
                    │    Cluster      │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
    ┌────▼────┐        ┌────▼────┐        ┌────▼────┐
    │  NiFi   │        │  NiFi   │        │  NiFi   │
    │ Node 1  │        │ Node 2  │        │ Node 3  │
    │(Primary)│        │         │        │         │
    └─────────┘        └─────────┘        └─────────┘
```

**nifi.properties для кластера:**
```properties
# Cluster settings
nifi.cluster.is.node=true
nifi.cluster.node.address=nifi-1.example.com
nifi.cluster.node.protocol.port=11443

# ZooKeeper
nifi.zookeeper.connect.string=zk1:2181,zk2:2181,zk3:2181
nifi.zookeeper.root.node=/nifi

# State management
nifi.state.management.embedded.zookeeper.start=false
nifi.state.management.provider.cluster=zk-provider

# Load balancing
nifi.cluster.load.balance.host=nifi-1.example.com
nifi.cluster.load.balance.port=6342
```

**state-management.xml:**
```xml
<cluster-provider>
    <id>zk-provider</id>
    <class>org.apache.nifi.controller.state.providers.zookeeper.ZooKeeperStateProvider</class>
    <property name="Connect String">zk1:2181,zk2:2181,zk3:2181</property>
    <property name="Root Node">/nifi</property>
</cluster-provider>
```

**Docker Compose кластер:**
```yaml
version: '3.8'
services:
  zookeeper:
    image: zookeeper:3.8
    ports:
      - "2181:2181"

  nifi-1:
    image: apache/nifi:1.23.0
    environment:
      - NIFI_CLUSTER_IS_NODE=true
      - NIFI_CLUSTER_NODE_PROTOCOL_PORT=11443
      - NIFI_ZK_CONNECT_STRING=zookeeper:2181
      - NIFI_ELECTION_MAX_WAIT=1 min
      - NIFI_WEB_HTTP_PORT=8080
    ports:
      - "8080:8080"
    depends_on:
      - zookeeper

  nifi-2:
    image: apache/nifi:1.23.0
    environment:
      - NIFI_CLUSTER_IS_NODE=true
      - NIFI_CLUSTER_NODE_PROTOCOL_PORT=11443
      - NIFI_ZK_CONNECT_STRING=zookeeper:2181
      - NIFI_ELECTION_MAX_WAIT=1 min
      - NIFI_WEB_HTTP_PORT=8080
    ports:
      - "8081:8080"
    depends_on:
      - zookeeper
```

**Load Distribution:**
- Primary Node - выполняет изолированные задачи
- Load Balanced connections - распределение данных

**Ключевые моменты:**
- Минимум 3 ноды для production
- ZooKeeper для координации
- Primary Node выбирается автоматически
- Все изменения реплицируются

---

### Вопрос 8: Сравните Airflow и NiFi

**Ответ:**

| Характеристика | Airflow | NiFi |
|----------------|---------|------|
| Тип | Batch orchestration | Data flow / Streaming |
| Интерфейс | Code (Python) | Visual (drag & drop) |
| Scheduling | Cron-based | Event-driven + scheduling |
| Data handling | Metadata только | Полный dataflow |
| Use case | ETL orchestration | Data routing & transformation |
| Latency | Минуты | Секунды/миллисекунды |
| Scaling | Workers | Кластер с load balancing |
| Provenance | Логи | Полная история данных |

**Когда Airflow:**
- Batch ETL pipelines
- Сложные зависимости между задачами
- Интеграция с ML workflows
- Когда нужен Python код
- Оркестрация Spark/Hadoop jobs

**Когда NiFi:**
- Real-time data routing
- IoT data ingestion
- Log aggregation
- Data transformation на лету
- Визуальное создание потоков
- Когда важна data provenance

**Совместное использование:**
```
[IoT Devices] ──► [NiFi] ──► [Kafka] ──► [Airflow] ──► [Data Warehouse]
                    │
                    └──► [Real-time Dashboard]

NiFi: сбор и маршрутизация данных в реальном времени
Airflow: batch обработка и загрузка в хранилище
```

**Пример архитектуры:**
```
                              ┌─────────────┐
                              │   Sensors   │
                              └──────┬──────┘
                                     │
                              ┌──────▼──────┐
                              │    NiFi     │
                              │ (ingest &   │
                              │  transform) │
                              └──────┬──────┘
                                     │
                    ┌────────────────┼────────────────┐
                    │                │                │
              ┌─────▼─────┐   ┌─────▼─────┐   ┌─────▼─────┐
              │   Kafka   │   │    S3     │   │ Real-time │
              │           │   │  (raw)    │   │ Alerts    │
              └─────┬─────┘   └─────┬─────┘   └───────────┘
                    │               │
              ┌─────▼───────────────▼─────┐
              │        Airflow            │
              │    (batch processing)     │
              └───────────────┬───────────┘
                              │
                    ┌─────────▼─────────┐
                    │   Data Warehouse  │
                    └───────────────────┘
```

**Ключевые моменты:**
- Airflow для оркестрации, NiFi для dataflow
- NiFi лучше для real-time, Airflow для batch
- Часто используются вместе
- Выбор зависит от latency requirements


