# Kubernetes - Вопросы для собеседования

## Архитектура кластера

### Вопрос 1: Из каких компонентов состоит Control Plane в Kubernetes?

**Ответ:**

Control Plane (мастер-нода) состоит из следующих компонентов:

1. **kube-apiserver** - центральный компонент, предоставляющий REST API. Все взаимодействия с кластером проходят через него. Обрабатывает запросы, валидирует их и сохраняет состояние в etcd.

2. **etcd** - распределённое key-value хранилище, где хранится всё состояние кластера (конфигурации, секреты, состояние подов и т.д.).

3. **kube-scheduler** - отвечает за распределение подов по нодам. Учитывает ресурсы, affinity/anti-affinity правила, taints/tolerations.

4. **kube-controller-manager** - запускает контроллеры:
   - Node Controller - следит за состоянием нод
   - Replication Controller - поддерживает нужное количество реплик
   - Endpoints Controller - связывает Services и Pods
   - Service Account Controller - создаёт аккаунты для namespace'ов

5. **cloud-controller-manager** (опционально) - взаимодействует с облачным провайдером (AWS, GCP, Azure).

**Ключевые моменты:**
- etcd - единственный stateful компонент, требует резервного копирования
- kube-apiserver - единственная точка входа в кластер
- Все компоненты могут работать в режиме HA (несколько реплик)

---

### Вопрос 2: Какие компоненты работают на Worker Node?

**Ответ:**

На каждой рабочей ноде запущены:

1. **kubelet** - агент, который:
   - Получает PodSpec от API server
   - Запускает контейнеры через container runtime
   - Отслеживает состояние подов и репортит обратно
   - Выполняет liveness/readiness probes
   - Монтирует volumes

2. **kube-proxy** - сетевой прокси:
   - Реализует Service abstraction
   - Управляет iptables/IPVS правилами для маршрутизации трафика
   - Обеспечивает load balancing между подами

3. **Container Runtime** - среда выполнения контейнеров:
   - containerd (наиболее распространён)
   - CRI-O
   - Docker (deprecated с v1.24)

**Ключевые моменты:**
- kubelet НЕ запускается в контейнере, это systemd-сервис
- kube-proxy может работать в режиме iptables или IPVS
- Container runtime должен поддерживать CRI (Container Runtime Interface)

---

### Вопрос 3: Что такое etcd и почему он важен?

**Ответ:**

**etcd** - распределённое, надёжное key-value хранилище, написанное на Go. В Kubernetes используется как единственный источник правды (single source of truth) о состоянии кластера.

**Хранит:**
- Конфигурацию всех объектов (Pods, Services, ConfigMaps и т.д.)
- Состояние кластера
- Секреты (в зашифрованном виде при правильной настройке)
- Метаданные

**Характеристики:**
- Использует алгоритм консенсуса Raft
- Требует нечётное количество нод (1, 3, 5) для кворума
- Обеспечивает strong consistency

**Резервное копирование:**
```bash
# Создание снапшота
etcdctl snapshot save /backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Восстановление
etcdctl snapshot restore /backup/etcd-snapshot.db
```

**Ключевые моменты:**
- Потеря etcd = потеря всего кластера
- Рекомендуется размещать etcd на SSD
- В production используйте минимум 3 ноды etcd

---

### Вопрос 4: Чем отличается Deployment от StatefulSet?

**Ответ:**

| Характеристика | Deployment | StatefulSet |
|----------------|------------|-------------|
| Идентичность подов | Все поды одинаковы | Каждый под имеет уникальный идентификатор |
| Порядок создания | Параллельно | Последовательно (0, 1, 2...) |
| Порядок удаления | Произвольный | Обратный порядок |
| Имена подов | Случайный хеш (app-7d8f9-xyz) | Упорядоченные (app-0, app-1, app-2) |
| Хранилище | Общий PVC или без состояния | volumeClaimTemplates - отдельный PVC для каждого пода |
| Сетевая идентичность | Нет гарантий | Стабильный DNS (pod-0.service.namespace) |

**Когда использовать StatefulSet:**
- Базы данных (PostgreSQL, MySQL, MongoDB)
- Распределённые системы (Kafka, Zookeeper, etcd)
- Приложения, требующие стабильной сетевой идентичности

**Пример StatefulSet:**
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: "postgres"
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:15
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
```

**Ключевые моменты:**
- StatefulSet требует Headless Service (clusterIP: None)
- При удалении StatefulSet PVC не удаляются автоматически
- Используйте Deployment для stateless приложений

---

### Вопрос 5: Что такое DaemonSet и когда его использовать?

**Ответ:**

**DaemonSet** гарантирует, что на каждой (или выбранной) ноде кластера запущена одна копия пода.

**Типичные use cases:**
- Сбор логов (Fluentd, Filebeat, Fluent Bit)
- Мониторинг ноды (Node Exporter, cAdvisor)
- Сетевые плагины (CNI: Calico, Cilium, Flannel)
- Хранилище (Longhorn, OpenEBS)
- Агенты безопасности

**Пример DaemonSet для Node Exporter:**
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      hostNetwork: true
      hostPID: true
      containers:
      - name: node-exporter
        image: prom/node-exporter:v1.6.1
        ports:
        - containerPort: 9100
        securityContext:
          privileged: true
      tolerations:
      - operator: Exists  # Запускать на всех нодах, включая master
```

**Управление размещением:**
```yaml
spec:
  template:
    spec:
      nodeSelector:
        node-type: worker
      # или affinity для более сложной логики
```

**Ключевые моменты:**
- При добавлении новой ноды под автоматически запускается
- При удалении ноды под удаляется
- Используйте tolerations для запуска на master-нодах

---

## Networking

### Вопрос 6: Объясните типы Service в Kubernetes

**Ответ:**

