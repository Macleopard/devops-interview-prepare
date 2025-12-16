# Apache Airflow, NiFi и Spark - Вопросы для собеседования

## Apache Spark

### Вопрос 0.1: Объясните архитектуру Apache Spark

**Ответ:**

**Apache Spark** - распределённый движок для обработки больших данных.

```
┌─────────────────────────────────────────────────────────────────┐
│                     Spark Architecture                           │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Driver Program                         │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │              SparkContext                        │   │   │
│  │  │   - Создаёт RDD/DataFrame                       │   │   │
│  │  │   - Планирует задачи                            │   │   │
│  │  │   - Координирует executors                       │   │   │
│  │  └─────────────────────────┬───────────────────────┘   │   │
│  └─────────────────────────────┼───────────────────────────┘   │
│                                │                                 │
│  ┌─────────────────────────────▼───────────────────────────┐   │
│  │                    Cluster Manager                       │   │
│  │         (Standalone / YARN / Mesos / K8s)               │   │
│  └─────────────────────────────┬───────────────────────────┘   │
│                                │                                 │
│         ┌──────────────────────┼──────────────────────┐        │
│         │                      │                      │        │
│    ┌────▼────┐            ┌────▼────┐           ┌────▼────┐   │
│    │ Worker  │            │ Worker  │           │ Worker  │   │
│    │  Node   │            │  Node   │           │  Node   │   │
│    │┌───────┐│            │┌───────┐│           │┌───────┐│   │
│    ││Executor│            ││Executor│           ││Executor│   │
│    ││       ││            ││       ││           ││       ││   │
│    ││┌─────┐││            ││┌─────┐││           ││┌─────┐││   │
│    │││Task │││            │││Task │││           │││Task │││   │
│    ││├─────┤││            ││├─────┤││           ││├─────┤││   │
│    │││Task │││            │││Task │││           │││Task │││   │
│    ││└─────┘││            ││└─────┘││           ││└─────┘││   │
│    │└───────┘│            │└───────┘│           │└───────┘│   │
│    └─────────┘            └─────────┘           └─────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

**Компоненты:**

| Компонент | Описание |
|-----------|----------|
| **Driver** | Главный процесс, создаёт SparkContext |
| **SparkContext** | Точка входа, координирует вычисления |
| **Cluster Manager** | Управляет ресурсами кластера |
| **Worker Node** | Узел с compute ресурсами |
| **Executor** | JVM процесс на worker, выполняет tasks |
| **Task** | Единица работы на одной партиции |

**Абстракции данных:**
```
┌─────────────────────────────────────────────────────────────┐
│                    Spark Data Abstractions                   │
│                                                              │
│  Low-level:                                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  RDD (Resilient Distributed Dataset)                 │   │
│  │  - Неизменяемая распределённая коллекция            │   │
│  │  - Ленивые вычисления                               │   │
│  │  - Transformations + Actions                         │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  High-level (рекомендуется):                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  DataFrame                                           │   │
│  │  - Таблица с именованными колонками                 │   │
│  │  - SQL-like операции                                │   │
│  │  - Catalyst optimizer                                │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Dataset (Scala/Java)                               │   │
│  │  - Типизированный DataFrame                         │   │
│  │  - Compile-time type safety                         │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

**Режимы запуска:**
- **Local** - всё на одной машине (`local[*]`)
- **Standalone** - собственный кластер Spark
- **YARN** - на Hadoop кластере
- **Mesos** - Apache Mesos
- **Kubernetes** - в K8s кластере

---

### Вопрос 0.2: Как запустить Spark приложение?

**Ответ:**

**1. Local mode (разработка):**
```bash
# PySpark shell
pyspark --master local[4]

# Scala shell
spark-shell --master local[*]

# Submit приложения
spark-submit --master local[4] my_app.py
```

**2. Standalone cluster:**
```bash
# Запуск Master
$SPARK_HOME/sbin/start-master.sh

# Запуск Worker
$SPARK_HOME/sbin/start-worker.sh spark://master:7077

# Submit
spark-submit \
    --master spark://master:7077 \
    --deploy-mode cluster \
    --executor-memory 4G \
    --executor-cores 2 \
    --num-executors 10 \
    my_app.py
```

**3. YARN:**
```bash
spark-submit \
    --master yarn \
    --deploy-mode cluster \
    --queue production \
    --executor-memory 8G \
    --executor-cores 4 \
    --num-executors 20 \
    --conf spark.yarn.maxAppAttempts=2 \
    my_app.py
```

**4. Kubernetes:**
```bash
spark-submit \
    --master k8s://https://k8s-apiserver:6443 \
    --deploy-mode cluster \
    --name spark-app \
    --conf spark.kubernetes.container.image=spark:3.4.0 \
    --conf spark.kubernetes.namespace=spark \
    --conf spark.executor.instances=5 \
    --conf spark.executor.memory=4g \
    --conf spark.executor.cores=2 \
    local:///opt/spark/app/my_app.py
```

**Ключевые параметры:**

| Параметр | Описание |
|----------|----------|
| `--master` | URL кластера |
| `--deploy-mode` | client (driver локально) / cluster (driver на кластере) |
| `--executor-memory` | RAM для каждого executor |
| `--executor-cores` | CPU cores для executor |
| `--num-executors` | Количество executors |
| `--driver-memory` | RAM для driver |
| `--conf` | Дополнительные конфигурации |

---

### Вопрос 0.3: Напишите пример Spark приложения

**Ответ:**

**PySpark (Python):**
```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, sum, avg, count, when

# Создание SparkSession
spark = SparkSession.builder \
    .appName("SalesAnalysis") \
    .config("spark.sql.shuffle.partitions", "200") \
    .config("spark.executor.memory", "4g") \
    .getOrCreate()

# Чтение данных
df = spark.read \
    .option("header", "true") \
    .option("inferSchema", "true") \
    .csv("hdfs:///data/sales.csv")

# Альтернативно: Parquet, JSON, JDBC
# df = spark.read.parquet("s3a://bucket/sales.parquet")
# df = spark.read.json("data/*.json")
# df = spark.read.jdbc(url, table, properties)

# Показать схему
df.printSchema()

# Transformations (ленивые)
result = df \
    .filter(col("year") >= 2023) \
    .groupBy("region", "product") \
    .agg(
        sum("amount").alias("total_sales"),
        avg("amount").alias("avg_sale"),
        count("*").alias("num_transactions")
    ) \
    .orderBy(col("total_sales").desc())

# SQL альтернатива
df.createOrReplaceTempView("sales")
result_sql = spark.sql("""
    SELECT region, product,
           SUM(amount) as total_sales,
           AVG(amount) as avg_sale,
           COUNT(*) as num_transactions
    FROM sales
    WHERE year >= 2023
    GROUP BY region, product
    ORDER BY total_sales DESC
""")

# Action (запуск вычислений)
result.show(20)

# Запись результата
result.write \
    .mode("overwrite") \
    .partitionBy("region") \
    .parquet("hdfs:///output/sales_summary")

# Остановка
spark.stop()
```

**Scala:**
```scala
import org.apache.spark.sql.SparkSession
import org.apache.spark.sql.functions._

object SalesAnalysis {
  def main(args: Array[String]): Unit = {
    val spark = SparkSession.builder()
      .appName("SalesAnalysis")
      .getOrCreate()

    import spark.implicits._

    val df = spark.read
      .option("header", "true")
      .option("inferSchema", "true")
      .csv("hdfs:///data/sales.csv")

    val result = df
      .filter($"year" >= 2023)
      .groupBy("region", "product")
      .agg(
        sum("amount").as("total_sales"),
        avg("amount").as("avg_sale"),
        count("*").as("num_transactions")
      )
      .orderBy($"total_sales".desc)

    result.write
      .mode("overwrite")
      .parquet("hdfs:///output/sales_summary")

    spark.stop()
  }
}
```

**Streaming (Structured Streaming):**
```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import *

spark = SparkSession.builder \
    .appName("StreamingApp") \
    .getOrCreate()

# Чтение из Kafka
df = spark.readStream \
    .format("kafka") \
    .option("kafka.bootstrap.servers", "kafka:9092") \
    .option("subscribe", "events") \
    .option("startingOffsets", "latest") \
    .load()

# Парсинг JSON
parsed = df.select(
    from_json(col("value").cast("string"), schema).alias("data")
).select("data.*")

# Агрегация с окном
windowed = parsed \
    .withWatermark("timestamp", "10 minutes") \
    .groupBy(
        window(col("timestamp"), "5 minutes"),
        col("category")
    ) \
    .count()

# Запись в консоль (для отладки)
query = windowed.writeStream \
    .outputMode("update") \
    .format("console") \
    .start()

# Или в Kafka
query = windowed.writeStream \
    .format("kafka") \
    .option("kafka.bootstrap.servers", "kafka:9092") \
    .option("topic", "aggregated") \
    .option("checkpointLocation", "/checkpoint") \
    .start()

query.awaitTermination()
```

---

### Вопрос 0.4: Как оптимизировать Spark приложения?

**Ответ:**

**1. Partitioning:**
```python
# Проверить количество партиций
df.rdd.getNumPartitions()

# Увеличить партиции (для больших данных)
df = df.repartition(200)

# Уменьшить партиции (после фильтрации)
df = df.coalesce(50)

# Партиционирование по колонке
df = df.repartition(100, "date")
```

**2. Caching:**
```python
# Кэшировать в память
df.cache()  # или df.persist()

# С уровнем хранения
from pyspark import StorageLevel
df.persist(StorageLevel.MEMORY_AND_DISK)

# Освободить кэш
df.unpersist()

# Когда кэшировать:
# - Данные используются несколько раз
# - После дорогих трансформаций
```

