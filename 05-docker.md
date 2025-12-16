# Docker - Вопросы для собеседования

## Архитектура и основы

### Вопрос 1: Объясните архитектуру Docker

**Ответ:**

**Docker** использует клиент-серверную архитектуру.

```
┌─────────────────────────────────────────────────────────────┐
│                        Docker Host                          │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                   Docker Daemon                      │   │
│  │                    (dockerd)                         │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │   │
│  │  │ Container 1 │  │ Container 2 │  │ Container 3 │   │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘   │   │
│  │                                                      │   │
│  │  ┌─────────────────────────────────────────────┐     │   │
│  │  │              Images Cache                    │    │   │
│  │  └─────────────────────────────────────────────┘     │   │
│  └──────────────────────────────────────────────────────┘   │
│                            ▲                                │
│                            │ Unix socket / TCP              │
│                            │                                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                   Docker Client                      │   │
│  │                    (docker CLI)                      │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
              ┌─────────────────────────┐
              │     Docker Registry     │
              │    (Docker Hub, etc.)   │
              └─────────────────────────┘
```

**Компоненты:**

**1. Docker Client (docker)**
- CLI для взаимодействия с daemon
- Может подключаться к удалённому daemon

**2. Docker Daemon (dockerd)**
- Управляет образами, контейнерами, сетями, volumes
- Слушает Docker API запросы
- Взаимодействует с containerd

**3. containerd**
- Container runtime
- Управляет жизненным циклом контейнеров
- Используется также в Kubernetes

**4. runc**
- OCI-совместимый runtime
- Фактически запускает контейнеры

**5. Docker Registry**
- Хранилище образов
- Docker Hub - публичный registry
- Можно использовать свой

**Технологии ядра Linux:**
- **Namespaces** - изоляция (pid, net, mnt, uts, ipc, user)
- **Cgroups** - ограничение ресурсов (CPU, memory)
- **Union filesystems** - overlay для слоёв образа

**Ключевые моменты:**
- Docker daemon требует root (или Docker группу)
- containerd может работать без Docker
- Rootless Docker доступен для безопасности

---

### Вопрос 2: Чем контейнер отличается от виртуальной машины?

**Ответ:**

```
Virtual Machine                    Container
┌─────────────────────┐           ┌─────────────────────┐
│       App A         │           │       App A         │
├─────────────────────┤           ├─────────────────────┤
│      Bins/Libs      │           │      Bins/Libs      │
├─────────────────────┤           ├─────────────────────┤
│     Guest OS        │           │                     │
├─────────────────────┤           │                     │
│     Hypervisor      │           │   Container Engine  │
├─────────────────────┤           ├─────────────────────┤
│      Host OS        │           │      Host OS        │
├─────────────────────┤           ├─────────────────────┤
│     Hardware        │           │     Hardware        │
└─────────────────────┘           └─────────────────────┘
```

| Характеристика | VM | Container |
|----------------|-----|-----------|
| Изоляция | Полная (hypervisor) | На уровне процесса |
| Размер | GB (включает OS) | MB (только app + libs) |
| Запуск | Минуты | Секунды |
| Производительность | Оверхед виртуализации | Почти нативная |
| Безопасность | Сильная изоляция | Слабее (общее ядро) |
| Плотность | Десятки на хост | Сотни на хост |
| Portability | Образ VM | Docker image |

**Когда использовать VM:**
- Нужна полная изоляция (multi-tenant)
- Разные ОС на одном хосте
- Legacy приложения
- Regulatory requirements

**Когда использовать контейнеры:**
- Микросервисы
- CI/CD пайплайны
- Горизонтальное масштабирование
- Development environments

**Ключевые моменты:**
- Контейнеры используют ядро хоста
- VM даёт сильнее изоляцию но больше оверхед
- Kata Containers - компромисс (контейнеры в лёгких VM)

---

### Вопрос 3: Объясните изоляцию контейнеров через Linux Namespaces

**Ответ:**

**Namespaces** - механизм ядра Linux, обеспечивающий изоляцию процессов. Каждый namespace создаёт отдельное представление системных ресурсов.

```
┌─────────────────────────────────────────────────────────────────┐
│                         Host System                              │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    Container 1                           │    │
│  │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐       │    │
│  │  │ PID │ │ NET │ │ MNT │ │ UTS │ │ IPC │ │USER │       │    │
│  │  └─────┘ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘       │    │
│  │     │       │       │       │       │       │           │    │
│  │     └───────┴───────┴───────┴───────┴───────┘           │    │
│  │                    Изолированный процесс                 │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    Container 2                           │    │
│  │       (аналогичный набор namespaces)                    │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

**Типы Namespaces:**

**1. PID Namespace (изоляция процессов)**
```bash
# Процесс в контейнере видит себя как PID 1
# С хоста тот же процесс имеет другой PID

# Посмотреть PID в контейнере
docker exec container_name ps aux
# PID 1 - это entrypoint процесс