**1. ClusterIP (по умолчанию)**
- Создаёт внутренний IP, доступный только внутри кластера
- Используется для внутренней коммуникации между сервисами

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
```

**2. NodePort**
- Открывает порт на каждой ноде кластера (30000-32767)
- Доступен извне по `<NodeIP>:<NodePort>`

```yaml
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080  # опционально, иначе назначится автоматически
```

**3. LoadBalancer**
- Создаёт внешний балансировщик нагрузки (в облаке)
- Автоматически создаёт NodePort и ClusterIP

```yaml
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 8080
```

**4. ExternalName**
- Создаёт CNAME запись для внешнего сервиса
- Не создаёт proxy, просто DNS алиас

```yaml
spec:
  type: ExternalName
  externalName: my.database.example.com
```

**5. Headless Service (clusterIP: None)**
- Не создаёт единый IP
- DNS возвращает IP всех подов напрямую
- Используется для StatefulSet

```yaml
spec:
  clusterIP: None
  selector:
    app: my-stateful-app
```

**Ключевые моменты:**
- ClusterIP для внутренних сервисов
- NodePort для тестирования/dev окружений
- LoadBalancer для production в облаке
- Ingress - предпочтительный способ для HTTP трафика

---

### Вопрос 7: Что такое Ingress и Ingress Controller?

**Ответ:**

**Ingress** - объект Kubernetes, определяющий правила маршрутизации HTTP/HTTPS трафика к сервисам.

**Ingress Controller** - компонент, который реализует эти правила. Примеры:
- NGINX Ingress Controller
- Traefik
- HAProxy Ingress
- Kong Ingress
- AWS ALB Ingress Controller

**Возможности Ingress:**
- Маршрутизация по хосту и пути
- TLS termination
- Load balancing
- Rewrite rules

**Пример Ingress:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-tls
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
```

**pathType варианты:**
- `Prefix` - совпадение по префиксу пути
- `Exact` - точное совпадение
- `ImplementationSpecific` - зависит от Ingress Controller

**Ключевые моменты:**
- Ingress без Controller не работает
- Один Ingress Controller может обслуживать много Ingress ресурсов
- Для TCP/UDP трафика Ingress не подходит (используйте NodePort/LoadBalancer)

---

### Вопрос 8: Что такое Network Policy?

**Ответ:**

**Network Policy** - ресурс для контроля сетевого трафика между подами на уровне L3/L4 (IP/порт).

**По умолчанию:** все поды могут общаться друг с другом без ограничений.

**Типы правил:**
- `ingress` - входящий трафик к подам
- `egress` - исходящий трафик от подов

**Пример: разрешить трафик только от определённых подов:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-allow-frontend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    - namespaceSelector:
        matchLabels:
          env: production
    ports:
    - protocol: TCP
      port: 8080
```

**Пример: запретить весь входящий трафик (default deny):**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}  # применяется ко всем подам в namespace
  policyTypes:
  - Ingress
```

**Пример: разрешить egress только к определённым IP:**
```yaml
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 10.0.0.0/24
        except:
        - 10.0.0.1/32
    ports:
    - protocol: TCP
      port: 5432
```

**Ключевые моменты:**
- Требует CNI с поддержкой Network Policy (Calico, Cilium, Weave Net)
- Flannel НЕ поддерживает Network Policy
- Network Policy аддитивны - если создано несколько, применяются все
- Пустой podSelector `{}` означает "все поды в namespace"

---

### Вопрос 9: Что такое CNI и какие плагины вы знаете?

**Ответ:**

**CNI (Container Network Interface)** - стандарт для настройки сетевых интерфейсов Linux-контейнеров. Определяет API между container runtime и сетевым плагином.

**Популярные CNI плагины:**

| Плагин | Особенности |
|--------|-------------|
| **Calico** | L3 маршрутизация, Network Policy, BGP, высокая производительность |
| **Cilium** | eBPF-based, L7 policy, observability, высокая производительность |
| **Flannel** | Простой, overlay network (VXLAN), НЕТ Network Policy |
| **Weave Net** | Mesh network, encryption, Network Policy |
| **Canal** | Flannel + Calico Network Policy |
| **Antrea** | VMware, OVS-based, Network Policy |

**Выбор CNI:**
- **Flannel** - для простых инсталляций без Network Policy
- **Calico** - production-ready, хорошая документация
- **Cilium** - если нужен L7 policy и observability

**Проверка CNI:**
```bash
# Посмотреть какой CNI установлен
ls /etc/cni/net.d/
cat /etc/cni/net.d/10-calico.conflist

# Посмотреть поды CNI
kubectl get pods -n kube-system | grep -E "calico|cilium|flannel|weave"
```

**Ключевые моменты:**
- CNI плагин должен быть установлен до запуска подов
- Смена CNI требует пересоздания кластера или сложных миграций
- Calico и Cilium - наиболее распространённый выбор для production

---

## Storage

### Вопрос 10: Объясните концепцию PV, PVC и StorageClass

**Ответ:**

**PersistentVolume (PV)** - кусок хранилища в кластере, созданный администратором или динамически через StorageClass. Lifecycle независим от подов.

**PersistentVolumeClaim (PVC)** - запрос на хранилище от пользователя. Привязывается к PV.

**StorageClass** - определяет "класс" хранилища и провизионер для динамического создания PV.

**Жизненный цикл:**
```
StorageClass (шаблон)
       │
       ▼
PVC (запрос) ──────► PV (создаётся динамически или привязывается к существующему)
       │
       ▼
Pod (использует PVC)
```

**Пример StorageClass для Longhorn:**
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: longhorn
provisioner: driver.longhorn.io
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
parameters:
  numberOfReplicas: "3"
  staleReplicaTimeout: "2880"
```

**Пример PVC:**
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: longhorn
  resources:
    requests:
      storage: 10Gi
```

**Пример использования в Pod:**
```yaml
spec:
  containers:
  - name: app
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: my-pvc
```

**Access Modes:**
- `ReadWriteOnce (RWO)` - один узел может монтировать для чтения/записи
- `ReadOnlyMany (ROX)` - много узлов могут монтировать только для чтения
- `ReadWriteMany (RWX)` - много узлов могут монтировать для чтения/записи

**Reclaim Policy:**
- `Delete` - PV удаляется вместе с PVC
- `Retain` - PV сохраняется после удаления PVC