**3. Broadcast Join:**
```python
from pyspark.sql.functions import broadcast

# Маленькую таблицу в broadcast
result = big_df.join(broadcast(small_df), "key")

# Порог автоматического broadcast
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", "100MB")
```

**4. Избегать Shuffle:**
```python
# Плохо: shuffle при groupBy
df.groupBy("key").count()

# Лучше: reduceByKey для RDD
rdd.reduceByKey(lambda a, b: a + b)

# Использовать партиционирование
df = df.repartition("key")
df.groupBy("key").count()  # Меньше shuffle
```

**5. Конфигурации:**
```python
spark.conf.set("spark.sql.shuffle.partitions", "200")  # Default 200
spark.conf.set("spark.sql.adaptive.enabled", "true")   # Adaptive Query Execution
spark.conf.set("spark.sql.adaptive.coalescePartitions.enabled", "true")
spark.conf.set("spark.serializer", "org.apache.spark.serializer.KryoSerializer")
```

**6. Memory Tuning:**
```
┌─────────────────────────────────────────────────────────────┐
│                    Executor Memory                           │
│  spark.executor.memory = 4g                                 │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Execution Memory (60%)                              │   │
│  │  - Shuffle, Join, Sort, Aggregation                  │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Storage Memory (40%)                                │   │
│  │  - Cache, Broadcast variables                        │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  User Memory (остаток)                               │   │
│  │  - UDF, custom objects                               │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Reserved (300MB)                                    │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

```bash
spark-submit \
    --executor-memory 8g \
    --conf spark.memory.fraction=0.6 \
    --conf spark.memory.storageFraction=0.5 \
    app.py
```

**7. Data Skew:**
```python
# Проблема: одна партиция намного больше других
# Решение 1: Salting
from pyspark.sql.functions import concat, lit, rand

df_salted = df.withColumn("salted_key", 
    concat(col("key"), lit("_"), (rand() * 10).cast("int")))

# Решение 2: Repartition
df = df.repartition(200, "key")

# Решение 3: Adaptive Query Execution
spark.conf.set("spark.sql.adaptive.skewJoin.enabled", "true")
```

**Мониторинг:**
```
Spark UI: http://driver:4040
- Jobs, Stages, Tasks
- Storage (cached RDDs)
- Environment (конфигурация)
- SQL (query plans)

History Server: http://master:18080
```

---

### Вопрос 0.5: Как интегрировать Spark с другими системами?

**Ответ:**

**1. HDFS:**
```python
df = spark.read.parquet("hdfs://namenode:9000/data/file.parquet")
df.write.parquet("hdfs://namenode:9000/output/")
```

**2. S3/MinIO:**
```python
spark = SparkSession.builder \
    .config("spark.hadoop.fs.s3a.endpoint", "http://minio:9000") \
    .config("spark.hadoop.fs.s3a.access.key", "minioadmin") \
    .config("spark.hadoop.fs.s3a.secret.key", "minioadmin") \
    .config("spark.hadoop.fs.s3a.path.style.access", "true") \
    .getOrCreate()

df = spark.read.parquet("s3a://bucket/data/")
df.write.parquet("s3a://bucket/output/")
```

**3. Kafka:**
```python
# Чтение
df = spark.read \
    .format("kafka") \
    .option("kafka.bootstrap.servers", "kafka:9092") \
    .option("subscribe", "topic") \
    .load()

# Запись
df.write \
    .format("kafka") \
    .option("kafka.bootstrap.servers", "kafka:9092") \
    .option("topic", "output-topic") \
    .save()
```

**4. PostgreSQL/MySQL:**
```python
# Чтение
df = spark.read \
    .format("jdbc") \
    .option("url", "jdbc:postgresql://host:5432/db") \
    .option("dbtable", "schema.table") \
    .option("user", "user") \
    .option("password", "pass") \
    .option("driver", "org.postgresql.Driver") \
    .load()

# Запись
df.write \
    .format("jdbc") \
    .option("url", "jdbc:postgresql://host:5432/db") \
    .option("dbtable", "output_table") \
    .option("user", "user") \
    .option("password", "pass") \
    .mode("overwrite") \
    .save()
```

**5. Hive:**
```python
spark = SparkSession.builder \
    .config("spark.sql.warehouse.dir", "/user/hive/warehouse") \
    .config("hive.metastore.uris", "thrift://hive-metastore:9083") \
    .enableHiveSupport() \
    .getOrCreate()

df = spark.sql("SELECT * FROM hive_db.table")
df.write.saveAsTable("hive_db.new_table")
```

**6. Delta Lake:**
```python
# pip install delta-spark
from delta import *

spark = SparkSession.builder \
    .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension") \
    .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog") \
    .getOrCreate()

# ACID транзакции
df.write.format("delta").save("/delta/table")

# Time travel
spark.read.format("delta").option("versionAsOf", 0).load("/delta/table")

# Upsert (merge)
deltaTable = DeltaTable.forPath(spark, "/delta/table")
deltaTable.alias("target").merge(
    updates.alias("source"),
    "target.id = source.id"
).whenMatchedUpdateAll().whenNotMatchedInsertAll().execute()
```

**Ключевые моменты:**
- DataFrame API предпочтительнее RDD
- Используйте Parquet/ORC вместо CSV/JSON
- Catalyst optimizer автоматически оптимизирует SQL
- Adaptive Query Execution в Spark 3.0+

---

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

### Вопрос 3.1: Архитектура Airflow: Bare Metal, Docker, Kubernetes

**Ответ:**

**1. BARE METAL (традиционная установка):**

```
┌─────────────────────────────────────────────────────────────────┐
│                     Bare Metal Architecture                      │
│                                                                  │
│  Server 1 (Master)           Server 2-N (Workers)               │
│  ┌─────────────────────┐     ┌─────────────────────┐           │
│  │ ┌─────────────────┐ │     │ ┌─────────────────┐ │           │
│  │ │   Web Server    │ │     │ │  Celery Worker  │ │           │
│  │ │   (Gunicorn)    │ │     │ │                 │ │           │
│  │ └─────────────────┘ │     │ └─────────────────┘ │           │
│  │ ┌─────────────────┐ │     │ ┌─────────────────┐ │           │
│  │ │   Scheduler     │ │     │ │  Celery Worker  │ │           │
│  │ │   (HA: 2+)      │ │     │ │                 │ │           │
│  │ └─────────────────┘ │     │ └─────────────────┘ │           │
│  └─────────────────────┘     └─────────────────────┘           │
│            │                           │                        │
│            └───────────┬───────────────┘                        │
│                        │                                        │
│  ┌─────────────────────┼─────────────────────┐                 │
│  │                     ▼                     │                 │
│  │  ┌─────────────┐  ┌─────────────┐       │                 │
│  │  │ PostgreSQL  │  │   Redis     │       │                 │
│  │  │ (metadata)  │  │  (broker)   │       │                 │
│  │  └─────────────┘  └─────────────┘       │                 │
│  │              Shared Storage              │                 │
│  │  ┌───────────────────────────────────┐  │                 │
│  │  │   NFS: /opt/airflow/dags          │  │                 │
│  │  │         /opt/airflow/logs         │  │                 │
│  │  └───────────────────────────────────┘  │                 │
│  └───────────────────────────────────────────┘                 │
└─────────────────────────────────────────────────────────────────┘
```

**Установка на Bare Metal:**
```bash
# 1. Создать пользователя
sudo useradd -m -s /bin/bash airflow
sudo mkdir -p /opt/airflow/{dags,logs,plugins}
sudo chown -R airflow:airflow /opt/airflow

# 2. Установить зависимости
sudo apt install python3-pip python3-venv libpq-dev

# 3. Virtual environment
sudo -u airflow python3 -m venv /opt/airflow/venv
source /opt/airflow/venv/bin/activate

# 4. Установить Airflow
pip install "apache-airflow[celery,postgres,redis]==2.7.0" \
    --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.7.0/constraints-3.10.txt"

# 5. Конфигурация
export AIRFLOW_HOME=/opt/airflow
cat > /opt/airflow/airflow.cfg << 'EOF'
[core]
dags_folder = /opt/airflow/dags
executor = CeleryExecutor
sql_alchemy_conn = postgresql+psycopg2://airflow:password@db-host:5432/airflow
load_examples = False

[celery]
broker_url = redis://redis-host:6379/0
result_backend = db+postgresql://airflow:password@db-host:5432/airflow
worker_concurrency = 16

[webserver]
web_server_host = 0.0.0.0
web_server_port = 8080
workers = 4

[scheduler]
max_threads = 4
EOF

# 6. Инициализация
airflow db init
airflow users create --username admin --password admin --role Admin --email admin@example.com
```

**Systemd services:**
```ini
# /etc/systemd/system/airflow-webserver.service
[Unit]
Description=Airflow Webserver
After=network.target postgresql.service redis.service
Wants=postgresql.service redis.service

[Service]
User=airflow
Group=airflow
Type=simple
Environment="AIRFLOW_HOME=/opt/airflow"
ExecStart=/opt/airflow/venv/bin/airflow webserver
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target

# /etc/systemd/system/airflow-scheduler.service
[Unit]
Description=Airflow Scheduler
After=network.target postgresql.service

[Service]
User=airflow
Group=airflow
Type=simple
Environment="AIRFLOW_HOME=/opt/airflow"
ExecStart=/opt/airflow/venv/bin/airflow scheduler
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target

# /etc/systemd/system/airflow-worker.service (на worker нодах)
[Unit]
Description=Airflow Celery Worker
After=network.target redis.service