# Посмотреть реальный PID на хосте
docker inspect --format '{{.State.Pid}}' container_name
ps aux | grep <pid>
```

**Особенности PID namespace:**
- Процессы в контейнере не видят процессы хоста
- PID 1 в контейнере - init процесс (обрабатывает сигналы)
- При смерти PID 1 контейнер останавливается
- Вложенные PID namespaces образуют иерархию

```bash
# Демонстрация изоляции
docker run -d --name test nginx
docker exec test ps aux
#   PID USER  COMMAND
#     1 root  nginx: master process
#    29 nginx nginx: worker process

# На хосте
ps aux | grep nginx
# Видим тот же процесс с другим PID
```

**2. Network Namespace (изоляция сети)**
```bash
# Каждый контейнер имеет свой сетевой стек:
# - Сетевые интерфейсы (eth0, lo)
# - Таблицы маршрутизации
# - Правила iptables
# - Сокеты

# Посмотреть сетевые интерфейсы в контейнере
docker exec container_name ip addr

# Посмотреть network namespace на хосте
lsns -t net
ls -la /var/run/docker/netns/
```

**Режимы сети Docker:**
```bash
# bridge (default) - свой network namespace + veth pair
docker run --network bridge nginx

# host - использует network namespace хоста
docker run --network host nginx
# Нет изоляции сети, но лучшая производительность

# none - только loopback
docker run --network none nginx

# container - разделяет namespace с другим контейнером
docker run --network container:other_container nginx
```

**Как работает bridge networking:**
```
┌─────────────────────────────────────────────────────────┐
│                        Host                              │
│                                                          │
│  ┌──────────────┐        ┌──────────────┐               │
│  │  Container 1 │        │  Container 2 │               │
│  │   eth0       │        │   eth0       │               │
│  │   172.17.0.2 │        │   172.17.0.3 │               │
│  └──────┬───────┘        └──────┬───────┘               │
│         │ veth                   │ veth                  │
│         └────────────┬──────────┘                       │
│                      │                                   │
│              ┌───────┴───────┐                          │
│              │  docker0      │ (bridge)                 │
│              │  172.17.0.1   │                          │
│              └───────┬───────┘                          │
│                      │ NAT (iptables)                   │
│              ┌───────┴───────┐                          │
│              │    eth0       │ (host interface)         │
│              │  192.168.1.10 │                          │
│              └───────────────┘                          │
└─────────────────────────────────────────────────────────┘
```

**3. Mount Namespace (изоляция файловой системы)**
```bash
# Каждый контейнер имеет свой корень файловой системы
# Изменения в контейнере не влияют на хост (если нет volumes)

# Overlay filesystem - слои образа
docker inspect container_name | jq '.[0].GraphDriver'

# Структура слоёв:
# Lower (read-only) - слои образа
# Upper (read-write) - изменения контейнера  
# Merged - объединённый вид
```

```
┌─────────────────────────────────────────┐
│           Container View (merged)        │
│              /app /etc /var              │
└─────────────────────────────────────────┘
                    ▲
┌───────────────────┴─────────────────────┐
│         Upper Layer (writable)           │
│    Изменения, сделанные в контейнере     │
└─────────────────────────────────────────┘
                    ▲
┌───────────────────┴─────────────────────┐
│         Lower Layers (read-only)         │
│   Layer 3: app files                     │
│   Layer 2: dependencies                  │
│   Layer 1: base image                    │
└─────────────────────────────────────────┘
```

**4. UTS Namespace (изоляция hostname)**
```bash
# Контейнер имеет свой hostname
docker run --hostname mycontainer alpine hostname
# mycontainer

# Изменение hostname в контейнере не влияет на хост
docker exec container_name hostname newname
```

**5. IPC Namespace (изоляция межпроцессного взаимодействия)**
```bash
# Изолирует:
# - Очереди сообщений System V
# - Семафоры
# - Разделяемую память (shared memory)

# Проверить IPC ресурсы
docker exec container_name ipcs

# Разделить IPC namespace между контейнерами
docker run --ipc=container:other_container myimage
```

**6. User Namespace (изоляция пользователей)**
```bash
# root в контейнере ≠ root на хосте (при включённом user namespace)

# Включить user namespace remapping в daemon.json
{
  "userns-remap": "default"
}

# Проверить маппинг
cat /etc/subuid
cat /etc/subgid

# root (UID 0) в контейнере маппится на непривилегированного пользователя хоста
```

**7. Cgroup Namespace (K8s 1.25+, Docker 20.10+)**
```bash
# Изолирует представление cgroups
# Процесс видит только свои cgroups как корневые
```

**Просмотр namespaces:**
```bash
# Все namespaces в системе
lsns

# Namespaces конкретного процесса
ls -la /proc/<pid>/ns/

# Namespace контейнера
docker inspect --format '{{.State.Pid}}' container_name
ls -la /proc/<pid>/ns/