**Ключевые моменты:**
- StorageClass позволяет динамически создавать PV
- volumeBindingMode: WaitForFirstConsumer - создаёт PV только когда под запланирован
- Не все хранилища поддерживают RWX

---

### Вопрос 11: Что такое Longhorn и как он работает?

**Ответ:**

**Longhorn** - распределённая система хранения для Kubernetes от Rancher/SUSE. Предоставляет block storage с репликацией.

**Архитектура:**
```
┌─────────────────────────────────────────────────┐
│                   Longhorn UI                    │
└────────────────────────┬────────────────────────┘
                         │
┌────────────────────────┴────────────────────────┐
│              Longhorn Manager                    │
│         (DaemonSet на каждой ноде)              │
└────────────────────────┬────────────────────────┘
                         │
┌────────────────────────┴────────────────────────┐
│     ┌─────────┐ ┌─────────┐ ┌─────────┐        │
│     │ Engine  │ │ Engine  │ │ Engine  │        │
│     │ (iSCSI) │ │ (iSCSI) │ │ (iSCSI) │        │
│     └────┬────┘ └────┬────┘ └────┬────┘        │
│          │           │           │              │
│     ┌────┴────┐ ┌────┴────┐ ┌────┴────┐        │
│     │Replica 1│ │Replica 2│ │Replica 3│        │
│     │ Node A  │ │ Node B  │ │ Node C  │        │
│     └─────────┘ └─────────┘ └─────────┘        │
└─────────────────────────────────────────────────┘
```

**Особенности:**
- Репликация данных между нодами
- Snapshots и backups (S3-совместимые хранилища)
- DR (Disaster Recovery) через backup/restore
- Incremental backups
- Мониторинг через Prometheus
- UI для управления

**Установка:**
```bash
# Через Helm
helm repo add longhorn https://charts.longhorn.io
helm install longhorn longhorn/longhorn -n longhorn-system --create-namespace
```

**Требования:**
- open-iscsi на нодах
- NFSv4 client (для RWX volumes)
- Минимум 3 ноды для репликации

**Troubleshooting команды:**
```bash
# Проверить состояние volumes
kubectl -n longhorn-system get volumes.longhorn.io

# Проверить replicas
kubectl -n longhorn-system get replicas.longhorn.io

# Логи Longhorn Manager
kubectl -n longhorn-system logs -l app=longhorn-manager

# Проверить iSCSI на ноде
iscsiadm -m session
```

**Ключевые моменты:**
- Longhorn использует local storage нод и реплицирует между ними
- Каждый volume имеет dedicated engine (iSCSI target)
- При потере ноды автоматически перестраивает реплики
- Хорошо подходит для bare-metal и on-premise

---

## ConfigMaps и Secrets

### Вопрос 12: Чем отличается ConfigMap от Secret?

**Ответ:**

| Характеристика | ConfigMap | Secret |
|----------------|-----------|--------|
| Назначение | Конфигурация приложений | Чувствительные данные |
| Кодирование | Plain text | Base64 |
| Шифрование в etcd | Нет (по умолчанию) | Можно включить |
| Размер | До 1 МБ | До 1 МБ |
| Монтирование | Как файл или env var | Как файл или env var |

**ConfigMap пример:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
  LOG_LEVEL: info
  config.yaml: |
    database:
      host: postgres
      port: 5432
```

**Secret пример:**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  username: YWRtaW4=        # base64 encoded "admin"
  password: cGFzc3dvcmQxMjM= # base64 encoded "password123"
```

**Создание Secret из командной строки:**
```bash
# Создание
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal=password=password123

# Или из файлов
kubectl create secret generic tls-secret \
  --from-file=tls.crt=./cert.pem \
  --from-file=tls.key=./key.pem
```

**Использование в Pod:**
```yaml
spec:
  containers:
  - name: app
    envFrom:
    - configMapRef:
        name: app-config
    - secretRef:
        name: db-credentials
    # Или отдельные переменные
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
    # Или как volume
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
  volumes:
  - name: config-volume
    configMap:
      name: app-config
```

**Ключевые моменты:**
- Base64 - НЕ шифрование, а кодирование
- Для реального шифрования используйте Sealed Secrets или External Secrets Operator
- ConfigMap/Secret обновления НЕ перезапускают поды автоматически
- Используйте checksum annotation в Deployment для автоматического рестарта

---

## Troubleshooting

### Вопрос 13: Под в статусе Pending - как диагностировать?

**Ответ:**

**Шаг 1: Посмотреть события пода**
```bash
kubectl describe pod <pod-name>
# Смотрим секцию Events в конце вывода
```

**Частые причины Pending:**

**1. Недостаточно ресурсов:**
```
Events:
  Warning  FailedScheduling  0/3 nodes are available: 
    3 Insufficient cpu, 3 Insufficient memory.
```
Решение: уменьшить requests или добавить ноды

**2. Node Selector не совпадает:**
```
Events:
  Warning  FailedScheduling  0/3 nodes are available: 
    3 node(s) didn't match node selector.
```
Решение: проверить labels на нодах

**3. Taints на нодах:**
```
Events:
  Warning  FailedScheduling  0/3 nodes are available: 
    3 node(s) had taints that the pod didn't tolerate.
```
Решение: добавить tolerations в pod spec

**4. PVC не привязан:**
```
Events:
  Warning  FailedScheduling  0/3 nodes are available: 
    persistentvolumeclaim "my-pvc" not found
```
Решение: создать PVC или проверить StorageClass

**5. Affinity rules:**
```
Events:
  Warning  FailedScheduling  0/3 nodes are available: 
    3 node(s) didn't match pod affinity/anti-affinity rules.
```

**Команды для диагностики:**
```bash
# Проверить события в namespace
kubectl get events --sort-by='.lastTimestamp'

# Проверить ресурсы нод
kubectl describe nodes | grep -A 5 "Allocated resources"

# Проверить taints
kubectl describe nodes | grep Taints

# Проверить PVC
kubectl get pvc
```

**Ключевые моменты:**
- Всегда начинайте с `kubectl describe pod`
- Проверяйте Events - там обычно написана причина
- Если ресурсов не хватает - смотрите requests, не limits