[Service]
User=airflow
Group=airflow
Type=simple
Environment="AIRFLOW_HOME=/opt/airflow"
ExecStart=/opt/airflow/venv/bin/airflow celery worker
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
# Запуск
sudo systemctl daemon-reload
sudo systemctl enable airflow-webserver airflow-scheduler
sudo systemctl start airflow-webserver airflow-scheduler

# На worker нодах
sudo systemctl enable airflow-worker
sudo systemctl start airflow-worker
```

---

**2. DOCKER (Docker Compose):**

```
┌─────────────────────────────────────────────────────────────────┐
│                    Docker Compose Architecture                   │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Docker Host                           │   │
│  │                                                          │   │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐          │   │
│  │  │ webserver  │ │ scheduler  │ │ triggerer  │          │   │
│  │  │ :8080      │ │            │ │            │          │   │
│  │  └────────────┘ └────────────┘ └────────────┘          │   │
│  │                                                          │   │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐          │   │
│  │  │  worker-1  │ │  worker-2  │ │  worker-N  │          │   │
│  │  │            │ │            │ │            │          │   │
│  │  └────────────┘ └────────────┘ └────────────┘          │   │
│  │                                                          │   │
│  │  ┌────────────┐ ┌────────────┐                         │   │
│  │  │ postgresql │ │   redis    │                         │   │
│  │  │ :5432      │ │   :6379    │                         │   │
│  │  └────────────┘ └────────────┘                         │   │
│  │                                                          │   │
│  │  Volumes:                                                │   │
│  │  - ./dags:/opt/airflow/dags                             │   │
│  │  - ./logs:/opt/airflow/logs                             │   │
│  │  - ./plugins:/opt/airflow/plugins                       │   │
│  │  - postgres-data:/var/lib/postgresql/data               │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

**Production Docker Compose:**
```yaml
version: '3.8'

x-airflow-common: &airflow-common
  image: apache/airflow:2.7.0
  environment: &airflow-common-env
    AIRFLOW__CORE__EXECUTOR: CeleryExecutor
    AIRFLOW__DATABASE__SQL_ALCHEMY_CONN: postgresql+psycopg2://airflow:airflow@postgres/airflow
    AIRFLOW__CELERY__RESULT_BACKEND: db+postgresql://airflow:airflow@postgres/airflow
    AIRFLOW__CELERY__BROKER_URL: redis://:@redis:6379/0
    AIRFLOW__CORE__FERNET_KEY: '${FERNET_KEY}'
    AIRFLOW__WEBSERVER__SECRET_KEY: '${SECRET_KEY}'
    AIRFLOW__CORE__DAGS_ARE_PAUSED_AT_CREATION: 'true'
    AIRFLOW__CORE__LOAD_EXAMPLES: 'false'
    # Logging
    AIRFLOW__LOGGING__REMOTE_LOGGING: 'true'
    AIRFLOW__LOGGING__REMOTE_BASE_LOG_FOLDER: 's3://airflow-logs'
    AIRFLOW__LOGGING__REMOTE_LOG_CONN_ID: 'aws_default'
    # Security
    AIRFLOW__WEBSERVER__EXPOSE_CONFIG: 'false'
    AIRFLOW__API__AUTH_BACKENDS: 'airflow.api.auth.backend.session'
  volumes:
    - ./dags:/opt/airflow/dags
    - ./logs:/opt/airflow/logs
    - ./plugins:/opt/airflow/plugins
    - ./config/airflow.cfg:/opt/airflow/airflow.cfg
  user: "${AIRFLOW_UID:-50000}:0"
  depends_on: &airflow-common-depends-on
    redis:
      condition: service_healthy
    postgres:
      condition: service_healthy

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_USER: airflow
      POSTGRES_PASSWORD: airflow
      POSTGRES_DB: airflow
    volumes:
      - postgres-db-volume:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "airflow"]
      interval: 10s
      retries: 5
    restart: always
    deploy:
      resources:
        limits:
          memory: 2G

  redis:
    image: redis:7
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      retries: 5
    restart: always
    deploy:
      resources:
        limits:
          memory: 512M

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
    restart: always
    deploy:
      resources:
        limits:
          memory: 2G
          cpus: '1'

  airflow-scheduler:
    <<: *airflow-common
    command: scheduler
    healthcheck:
      test: ["CMD-SHELL", 'airflow jobs check --job-type SchedulerJob --hostname "$${HOSTNAME}"']
      interval: 30s
      timeout: 10s
      retries: 5
    restart: always
    deploy:
      resources:
        limits:
          memory: 2G
          cpus: '2'

  airflow-worker:
    <<: *airflow-common
    command: celery worker
    healthcheck:
      test: ["CMD-SHELL", 'celery --app airflow.executors.celery_executor.app inspect ping -d "celery@$${HOSTNAME}"']
      interval: 30s
      timeout: 10s
      retries: 5
    restart: always
    deploy:
      mode: replicated
      replicas: 3
      resources:
        limits:
          memory: 4G
          cpus: '2'

  airflow-triggerer:
    <<: *airflow-common
    command: triggerer
    healthcheck:
      test: ["CMD-SHELL", 'airflow jobs check --job-type TriggererJob --hostname "$${HOSTNAME}"']
      interval: 30s
      timeout: 10s
      retries: 5
    restart: always

  flower:
    <<: *airflow-common
    command: celery flower
    ports:
      - "5555:5555"
    healthcheck:
      test: ["CMD", "curl", "--fail", "http://localhost:5555/"]
      interval: 30s
      timeout: 10s
      retries: 5
    restart: always

  airflow-init:
    <<: *airflow-common
    entrypoint: /bin/bash
    command:
      - -c
      - |
        airflow db init
        airflow users create \
          --username ${_AIRFLOW_WWW_USER_USERNAME:-admin} \
          --password ${_AIRFLOW_WWW_USER_PASSWORD:-admin} \
          --firstname Admin --lastname User \
          --role Admin --email admin@example.com
    environment:
      <<: *airflow-common-env
    depends_on:
      <<: *airflow-common-depends-on

volumes:
  postgres-db-volume:
```

**Масштабирование в Docker:**
```bash
# Добавить workers
docker-compose up -d --scale airflow-worker=5

# Обновление (rolling)
docker-compose pull
docker-compose up -d --no-deps airflow-worker
docker-compose up -d --no-deps airflow-scheduler
docker-compose up -d --no-deps airflow-webserver
```

---

**3. KUBERNETES (production-grade):**

```
┌─────────────────────────────────────────────────────────────────┐
│                  Kubernetes Architecture                         │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Namespace: airflow                    │   │
│  │                                                          │   │
│  │  Deployments:                                            │   │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐          │   │
│  │  │ webserver  │ │ scheduler  │ │ triggerer  │          │   │
│  │  │ replicas:2 │ │ replicas:2 │ │ replicas:1 │          │   │
│  │  └────────────┘ └────────────┘ └────────────┘          │   │
│  │                                                          │   │
│  │  StatefulSets (CeleryExecutor):                         │   │
│  │  ┌────────────┐                                         │   │
│  │  │  workers   │                                         │   │
│  │  │ replicas:5 │                                         │   │
│  │  └────────────┘                                         │   │
│  │                                                          │   │
│  │  OR KubernetesExecutor:                                 │   │
│  │  ┌────────────────────────────────────────────┐        │   │
│  │  │   Dynamic Pods (per task)                   │        │   │
│  │  │   ┌─────┐ ┌─────┐ ┌─────┐ ... ┌─────┐    │        │   │
│  │  │   │pod-1│ │pod-2│ │pod-3│     │pod-N│    │        │   │
│  │  │   └─────┘ └─────┘ └─────┘     └─────┘    │        │   │
│  │  └────────────────────────────────────────────┘        │   │
│  │                                                          │   │
│  │  Services:                                               │   │
│  │  ┌────────────┐ ┌────────────┐                         │   │
│  │  │ webserver  │ │   flower   │ (NodePort/LB)           │   │
│  │  │ :8080      │ │   :5555    │                         │   │
│  │  └────────────┘ └────────────┘                         │   │
│  │                                                          │   │
│  │  External:                                               │   │
│  │  ┌────────────┐ ┌────────────┐                         │   │
│  │  │ PostgreSQL │ │   Redis    │                         │   │
│  │  │ (external) │ │ (external) │                         │   │
│  │  └────────────┘ └────────────┘                         │   │
│  │                                                          │   │
│  │  PVC:                                                    │   │
│  │  ┌────────────────────────────────────────────┐        │   │
│  │  │  dags-pvc (ReadWriteMany - NFS/EFS)        │        │   │
│  │  │  logs-pvc (ReadWriteMany - NFS/EFS)        │        │   │
│  │  └────────────────────────────────────────────┘        │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

**Helm установка:**
```bash
# Добавить репозиторий
helm repo add apache-airflow https://airflow.apache.org
helm repo update

# Создать namespace
kubectl create namespace airflow

# Создать секреты
kubectl create secret generic airflow-secrets \
  --namespace airflow \
  --from-literal=webserver-secret-key=$(python3 -c 'import secrets; print(secrets.token_hex(16))') \
  --from-literal=fernet-key=$(python3 -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())')

# values.yaml для production
cat > values.yaml << 'EOF'
# Executor
executor: KubernetesExecutor

# Images
images:
  airflow:
    repository: apache/airflow
    tag: 2.7.0

# Webserver
webserver:
  replicas: 2
  resources:
    limits:
      cpu: 1
      memory: 2Gi
    requests:
      cpu: 500m
      memory: 1Gi
  service:
    type: ClusterIP
  