# Войти в namespace процесса
nsenter -t <pid> -n ip addr  # network namespace
nsenter -t <pid> -p -r ps    # pid namespace
```

**Ключевые моменты:**
- Namespaces обеспечивают изоляцию, но не безопасность сами по себе
- PID 1 в контейнере должен корректно обрабатывать сигналы
- User namespaces значительно повышают безопасность
- Network namespace создаёт отдельный сетевой стек

---

### Вопрос 4: Что такое cgroups и как Docker их использует?

**Ответ:**

**cgroups (Control Groups)** - механизм ядра Linux для ограничения и учёта ресурсов процессов.

```
┌─────────────────────────────────────────────────────────────┐
│                      cgroups Hierarchy                       │
│                                                              │
│  /sys/fs/cgroup/                                            │
│  ├── cpu/                                                   │
│  │   └── docker/                                            │
│  │       ├── container1/  (cpu.cfs_quota_us, cpu.shares)   │
│  │       └── container2/                                    │
│  ├── memory/                                                │
│  │   └── docker/                                            │
│  │       ├── container1/  (memory.limit_in_bytes)          │
│  │       └── container2/                                    │
│  ├── blkio/                                                 │
│  ├── pids/                                                  │
│  └── devices/                                               │
└─────────────────────────────────────────────────────────────┘
```

**Основные контроллеры cgroups:**

**1. CPU Controller**
```bash
# Ограничение CPU
docker run -d \
  --cpus=2 \                    # Максимум 2 CPU
  --cpu-shares=512 \            # Относительный вес (default 1024)
  --cpuset-cpus="0,1" \         # Привязка к конкретным ядрам
  myimage

# Проверить лимиты
docker inspect container_name | jq '.[0].HostConfig.NanoCpus'

# Файлы cgroup для CPU
cat /sys/fs/cgroup/cpu/docker/<container_id>/cpu.cfs_quota_us
cat /sys/fs/cgroup/cpu/docker/<container_id>/cpu.cfs_period_us
# quota/period = количество CPU (100000/100000 = 1 CPU)
```

**Пример CPU throttling:**
```bash
# Контейнер может использовать только 50% CPU
docker run -d --cpus=0.5 --name cpu-test stress --cpu 4

# Посмотреть throttling
cat /sys/fs/cgroup/cpu/docker/<id>/cpu.stat
# nr_throttled - сколько раз был ограничен
# throttled_time - общее время throttling в наносекундах
```

**2. Memory Controller**
```bash
# Ограничение памяти
docker run -d \
  --memory=512m \               # Hard limit
  --memory-reservation=256m \   # Soft limit
  --memory-swap=1g \            # Memory + Swap limit
  --memory-swappiness=10 \      # Склонность к использованию swap (0-100)
  --oom-kill-disable \          # Отключить OOM killer (опасно!)
  myimage

# Проверить использование памяти
docker stats container_name

# Файлы cgroup
cat /sys/fs/cgroup/memory/docker/<id>/memory.limit_in_bytes
cat /sys/fs/cgroup/memory/docker/<id>/memory.usage_in_bytes
cat /sys/fs/cgroup/memory/docker/<id>/memory.stat
```

**OOM (Out of Memory) поведение:**
```bash
# При превышении лимита памяти
# 1. Если swap доступен - использует swap
# 2. Если нет - OOM killer убивает процесс

# Проверить был ли OOM kill
docker inspect container_name | jq '.[0].State.OOMKilled'

# Логи при OOM
dmesg | grep -i "killed process"
```

**3. Block I/O Controller**
```bash
# Ограничение дискового I/O
docker run -d \
  --device-read-bps=/dev/sda:10mb \    # Лимит чтения
  --device-write-bps=/dev/sda:10mb \   # Лимит записи
  --device-read-iops=/dev/sda:1000 \   # IOPS чтения
  --device-write-iops=/dev/sda:1000 \  # IOPS записи
  --blkio-weight=500 \                  # Относительный вес (10-1000)
  myimage

# Проверить I/O stats
cat /sys/fs/cgroup/blkio/docker/<id>/blkio.throttle.io_serviced
```

**4. PIDs Controller**
```bash
# Ограничение количества процессов
docker run -d --pids-limit=100 myimage

# Защита от fork bomb
:(){ :|:& };:  # Это не сработает при pids-limit

# Проверить
cat /sys/fs/cgroup/pids/docker/<id>/pids.max
cat /sys/fs/cgroup/pids/docker/<id>/pids.current
```

**5. Devices Controller**
```bash
# Ограничение доступа к устройствам
docker run -d \
  --device=/dev/sda:/dev/sda:r \     # Только чтение
  --device=/dev/nvidia0 \             # GPU
  myimage

# По умолчанию контейнеры не имеют доступа к устройствам хоста
```

**cgroups v1 vs v2:**

| Характеристика | cgroups v1 | cgroups v2 |
|----------------|------------|------------|
| Иерархия | Несколько (по контроллеру) | Единая |
| Управление | Сложнее | Проще |
| Поддержка | Широкая | Docker 20.10+ |
| Путь | /sys/fs/cgroup/<controller>/ | /sys/fs/cgroup/ |

```bash
# Проверить версию cgroups
mount | grep cgroup
# cgroup2 - v2, cgroup - v1