---

### Вопрос 14: Под в статусе CrashLoopBackOff - как диагностировать?

**Ответ:**

**CrashLoopBackOff** означает, что контейнер падает сразу после запуска и Kubernetes пытается его перезапустить с экспоненциальной задержкой.

**Диагностика:**

```bash
# 1. Посмотреть статус и количество рестартов
kubectl get pod <pod-name>

# 2. Посмотреть логи текущего контейнера
kubectl logs <pod-name>

# 3. Посмотреть логи предыдущего упавшего контейнера
kubectl logs <pod-name> --previous

# 4. Для multi-container pod
kubectl logs <pod-name> -c <container-name> --previous

# 5. Детальная информация
kubectl describe pod <pod-name>
```

**Частые причины:**

**1. Ошибка в приложении:**
```bash
kubectl logs <pod-name> --previous
# Смотрим stack trace или error message
```

**2. Неправильная команда/entrypoint:**
```yaml
# Проблема - команда сразу завершается
command: ["echo", "hello"]

# Решение - команда которая работает постоянно
command: ["sleep", "infinity"]
```

**3. Отсутствует конфиг или secret:**
```
Error: configmap "app-config" not found
```

**4. Проблемы с liveness probe:**
```yaml
# Probe слишком строгая
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 5   # Может быть слишком мало
  periodSeconds: 5
```

**5. OOMKilled (нехватка памяти):**
```bash
kubectl describe pod <pod-name> | grep -A 3 "Last State"
# Если Reason: OOMKilled - увеличить memory limit
```

**6. Permission denied:**
```bash
# Контейнер пытается слушать privileged port или писать в read-only
kubectl logs <pod-name> --previous | grep -i permission
```

**Ключевые моменты:**
- `--previous` показывает логи упавшего контейнера
- OOMKilled часто не виден в логах, только в describe
- Проверьте что приложение не падает сразу при старте

---

### Вопрос 15: Под в статусе ImagePullBackOff - как решить?

**Ответ:**

**ImagePullBackOff** - Kubernetes не может скачать Docker образ.

**Диагностика:**
```bash
kubectl describe pod <pod-name>
# Смотрим Events
```

**Частые причины и решения:**

**1. Образ не существует:**
```
Failed to pull image "myapp:v1.0": rpc error: code = NotFound
```
Решение: проверить имя и тег образа

**2. Приватный registry без credentials:**
```
Failed to pull image: unauthorized: authentication required
```
Решение: создать imagePullSecret
```bash
# Создание secret
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=user \
  --docker-password=password \
  --docker-email=user@example.com

# Использование в pod
spec:
  imagePullSecrets:
  - name: regcred
  containers:
  - name: app
    image: registry.example.com/myapp:v1.0
```

**3. Сетевые проблемы:**
```
Failed to pull image: dial tcp: lookup registry.example.com: no such host
```
Решение: проверить DNS и сетевую доступность registry

**4. Rate limiting (Docker Hub):**
```
toomanyrequests: You have reached your pull rate limit
```
Решение: 
- Использовать authenticated pulls
- Настроить mirror registry
- Использовать другой registry

**5. Неправильный тег:**
```
Failed to pull image "nginx:latests": manifest unknown
```
Решение: проверить правильность тега (опечатка `latests` вместо `latest`)

**Проверка доступности образа:**
```bash
# На ноде
crictl pull registry.example.com/myapp:v1.0

# Или через Docker
docker pull registry.example.com/myapp:v1.0
```

**Ключевые моменты:**
- imagePullSecrets можно добавить в ServiceAccount для всех подов
- Используйте конкретные теги, избегайте `latest`
- Для production настройте внутренний mirror registry

---

### Вопрос 16: Как получить shell внутри контейнера?

**Ответ:**

**Основные команды:**

```bash
# Получить shell в контейнере
kubectl exec -it <pod-name> -- /bin/bash

# Если bash нет (alpine, distroless)
kubectl exec -it <pod-name> -- /bin/sh

# Для multi-container pod
kubectl exec -it <pod-name> -c <container-name> -- /bin/bash

# Выполнить одну команду
kubectl exec <pod-name> -- ls -la /app

# Копировать файлы из/в контейнер
kubectl cp <pod-name>:/path/to/file ./local-file
kubectl cp ./local-file <pod-name>:/path/to/file
```

**Если контейнер без shell (distroless):**
```bash
# Использовать ephemeral debug container (K8s 1.23+)
kubectl debug -it <pod-name> --image=busybox --target=<container-name>

# Или создать debug pod с теми же volumes
kubectl run debug --rm -it --image=busybox --overrides='
{
  "spec": {
    "containers": [{
      "name": "debug",
      "image": "busybox",
      "stdin": true,
      "tty": true,
      "volumeMounts": [{
        "name": "data",
        "mountPath": "/data"
      }]
    }],
    "volumes": [{
      "name": "data",
      "persistentVolumeClaim": {
        "claimName": "my-pvc"
      }
    }]
  }
}'
```

**Полезные команды внутри контейнера:**
```bash
# Проверить сетевую доступность
curl -v http://service-name:port
wget -qO- http://service-name:port

# DNS резолвинг
nslookup kubernetes.default
cat /etc/resolv.conf

# Переменные окружения
env | grep -i service

# Проверить файловую систему
df -h
ls -la /app
```

**Ключевые моменты:**
- `-it` нужен для интерактивного режима
- Некоторые образы не имеют shell - используйте debug containers
- `kubectl cp` требует tar внутри контейнера

---

### Вопрос 17: Как посмотреть использование ресурсов подами и нодами?

**Ответ:**

**Требования:** должен быть установлен Metrics Server

```bash
# Проверить наличие metrics-server
kubectl get deployment metrics-server -n kube-system
```

**Команды:**

```bash
# Ресурсы подов
kubectl top pods
kubectl top pods -n <namespace>
kubectl top pods --all-namespaces
kubectl top pod <pod-name>

# Ресурсы нод
kubectl top nodes

# Сортировка по CPU
kubectl top pods --sort-by=cpu

# Сортировка по памяти
kubectl top pods --sort-by=memory
```