# Scheduler (HA)
scheduler:
  replicas: 2
  resources:
    limits:
      cpu: 2
      memory: 4Gi
    requests:
      cpu: 1
      memory: 2Gi

# Workers (для CeleryExecutor)
workers:
  replicas: 3
  resources:
    limits:
      cpu: 2
      memory: 4Gi
    requests:
      cpu: 1
      memory: 2Gi
  persistence:
    enabled: true
    size: 10Gi

# Triggerer
triggerer:
  enabled: true
  replicas: 1

# PostgreSQL (внешняя рекомендуется)
postgresql:
  enabled: false

# Redis (внешний рекомендуется)
redis:
  enabled: false

# External Database
data:
  metadataConnection:
    user: airflow
    pass: password
    protocol: postgresql
    host: postgres.database.svc
    port: 5432
    db: airflow

# External Redis (для CeleryExecutor)
# data:
#   brokerUrl: redis://redis:6379/0

# DAGs
dags:
  persistence:
    enabled: true
    existingClaim: airflow-dags-pvc
  gitSync:
    enabled: true
    repo: https://github.com/org/airflow-dags.git
    branch: main
    subPath: dags
    wait: 60

# Logs
logs:
  persistence:
    enabled: true
    existingClaim: airflow-logs-pvc

# Ingress
ingress:
  enabled: true
  web:
    host: airflow.example.com
    annotations:
      kubernetes.io/ingress.class: nginx
      cert-manager.io/cluster-issuer: letsencrypt

# Config
config:
  AIRFLOW__CORE__LOAD_EXAMPLES: 'false'
  AIRFLOW__WEBSERVER__EXPOSE_CONFIG: 'false'
  AIRFLOW__LOGGING__REMOTE_LOGGING: 'true'
  AIRFLOW__LOGGING__REMOTE_BASE_LOG_FOLDER: 's3://airflow-logs'

# Secrets
extraSecrets:
  airflow-secrets:
    stringData:
      webserver-secret-key: '{{ .Values.webserverSecretKey }}'
EOF

# Установка
helm install airflow apache-airflow/airflow \
  --namespace airflow \
  --values values.yaml \
  --timeout 10m

# Проверка
kubectl get pods -n airflow
kubectl get svc -n airflow
```

**KubernetesExecutor vs CeleryExecutor:**

| Характеристика | KubernetesExecutor | CeleryExecutor |
|----------------|-------------------|----------------|
| Workers | Динамические pods | Статические pods |
| Масштабирование | Автоматическое | Manual/HPA |
| Ресурсы | По требованию | Постоянно выделены |
| Startup time | ~30-60 сек на pod | Мгновенно |
| Изоляция | Полная (отдельный pod) | Общий worker |
| Best for | Разнородные задачи | Много мелких задач |
| Dependencies | Per-task image | Общий image |

**Pod Template для KubernetesExecutor:**
```yaml
# pod_template.yaml
apiVersion: v1
kind: Pod
metadata:
  name: airflow-worker
spec:
  containers:
  - name: base
    image: apache/airflow:2.7.0
    resources:
      requests:
        cpu: "500m"
        memory: "1Gi"
      limits:
        cpu: "2"
        memory: "4Gi"
    volumeMounts:
    - name: dags
      mountPath: /opt/airflow/dags
      readOnly: true
    - name: logs
      mountPath: /opt/airflow/logs
  volumes:
  - name: dags
    persistentVolumeClaim:
      claimName: airflow-dags-pvc
  - name: logs
    persistentVolumeClaim:
      claimName: airflow-logs-pvc
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "airflow"
    effect: "NoSchedule"
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: workload
            operator: In
            values:
            - airflow
```

**Сравнение deployment моделей:**

| Аспект | Bare Metal | Docker | Kubernetes |
|--------|------------|--------|------------|
| Сложность | Средняя | Низкая | Высокая |
| Масштабирование | Manual | docker-compose scale | HPA/KEDA |
| HA Scheduler | Manual | Manual | Встроенное |
| Обновления | Rolling manual | Rolling easy | Helm upgrade |
| Изоляция | Процессы | Контейнеры | Pods |
| Best for | Legacy, простые setup | Dev, небольшой prod | Enterprise |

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

---

## Интеграции NiFi

### Вопрос 9: Как подключить Kafka к NiFi?

**Ответ:**

**Архитектура интеграции:**
```
┌─────────────────────────────────────────────────────────────────┐
│                    NiFi + Kafka Integration                      │
│                                                                  │
│  [Source] ──► [ConsumeKafka] ──► [Process] ──► [PublishKafka]  │
│                     │                               │            │
│                     ▼                               ▼            │
│              ┌─────────────────────────────────────────────┐    │
│              │              Kafka Cluster                   │    │
│              │  ┌─────────┐ ┌─────────┐ ┌─────────┐       │    │
│              │  │ Broker 1│ │ Broker 2│ │ Broker 3│       │    │
│              │  └─────────┘ └─────────┘ └─────────┘       │    │
│              └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

**1. ConsumeKafka_2_6 (Consumer):**

| Свойство | Значение | Описание |
|----------|----------|----------|
| Kafka Brokers | kafka1:9092,kafka2:9092 | Список брокеров |
| Topic Name(s) | my-topic | Топик(и) через запятую |
| Group ID | nifi-consumer-group | Consumer group |
| Offset Reset | earliest/latest | С начала или с конца |
| Max Poll Records | 10000 | Записей за один poll |
| Message Demarcator | (пусто) | Разделитель сообщений |

**Конфигурация с SSL/SASL:**
```
# Security Protocol
Security Protocol: SASL_SSL

# SSL Context Service (Controller Service)
SSL Context Service: StandardSSLContextService
  - Keystore Filename: /etc/nifi/ssl/keystore.jks
  - Keystore Password: ***
  - Truststore Filename: /etc/nifi/ssl/truststore.jks
  - Truststore Password: ***

# SASL
SASL Mechanism: SCRAM-SHA-512
SASL Username: nifi-user
SASL Password: ***
```

**2. PublishKafka_2_6 (Producer):**

| Свойство | Значение | Описание |
|----------|----------|----------|
| Kafka Brokers | kafka1:9092,kafka2:9092 | Список брокеров |
| Topic Name | output-topic | Топик назначения |
| Delivery Guarantee | GUARANTEE_REPLICATED_DELIVERY | Гарантия доставки |
| Compression Type | gzip | Сжатие |
| Message Key Field | ${kafka.key} | Ключ сообщения |

**3. Полный flow пример:**
```
[ConsumeKafka_2_6]
    │
    │ topic: raw-events
    │ group.id: nifi-processor
    ▼
[EvaluateJsonPath]
    │
    │ $.userId -> user_id
    │ $.eventType -> event_type
    ▼
[RouteOnAttribute]
    │
    ├── event_type == "click" ──► [PublishKafka: clicks-topic]
    ├── event_type == "view" ───► [PublishKafka: views-topic]
    └── unmatched ──────────────► [PublishKafka: other-topic]
```

**4. Kafka Record-based (рекомендуется):**
```
Controller Services:
├── JsonTreeReader
│     Schema Access Strategy: Infer Schema
├── JsonRecordSetWriter
│     Schema Access Strategy: Inherit Record Schema

ConsumeKafkaRecord_2_6:
├── Record Reader: JsonTreeReader
├── Record Writer: JsonRecordSetWriter
├── Topic: my-topic
└── Output: FlowFiles с несколькими записями

PublishKafkaRecord_2_6:
├── Record Reader: JsonTreeReader
├── Record Writer: JsonRecordSetWriter
└── Topic: output-topic
```

---

### Вопрос 10: Как подключить базу данных к NiFi?

**Ответ:**

**1. Database Controller Service:**
```
DBCPConnectionPool:
├── Database Connection URL: jdbc:postgresql://db-host:5432/mydb
├── Database Driver Class Name: org.postgresql.Driver
├── Database Driver Location(s): /opt/nifi/drivers/postgresql-42.6.0.jar
├── Database User: nifi_user
├── Password: ***
├── Max Wait Time: 500 millis
├── Max Total Connections: 10
└── Validation Query: SELECT 1
```

**Connection URLs для разных БД:**
```
# PostgreSQL
jdbc:postgresql://host:5432/database

# MySQL/MariaDB
jdbc:mysql://host:3306/database

# Oracle
jdbc:oracle:thin:@host:1521:SID

# MS SQL Server
jdbc:sqlserver://host:1433;databaseName=database

# ClickHouse
jdbc:clickhouse://host:8123/database
```

**2. Чтение данных (QueryDatabaseTable):**

| Свойство | Значение | Описание |
|----------|----------|----------|
| Database Connection Pool | DBCPConnectionPool | Controller Service |
| Database Type | PostgreSQL | Тип БД |
| Table Name | events | Таблица |
| Columns to Return | id, name, created_at | Колонки (* для всех) |
| Maximum-value Columns | id | Для инкрементального чтения |
| Where Clause | status = 'active' | Фильтр |
| Output Format | Avro / JSON | Формат вывода |

**3. Запись данных (PutDatabaseRecord):**
```
PutDatabaseRecord:
├── Record Reader: JsonTreeReader
├── Database Connection Pool: DBCPConnectionPool
├── Statement Type: INSERT / UPDATE / UPSERT
├── Table Name: target_table
├── Translate Field Names: true
├── Unmatched Field Behavior: IGNORE
└── Unmatched Column Behavior: IGNORE

# Для UPSERT указать
├── Update Keys: id
```

**4. Выполнение SQL (ExecuteSQL):**
```
ExecuteSQL:
├── Database Connection Pool: DBCPConnectionPool
├── SQL select query: SELECT * FROM users WHERE created_at > ${last_run}
├── Max Rows Per Flow File: 10000
└── Output Format: Avro
```