# Или
stat -fc %T /sys/fs/cgroup/
# cgroup2fs - v2, tmpfs - v1
```

**cgroups v2 unified hierarchy:**
```bash
# Все контроллеры в одном месте
/sys/fs/cgroup/
├── system.slice/
│   └── docker-<id>.scope/
│       ├── cpu.max           # CPU limit
│       ├── memory.max        # Memory limit
│       ├── memory.current    # Current usage
│       ├── io.max            # I/O limits
│       └── pids.max          # PIDs limit
```

**Docker Compose с ресурсными лимитами:**
```yaml
version: '3.8'
services:
  app:
    image: myapp
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
          pids: 100
        reservations:
          cpus: '0.25'
          memory: 256M
    # Для docker-compose (не Swarm) используйте:
    mem_limit: 512m
    memswap_limit: 1g
    cpus: 0.5
    pids_limit: 100
```

**Мониторинг ресурсов:**
```bash
# Real-time статистика
docker stats

# Детальная информация
docker stats --no-stream --format \
  "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.PIDs}}"

# Из cgroups напрямую
cat /sys/fs/cgroup/memory/docker/<id>/memory.stat
```

**Ключевые моменты:**
- cgroups ограничивают ресурсы, namespaces изолируют
- Всегда устанавливайте memory limits в production
- pids-limit защищает от fork bomb
- cgroups v2 - будущее, но v1 всё ещё широко используется
- OOM killer может убить процесс без предупреждения

---

### Вопрос 5: Как работают Linux capabilities и seccomp?

**Ответ:**

**Linux Capabilities** - разделение root-привилегий на отдельные возможности.

```bash
# Вместо полных root-прав процесс получает только нужные capabilities
# Всего ~40 capabilities в Linux

# Основные capabilities:
# CAP_NET_BIND_SERVICE - биндить порты < 1024
# CAP_NET_RAW          - raw sockets (ping)
# CAP_SYS_ADMIN        - широкие админ права (опасно!)
# CAP_SYS_PTRACE       - отладка процессов
# CAP_CHOWN            - менять владельца файлов
# CAP_DAC_OVERRIDE     - обходить проверки прав доступа
# CAP_SETUID/SETGID    - менять UID/GID
# CAP_KILL             - отправлять сигналы любым процессам
```

**Docker по умолчанию:**
```bash
# Docker контейнеры запускаются с ограниченным набором capabilities
# Даже root в контейнере не имеет всех capabilities

# Посмотреть capabilities контейнера
docker run --rm alpine cat /proc/1/status | grep Cap

# Декодировать capabilities
capsh --decode=00000000a80425fb
```

**Управление capabilities:**
```bash
# Убрать все capabilities
docker run --cap-drop=ALL myimage

# Добавить только нужные
docker run --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  --cap-add=CHOWN \
  myimage

# Привилегированный режим (ВСЕ capabilities + доступ к устройствам)
docker run --privileged myimage  # ОПАСНО для production!
```

**Типичные сценарии:**
```bash
# Nginx на порту 80 без root
docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE nginx

# Ping без full root
docker run --cap-drop=ALL --cap-add=NET_RAW alpine ping google.com

# Контейнер без возможности менять UID
docker run --cap-drop=SETUID --cap-drop=SETGID myimage
```

**Seccomp (Secure Computing Mode):**

Фильтрует системные вызовы, которые может делать процесс.

```bash
# Docker использует default seccomp profile
# Блокирует ~44 syscalls из ~300+

# Заблокированные syscalls (примеры):
# - reboot, kexec_load (перезагрузка)
# - mount, umount (монтирование)
# - ptrace (отладка)
# - init_module (загрузка модулей ядра)
```

**Использование seccomp:**
```bash
# Без seccomp (опасно!)
docker run --security-opt seccomp=unconfined myimage

# Свой профиль
docker run --security-opt seccomp=/path/to/profile.json myimage
```

**Пример seccomp profile:**
```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64"],
  "syscalls": [
    {
      "names": ["read", "write", "open", "close", "stat", "fstat"],
      "action": "SCMP_ACT_ALLOW"
    },
    {
      "names": ["clone"],
      "action": "SCMP_ACT_ALLOW",
      "args": [
        {
          "index": 0,
          "value": 2114060288,
          "op": "SCMP_CMP_MASKED_EQ"
        }
      ]
    }
  ]
}
```

**AppArmor и SELinux:**
```bash
# AppArmor (Ubuntu/Debian)
docker run --security-opt apparmor=docker-default myimage

# SELinux (RHEL/CentOS)
docker run --security-opt label=level:s0:c100,c200 myimage
docker run --security-opt label=disable myimage  # отключить
```

**Сравнение механизмов безопасности:**

| Механизм | Что контролирует | Уровень |
|----------|------------------|---------|
| Namespaces | Видимость ресурсов | Изоляция |
| cgroups | Количество ресурсов | Лимиты |
| Capabilities | Привилегии root | Авторизация |
| Seccomp | Системные вызовы | Syscall фильтр |
| AppArmor/SELinux | Доступ к файлам/сети | MAC (Mandatory Access Control) |

**Проверка безопасности контейнера:**
```bash
# Полная информация о security options
docker inspect --format '{{.HostConfig.SecurityOpt}}' container_name

# Проверить capabilities
docker inspect --format '{{.HostConfig.CapAdd}}' container_name
docker inspect --format '{{.HostConfig.CapDrop}}' container_name