**Пример вывода:**
```
NAME                     CPU(cores)   MEMORY(bytes)   
nginx-7d8f9-abc123       2m           15Mi           
postgres-0               50m          256Mi          
```

**Детальная информация о ресурсах ноды:**
```bash
kubectl describe node <node-name>

# В выводе есть секции:
# Capacity - общие ресурсы ноды
# Allocatable - доступно для подов
# Allocated resources - сколько запрошено подами
```

**Если metrics-server не установлен:**
```bash
# Установка через kubectl
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Или через Helm
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
helm install metrics-server metrics-server/metrics-server -n kube-system
```

**Альтернативы без metrics-server:**
```bash
# На ноде напрямую
crictl stats

# Через Prometheus/Grafana
# Используйте дашборды для визуализации
```

**Ключевые моменты:**
- `kubectl top` показывает реальное потребление, не requests/limits
- Metrics Server хранит данные только за последние несколько минут
- Для истории используйте Prometheus

---

## RBAC и безопасность

### Вопрос 18: Объясните RBAC в Kubernetes

**Ответ:**

**RBAC (Role-Based Access Control)** - система управления доступом на основе ролей.

**Основные объекты:**

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│    Subject      │────►│   RoleBinding   │────►│      Role       │
│ (User/Group/SA) │     │ ClusterRoleBinding│    │   ClusterRole   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
                                                        ▼
                                               ┌─────────────────┐
                                               │   Resources     │
                                               │  (pods, secrets)│
                                               └─────────────────┘
```

**Role vs ClusterRole:**
- **Role** - действует в рамках namespace
- **ClusterRole** - действует на уровне всего кластера

**Пример Role:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
- apiGroups: [""]       # "" означает core API group
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
- apiGroups: [""]
  resources: ["pods/log"]
  verbs: ["get"]
```

**Пример ClusterRole:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: secret-reader
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get", "watch", "list"]
```

**RoleBinding - привязка Role к Subject:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
- kind: ServiceAccount
  name: my-service-account
  namespace: default
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

**Проверка доступа:**
```bash
# Проверить что может делать пользователь
kubectl auth can-i list pods --as=jane
kubectl auth can-i create deployments --as=system:serviceaccount:default:my-sa

# Список всех разрешений
kubectl auth can-i --list --as=jane
```

**Verbs (действия):**
- `get` - получить конкретный ресурс
- `list` - получить список ресурсов
- `watch` - следить за изменениями
- `create` - создать
- `update` - обновить
- `patch` - частично обновить
- `delete` - удалить
- `deletecollection` - удалить коллекцию

**Ключевые моменты:**
- Принцип наименьших привилегий - давайте только необходимые права
- ServiceAccount автоматически создаётся в каждом namespace
- ClusterRoleBinding даёт права на весь кластер

---

### Вопрос 19: Что такое ServiceAccount и для чего используется?

**Ответ:**

**ServiceAccount** - идентификация для процессов, запущенных в подах. Используется для аутентификации в Kubernetes API.

**Автоматическое поведение:**
- В каждом namespace есть default ServiceAccount
- Каждый под получает ServiceAccount (default если не указан другой)
- Token автоматически монтируется в `/var/run/secrets/kubernetes.io/serviceaccount/`

**Создание ServiceAccount:**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-service-account
  namespace: default
```

**Использование в Pod:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  serviceAccountName: my-service-account
  containers:
  - name: app
    image: my-app
```

**Отключение автоматического монтирования токена:**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: no-token-sa
automountServiceAccountToken: false

# Или на уровне пода
spec:
  automountServiceAccountToken: false
```

**Связывание с imagePullSecrets:**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-sa
imagePullSecrets:
- name: regcred
```

**Использование токена для доступа к API:**
```bash
# Внутри пода
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
CACERT=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt

curl --cacert $CACERT \
     -H "Authorization: Bearer $TOKEN" \
     https://kubernetes.default.svc/api/v1/namespaces/default/pods
```

**Ключевые моменты:**
- ServiceAccount для подов, User для людей
- Не используйте default ServiceAccount для production приложений
- Создавайте отдельные SA с минимальными правами

---

## Практические задачи

### Вопрос 20: Как сделать rolling update и откатить его?

**Ответ:**

**Rolling Update - обновление без простоя:**
```bash
# Обновить образ
kubectl set image deployment/my-app my-container=my-image:v2

# Или редактировать манифест
kubectl edit deployment my-app

# Или применить обновлённый YAML
kubectl apply -f deployment.yaml
```

**Стратегия в Deployment:**
```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1    # Максимум 1 под недоступен
      maxSurge: 1          # Максимум 1 дополнительный под
```

**Наблюдение за процессом:**
```bash
# Статус rollout
kubectl rollout status deployment/my-app

# История версий
kubectl rollout history deployment/my-app

# Детали конкретной ревизии
kubectl rollout history deployment/my-app --revision=2
```

**Откат (Rollback):**
```bash
# Откатить на предыдущую версию
kubectl rollout undo deployment/my-app

# Откатить на конкретную ревизию
kubectl rollout undo deployment/my-app --to-revision=2
```

**Пауза и возобновление:**
```bash
# Приостановить rollout
kubectl rollout pause deployment/my-app

# Возобновить
kubectl rollout resume deployment/my-app
```

**Сохранение истории (для undo):**
```yaml
spec:
  revisionHistoryLimit: 10  # Хранить последние 10 ReplicaSets
```

**Ключевые моменты:**
- По умолчанию strategy: RollingUpdate
- История хранится в старых ReplicaSets
- Используйте `--record` для сохранения команды (deprecated, используйте annotations)

---

### Вопрос 21: Как настроить автоскейлинг подов?

**Ответ:**

**Horizontal Pod Autoscaler (HPA)** - автоматическое масштабирование количества подов.

**Требования:**
- Установлен Metrics Server
- Заданы resources.requests в контейнерах

**Создание HPA:**
```bash
# Через команду
kubectl autoscale deployment my-app \
  --min=2 \
  --max=10 \
  --cpu-percent=80