**5. Полный ETL flow:**
```
[GenerateFlowFile] (trigger каждую минуту)
    │
    ▼
[QueryDatabaseTable]
    │ Table: source_events
    │ Max-value Columns: id (incremental)
    ▼
[ConvertRecord]
    │ JSON -> JSON (трансформация)
    ▼
[PutDatabaseRecord]
    │ Table: target_events
    │ Statement Type: INSERT
    ▼
[LogAttribute] (success logging)
```

**6. Bulk load (для больших объёмов):**
```
# PostgreSQL COPY
ExecuteSQL:
  SQL: COPY target_table FROM STDIN WITH (FORMAT csv)
  
# Или через PutSQL с batch
PutSQL:
├── JDBC Connection Pool: DBCPConnectionPool
├── SQL Statement: ${sql.statement}  # из атрибута FlowFile
├── Batch Size: 1000
└── Transaction Timeout: 5 mins
```

---

### Вопрос 11: Как подключить S3/MinIO к NiFi?

**Ответ:**

**1. AWS Credentials Controller Service:**
```
AWSCredentialsProviderControllerService:
├── Access Key ID: AKIAIOSFODNN7EXAMPLE
├── Secret Access Key: ***
└── (для MinIO/Ceph)
    Endpoint Override URL: http://minio:9000
```

**Или Static Provider:**
```
AWSCredentialsProviderService:
├── Access Key: myaccesskey
├── Secret Key: mysecretkey
├── Credentials File: /etc/nifi/.aws/credentials
└── Profile Name: default
```

**2. ListS3 (получить список объектов):**

| Свойство | Значение | Описание |
|----------|----------|----------|
| Bucket | my-bucket | Название bucket |
| Region | us-east-1 | Регион (для MinIO любой) |
| Endpoint Override URL | http://minio:9000 | Для MinIO/Ceph |
| Prefix | data/2024/ | Фильтр по префиксу |
| AWS Credentials Provider | AWSCredentialsProvider | Controller Service |

**3. FetchS3Object (скачать объект):**
```
FetchS3Object:
├── Bucket: ${s3.bucket}  # из атрибута от ListS3
├── Object Key: ${filename}
├── Region: us-east-1
├── Endpoint Override URL: http://minio:9000
└── AWS Credentials Provider: AWSCredentialsProvider
```

**4. PutS3Object (загрузить объект):**

| Свойство | Значение | Описание |
|----------|----------|----------|
| Bucket | output-bucket | Bucket назначения |
| Object Key | ${filename} | Ключ (имя файла) |
| Content Type | application/json | MIME тип |
| Storage Class | STANDARD | Класс хранения |
| Endpoint Override URL | http://minio:9000 | Для MinIO |

**5. Полный flow: S3 -> обработка -> S3:**
```
[ListS3]
    │ Bucket: input-bucket
    │ Prefix: raw/
    ▼
[FetchS3Object]
    │
    ▼
[SplitJson]
    │ JsonPath: $.*
    ▼
[EvaluateJsonPath]
    │ $.id -> record_id
    │ $.timestamp -> ts
    ▼
[UpdateAttribute]
    │ filename: processed/${record_id}_${ts}.json
    ▼
[PutS3Object]
    │ Bucket: output-bucket
    │ Object Key: ${filename}
    ▼
[DeleteS3Object]  # удалить исходный после обработки
    │ Bucket: input-bucket
    │ Object Key: ${s3.key}
```

**6. S3 -> Kafka flow:**
```
[ListS3] ──► [FetchS3Object] ──► [SplitRecord] ──► [PublishKafkaRecord]
    │                                                      │
    │ Prefix: events/                                      │ Topic: events
    │ Min Age: 1 min                                       │
```

**7. Kafka -> S3 flow (архивация):**
```
[ConsumeKafkaRecord]
    │ Topic: logs
    │
    ▼
[MergeRecord]
    │ Min Records: 10000
    │ Max Bin Age: 5 min
    ▼
[CompressContent]
    │ Compression: gzip
    ▼
[UpdateAttribute]
    │ filename: logs/${now():format('yyyy/MM/dd/HH')}/batch_${UUID()}.json.gz
    ▼
[PutS3Object]
    │ Bucket: archive-bucket
```

**8. Path Style vs Virtual Hosted:**
```
# Для MinIO обязательно Path Style
PutS3Object:
├── Endpoint Override URL: http://minio:9000
├── Signer Override: AWSS3V4SignerType
└── Path Style Access: true  # ВАЖНО для MinIO

# Для AWS S3 по умолчанию Virtual Hosted
# bucket.s3.amazonaws.com/key
```

---

### Вопрос 12: Как организовать мониторинг и отладку NiFi flows?

**Ответ:**

**1. Провенанс (Data Provenance):**
```
# Отслеживание истории каждого FlowFile
Menu → Data Provenance → Search

Фильтры:
- Component ID
- FlowFile UUID
- Filename
- Event Type (CREATE, SEND, RECEIVE, etc.)
- Time Range

# Просмотр lineage (происхождение данных)
Click on event → View Lineage
```

**2. Bulletins (уведомления):**
```
# Глобальные bulletins
Menu → Bulletin Board

# На процессоре - жёлтый/красный индикатор
- WARNING: жёлтый
- ERROR: красный

# Настройка Bulletin Level
Processor Settings → Bulletin Level: WARN / ERROR / INFO
```

**3. Логирование:**
```
# Процессор LogAttribute
LogAttribute:
├── Log Level: info
├── Attributes to Log: All Attributes
├── Log Payload: true
└── Log prefix: DEBUG_FLOW

# Просмотр логов
tail -f /opt/nifi/logs/nifi-app.log | grep DEBUG_FLOW
```

**4. Prometheus метрики:**
```properties
# nifi.properties
nifi.prometheus.metrics.enabled=true

# Метрики доступны на
http://nifi:9092/metrics

# Ключевые метрики:
nifi_amount_flowfiles_queued
nifi_amount_bytes_queued
nifi_percent_used_count
nifi_percent_used_bytes
nifi_processor_bytes_read
nifi_processor_bytes_written
```

**5. Reporting Tasks:**
```
Controller Settings → Reporting Tasks

# PrometheusReportingTask
├── Prometheus Metrics Port: 9092
├── Instance ID: nifi-cluster
└── Send JVM Metrics: true

# SiteToSiteBulletinReportingTask
# Отправляет bulletins на другой NiFi

# AmbariReportingTask (для Ambari)
```

**6. Отладка проблем:**
```
# Процессор остановился
1. Проверить Bulletins на процессоре
2. Проверить очереди (backpressure)
3. Смотреть логи /opt/nifi/logs/nifi-app.log

# Медленная обработка
1. Проверить Concurrent Tasks (увеличить)
2. Проверить Run Schedule
3. Анализировать метрики (Bytes In/Out, Tasks)

# Потеря данных
1. Data Provenance → найти FlowFile
2. Проверить failure relationships
3. Replay из Provenance если нужно
```

**7. Настройка очередей (Backpressure):**
```
Connection Settings:
├── Back Pressure Object Threshold: 10000
├── Back Pressure Data Size Threshold: 1 GB
├── FlowFile Expiration: 0 sec (никогда)
├── Available Prioritizers:
│   ├── FirstInFirstOutPrioritizer
│   ├── NewestFlowFileFirstPrioritizer
│   ├── OldestFlowFileFirstPrioritizer
│   └── PriorityAttributePrioritizer
└── Load Balance Strategy:
    ├── Do not load balance
    ├── Partition by attribute
    ├── Round robin
    └── Single node
```

**Ключевые моменты:**
- Data Provenance - основной инструмент отладки
- Используйте LogAttribute для debug
- Настройте backpressure чтобы избежать OOM
- Prometheus для мониторинга в production

---

### Вопрос 13: Как использовать NiFi Registry для версионирования flows?

**Ответ:**

**NiFi Registry** — централизованное хранилище версий dataflows с поддержкой Git.

**Архитектура:**
```
┌─────────────────────────────────────────────────────────────────┐
│                    NiFi + Registry + Git                         │
│                                                                  │
│  ┌─────────────────┐     ┌─────────────────┐                   │
│  │   NiFi Node 1   │     │   NiFi Node 2   │                   │
│  │                 │     │                 │                   │
│  │  ┌───────────┐  │     │  ┌───────────┐  │                   │
│  │  │ Process   │  │     │  │ Process   │  │                   │
│  │  │ Group v3  │  │     │  │ Group v3  │  │                   │
│  │  └─────┬─────┘  │     │  └─────┬─────┘  │                   │
│  └────────┼────────┘     └────────┼────────┘                   │
│           │                       │                             │
│           └───────────┬───────────┘                             │
│                       │ Version Control                         │
│                       ▼                                         │
│           ┌───────────────────────┐                            │
│           │    NiFi Registry      │                            │
│           │                       │                            │
│           │  ┌─────────────────┐  │                            │
│           │  │ Flow Storage    │  │                            │
│           │  │ - Buckets       │  │                            │
│           │  │ - Versions      │  │                            │
│           │  └────────┬────────┘  │                            │
│           └───────────┼───────────┘                            │
│                       │ GitFlowPersistenceProvider             │
│                       ▼                                         │
│           ┌───────────────────────┐                            │
│           │     Git Repository    │                            │
│           │  (GitLab/GitHub/etc)  │                            │
│           └───────────────────────┘                            │
└─────────────────────────────────────────────────────────────────┘
```

**1. Установка NiFi Registry:**