# Привилегированный ли контейнер
docker inspect --format '{{.HostConfig.Privileged}}' container_name
```

**Best practices:**
```dockerfile
# В Dockerfile
FROM alpine:3.18
RUN adduser -D -s /bin/false appuser
USER appuser
# Приложение работает без root

# При запуске
docker run \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  --security-opt=no-new-privileges:true \
  --read-only \
  --user 1000:1000 \
  myimage
```

**Ключевые моменты:**
- Никогда не используйте --privileged в production
- Используйте --cap-drop=ALL и добавляйте только нужное
- Seccomp default profile достаточен для большинства случаев
- no-new-privileges предотвращает эскалацию привилегий

---

### Вопрос 6: Как оптимизировать Dockerfile?

**Ответ:**

**Плохой Dockerfile:**
```dockerfile
FROM ubuntu:latest
RUN apt-get update
RUN apt-get install -y python3
RUN apt-get install -y python3-pip
COPY . /app
RUN pip3 install -r /app/requirements.txt
CMD ["python3", "/app/app.py"]
```

**Хороший Dockerfile:**
```dockerfile
# 1. Используйте конкретные теги
FROM python:3.11-slim-bookworm

# 2. Метаданные
LABEL maintainer="your@email.com"
LABEL version="1.0"

# 3. Установите рабочую директорию
WORKDIR /app

# 4. Сначала зависимости (для кэширования)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 5. Потом код приложения
COPY . .

# 6. Не запускайте от root
RUN useradd -r -s /bin/false appuser
USER appuser

# 7. Expose port
EXPOSE 8080

# 8. Healthcheck
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:8080/health || exit 1

# 9. CMD или ENTRYPOINT
CMD ["python", "app.py"]
```

**Multi-stage build:**
```dockerfile
# Build stage
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.* ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server

# Production stage
FROM gcr.io/distroless/static-debian12
COPY --from=builder /app/server /server
USER nonroot:nonroot
ENTRYPOINT ["/server"]
```

**Оптимизации:**

**1. Минимизация слоёв:**
```dockerfile
# Плохо - 3 слоя
RUN apt-get update
RUN apt-get install -y package1
RUN apt-get install -y package2