```

**Через YAML:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 80
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # Ждать 5 минут перед scale down
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
```

**Проверка HPA:**
```bash
kubectl get hpa
kubectl describe hpa my-app-hpa
```

**Пример вывода:**
```
NAME         REFERENCE           TARGETS   MINPODS   MAXPODS   REPLICAS
my-app-hpa   Deployment/my-app   45%/80%   2         10        3
```

**Custom Metrics (для масштабирования по другим метрикам):**
```yaml
metrics:
- type: Pods
  pods:
    metric:
      name: requests_per_second
    target:
      type: AverageValue
      averageValue: 1000
```

**Vertical Pod Autoscaler (VPA):**
- Автоматически настраивает requests/limits
- Требует отдельной установки
- Не работает одновременно с HPA на CPU/Memory

**Ключевые моменты:**
- HPA смотрит на реальное потребление относительно requests
- stabilizationWindowSeconds предотвращает "пилу" (частые scale up/down)
- Для custom metrics нужен Prometheus Adapter

---

### Вопрос 22: Как настроить liveness и readiness probes?

**Ответ:**

**Probes** - механизм проверки состояния контейнера.

**Типы проб:**

| Probe | Назначение | При неудаче |
|-------|------------|-------------|
| **livenessProbe** | Проверяет, что приложение живо | Контейнер перезапускается |
| **readinessProbe** | Проверяет готовность принимать трафик | Под убирается из Service |
| **startupProbe** | Проверка при запуске (для медленных приложений) | Контейнер перезапускается |

**Типы проверок:**

**1. HTTP GET:**
```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
    httpHeaders:
    - name: Custom-Header
      value: Awesome
  initialDelaySeconds: 15
  periodSeconds: 10
  timeoutSeconds: 5
  successThreshold: 1
  failureThreshold: 3
```

**2. TCP Socket:**
```yaml
readinessProbe:
  tcpSocket:
    port: 3306
  initialDelaySeconds: 5
  periodSeconds: 10
```

**3. Exec (выполнение команды):**
```yaml
livenessProbe:
  exec:
    command:
    - cat
    - /tmp/healthy
  initialDelaySeconds: 5
  periodSeconds: 5
```

**4. gRPC (K8s 1.24+):**
```yaml
livenessProbe:
  grpc:
    port: 50051
  initialDelaySeconds: 10
```

**Параметры:**
- `initialDelaySeconds` - задержка перед первой проверкой
- `periodSeconds` - интервал между проверками (default: 10)
- `timeoutSeconds` - таймаут проверки (default: 1)
- `successThreshold` - сколько успешных проверок нужно (default: 1)
- `failureThreshold` - сколько неудач до действия (default: 3)

**Типичная конфигурация:**
```yaml
spec:
  containers:
  - name: app
    image: my-app:v1
    ports:
    - containerPort: 8080
    startupProbe:
      httpGet:
        path: /healthz
        port: 8080
      failureThreshold: 30
      periodSeconds: 10
      # До 5 минут на старт (30 * 10 = 300 секунд)
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      periodSeconds: 10
      failureThreshold: 3
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      periodSeconds: 5
      failureThreshold: 3
```

**Ключевые моменты:**
- Используйте startupProbe для приложений с долгим стартом
- livenessProbe не должен проверять зависимости (БД, другие сервисы)
- readinessProbe может проверять зависимости
- Слишком агрессивные probes могут вызывать лишние рестарты

---

### Вопрос 23: Что такое Taints и Tolerations?

**Ответ:**

**Taints** - метки на нодах, которые "отталкивают" поды.
**Tolerations** - разрешение поду игнорировать определённые taints.

**Добавление taint на ноду:**
```bash
# Формат: key=value:effect
kubectl taint nodes node1 dedicated=gpu:NoSchedule

# Несколько taint-ов
kubectl taint nodes node1 special=true:NoExecute
```

**Effects (эффекты):**
- `NoSchedule` - новые поды не будут планироваться
- `PreferNoSchedule` - scheduler попытается избежать, но не гарантирует
- `NoExecute` - существующие поды будут эвакуированы, новые не будут планироваться

**Toleration в Pod:**
```yaml
spec:
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "gpu"
    effect: "NoSchedule"
  
  # Или для любого значения
  - key: "special"
    operator: "Exists"
    effect: "NoExecute"
    tolerationSeconds: 3600  # Сколько секунд оставаться на ноде
  
  # Tolerate всё (для DaemonSet)
  - operator: "Exists"
```

**Удаление taint:**
```bash
kubectl taint nodes node1 dedicated=gpu:NoSchedule-
```

**Типичные use cases:**

**1. Выделенные ноды для определённых workloads:**
```bash
kubectl taint nodes gpu-node-1 gpu=true:NoSchedule
kubectl label nodes gpu-node-1 gpu=true
```

**2. Master nodes (уже имеют taint по умолчанию):**
```bash
# Просмотр
kubectl describe node master | grep Taint

# Типичный вывод:
Taints: node-role.kubernetes.io/control-plane:NoSchedule
```

**3. Корректное завершение при NoExecute:**
```yaml
tolerations:
- key: "node.kubernetes.io/unreachable"
  operator: "Exists"
  effect: "NoExecute"
  tolerationSeconds: 300
```

**Ключевые моменты:**
- Taints отталкивают, Tolerations разрешают
- Используйте вместе с nodeSelector или nodeAffinity для полного контроля
- DaemonSet имеют tolerations по умолчанию для некоторых taints

---

### Вопрос 24: Что такое Pod Disruption Budget (PDB)?

**Ответ:**

**PDB** ограничивает количество подов, которые могут быть недоступны одновременно при добровольных прерываниях (voluntary disruptions).

**Voluntary disruptions:**
- Drain ноды
- Обновление кластера
- Autoscaling scale down
- Удаление Deployment/ReplicaSet

**Involuntary disruptions (PDB не защищает):**
- Сбой hardware
- Kernel panic
- OOM kill