```bash
# Docker
docker run -d \
    --name nifi-registry \
    -p 18080:18080 \
    -v nifi-registry-data:/opt/nifi-registry/nifi-registry-current/database \
    -v nifi-registry-flow:/opt/nifi-registry/nifi-registry-current/flow_storage \
    apache/nifi-registry:latest

# Docker Compose
version: '3.8'
services:
  nifi-registry:
    image: apache/nifi-registry:latest
    ports:
      - "18080:18080"
    volumes:
      - ./registry-data:/opt/nifi-registry/nifi-registry-current/database
      - ./flow-storage:/opt/nifi-registry/nifi-registry-current/flow_storage
      - ./providers.xml:/opt/nifi-registry/nifi-registry-current/conf/providers.xml
    environment:
      - NIFI_REGISTRY_WEB_HTTP_PORT=18080
```

**2. Настройка Git Persistence Provider:**

```xml
<!-- /opt/nifi-registry/conf/providers.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<providers>
    <flowPersistenceProvider>
        <class>org.apache.nifi.registry.provider.flow.git.GitFlowPersistenceProvider</class>
        <property name="Flow Storage Directory">./flow_storage</property>
        <property name="Remote To Push">origin</property>
        <property name="Remote Access User">git-user</property>
        <property name="Remote Access Password">git-token</property>
        <!-- или через SSH -->
        <!-- <property name="SSH Private Key">/home/nifi/.ssh/id_rsa</property> -->
        <!-- <property name="SSH Private Key Passphrase">passphrase</property> -->
    </flowPersistenceProvider>
    
    <eventHookProvider>
        <class>org.apache.nifi.registry.provider.hook.ScriptEventHookProvider</class>
        <property name="Script Path">./scripts/git-push.sh</property>
        <property name="Script Engine">bash</property>
        <property name="Whitelisted Script Extensions">.sh</property>
    </eventHookProvider>
</providers>
```

**3. Инициализация Git репозитория:**

```bash
# В директории flow_storage
cd /opt/nifi-registry/flow_storage

# Инициализировать Git
git init
git remote add origin https://gitlab.example.com/nifi/flows.git

# Или клонировать существующий
git clone https://gitlab.example.com/nifi/flows.git /opt/nifi-registry/flow_storage

# Настроить пользователя
git config user.email "nifi-registry@example.com"
git config user.name "NiFi Registry"
```

**4. Подключение NiFi к Registry:**

```
# В NiFi UI:
Controller Settings → Registry Clients → Add (+)

Name: NiFi Registry
URL: http://nifi-registry:18080

# Или через nifi.properties
nifi.registry.client.name=NiFi Registry
nifi.registry.client.url=http://nifi-registry:18080
```

**5. Версионирование Process Group:**

```
# Создать Bucket в Registry UI:
http://nifi-registry:18080
Buckets → New Bucket → "production-flows"

# В NiFi UI:
1. Правый клик на Process Group
2. Version → Start version control
3. Выбрать Registry Client
4. Выбрать Bucket
5. Ввести название и описание версии
6. Save

# Для обновления версии:
1. Внести изменения в Process Group
2. Правый клик → Version → Commit local changes
3. Ввести комментарий
4. Commit
```

**6. Git скрипт для автоматического push:**

```bash
#!/bin/bash
# /opt/nifi-registry/scripts/git-push.sh

FLOW_STORAGE="/opt/nifi-registry/flow_storage"
cd "$FLOW_STORAGE"

# Add all changes
git add -A

# Commit with timestamp
COMMIT_MSG="NiFi Registry update: $(date '+%Y-%m-%d %H:%M:%S')"
git commit -m "$COMMIT_MSG" || exit 0

# Push to remote
git push origin main

echo "Changes pushed to Git repository"
```

**7. Структура Git репозитория:**

```
flow_storage/
├── buckets/
│   ├── production-flows/
│   │   ├── bucket.yml
│   │   └── flows/
│   │       ├── etl-pipeline/
│   │       │   ├── flow.snapshot.json    # Текущая версия
│   │       │   └── versions/
│   │       │       ├── 1.json
│   │       │       ├── 2.json
│   │       │       └── 3.json
│   │       └── kafka-consumer/
│   │           ├── flow.snapshot.json
│   │           └── versions/
│   └── development-flows/
│       └── ...
└── README.md
```

**8. CI/CD интеграция:**

```yaml
# .gitlab-ci.yml
stages:
  - validate
  - deploy

validate-flows:
  stage: validate
  image: python:3.9
  script:
    - pip install jsonschema
    - python scripts/validate_flows.py
  only:
    - merge_requests

deploy-to-prod:
  stage: deploy
  script:
    # Импорт flows в production NiFi через API
    - |
      curl -X POST "http://nifi-prod:8080/nifi-api/process-groups/root/process-groups" \
        -H "Content-Type: application/json" \
        -d @flows/etl-pipeline/flow.snapshot.json
  only:
    - main
  when: manual
```

**9. REST API NiFi Registry:**

```bash
# Список buckets
curl http://nifi-registry:18080/nifi-registry-api/buckets

# Список flows в bucket
curl http://nifi-registry:18080/nifi-registry-api/buckets/{bucket-id}/flows

# Версии flow
curl http://nifi-registry:18080/nifi-registry-api/buckets/{bucket-id}/flows/{flow-id}/versions

# Экспорт версии flow
curl http://nifi-registry:18080/nifi-registry-api/buckets/{bucket-id}/flows/{flow-id}/versions/{version} \
    -o flow-export.json

# Импорт flow
curl -X POST http://nifi-registry:18080/nifi-registry-api/buckets/{bucket-id}/flows \
    -H "Content-Type: application/json" \
    -d @flow-export.json
```

**10. Миграция flows между environments:**

```bash
#!/bin/bash
# migrate-flow.sh

# Экспорт из dev
curl -s "http://nifi-registry-dev:18080/nifi-registry-api/buckets/${BUCKET_ID}/flows/${FLOW_ID}/versions/latest" \
    -o flow-export.json

# Импорт в prod (как новую версию)
curl -X POST "http://nifi-registry-prod:18080/nifi-registry-api/buckets/${PROD_BUCKET_ID}/flows/${PROD_FLOW_ID}/versions" \
    -H "Content-Type: application/json" \
    -d @flow-export.json

# Применить в NiFi prod
# В NiFi UI: Process Group → Version → Change version → Select latest
```

**11. Docker Compose полный стек:**

```yaml
version: '3.8'

services:
  nifi:
    image: apache/nifi:latest
    ports:
      - "8080:8080"
    environment:
      - NIFI_WEB_HTTP_PORT=8080
    volumes:
      - nifi-data:/opt/nifi/nifi-current/data
    depends_on:
      - nifi-registry

  nifi-registry:
    image: apache/nifi-registry:latest
    ports:
      - "18080:18080"
    volumes:
      - ./providers.xml:/opt/nifi-registry/nifi-registry-current/conf/providers.xml
      - ./flow-storage:/opt/nifi-registry/nifi-registry-current/flow_storage
      - ./scripts:/opt/nifi-registry/scripts
      - ~/.ssh:/home/nifi/.ssh:ro  # Для Git SSH

volumes:
  nifi-data:
```

**Ключевые моменты:**
- NiFi Registry обеспечивает версионирование flows
- GitFlowPersistenceProvider синхронизирует с Git
- Используйте buckets для разделения environments (dev/prod)
- CI/CD для автоматизации deployment
- Все изменения flows сохраняются как JSON

---

### Вопрос 14: Как настроить SSL/TLS в NiFi (Keystore и Truststore)?

**Ответ:**

**Концепция:**
```
┌─────────────────────────────────────────────────────────────────┐
│                    SSL/TLS в Apache NiFi                         │
│                                                                  │
│  Keystore (хранилище ключей):                                   │
│  ├── Приватный ключ сервера                                     │
│  ├── Сертификат сервера                                         │
│  └── Используется для идентификации NiFi                        │
│                                                                  │
│  Truststore (хранилище доверия):                                │
│  ├── CA сертификаты                                             │
│  ├── Сертификаты доверенных серверов/клиентов                  │
│  └── Используется для проверки входящих соединений             │
│                                                                  │
│  Форматы:                                                       │
│  - JKS (Java KeyStore) - стандартный для Java                   │
│  - PKCS12 (.p12, .pfx) - кроссплатформенный                    │
│  - PEM - текстовый формат (конвертируется)                      │
└─────────────────────────────────────────────────────────────────┘
```

---

### Вопрос 15: Как создать Keystore и Truststore для NiFi?

**Ответ:**

**1. Создание самоподписанного сертификата и Keystore:**

```bash
#!/bin/bash
# create-keystore.sh

KEYSTORE_DIR="/etc/nifi/ssl"
KEYSTORE_PASSWORD="changeit"
KEY_PASSWORD="changeit"
ALIAS="nifi-key"
DNAME="CN=nifi.example.com,OU=IT,O=Company,L=Moscow,ST=Moscow,C=RU"
VALIDITY=365

mkdir -p ${KEYSTORE_DIR}

# Создание keystore с самоподписанным сертификатом
keytool -genkeypair \
    -alias ${ALIAS} \
    -keyalg RSA \
    -keysize 2048 \
    -validity ${VALIDITY} \
    -dname "${DNAME}" \
    -keystore ${KEYSTORE_DIR}/keystore.jks \
    -storepass ${KEYSTORE_PASSWORD} \
    -keypass ${KEY_PASSWORD} \
    -storetype JKS

# Проверка содержимого
keytool -list -v -keystore ${KEYSTORE_DIR}/keystore.jks -storepass ${KEYSTORE_PASSWORD}
```