# Хорошо - 1 слой
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        package1 \
        package2 && \
    rm -rf /var/lib/apt/lists/*
```

**2. Использование .dockerignore:**
```
# .dockerignore
.git
.gitignore
Dockerfile
docker-compose.yml
*.md
node_modules
__pycache__
.env
.vscode
```

**3. Порядок COPY для кэширования:**
```dockerfile
# Сначала файлы, которые меняются реже
COPY package.json package-lock.json ./
RUN npm ci --only=production

# Потом код, который меняется чаще
COPY src/ ./src/
```

**4. Минимальные базовые образы:**
```dockerfile
# По размеру (примерно):
# ubuntu:22.04     - 77MB
# debian:bookworm  - 124MB
# debian:bookworm-slim - 74MB
# alpine:3.18      - 7MB
# distroless       - 2-20MB
# scratch          - 0MB

FROM alpine:3.18
# или для production без shell
FROM gcr.io/distroless/static
```

**5. BuildKit для параллельной сборки:**
```bash
DOCKER_BUILDKIT=1 docker build -t myimage .
```

**Ключевые моменты:**
- Порядок инструкций влияет на кэш
- Multi-stage уменьшает размер в разы
- Не храните secrets в образе
- Используйте `--no-cache-dir` для pip/npm

---

### Вопрос 7: Объясните networking в Docker

**Ответ:**

**Типы сетей:**

**1. bridge (default)**
- Изолированная сеть на хосте
- Контейнеры общаются по имени через DNS
- NAT для доступа наружу

```bash
# Создать сеть
docker network create mynet

# Запустить в сети
docker run -d --name web --network mynet nginx
docker run -d --name app --network mynet myapp

# Из app можно достучаться до web по имени
curl http://web:80
```

**2. host**
- Контейнер использует сеть хоста напрямую
- Нет изоляции сети
- Лучшая производительность

```bash
docker run -d --network host nginx
# nginx слушает напрямую на портах хоста
```

**3. none**
- Нет сети вообще
- Только loopback

```bash
docker run -d --network none alpine
```

**4. overlay**
- Для Docker Swarm
- Связывает контейнеры на разных хостах

**5. macvlan**
- Контейнер получает свой MAC адрес
- Выглядит как физическое устройство в сети

```bash
docker network create -d macvlan \
  --subnet=192.168.1.0/24 \
  --gateway=192.168.1.1 \
  -o parent=eth0 \
  mynet
```

**Port mapping:**
```bash
# Publish port
docker run -d -p 8080:80 nginx
# host:container

# Все порты из EXPOSE
docker run -d -P nginx

# Конкретный IP
docker run -d -p 127.0.0.1:8080:80 nginx
```

**DNS и service discovery:**
```bash
# Создать сеть с кастомным DNS
docker network create --driver bridge \
  --subnet 172.20.0.0/16 \
  --dns 8.8.8.8 \
  mynet

# Алиасы
docker run -d --name db --network mynet --network-alias mysql mysql
# Теперь можно обращаться как db или mysql
```

**Просмотр сетей:**
```bash
docker network ls
docker network inspect bridge
docker inspect container_name | jq '.[0].NetworkSettings'
```

**Ключевые моменты:**
- bridge - для локальной разработки
- host - для максимальной производительности
- overlay - для кластеров
- Используйте user-defined bridge вместо default

---

### Вопрос 8: Как работают Docker volumes?

**Ответ:**

**Типы хранилищ:**

```
┌─────────────────────────────────────────────────────────────┐
│                        Container                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   Volume    │  │ Bind Mount  │  │    tmpfs    │         │
│  │  /data      │  │  /app       │  │   /tmp      │         │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘         │
└─────────┼────────────────┼────────────────┼─────────────────┘
          │                │                │
          ▼                ▼                ▼
   /var/lib/docker/    /home/user/     Memory
      volumes/           project/
```

**1. Volumes (управляются Docker):**
```bash
# Создать volume
docker volume create mydata

# Использовать
docker run -d -v mydata:/data nginx
docker run -d --mount source=mydata,target=/data nginx

# Просмотр
docker volume ls
docker volume inspect mydata

# Удалить
docker volume rm mydata
docker volume prune  # Все неиспользуемые
```

**2. Bind mounts (локальные пути):**
```bash
# Монтировать директорию
docker run -d -v /host/path:/container/path nginx
docker run -d -v $(pwd):/app node

# Read-only
docker run -d -v /host/config:/config:ro nginx

# С mount синтаксисом
docker run -d \
  --mount type=bind,source=/host/path,target=/container/path,readonly \
  nginx
```

**3. tmpfs (в памяти):**
```bash
docker run -d --tmpfs /tmp nginx
docker run -d --mount type=tmpfs,destination=/tmp,tmpfs-size=100m nginx
```

**Volume drivers:**
```bash
# Локальный драйвер (default)
docker volume create --driver local mydata

# NFS
docker volume create \
  --driver local \
  --opt type=nfs \
  --opt o=addr=192.168.1.1,rw \
  --opt device=:/path/to/dir \
  nfsvolume

# Plugins (AWS EBS, Azure Disk, etc.)
docker plugin install rexray/ebs
```

**Docker Compose volumes:**
```yaml
version: '3.8'
services:
  db:
    image: postgres
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro

volumes:
  pgdata:
    driver: local
    driver_opts:
      type: none
      device: /data/postgres
      o: bind
```

**Backup и restore:**
```bash
# Backup volume
docker run --rm -v mydata:/data -v $(pwd):/backup alpine \
  tar czf /backup/mydata-backup.tar.gz -C /data .

# Restore
docker run --rm -v mydata:/data -v $(pwd):/backup alpine \
  tar xzf /backup/mydata-backup.tar.gz -C /data
```

**Ключевые моменты:**
- Volumes хранятся в /var/lib/docker/volumes/
- Bind mounts для development
- Volumes для production данных
- tmpfs для чувствительных данных

---

## Troubleshooting

### Вопрос 9: Как диагностировать проблемы с контейнерами?

**Ответ:**

**1. Проверка статуса:**
```bash
# Список контейнеров
docker ps -a

# Детальная информация
docker inspect container_name

# Логи
docker logs container_name
docker logs -f container_name  # Follow
docker logs --tail 100 container_name
docker logs --since 1h container_name

# События
docker events
docker events --filter container=mycontainer
```

**2. Диагностика ресурсов:**
```bash
# Статистика
docker stats
docker stats container_name

# Процессы в контейнере
docker top container_name

# Использование диска
docker system df
docker system df -v
```

**3. Вход в контейнер:**
```bash
# Bash shell
docker exec -it container_name bash
docker exec -it container_name sh  # Если bash нет

# Выполнить команду
docker exec container_name ls -la
docker exec -u root container_name whoami

# Если контейнер остановлен, можно запустить с другим entrypoint
docker run -it --entrypoint sh myimage
```

**4. Проверка сети:**
```bash
# IP контейнера
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name

# Порты
docker port container_name

# Сетевые подключения внутри
docker exec container_name netstat -tlnp
docker exec container_name ss -tlnp
```

**5. Файловая система:**
```bash
# Изменения в контейнере
docker diff container_name

# Копирование файлов
docker cp container_name:/path/to/file ./
docker cp ./file container_name:/path/to/file

# Экспорт файловой системы
docker export container_name > container.tar
```

**6. История образа:**
```bash
docker history myimage
docker history --no-trunc myimage
```

**Типичные проблемы:**

| Проблема | Диагностика | Решение |
|----------|-------------|---------|
| Container exits immediately | `docker logs`, `docker inspect` State.ExitCode | Проверить CMD/ENTRYPOINT |
| OOM killed | `docker inspect` OOMKilled:true | Увеличить --memory |
| Permission denied | `docker exec whoami`, проверить volumes | Права на файлы, USER |
| Network unreachable | `docker network inspect` | Проверить сеть, DNS |
| Image pull failed | `docker login`, проверить registry | Credentials, сеть |

**7. Debug mode:**
```bash
# Запустить daemon в debug mode
dockerd --debug

# Или в /etc/docker/daemon.json
{
  "debug": true,
  "log-level": "debug"
}
```

**Ключевые моменты:**
- `docker logs` - первое место для диагностики
- `docker inspect` - вся информация о контейнере
- Используйте `--entrypoint sh` для отладки failing контейнеров

---

### Вопрос 10: Как обеспечить безопасность Docker?

**Ответ:**

**1. Не запускайте от root:**
```dockerfile
# В Dockerfile
RUN useradd -r -s /bin/false appuser
USER appuser

# Или при запуске
docker run --user 1000:1000 myimage
```

**2. Используйте read-only filesystem:**
```bash
docker run --read-only myimage
docker run --read-only --tmpfs /tmp myimage
```

**3. Ограничивайте capabilities:**
```bash
# Убрать все, добавить нужные
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE myimage

# Или конкретные
docker run --cap-drop SYS_ADMIN myimage
```

**4. Ограничивайте ресурсы:**
```bash
docker run \
  --memory=512m \
  --memory-swap=512m \
  --cpus=0.5 \
  --pids-limit=100 \
  myimage
```

**5. Сканирование образов:**
```bash
# Trivy
trivy image myimage:latest

# Docker Scout (встроен в Docker)
docker scout cves myimage:latest

# Grype
grype myimage:latest
```

**6. Подпись образов:**
```bash
# Docker Content Trust
export DOCKER_CONTENT_TRUST=1
docker push myimage:latest

# Cosign
cosign sign myimage:latest
cosign verify myimage:latest
```

**7. Seccomp и AppArmor:**
```bash
# Использовать профиль seccomp
docker run --security-opt seccomp=/path/to/profile.json myimage

# Использовать AppArmor
docker run --security-opt apparmor=docker-default myimage
```

**8. Daemon configuration:**
```json
// /etc/docker/daemon.json
{
  "icc": false,  // Запретить inter-container communication
  "userns-remap": "default",  // User namespaces
  "no-new-privileges": true,
  "live-restore": true,
  "userland-proxy": false,
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

**9. Secrets management:**
```bash
# Docker secrets (Swarm)
echo "mypassword" | docker secret create db_password -

# В compose с external secrets
services:
  app:
    secrets:
      - db_password
secrets:
  db_password:
    external: true
```

**10. Network security:**
```yaml
# Изолированные сети
networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true  # Нет доступа наружу
```

**Checklist безопасности:**
- [ ] Не используйте latest тег
- [ ] Не храните secrets в образе
- [ ] Используйте multi-stage builds
- [ ] Регулярно обновляйте базовые образы
- [ ] Сканируйте на уязвимости
- [ ] Ограничьте capabilities
- [ ] Используйте non-root user

**Ключевые моменты:**
- Принцип наименьших привилегий
- Регулярное сканирование образов
- Подпись образов для production
- Изоляция сетей между сервисами

---

## Docker Compose

### Вопрос 11: Как использовать Docker Compose для multi-container приложений?

**Ответ:**

**Базовая структура docker-compose.yml:**
```yaml
version: '3.8'

services:
  web:
    build: ./web
    ports:
      - "80:80"
    depends_on:
      - api
      - db
    environment:
      - API_URL=http://api:3000
    networks:
      - frontend
      - backend

  api:
    image: node:18-alpine
    working_dir: /app
    volumes:
      - ./api:/app
      - node_modules:/app/node_modules
    command: npm run dev
    environment:
      DATABASE_URL: postgres://user:pass@db:5432/mydb
    depends_on:
      db:
        condition: service_healthy
    networks:
      - backend

  db:
    image: postgres:15
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d mydb"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - backend

  redis:
    image: redis:7-alpine
    command: redis-server --requirepass redispass
    volumes:
      - redisdata:/data
    networks:
      - backend

networks:
  frontend:
  backend:

volumes:
  pgdata:
  redisdata:
  node_modules:
```

**Команды:**
```bash
# Запуск
docker compose up -d
docker compose up -d --build  # С пересборкой

# Остановка
docker compose down
docker compose down -v  # С удалением volumes

# Логи
docker compose logs
docker compose logs -f api
docker compose logs --tail 100 api

# Масштабирование
docker compose up -d --scale api=3

# Выполнение команды
docker compose exec api npm test
docker compose run --rm api npm install package

# Статус
docker compose ps
docker compose top
```

**Расширенные возможности:**

**Profiles:**
```yaml
services:
  web:
    profiles: ["frontend"]
  api:
    profiles: ["backend"]
  debug:
    profiles: ["debug"]
    image: debug-tools

# Запуск с профилем
docker compose --profile frontend up -d
```

**Extends и include:**
```yaml
# docker-compose.yml
include:
  - docker-compose.db.yml

services:
  api:
    extends:
      file: common.yml
      service: app
    environment:
      - NODE_ENV=production
```

**Environment files:**
```yaml
services:
  api:
    env_file:
      - .env
      - .env.production
    environment:
      - DEBUG=${DEBUG:-false}
```

**Override файлы:**
```bash
# docker-compose.yml - базовый
# docker-compose.override.yml - для dev (применяется автоматически)
# docker-compose.prod.yml - для production

# Production
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

**docker-compose.override.yml пример:**
```yaml
services:
  api:
    volumes:
      - ./api:/app  # Монтируем код для hot reload
    command: npm run dev
    environment:
      - DEBUG=true
```

**docker-compose.prod.yml пример:**
```yaml
services:
  api:
    image: registry.example.com/api:${TAG}
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
    restart: always
```

**Health checks и depends_on:**
```yaml
services:
  api:
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
      migrations:
        condition: service_completed_successfully
```

**Ключевые моменты:**
- Используйте override файлы для разных окружений
- depends_on с condition для правильного порядка запуска
- Именованные volumes для персистентности
- Profiles для опциональных сервисов

---

### Вопрос 12: Как настроить логирование и мониторинг Docker?

**Ответ:**

**Logging drivers:**
```bash
# Посмотреть текущий драйвер
docker info --format '{{.LoggingDriver}}'

# Драйверы:
# json-file (default) - JSON файлы
# syslog - системный syslog
# journald - systemd journal
# fluentd - Fluentd
# gelf - Graylog
# awslogs - AWS CloudWatch
# splunk - Splunk

# Задать при запуске
docker run --log-driver=syslog myimage

# В daemon.json (глобально)
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3",
    "labels": "production_status",
    "env": "os,customer"
  }
}
```

**Docker Compose logging:**
```yaml
services:
  api:
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
        
  # Fluentd
  web:
    logging:
      driver: fluentd
      options:
        fluentd-address: localhost:24224
        tag: "docker.{{.Name}}"
```

**Отправка в ELK через Filebeat:**
```yaml
# filebeat.docker.yml
filebeat.inputs:
- type: container
  paths:
    - '/var/lib/docker/containers/*/*.log'