**Пример PDB:**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
spec:
  # Вариант 1: минимум доступных подов
  minAvailable: 2
  
  # Вариант 2: максимум недоступных (альтернатива minAvailable)
  # maxUnavailable: 1
  
  selector:
    matchLabels:
      app: my-app
```

**С процентами:**
```yaml
spec:
  minAvailable: "50%"
  # или
  maxUnavailable: "25%"
```

**Проверка:**
```bash
kubectl get pdb
kubectl describe pdb my-app-pdb
```

**Пример вывода:**
```
NAME         MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
my-app-pdb   2               N/A               1                     1h
```

**Практический пример:**
```bash
# Если PDB нарушается, drain будет ждать
kubectl drain node1 --ignore-daemonsets --delete-emptydir-data

# Сообщение:
# evicting pod default/my-app-xyz
# error when evicting pods/"my-app-xyz" -n "default": 
# Cannot evict pod as it would violate the pod's disruption budget.
```

**Ключевые моменты:**
- PDB критичен для production workloads
- Не устанавливайте minAvailable равным количеству реплик
- PDB работает только для voluntary disruptions
- Используйте для stateful приложений и критичных сервисов

---

### Вопрос 25: Как работает kube-proxy?

**Ответ:**

**kube-proxy** - сетевой компонент на каждой ноде, реализующий абстракцию Kubernetes Service.

**Режимы работы:**

**1. iptables mode (default):**
- Создаёт iptables правила для маршрутизации
- Использует DNAT для перенаправления трафика
- Случайный выбор backend (round-robin через iptables)

```bash
# Посмотреть правила
iptables -t nat -L KUBE-SERVICES -n
```

**2. IPVS mode:**
- Использует Linux IPVS (IP Virtual Server)
- Лучше масштабируется (O(1) vs O(n) для iptables)
- Больше алгоритмов балансировки (rr, lc, dh, sh, sed, nq)

```bash
# Включение IPVS
# В kube-proxy конфигурации:
mode: "ipvs"
ipvs:
  scheduler: "rr"  # round-robin

# Проверка
ipvsadm -L -n
```

**3. userspace mode (legacy):**
- Устаревший режим
- Весь трафик идёт через процесс kube-proxy
- Медленный, не используйте

**Как работает (iptables):**
```
Client Pod
    │
    ▼
iptables PREROUTING
    │
    ▼
KUBE-SERVICES chain
    │ (match Service ClusterIP)
    ▼
KUBE-SVC-XXX chain
    │ (random selection)
    ▼
KUBE-SEP-YYY chain
    │ (DNAT to Pod IP)
    ▼
Backend Pod
```

**Сравнение:**
| Характеристика | iptables | IPVS |
|----------------|----------|------|
| Масштабируемость | До ~5000 сервисов | До ~100000 сервисов |
| Производительность | Хорошая | Отличная |
| Алгоритмы LB | Round-robin | rr, lc, dh, sh, sed, nq |
| Сложность | Низкая | Средняя |

**Проверка режима:**
```bash
kubectl get configmap kube-proxy -n kube-system -o yaml | grep mode
```

**Ключевые моменты:**
- kube-proxy не проксирует трафик (несмотря на название)
- Для больших кластеров используйте IPVS
- Calico и Cilium могут заменить kube-proxy

---

## Rancher, RKE, Deckhouse

### Вопрос 26: Что такое Rancher и для чего используется?

**Ответ:**

**Rancher** - платформа управления множеством Kubernetes кластеров.

**Основные возможности:**
- Создание и управление кластерами (RKE, K3s, imported clusters)
- Единый UI для всех кластеров
- RBAC и multi-tenancy
- Каталог приложений (Helm charts)
- Мониторинг и логирование
- CI/CD через Fleet

**Архитектура:**
```
┌─────────────────────────────────────────┐
│           Rancher Server                │
│     (API, UI, Controllers)              │
└─────────────────┬───────────────────────┘
                  │
    ┌─────────────┼─────────────┐
    ▼             ▼             ▼
┌────────┐  ┌────────┐  ┌────────┐
│Cluster1│  │Cluster2│  │Cluster3│
│  RKE   │  │  EKS   │  │  GKE   │
└────────┘  └────────┘  └────────┘
```

**Установка Rancher:**
```bash
# На существующий кластер через Helm
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable

kubectl create namespace cattle-system

helm install rancher rancher-stable/rancher \
  --namespace cattle-system \
  --set hostname=rancher.my-domain.com \
  --set bootstrapPassword=admin
```

**Ключевые моменты:**
- Rancher сам может работать на Kubernetes (HA setup)
- Поддерживает импорт существующих кластеров
- Longhorn - хранилище от Rancher

---

### Вопрос 27: Что такое RKE и RKE2?

**Ответ:**

**RKE (Rancher Kubernetes Engine)** - инструмент для развёртывания production-ready Kubernetes кластеров.

**RKE1:**
- Использует Docker как container runtime
- Конфигурация через YAML файл (cluster.yml)
- Компоненты control plane запускаются как контейнеры

**cluster.yml пример:**
```yaml
nodes:
  - address: 192.168.1.10
    user: ubuntu
    role: [controlplane, etcd]
    ssh_key_path: ~/.ssh/id_rsa
  - address: 192.168.1.11
    user: ubuntu
    role: [worker]
    ssh_key_path: ~/.ssh/id_rsa

kubernetes_version: "v1.26.9-rancher1-1"

services:
  etcd:
    backup_config:
      enabled: true
      interval_hours: 12
      retention: 6

ingress:
  provider: nginx
```

```bash
# Развёртывание
rke up --config cluster.yml

# Обновление
rke up --config cluster.yml --update

# Бекап etcd
rke etcd snapshot-save --config cluster.yml --name backup-name
```

**RKE2 (RKE Government):**
- Более безопасный (FIPS compliant)
- Использует containerd вместо Docker
- Embedded etcd
- Автоматические security defaults

**Установка RKE2:**
```bash
# На первой ноде (server)
curl -sfL https://get.rke2.io | sh -
systemctl enable rke2-server.service
systemctl start rke2-server.service

# Получить токен
cat /var/lib/rancher/rke2/server/node-token