**2. Создание Keystore из существующего сертификата (PEM):**

```bash
#!/bin/bash
# import-pem-to-keystore.sh

# Входные файлы
PRIVATE_KEY="server.key"        # Приватный ключ
CERTIFICATE="server.crt"        # Сертификат
CA_CHAIN="ca-chain.crt"        # Цепочка CA (опционально)

KEYSTORE_DIR="/etc/nifi/ssl"
KEYSTORE_PASSWORD="changeit"
ALIAS="nifi-key"

mkdir -p ${KEYSTORE_DIR}

# Шаг 1: Объединить сертификат с цепочкой CA
cat ${CERTIFICATE} ${CA_CHAIN} > fullchain.crt

# Шаг 2: Создать PKCS12 из PEM
openssl pkcs12 -export \
    -in fullchain.crt \
    -inkey ${PRIVATE_KEY} \
    -name ${ALIAS} \
    -out ${KEYSTORE_DIR}/keystore.p12 \
    -password pass:${KEYSTORE_PASSWORD}

# Шаг 3: Конвертировать PKCS12 в JKS (если нужен JKS)
keytool -importkeystore \
    -srckeystore ${KEYSTORE_DIR}/keystore.p12 \
    -srcstoretype PKCS12 \
    -srcstorepass ${KEYSTORE_PASSWORD} \
    -destkeystore ${KEYSTORE_DIR}/keystore.jks \
    -deststoretype JKS \
    -deststorepass ${KEYSTORE_PASSWORD}

# Проверка
keytool -list -v -keystore ${KEYSTORE_DIR}/keystore.jks -storepass ${KEYSTORE_PASSWORD}
```

**3. Создание Truststore:**

```bash
#!/bin/bash
# create-truststore.sh

TRUSTSTORE_DIR="/etc/nifi/ssl"
TRUSTSTORE_PASSWORD="changeit"

mkdir -p ${TRUSTSTORE_DIR}

# Создать пустой truststore
keytool -genkeypair \
    -alias temp \
    -keyalg RSA \
    -keystore ${TRUSTSTORE_DIR}/truststore.jks \
    -storepass ${TRUSTSTORE_PASSWORD} \
    -dname "CN=temp" \
    -validity 1

# Удалить временный ключ
keytool -delete \
    -alias temp \
    -keystore ${TRUSTSTORE_DIR}/truststore.jks \
    -storepass ${TRUSTSTORE_PASSWORD}

echo "Empty truststore created"
```

---

### Вопрос 16: Как добавить сертификаты в Truststore?

**Ответ:**

**1. Добавить CA сертификат:**

```bash
#!/bin/bash
# add-ca-to-truststore.sh

TRUSTSTORE="/etc/nifi/ssl/truststore.jks"
TRUSTSTORE_PASSWORD="changeit"
CA_CERT="ca-certificate.crt"   # PEM формат
ALIAS="my-ca"

# Импорт CA сертификата
keytool -importcert \
    -alias ${ALIAS} \
    -file ${CA_CERT} \
    -keystore ${TRUSTSTORE} \
    -storepass ${TRUSTSTORE_PASSWORD} \
    -noprompt \
    -trustcacerts

# Проверка
keytool -list -keystore ${TRUSTSTORE} -storepass ${TRUSTSTORE_PASSWORD}
```

**2. Добавить сертификат сервера (для клиентских подключений):**

```bash
# Скачать сертификат с удалённого сервера
openssl s_client -connect kafka.example.com:9093 -showcerts </dev/null 2>/dev/null \
    | openssl x509 -outform PEM > kafka-server.crt

# Добавить в truststore
keytool -importcert \
    -alias kafka-server \
    -file kafka-server.crt \
    -keystore /etc/nifi/ssl/truststore.jks \
    -storepass changeit \
    -noprompt
```

**3. Массовый импорт сертификатов:**

```bash
#!/bin/bash
# import-all-certs.sh

TRUSTSTORE="/etc/nifi/ssl/truststore.jks"
TRUSTSTORE_PASSWORD="changeit"
CERTS_DIR="/etc/nifi/ssl/certs"

# Импортировать все .crt и .pem файлы из директории
for cert in ${CERTS_DIR}/*.crt ${CERTS_DIR}/*.pem; do
    if [ -f "$cert" ]; then
        filename=$(basename "$cert")
        alias="${filename%.*}"
        
        echo "Importing: ${alias}"
        
        keytool -importcert \
            -alias "${alias}" \
            -file "${cert}" \
            -keystore ${TRUSTSTORE} \
            -storepass ${TRUSTSTORE_PASSWORD} \
            -noprompt 2>/dev/null
    fi
done

echo "Import completed"
keytool -list -keystore ${TRUSTSTORE} -storepass ${TRUSTSTORE_PASSWORD}
```

**4. Импорт системных CA (Java cacerts):**

```bash
# Скопировать системные CA из Java
JAVA_CACERTS="${JAVA_HOME}/lib/security/cacerts"
TRUSTSTORE="/etc/nifi/ssl/truststore.jks"

# Импортировать все CA из Java truststore
keytool -importkeystore \
    -srckeystore ${JAVA_CACERTS} \
    -srcstorepass changeit \
    -destkeystore ${TRUSTSTORE} \
    -deststorepass changeit \
    -noprompt
```

---

### Вопрос 17: Как управлять сертификатами в Keystore/Truststore?

**Ответ:**

**1. Просмотр содержимого:**

```bash
# Список всех записей
keytool -list -keystore keystore.jks -storepass changeit

# Подробная информация
keytool -list -v -keystore keystore.jks -storepass changeit

# Информация об одном alias
keytool -list -v -alias nifi-key -keystore keystore.jks -storepass changeit

# Проверить срок действия сертификатов
keytool -list -v -keystore truststore.jks -storepass changeit | grep -A2 "Valid from"
```

**2. Удаление записи:**

```bash
keytool -delete \
    -alias old-cert \
    -keystore truststore.jks \
    -storepass changeit
```

**3. Переименование alias:**

```bash
keytool -changealias \
    -alias old-name \
    -destalias new-name \
    -keystore keystore.jks \
    -storepass changeit
```

**4. Экспорт сертификата:**

```bash
# Экспорт в DER
keytool -exportcert \
    -alias nifi-key \
    -keystore keystore.jks \
    -storepass changeit \
    -file certificate.der

# Экспорт в PEM
keytool -exportcert \
    -alias nifi-key \
    -keystore keystore.jks \
    -storepass changeit \
    -rfc \
    -file certificate.pem
```

**5. Изменение пароля:**

```bash
# Пароль хранилища
keytool -storepasswd \
    -keystore keystore.jks \
    -storepass oldpass \
    -new newpass

# Пароль ключа
keytool -keypasswd \
    -alias nifi-key \
    -keystore keystore.jks \
    -storepass storepass \
    -keypass oldkeypass \
    -new newkeypass
```

**6. Проверка сертификата:**

```bash
# Проверка срока действия
keytool -list -v -keystore keystore.jks -storepass changeit -alias nifi-key \
    | grep "Valid from"

# Скрипт проверки истекающих сертификатов
#!/bin/bash
KEYSTORE="/etc/nifi/ssl/truststore.jks"
DAYS_BEFORE_EXPIRY=30

keytool -list -v -keystore ${KEYSTORE} -storepass changeit 2>/dev/null | \
while read line; do
    if [[ $line == *"Alias name:"* ]]; then
        alias=$(echo "$line" | cut -d: -f2 | xargs)
    fi
    if [[ $line == *"Valid from:"* ]]; then
        until_date=$(echo "$line" | sed 's/.*until: //')
        expiry=$(date -d "$until_date" +%s 2>/dev/null || date -j -f "%a %b %d %T %Z %Y" "$until_date" +%s)
        now=$(date +%s)
        days_left=$(( (expiry - now) / 86400 ))
        
        if [ $days_left -lt $DAYS_BEFORE_EXPIRY ]; then
            echo "WARNING: Certificate '$alias' expires in $days_left days"
        fi
    fi
done
```

---

### Вопрос 18: Как настроить NiFi для использования SSL?

**Ответ:**

**1. Конфигурация nifi.properties:**

```properties
# /opt/nifi/conf/nifi.properties

# Отключить HTTP, включить HTTPS
nifi.web.http.host=
nifi.web.http.port=
nifi.web.https.host=0.0.0.0
nifi.web.https.port=8443

# Keystore настройки
nifi.security.keystore=/etc/nifi/ssl/keystore.jks
nifi.security.keystoreType=JKS
nifi.security.keystorePasswd=changeit
nifi.security.keyPasswd=changeit

# Truststore настройки
nifi.security.truststore=/etc/nifi/ssl/truststore.jks
nifi.security.truststoreType=JKS
nifi.security.truststorePasswd=changeit

# Протоколы и шифры
nifi.security.needClientAuth=false
# Для mTLS: nifi.security.needClientAuth=true

# Site-to-Site SSL
nifi.remote.input.secure=true
nifi.remote.input.socket.port=10443
```

**2. Создание SSL Context Service (Controller Service):**

```
NiFi UI → Controller Settings → Controller Services → Add

StandardSSLContextService:
├── Keystore Filename: /etc/nifi/ssl/keystore.jks
├── Keystore Password: ***
├── Keystore Type: JKS
├── Key Password: ***
├── Truststore Filename: /etc/nifi/ssl/truststore.jks
├── Truststore Password: ***
├── Truststore Type: JKS
├── SSL Protocol: TLS
└── TLS Protocol: TLSv1.2, TLSv1.3
```

**3. Использование SSL Context Service в процессорах:**