processors:
- add_docker_metadata:
    host: "unix:///var/run/docker.sock"

output.elasticsearch:
  hosts: ["elasticsearch:9200"]
  index: "docker-%{+yyyy.MM.dd}"
```

**Docker metrics для Prometheus:**
```json
// /etc/docker/daemon.json
{
  "metrics-addr": "0.0.0.0:9323",
  "experimental": true
}
```

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'docker'
    static_configs:
      - targets: ['docker-host:9323']
```

**cAdvisor для метрик контейнеров:**
```yaml
# docker-compose.yml
services:
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
```

**Мониторинг с Prometheus + Grafana:**
```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana
    volumes:
      - grafana_data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    ports:
      - "3000:3000"

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    ports:
      - "8080:8080"

  node-exporter:
    image: prom/node-exporter
    ports:
      - "9100:9100"

volumes:
  prometheus_data:
  grafana_data:
```

**prometheus.yml:**
```yaml
scrape_configs:
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'docker'
    static_configs:
      - targets: ['host.docker.internal:9323']
```

**Ключевые моменты:**
- json-file с ограничением размера предотвращает заполнение диска
- cAdvisor даёт детальные метрики контейнеров
- Для production используйте централизованное логирование
- Grafana dashboard ID 893 для Docker мониторинга