# На worker нодах
curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="agent" sh -
```

**Ключевые моменты:**
- RKE2 - рекомендуемый выбор для новых инсталляций
- RKE1 требует Docker на нодах
- Оба интегрируются с Rancher

---

### Вопрос 28: Что такое Deckhouse?

**Ответ:**

**Deckhouse** - Kubernetes платформа от Флант (российская компания). Enterprise-ready решение с множеством встроенных модулей.

**Особенности:**
- Декларативная конфигурация через CRD
- Модульная архитектура
- Автоматизация Day-2 операций
- Встроенный мониторинг и логирование
- Автоматические обновления

**Компоненты:**
- Deckhouse Controller - управляет модулями
- Модули: monitoring, ingress-nginx, cert-manager, log-shipper и др.
- Shell-operator - для автоматизации

**Пример конфигурации модуля:**
```yaml
apiVersion: deckhouse.io/v1alpha1
kind: ModuleConfig
metadata:
  name: prometheus
spec:
  enabled: true
  settings:
    retentionDays: 15
    storageClass: longhorn
```

**Установка:**
```bash
# Использует dhctl для установки
dhctl bootstrap \
  --ssh-user=ubuntu \
  --ssh-key=~/.ssh/id_rsa \
  --config=config.yml
```

**config.yml пример:**
```yaml
apiVersion: deckhouse.io/v1
kind: ClusterConfiguration
clusterType: Cloud
cloud:
  provider: OpenStack
  prefix: "production"
podSubnetCIDR: 10.111.0.0/16
serviceSubnetCIDR: 10.222.0.0/16
kubernetesVersion: "1.27"
```

**Ключевые моменты:**
- Хорошо подходит для российского рынка
- Поддерживает on-premise и облака
- Есть Community Edition (бесплатная)
- Сильная интеграция с мониторингом

---

### Вопрос 29: Как обновить Kubernetes кластер с минимальным downtime?

**Ответ:**

**Общая стратегия:**
1. Обновлять по одной minor версии (1.26 → 1.27 → 1.28)
2. Сначала control plane, потом worker nodes
3. Использовать PodDisruptionBudgets

**Для kubeadm кластера:**

```bash
# 1. Проверить план обновления
kubeadm upgrade plan

# 2. Обновить kubeadm на control plane
apt-get update
apt-get install -y kubeadm=1.27.x-00

# 3. Применить обновление control plane
kubeadm upgrade apply v1.27.x

# 4. Обновить kubelet и kubectl на control plane
apt-get install -y kubelet=1.27.x-00 kubectl=1.27.x-00
systemctl daemon-reload
systemctl restart kubelet

# 5. Для каждой worker ноды:
# На control plane:
kubectl drain node-1 --ignore-daemonsets --delete-emptydir-data

# На worker ноде:
apt-get update
apt-get install -y kubeadm=1.27.x-00
kubeadm upgrade node
apt-get install -y kubelet=1.27.x-00
systemctl daemon-reload
systemctl restart kubelet

# На control plane:
kubectl uncordon node-1
```

**Для RKE:**
```bash
# Обновить версию в cluster.yml
kubernetes_version: "v1.27.x-rancher1-1"

# Применить обновление
rke up --config cluster.yml
```

**Для RKE2:**
```bash
# Обновить пакет
curl -sfL https://get.rke2.io | INSTALL_RKE2_VERSION=v1.27.x+rke2r1 sh -
systemctl restart rke2-server
```

**Проверки после обновления:**
```bash
# Версии компонентов
kubectl get nodes
kubectl version

# Состояние подов
kubectl get pods --all-namespaces

# Состояние системных компонентов
kubectl get pods -n kube-system
```

**Ключевые моменты:**
- Всегда делайте бекап etcd перед обновлением
- Читайте release notes для breaking changes
- Тестируйте сначала на staging окружении
- Используйте drain для graceful эвакуации подов

---

### Вопрос 30: Как диагностировать проблемы с DNS в кластере?

**Ответ:**

**DNS в Kubernetes:**
- CoreDNS (или kube-dns) отвечает за DNS resolution
- Поды получают DNS настройки из /etc/resolv.conf
- Формат: `<service>.<namespace>.svc.cluster.local`

**Диагностика:**

**1. Проверить что CoreDNS работает:**
```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns
```

**2. Запустить debug pod:**
```bash
kubectl run dnsutils --image=gcr.io/kubernetes-e2e-test-images/dnsutils:1.3 \
  --rm -it -- /bin/sh
```

**3. Внутри debug pod:**
```bash
# Проверить resolv.conf
cat /etc/resolv.conf

# Должен быть примерно такой вывод:
# nameserver 10.96.0.10
# search default.svc.cluster.local svc.cluster.local cluster.local
# options ndots:5

# Резолвинг сервиса
nslookup kubernetes.default
nslookup my-service.my-namespace

# Полное имя
nslookup my-service.my-namespace.svc.cluster.local

# Внешние адреса
nslookup google.com
```

**4. Частые проблемы:**

**CoreDNS не отвечает:**
```bash
# Проверить endpoints
kubectl get endpoints kube-dns -n kube-system

# Проверить Network Policy
kubectl get networkpolicy -A | grep dns
```

**ndots проблема (медленный резолвинг):**
```yaml
# В pod spec:
spec:
  dnsConfig:
    options:
    - name: ndots
      value: "2"
```

**Нет доступа к внешним DNS:**
```bash
# Проверить upstream DNS в CoreDNS config
kubectl get configmap coredns -n kube-system -o yaml
```

**5. CoreDNS ConfigMap:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        errors
        health
        kubernetes cluster.local in-addr.arpa ip6.arpa {
          pods insecure
          fallthrough in-addr.arpa ip6.arpa
        }
        forward . /etc/resolv.conf
        cache 30
        loop
        reload
        loadbalance
    }
```

**Ключевые моменты:**
- `ndots:5` означает, что имена с менее чем 5 точками будут искаться с search domains
- CoreDNS использует upstream DNS из /etc/resolv.conf ноды
- Проверяйте Network Policy - они могут блокировать DNS трафик (UDP 53)