```
# InvokeHTTP (HTTPS запросы)
InvokeHTTP:
├── SSL Context Service: StandardSSLContextService
├── Remote URL: https://api.example.com/data
└── ...

# PublishKafka (с SSL)
PublishKafka_2_6:
├── SSL Context Service: StandardSSLContextService
├── Security Protocol: SSL
├── Kafka Brokers: kafka:9093
└── ...

# PutDatabaseRecord (JDBC с SSL)
DBCPConnectionPool:
├── SSL Context Service: StandardSSLContextService
├── Database Connection URL: jdbc:postgresql://db:5432/mydb?ssl=true
└── ...
```

**4. Docker Compose с SSL:**

```yaml
version: '3.8'

services:
  nifi:
    image: apache/nifi:latest
    ports:
      - "8443:8443"
    environment:
      - NIFI_WEB_HTTPS_PORT=8443
      - NIFI_WEB_HTTPS_HOST=0.0.0.0
      - NIFI_SECURITY_KEYSTORE=/opt/nifi/ssl/keystore.jks
      - NIFI_SECURITY_KEYSTOREPASSWD=changeit
      - NIFI_SECURITY_KEYSTORETYPE=JKS
      - NIFI_SECURITY_TRUSTSTORE=/opt/nifi/ssl/truststore.jks
      - NIFI_SECURITY_TRUSTSTOREPASSWD=changeit
      - NIFI_SECURITY_TRUSTSTORETYPE=JKS
      - SINGLE_USER_CREDENTIALS_USERNAME=admin
      - SINGLE_USER_CREDENTIALS_PASSWORD=adminpassword
    volumes:
      - ./ssl:/opt/nifi/ssl:ro
      - nifi-data:/opt/nifi/nifi-current/data

volumes:
  nifi-data:
```

---

### Вопрос 19: Как использовать NiFi Toolkit для генерации SSL?

**Ответ:**

**NiFi Toolkit** — официальный инструмент для генерации сертификатов.

**1. Генерация для standalone NiFi:**

```bash
# Скачать NiFi Toolkit
wget https://archive.apache.org/dist/nifi/1.23.0/nifi-toolkit-1.23.0-bin.zip
unzip nifi-toolkit-1.23.0-bin.zip
cd nifi-toolkit-1.23.0

# Генерация сертификатов
./bin/tls-toolkit.sh standalone \
    -n 'nifi.example.com' \
    -C 'CN=admin, OU=NiFi' \
    -o ./ssl-output \
    -P changeit \
    -S changeit \
    --days 365

# Результат в ssl-output/
# ├── nifi.example.com/
# │   ├── keystore.jks
# │   ├── truststore.jks
# │   └── nifi.properties
# ├── nifi-cert.pem (CA сертификат)
# └── nifi-key.key (CA ключ)
```

**2. Генерация для NiFi кластера:**

```bash
./bin/tls-toolkit.sh standalone \
    -n 'nifi-node1.example.com,nifi-node2.example.com,nifi-node3.example.com' \
    -C 'CN=admin, OU=NiFi' \
    -o ./ssl-cluster \
    -P changeit \
    -S changeit \
    --days 365

# Результат:
# ssl-cluster/
# ├── nifi-node1.example.com/
# ├── nifi-node2.example.com/
# ├── nifi-node3.example.com/
# ├── nifi-cert.pem
# └── nifi-key.key
```

**3. Генерация клиентского сертификата:**

```bash
./bin/tls-toolkit.sh standalone \
    -n 'nifi.example.com' \
    -C 'CN=nifi-client, OU=DevOps, O=Company' \
    -o ./ssl-output \
    -P changeit \
    -S changeit

# Клиентский сертификат для браузера
# ssl-output/CN=nifi-client_OU=DevOps_O=Company.p12
```

**4. Скрипт полной настройки:**

```bash
#!/bin/bash
# setup-nifi-ssl.sh

NIFI_HOME="/opt/nifi"
TOOLKIT_HOME="/opt/nifi-toolkit"
HOSTNAME=$(hostname -f)
OUTPUT_DIR="${NIFI_HOME}/ssl"

# Генерация сертификатов
${TOOLKIT_HOME}/bin/tls-toolkit.sh standalone \
    -n "${HOSTNAME}" \
    -C "CN=admin, OU=NiFi" \
    -o "${OUTPUT_DIR}" \
    -P changeit \
    -S changeit \
    --days 365

# Копирование keystore/truststore
cp "${OUTPUT_DIR}/${HOSTNAME}/keystore.jks" "${NIFI_HOME}/conf/"
cp "${OUTPUT_DIR}/${HOSTNAME}/truststore.jks" "${NIFI_HOME}/conf/"

# Обновление nifi.properties
cat >> ${NIFI_HOME}/conf/nifi.properties << EOF

# SSL Configuration (auto-generated)
nifi.web.https.host=${HOSTNAME}
nifi.web.https.port=8443
nifi.security.keystore=${NIFI_HOME}/conf/keystore.jks
nifi.security.keystoreType=JKS
nifi.security.keystorePasswd=changeit
nifi.security.keyPasswd=changeit
nifi.security.truststore=${NIFI_HOME}/conf/truststore.jks
nifi.security.truststoreType=JKS
nifi.security.truststorePasswd=changeit
EOF

echo "SSL setup completed for ${HOSTNAME}"
echo "Admin certificate: ${OUTPUT_DIR}/CN=admin_OU=NiFi.p12"
```

---

### Вопрос 20: Частые проблемы с SSL в NiFi и их решение

**Ответ:**

**1. Проблема: "unable to find valid certification path"**

```bash
# Причина: сертификат CA не в truststore

# Решение: добавить CA
keytool -importcert \
    -alias root-ca \
    -file ca-certificate.crt \
    -keystore /etc/nifi/ssl/truststore.jks \
    -storepass changeit \
    -noprompt

# Или получить сертификат с сервера
openssl s_client -connect server:443 -showcerts </dev/null 2>/dev/null \
    | sed -n '/-----BEGIN/,/-----END/p' > server-chain.pem
```

**2. Проблема: "Keystore was tampered with, or password was incorrect"**

```bash
# Проверить пароль
keytool -list -keystore keystore.jks -storepass YOUR_PASSWORD

# Если забыли пароль - пересоздать keystore
```

**3. Проблема: "No name matching X found"**

```bash
# Причина: hostname не совпадает с CN/SAN в сертификате

# Проверить CN/SAN
keytool -list -v -keystore keystore.jks -storepass changeit | grep -A1 "Owner"
openssl x509 -in cert.pem -text -noout | grep -A1 "Subject Alternative Name"

# Решение: пересоздать сертификат с правильным hostname
# Или добавить SAN
```

**4. Проблема: "Certificate expired"**

```bash
# Проверить срок действия
keytool -list -v -keystore keystore.jks -storepass changeit | grep "Valid from"

# Решение: обновить сертификат
keytool -delete -alias old-cert -keystore keystore.jks -storepass changeit
keytool -importcert -alias new-cert -file new-cert.crt -keystore keystore.jks -storepass changeit
```

**5. Проблема: "SSLHandshakeException: Received fatal alert: certificate_unknown"**

```bash
# Причина: клиент не доверяет серверу (mTLS)

# Решение для NiFi: добавить клиентский сертификат в truststore
keytool -importcert \
    -alias client-cert \
    -file client.crt \
    -keystore /etc/nifi/ssl/truststore.jks \
    -storepass changeit
```

**6. Таблица диагностики:**

| Ошибка | Причина | Решение |
|--------|---------|---------|
| `PKIX path building failed` | CA не в truststore | Добавить CA в truststore |
| `Certificate has expired` | Истёк срок | Обновить сертификат |
| `No subject alternative names present` | Нет SAN | Пересоздать с SAN |
| `Keystore password incorrect` | Неверный пароль | Проверить/сбросить пароль |
| `unable to find key` | Нет приватного ключа | Проверить alias в keystore |

**7. Скрипт диагностики:**

```bash
#!/bin/bash
# diagnose-ssl.sh

KEYSTORE="/etc/nifi/ssl/keystore.jks"
TRUSTSTORE="/etc/nifi/ssl/truststore.jks"
PASSWORD="changeit"

echo "=== Keystore ==="
keytool -list -v -keystore ${KEYSTORE} -storepass ${PASSWORD} 2>/dev/null | grep -E "Alias|Valid|Owner"

echo ""
echo "=== Truststore ==="
keytool -list -keystore ${TRUSTSTORE} -storepass ${PASSWORD} 2>/dev/null | grep -E "trustedCertEntry"

echo ""
echo "=== Expiring certificates (< 30 days) ==="
keytool -list -v -keystore ${TRUSTSTORE} -storepass ${PASSWORD} 2>/dev/null | \
    awk '/Alias name:/{alias=$3} /until:/{print alias, $0}' | \
    while read alias rest; do
        expiry=$(echo "$rest" | sed 's/.*until: //')
        exp_epoch=$(date -d "$expiry" +%s 2>/dev/null)
        now=$(date +%s)
        days=$(( (exp_epoch - now) / 86400 ))
        if [ $days -lt 30 ]; then
            echo "WARNING: $alias expires in $days days"
        fi
    done

echo ""
echo "=== Test connection ==="
echo | openssl s_client -connect localhost:8443 2>/dev/null | head -10
```

**Ключевые моменты:**
- JKS — стандарт для Java, PKCS12 — кроссплатформенный
- Keystore = приватный ключ + сертификат сервера
- Truststore = CA сертификаты для проверки клиентов/серверов
- NiFi Toolkit упрощает генерацию сертификатов
- Всегда проверяйте срок действия сертификатов
- Используйте SSL Context Service для переиспользования настроек