---

### Вопрос 13: Как управлять Docker в production?

**Ответ:**

**1. Resource limits:**
```yaml
services:
  api:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
    # Для docker run
    # --memory=512m --cpus=0.5
```

**2. Restart policies:**
```yaml
services:
  api:
    restart: unless-stopped
    # Варианты:
    # no - не перезапускать
    # always - всегда перезапускать
    # on-failure - только при ошибке
    # unless-stopped - кроме ручной остановки
```

**3. Health checks:**
```yaml
services:
  api:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

**4. Rolling updates (Swarm):**
```yaml
services:
  api:
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
        order: start-first
      rollback_config:
        parallelism: 1
        delay: 10s
```

**5. Secrets и configs:**
```yaml
services:
  api:
    secrets:
      - db_password
    configs:
      - source: nginx_config
        target: /etc/nginx/nginx.conf

secrets:
  db_password:
    file: ./secrets/db_password.txt
    # или external: true для Swarm

configs:
  nginx_config:
    file: ./nginx.conf
```

**6. Private registry:**
```bash
# Login
docker login registry.example.com

# Push
docker tag myimage registry.example.com/myimage:v1.0
docker push registry.example.com/myimage:v1.0

# Pull
docker pull registry.example.com/myimage:v1.0
```

**7. Cleanup:**
```bash
# Удалить неиспользуемое
docker system prune -a --volumes

# Автоматическая очистка (cron)
0 2 * * * docker system prune -af --filter "until=168h"
```

**8. Backup strategy:**
```bash
# Volumes
docker run --rm -v myvolume:/data -v $(pwd):/backup alpine \
  tar czf /backup/backup.tar.gz -C /data .

# Database
docker exec postgres pg_dump -U user db > backup.sql
```

**9. Monitoring checklist:**
- Container health status
- Resource usage (CPU, memory)
- Container restarts
- Image vulnerabilities
- Log aggregation

**10. CI/CD integration:**
```yaml
# GitLab CI example
deploy:
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker pull $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - docker compose -f docker-compose.prod.yml up -d
```

**Ключевые моменты:**
- Всегда ограничивайте ресурсы
- Используйте healthchecks
- Настройте централизованное логирование
- Регулярные бекапы volumes
- Сканирование образов на уязвимости

