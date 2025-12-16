# Linux - Вопросы для собеседования

## Процессы и системные службы

### Вопрос 1: Объясните жизненный цикл процесса в Linux

**Ответ:**

**Состояния процесса:**

```
                    fork()
    ┌─────────────────────────────────────┐
    │                                     ▼
┌───┴───┐     schedule()            ┌─────────┐
│ READY │◄──────────────────────────│ RUNNING │
│  (R)  │                           │   (R)   │
└───┬───┘                           └────┬────┘
    │                                    │
    │ wait for I/O                       │ I/O complete
    │ or resource                        │
    │                                    │
    ▼                                    │
┌─────────┐                             │
│SLEEPING │◄────────────────────────────┘
│(S or D) │
└────┬────┘
     │ exit()
     ▼
┌─────────┐
│ ZOMBIE  │ (Z) - ждёт пока родитель вызовет wait()
└────┬────┘
     │ parent calls wait()
     ▼
┌─────────┐
│TERMINATED│
└─────────┘
```

**Состояния в ps:**
- `R` - Running (выполняется или в очереди)
- `S` - Sleeping (ожидает события, прерываемый)
- `D` - Disk sleep (непрерываемый, обычно I/O)
- `Z` - Zombie (завершён, ждёт родителя)
- `T` - Stopped (остановлен сигналом)
- `t` - Tracing stop (остановлен отладчиком)
- `X` - Dead (не должен быть виден)

**Полезные команды:**
```bash
# Все процессы
ps aux
ps -ef

# Дерево процессов
pstree -p
ps auxf

# Процессы конкретного пользователя
ps -u username

# Top 10 по CPU
ps aux --sort=-%cpu | head -10

# Top 10 по памяти
ps aux --sort=-%mem | head -10

# Найти процесс по имени
pgrep -a nginx
pidof nginx

# Детали процесса
cat /proc/PID/status
cat /proc/PID/cmdline
ls -la /proc/PID/fd  # Открытые файлы
```

**Сигналы:**
```bash
# Список сигналов
kill -l

# Часто используемые
kill -15 PID   # SIGTERM - корректное завершение (default)
kill -9 PID    # SIGKILL - принудительное завершение
kill -1 PID    # SIGHUP - перечитать конфиг
kill -19 PID   # SIGSTOP - остановить
kill -18 PID   # SIGCONT - продолжить

# Всем процессам по имени
pkill nginx
killall nginx
```

**Ключевые моменты:**
- Zombie процессы не потребляют ресурсы, но занимают PID
- Процесс в состоянии D нельзя убить (ждёт I/O)
- PID 1 - init/systemd, родитель всех процессов

---

### Вопрос 2: Как работает systemd?

**Ответ:**

**systemd** - система инициализации и менеджер служб в современных Linux.

**Основные компоненты:**
- `systemd` - PID 1, главный процесс
- `systemctl` - управление службами
- `journald` - логирование
- `networkd` - сеть
- `timesyncd` - синхронизация времени

**Типы юнитов:**
- `.service` - службы
- `.socket` - сокеты
- `.timer` - таймеры (замена cron)
- `.mount` - точки монтирования
- `.target` - группы юнитов

**Управление службами:**
```bash
# Статус
systemctl status nginx

# Запуск/остановка/перезапуск
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl reload nginx  # Перечитать конфиг без рестарта

# Автозапуск
systemctl enable nginx
systemctl disable nginx
systemctl is-enabled nginx

# Список всех служб
systemctl list-units --type=service
systemctl list-units --type=service --state=running

# Failed services
systemctl --failed

# Перечитать конфиги systemd
systemctl daemon-reload
```

**Создание своей службы:**
```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Application
Documentation=https://example.com/docs
After=network.target postgresql.service
Requires=postgresql.service

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
Environment=NODE_ENV=production
EnvironmentFile=/etc/myapp/env
ExecStart=/usr/bin/node /opt/myapp/server.js
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal

# Security
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ReadWritePaths=/opt/myapp/data

[Install]
WantedBy=multi-user.target
```

**Типы служб (Type):**
- `simple` - процесс запускается сразу (default)
- `forking` - демон форкается в фон
- `oneshot` - выполнить и завершиться
- `notify` - как simple, но уведомляет о готовности
- `dbus` - регистрируется в D-Bus

**Targets (runlevels):**
```bash
# Текущий target
systemctl get-default

# Изменить default
systemctl set-default multi-user.target

# Переключиться
systemctl isolate rescue.target

# Соответствие runlevels:
# runlevel 3 = multi-user.target
# runlevel 5 = graphical.target
```

**Ключевые моменты:**
- systemd загружает службы параллельно
- Используйте `After=` для зависимостей запуска
- `Requires=` - жёсткая зависимость, `Wants=` - мягкая
- journald хранит логи структурированно

---

### Вопрос 3: Как читать и анализировать логи через journald?

**Ответ:**

**journalctl** - утилита для работы с journald логами.

**Основные команды:**
```bash
# Все логи
journalctl

# Логи конкретной службы
journalctl -u nginx.service
journalctl -u nginx -u postgresql  # Несколько служб

# Следить в реальном времени
journalctl -f
journalctl -fu nginx

# Логи с определённого времени
journalctl --since "2024-01-15 10:00:00"
journalctl --since "1 hour ago"
journalctl --since yesterday
journalctl --since "2024-01-15" --until "2024-01-16"

# Логи текущей загрузки
journalctl -b

# Предыдущая загрузка
journalctl -b -1

# Список загрузок
journalctl --list-boots

# По приоритету
journalctl -p err      # error и выше
journalctl -p warning  # warning и выше
# Приоритеты: emerg, alert, crit, err, warning, notice, info, debug

# По PID
journalctl _PID=1234

# По пользователю
journalctl _UID=1000

# Kernel messages (dmesg)
journalctl -k

# Вывод в JSON
journalctl -o json-pretty

# Размер журнала
journalctl --disk-usage

# Очистка старых логов
journalctl --vacuum-time=7d
journalctl --vacuum-size=1G
```

**Фильтрация:**
```bash
# Комбинирование фильтров
journalctl -u nginx -p err --since "1 hour ago"

# По полям
journalctl CONTAINER_NAME=myapp
journalctl _SYSTEMD_UNIT=docker.service CONTAINER_NAME=nginx

# Grep
journalctl -u nginx | grep "error"
journalctl -u nginx --grep="error|warn"
```

**Настройка journald:**
```ini
# /etc/systemd/journald.conf
[Journal]
Storage=persistent          # auto, volatile, persistent, none
Compress=yes
SystemMaxUse=1G            # Максимум для /var/log/journal
SystemKeepFree=1G          # Минимум свободного места
MaxRetentionSec=1month     # Максимальное время хранения
MaxFileSec=1week           # Ротация файлов
ForwardToSyslog=yes        # Дублировать в syslog
```

```bash
# Применить изменения
systemctl restart systemd-journald
```

**Полезные примеры:**
```bash
# Ошибки SSH
journalctl -u sshd --since today | grep -i "failed\|error"

# OOM events
journalctl -k | grep -i "oom\|killed"

# Последние 100 строк nginx
journalctl -u nginx -n 100 --no-pager

# Экспорт логов
journalctl -u nginx --since "2024-01-15" > nginx.log
```

**Ключевые моменты:**
- journald хранит больше метаданных чем syslog
- Логи бинарные, используйте journalctl для чтения
- Настройте ротацию чтобы не заполнить диск
- Можно форвардить в syslog для совместимости

---

## Networking

### Вопрос 4: Как диагностировать сетевые проблемы в Linux?

**Ответ:**

**1. Проверка интерфейсов:**
```bash
# Список интерфейсов
ip addr
ip link show
ifconfig  # legacy

# Включить/выключить интерфейс
ip link set eth0 up
ip link set eth0 down

# Статистика интерфейса
ip -s link show eth0
cat /sys/class/net/eth0/statistics/rx_bytes
```

**2. Проверка маршрутизации:**
```bash
# Таблица маршрутизации
ip route
ip route show
route -n  # legacy

# Маршрут до хоста
ip route get 8.8.8.8

# Добавить/удалить маршрут
ip route add 10.0.0.0/24 via 192.168.1.1
ip route del 10.0.0.0/24
```

**3. Проверка DNS:**
```bash
# Resolv.conf
cat /etc/resolv.conf

# DNS lookup
nslookup google.com
dig google.com
dig @8.8.8.8 google.com  # Конкретный DNS сервер
host google.com

# Reverse lookup
dig -x 8.8.8.8
```

**4. Проверка соединений:**
```bash
# Ping
ping -c 4 google.com
ping6 -c 4 ipv6.google.com

# Traceroute
traceroute google.com
traceroute -n google.com  # Без DNS resolution
mtr google.com  # Интерактивный

# TCP соединение
nc -vz google.com 443
telnet google.com 80

# Проверка порта локально
ss -tlnp  # TCP listening
ss -ulnp  # UDP listening
ss -anp   # Все соединения
netstat -tulnp  # legacy
```

**5. Анализ трафика:**
```bash
# tcpdump
tcpdump -i eth0
tcpdump -i eth0 port 80
tcpdump -i eth0 host 192.168.1.100
tcpdump -i eth0 -w capture.pcap  # Запись в файл
tcpdump -r capture.pcap  # Чтение файла

# Примеры фильтров
tcpdump -i eth0 'tcp port 80 and host 192.168.1.100'
tcpdump -i eth0 'icmp'
tcpdump -i eth0 -A 'port 80'  # ASCII вывод
```

**6. Состояние сокетов:**
```bash
# Все TCP соединения
ss -t state established

# Соединения к конкретному порту
ss -tnp | grep :80

# TIME_WAIT соединения
ss -t state time-wait | wc -l

# Статистика TCP
ss -s
```

**7. Firewall:**
```bash
# iptables
iptables -L -n -v
iptables -L -t nat -n -v

# nftables
nft list ruleset

# firewalld
firewall-cmd --list-all
```

**Типичные проблемы и решения:**

| Симптом | Возможная причина | Команды для диагностики |
|---------|-------------------|------------------------|
| "Network unreachable" | Нет маршрута | `ip route`, `ping gateway` |
| "Connection refused" | Сервис не запущен | `ss -tlnp`, `systemctl status` |
| "Connection timed out" | Firewall блокирует | `iptables -L`, `tcpdump` |
| "Name resolution failed" | Проблема DNS | `dig`, `cat /etc/resolv.conf` |
| Медленная сеть | MTU, congestion | `ping -M do -s 1472`, `iperf3` |

**Ключевые моменты:**
- Начинайте с ping gateway, потом внешние адреса
- tcpdump - лучший друг при сетевых проблемах
- Проверяйте firewall на всех уровнях (host, network)

---

### Вопрос 5: Как работает iptables?

**Ответ:**

**iptables** - инструмент для настройки netfilter (firewall в ядре Linux).

**Структура:**
```
                           NETWORK
                              │
                              ▼
                        ┌───────────┐
                        │ PREROUTING│ (nat, mangle)
                        └─────┬─────┘
                              │
                    ┌─────────┴─────────┐
                    │ Routing decision  │
                    └─────────┬─────────┘
                              │
              ┌───────────────┴───────────────┐
              │ for this host                  │ forward
              ▼                                ▼
        ┌───────────┐                   ┌───────────┐
        │   INPUT   │                   │  FORWARD  │
        │ (filter)  │                   │ (filter)  │
        └─────┬─────┘                   └─────┬─────┘
              │                               │
              ▼                               │
        Local Process                         │
              │                               │
              ▼                               │
        ┌───────────┐                         │
        │  OUTPUT   │                         │
        │(filter,nat)│                        │
        └─────┬─────┘                         │
              │                               │
              └───────────────┬───────────────┘
                              │
                        ┌─────▼─────┐
                        │POSTROUTING│ (nat, mangle)
                        └─────┬─────┘
                              │
                              ▼
                           NETWORK
```

**Таблицы:**
- `filter` - фильтрация (INPUT, FORWARD, OUTPUT)
- `nat` - трансляция адресов (PREROUTING, POSTROUTING, OUTPUT)
- `mangle` - модификация пакетов
- `raw` - обход conntrack

**Основные команды:**
```bash
# Просмотр правил
iptables -L -n -v
iptables -L -n -v --line-numbers
iptables -t nat -L -n -v

# Добавить правило
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Вставить в начало
iptables -I INPUT 1 -p tcp --dport 22 -j ACCEPT

# Удалить правило
iptables -D INPUT -p tcp --dport 80 -j ACCEPT
iptables -D INPUT 3  # По номеру

# Политика по умолчанию
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Очистить все правила
iptables -F
iptables -t nat -F
```

**Примеры правил:**
```bash
# Разрешить established соединения
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Разрешить loopback
iptables -A INPUT -i lo -j ACCEPT

# Разрешить ping
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# Разрешить SSH с определённой сети
iptables -A INPUT -p tcp -s 192.168.1.0/24 --dport 22 -j ACCEPT

# Блокировать IP
iptables -A INPUT -s 1.2.3.4 -j DROP

# Логирование
iptables -A INPUT -j LOG --log-prefix "IPTables-Dropped: "

# Port forwarding (DNAT)
iptables -t nat -A PREROUTING -p tcp --dport 80 -j DNAT --to-destination 192.168.1.10:8080

# Masquerade (SNAT для динамического IP)
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

# SNAT
iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o eth0 -j SNAT --to-source 1.2.3.4
```

**Сохранение правил:**
```bash
# Debian/Ubuntu
iptables-save > /etc/iptables/rules.v4
iptables-restore < /etc/iptables/rules.v4

# С пакетом iptables-persistent
apt install iptables-persistent
netfilter-persistent save

# RHEL/CentOS
service iptables save
# или
iptables-save > /etc/sysconfig/iptables
```

**Типовой скрипт firewall:**
```bash
#!/bin/bash
# Очистка
iptables -F
iptables -X
iptables -t nat -F

# Политики по умолчанию
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Loopback
iptables -A INPUT -i lo -j ACCEPT

# Established
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# SSH
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# HTTP/HTTPS
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Ping
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# Логирование dropped
iptables -A INPUT -j LOG --log-prefix "DROPPED: " --log-level 4
```

**Ключевые моменты:**
- Правила проверяются последовательно, первое совпадение выигрывает
- DROP vs REJECT: DROP молча отбрасывает, REJECT отправляет ответ
- Используйте state module для stateful firewall
- nftables - современная замена iptables

---

## Performance и Troubleshooting

### Вопрос 6: Как диагностировать проблемы с производительностью?

**Ответ:**

**Методология USE (Utilization, Saturation, Errors):**

| Ресурс | Utilization | Saturation | Errors |
|--------|-------------|------------|--------|
| CPU | `top`, `mpstat` | `vmstat` (run queue) | `dmesg` |
| Memory | `free`, `vmstat` | `vmstat` (si/so) | `dmesg` (OOM) |
| Disk I/O | `iostat` | `iostat` (avgqu-sz) | `dmesg` |
| Network | `sar -n DEV` | `ss -s` | `ip -s link` |

**1. Общий обзор системы:**
```bash
# Быстрый обзор
uptime       # Load average
top          # CPU, память, процессы
htop         # Интерактивный top
vmstat 1     # Виртуальная память
iostat 1     # I/O статистика

# Одной командой
glances      # Если установлен
```

**2. CPU:**
```bash
# Load average
uptime
# Load average: 2.50, 2.00, 1.50
# Если > количества CPU, система перегружена

# Детали по CPU
mpstat -P ALL 1

# Процессы по CPU
top -o %CPU
ps aux --sort=-%cpu | head -10

# CPU time по процессу
pidstat -u 1

# Профилирование (если perf установлен)
perf top
perf record -g -p PID
perf report
```

**3. Память:**
```bash
# Общее состояние
free -h

# Пример вывода:
#               total        used        free      shared  buff/cache   available
# Mem:           15Gi       8.0Gi       2.0Gi       500Mi       5.0Gi       6.5Gi
# Swap:          2.0Gi       0.5Gi       1.5Gi

# available - сколько реально доступно (free + reclaimable cache)

# Детали
cat /proc/meminfo

# Процессы по памяти
ps aux --sort=-%mem | head -10
top -o %MEM

# Память процесса
pmap PID
cat /proc/PID/status | grep -i vm
cat /proc/PID/smaps

# OOM events
dmesg | grep -i oom
journalctl | grep -i "out of memory"
```

**4. Disk I/O:**
```bash
# Использование дисков
df -h
df -i  # inodes

# I/O статистика
iostat -xz 1

# Важные метрики:
# %util - утилизация диска (>70% = проблема)
# await - среднее время ожидания (ms)
# avgqu-sz - средний размер очереди

# I/O по процессам
iotop -o
pidstat -d 1

# Какие файлы открыты
lsof +D /path/to/dir
lsof -p PID
```

**5. Network:**
```bash
# Bandwidth
sar -n DEV 1
iftop
nload

# Соединения
ss -s  # Статистика
ss -t state established | wc -l  # Количество соединений
ss -t state time-wait | wc -l    # TIME_WAIT

# Ошибки интерфейса
ip -s link show eth0
# Смотрим: RX errors, TX errors, dropped

# Netstat статистика
netstat -s | grep -i error
```

**6. Swap и OOM:**
```bash
# Активность swap
vmstat 1
# si (swap in), so (swap out) - должны быть близки к 0

# Включить/выключить swap
swapoff -a
swapon -a

# vm.swappiness
cat /proc/sys/vm/swappiness
sysctl vm.swappiness=10

# OOM score процесса
cat /proc/PID/oom_score
cat /proc/PID/oom_score_adj  # -1000 до 1000, -1000 = никогда не убивать
```

**7. strace и ltrace:**
```bash
# Системные вызовы процесса
strace -p PID
strace -p PID -e open,read,write
strace -c -p PID  # Статистика

# Запустить с трассировкой
strace -o output.txt command

# Library calls
ltrace -p PID
```

**Инструменты BPF/eBPF:**
```bash
# Если установлены bcc-tools
execsnoop    # Новые процессы
opensnoop    # Открытие файлов
biolatency   # Latency блочного I/O
tcpconnect   # TCP соединения
```

**Ключевые моменты:**
- Начинайте с `uptime`, `top`, `vmstat`, `iostat`
- Load average > кол-во CPU = перегрузка
- Swap активность (si/so) - плохой знак
- `%util` диска > 70% = bottleneck

---

### Вопрос 7: Как настроить и использовать LVM?

**Ответ:**

**LVM (Logical Volume Manager)** - гибкое управление дисковым пространством.

**Структура:**
```
Physical Volumes (PV)     Volume Group (VG)      Logical Volumes (LV)
┌────────────┐           ┌────────────────┐     ┌────────────────┐
│  /dev/sda1 │───┐       │                │     │   /dev/vg/root │
└────────────┘   │       │                │────►│   /dev/vg/home │
┌────────────┐   ├──────►│     vg_data    │     │   /dev/vg/var  │
│  /dev/sdb1 │───┤       │                │     └────────────────┘
└────────────┘   │       │                │
┌────────────┐   │       └────────────────┘
│  /dev/sdc1 │───┘
└────────────┘
```

**Создание LVM:**
```bash
# 1. Создать Physical Volume
pvcreate /dev/sdb
pvcreate /dev/sdc

# Просмотр
pvs
pvdisplay /dev/sdb

# 2. Создать Volume Group
vgcreate vg_data /dev/sdb /dev/sdc

# Просмотр
vgs
vgdisplay vg_data

# 3. Создать Logical Volume
lvcreate -L 100G -n lv_app vg_data
# или процент от свободного места
lvcreate -l 50%FREE -n lv_logs vg_data

# Просмотр
lvs
lvdisplay /dev/vg_data/lv_app

# 4. Создать файловую систему
mkfs.ext4 /dev/vg_data/lv_app

# 5. Монтировать
mkdir /app
mount /dev/vg_data/lv_app /app

# Добавить в fstab
echo '/dev/vg_data/lv_app /app ext4 defaults 0 2' >> /etc/fstab
```

**Расширение LVM:**
```bash
# Добавить диск в VG
pvcreate /dev/sdd
vgextend vg_data /dev/sdd

# Расширить LV
lvextend -L +50G /dev/vg_data/lv_app
# или до конкретного размера
lvextend -L 200G /dev/vg_data/lv_app
# или на всё свободное
lvextend -l +100%FREE /dev/vg_data/lv_app

# Расширить файловую систему
# ext4
resize2fs /dev/vg_data/lv_app
# xfs
xfs_growfs /app
```

**Уменьшение LVM (только ext4, XFS нельзя уменьшить):**
```bash
# 1. Размонтировать
umount /app

# 2. Проверить ФС
e2fsck -f /dev/vg_data/lv_app

# 3. Уменьшить ФС
resize2fs /dev/vg_data/lv_app 50G

# 4. Уменьшить LV
lvreduce -L 50G /dev/vg_data/lv_app

# 5. Монтировать
mount /app
```

**Снапшоты:**
```bash
# Создать снапшот
lvcreate -L 10G -s -n lv_app_snap /dev/vg_data/lv_app

# Монтировать снапшот (только чтение)
mount -o ro /dev/vg_data/lv_app_snap /mnt/snapshot

# Восстановить из снапшота
umount /app
lvconvert --merge /dev/vg_data/lv_app_snap
mount /app

# Удалить снапшот
lvremove /dev/vg_data/lv_app_snap
```

**Удаление:**
```bash
# Размонтировать
umount /app

# Удалить LV
lvremove /dev/vg_data/lv_app

# Удалить VG
vgremove vg_data

# Удалить PV
pvremove /dev/sdb /dev/sdc
```

**Ключевые моменты:**
- LVM позволяет динамически изменять размеры
- Снапшоты занимают место пропорционально изменениям
- XFS нельзя уменьшить, только ext4
- Для production используйте LVM thin provisioning

---

### Вопрос 8: Как управлять пользователями и правами доступа?

**Ответ:**

**Управление пользователями:**
```bash
# Создать пользователя
useradd -m -s /bin/bash username
useradd -m -s /bin/bash -G wheel,docker username

# Задать пароль
passwd username

# Изменить пользователя
usermod -aG docker username    # Добавить в группу
usermod -s /bin/zsh username   # Изменить shell
usermod -l newname oldname     # Переименовать

# Удалить пользователя
userdel username
userdel -r username  # С домашней директорией

# Информация о пользователе
id username
groups username
getent passwd username
```

**Управление группами:**
```bash
# Создать группу
groupadd developers

# Добавить пользователя в группу
usermod -aG developers username
gpasswd -a username developers

# Удалить из группы
gpasswd -d username developers

# Удалить группу
groupdel developers

# Список групп
cat /etc/group
getent group developers
```

**Права доступа (chmod):**
```bash
# Числовой формат
chmod 755 file   # rwxr-xr-x
chmod 644 file   # rw-r--r--
chmod 600 file   # rw-------
chmod 777 file   # rwxrwxrwx (не используйте!)

# Символьный формат
chmod u+x file       # Добавить execute для owner
chmod g-w file       # Убрать write для group
chmod o=r file       # Установить только read для others
chmod a+x file       # Добавить execute для всех
chmod u=rwx,g=rx,o=r file

# Рекурсивно
chmod -R 755 directory

# Значения:
# r (read)    = 4
# w (write)   = 2
# x (execute) = 1
# rwx = 4+2+1 = 7
# rw- = 4+2   = 6
# r-x = 4+1   = 5
# r-- = 4     = 4
```

**Владелец (chown):**
```bash
# Изменить владельца
chown user file
chown user:group file
chown :group file

# Рекурсивно
chown -R user:group directory
```

**Специальные биты:**
```bash
# SUID - выполняется с правами владельца файла
chmod u+s /usr/bin/passwd   # 4755
# Пример: passwd позволяет обычному пользователю менять /etc/shadow

# SGID - выполняется с правами группы
# На директории - новые файлы наследуют группу директории
chmod g+s /shared           # 2755

# Sticky bit - только владелец может удалить файл
chmod +t /tmp               # 1777
ls -la /tmp
# drwxrwxrwt - t в конце означает sticky bit
```

**ACL (Access Control Lists):**
```bash
# Включить ACL (если не включено)
mount -o remount,acl /

# Просмотр ACL
getfacl file

# Установить ACL
setfacl -m u:username:rw file     # Конкретному пользователю
setfacl -m g:groupname:rx file    # Конкретной группе
setfacl -m o::r file              # Others

# Default ACL для директории (наследуются новыми файлами)
setfacl -d -m u:username:rwx directory

# Удалить ACL
setfacl -x u:username file        # Удалить конкретный
setfacl -b file                   # Удалить все

# Пример: разрешить пользователю доступ к чужой директории
setfacl -m u:developer:rx /home/admin/project
```

**sudoers:**
```bash
# Редактировать через visudo
visudo

# Примеры записей в /etc/sudoers:
# Полный доступ
username ALL=(ALL:ALL) ALL

# Без пароля
username ALL=(ALL) NOPASSWD: ALL

# Конкретные команды
username ALL=(ALL) /usr/bin/systemctl restart nginx, /usr/bin/docker

# Группа
%developers ALL=(ALL) /usr/bin/docker

# С логированием
Defaults logfile="/var/log/sudo.log"

# Включение файлов из директории
# /etc/sudoers.d/username
echo "username ALL=(ALL) NOPASSWD: /usr/bin/docker" > /etc/sudoers.d/docker-user
chmod 440 /etc/sudoers.d/docker-user
```

**Ключевые моменты:**
- Не используйте 777 в production
- SUID на скриптах не работает (безопасность)
- sudoers редактируйте только через visudo
- ACL для сложных сценариев доступа

---

### Вопрос 9: Как настроить SSH сервер и использовать ключи?

**Ответ:**

**Настройка SSH сервера:**
```bash
# Конфигурация: /etc/ssh/sshd_config

# Важные параметры:
Port 22                          # Порт (можно изменить)
PermitRootLogin no               # Запретить root логин
PasswordAuthentication no        # Только ключи
PubkeyAuthentication yes         # Разрешить ключи
AllowUsers user1 user2           # Только эти пользователи
AllowGroups sshusers             # Только эта группа
MaxAuthTries 3                   # Максимум попыток
ClientAliveInterval 300          # Keepalive
ClientAliveCountMax 2            # Сколько keepalive без ответа

# Применить изменения
systemctl restart sshd
```

**Генерация SSH ключей:**
```bash
# ED25519 (рекомендуется)
ssh-keygen -t ed25519 -C "your_email@example.com"

# RSA (если нужна совместимость)
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# С кастомным именем
ssh-keygen -t ed25519 -f ~/.ssh/work_key

# Без passphrase (не рекомендуется)
ssh-keygen -t ed25519 -N ""
```

**Копирование публичного ключа:**
```bash
# Автоматически
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server

# Вручную
cat ~/.ssh/id_ed25519.pub | ssh user@server "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"

# На сервере
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

**SSH config (~/.ssh/config):**
```
# ~/.ssh/config
Host dev
    HostName 192.168.1.10
    User developer
    IdentityFile ~/.ssh/work_key
    Port 22

Host prod
    HostName prod.example.com
    User admin
    IdentityFile ~/.ssh/prod_key
    ProxyJump bastion

Host bastion
    HostName bastion.example.com
    User jump
    IdentityFile ~/.ssh/bastion_key

Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
    AddKeysToAgent yes
```

```bash
# Использование
ssh dev
ssh prod
```

**SSH Agent:**
```bash
# Запустить агент
eval $(ssh-agent)

# Добавить ключ
ssh-add ~/.ssh/id_ed25519
ssh-add -l  # Список загруженных ключей

# С таймаутом
ssh-add -t 3600 ~/.ssh/id_ed25519  # 1 час
```

**SSH туннели:**
```bash
# Local port forward (локальный порт -> удалённый сервис)
ssh -L 8080:localhost:80 user@server
# Теперь localhost:8080 -> server:80

# Remote port forward (удалённый порт -> локальный сервис)
ssh -R 8080:localhost:3000 user@server
# Теперь server:8080 -> localhost:3000

# Dynamic port forward (SOCKS proxy)
ssh -D 1080 user@server
# Настроить браузер на SOCKS5 localhost:1080

# Jump host
ssh -J bastion user@internal-server
```

**SCP и rsync:**
```bash
# Копировать файл
scp file.txt user@server:/path/
scp user@server:/path/file.txt ./

# Копировать директорию
scp -r directory user@server:/path/

# rsync (лучше для больших объёмов)
rsync -avz --progress directory/ user@server:/path/
rsync -avz --delete directory/ user@server:/path/  # Синхронизация с удалением
```

**Безопасность:**
```bash
# Fail2ban для защиты от брутфорса
apt install fail2ban

# /etc/fail2ban/jail.local
[sshd]
enabled = true
port = 22
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 3600

# Проверить
fail2ban-client status sshd
```

**Ключевые моменты:**
- Отключайте PasswordAuthentication после настройки ключей
- Не используйте root для SSH
- ED25519 ключи безопаснее и короче RSA
- Используйте bastion host для доступа к внутренним серверам

---

### Вопрос 10: Как работать с системными логами?

**Ответ:**

**Структура логов:**
```
/var/log/
├── syslog          # Общие системные сообщения (Debian/Ubuntu)
├── messages        # Общие системные сообщения (RHEL/CentOS)
├── auth.log        # Аутентификация (Debian/Ubuntu)
├── secure          # Аутентификация (RHEL/CentOS)
├── kern.log        # Ядро
├── dmesg           # Загрузка ядра
├── boot.log        # Загрузка системы
├── nginx/
│   ├── access.log
│   └── error.log
├── apache2/
│   ├── access.log
│   └── error.log
└── journal/        # systemd-journald
```

**Просмотр логов:**
```bash
# Последние строки
tail -f /var/log/syslog
tail -n 100 /var/log/syslog

# Фильтрация
grep "error" /var/log/syslog
grep -i "ssh" /var/log/auth.log
zgrep "error" /var/log/syslog.*.gz  # В архивах

# Логи ядра
dmesg
dmesg | tail -20
dmesg -T  # С человечными timestamp

# journalctl (см. вопрос 3)
journalctl -u nginx
journalctl -f
```

**Ротация логов (logrotate):**
```bash
# Конфигурация: /etc/logrotate.conf
# Отдельные конфиги: /etc/logrotate.d/

# Пример /etc/logrotate.d/nginx
/var/log/nginx/*.log {
    daily                   # Ежедневно
    missingok              # Не ошибка если файла нет
    rotate 14              # Хранить 14 копий
    compress               # Сжимать
    delaycompress          # Сжимать со второй копии
    notifempty             # Не ротировать пустые
    create 0640 www-data adm  # Права нового файла
    sharedscripts
    postrotate
        [ -f /var/run/nginx.pid ] && kill -USR1 `cat /var/run/nginx.pid`
    endscript
}

# Тестирование
logrotate -d /etc/logrotate.d/nginx  # Dry run
logrotate -f /etc/logrotate.d/nginx  # Принудительно
```

**rsyslog:**
```bash
# Конфигурация: /etc/rsyslog.conf, /etc/rsyslog.d/

# Формат: facility.priority action
# Примеры:
auth,authpriv.*                 /var/log/auth.log
*.*;auth,authpriv.none          /var/log/syslog
kern.*                          /var/log/kern.log
mail.*                          /var/log/mail.log

# Facilities: auth, authpriv, cron, daemon, kern, mail, user, local0-local7
# Priorities: debug, info, notice, warning, err, crit, alert, emerg

# Отправка на удалённый сервер
*.* @@logserver:514    # TCP
*.* @logserver:514     # UDP

# Перезапуск
systemctl restart rsyslog
```

**Полезные команды для анализа:**
```bash
# Количество ошибок по дням
grep -c "error" /var/log/app/*.log

# Уникальные IP из access log
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -10

# HTTP коды ответов
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn

# Запросы в секунду
cat /var/log/nginx/access.log | awk '{print $4}' | cut -d: -f1-3 | sort | uniq -c

# Медленные запросы (если логируется время)
awk '$NF > 1.0 {print $0}' /var/log/nginx/access.log
```

**Централизованное логирование:**
```bash
# Отправка в ELK через Filebeat
# /etc/filebeat/filebeat.yml
filebeat.inputs:
- type: log
  paths:
    - /var/log/*.log
    - /var/log/nginx/*.log
  
output.elasticsearch:
  hosts: ["elasticsearch:9200"]
```

**Ключевые моменты:**
- journald + rsyslog работают вместе
- Настраивайте ротацию логов чтобы не заполнить диск
- Для production используйте централизованное логирование
- Логи аутентификации важны для безопасности

---

### Вопрос 11: Как настроить SFTP сервер в Linux?

**Ответ:**

**SFTP** (SSH File Transfer Protocol) - безопасная передача файлов поверх SSH.

**Архитектура:**
```
┌─────────────────────────────────────────────────────────────────┐
│                         SFTP Server                              │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                       sshd                               │   │
│  │                                                          │   │
│  │  ┌──────────────────────────────────────────────────┐  │   │
│  │  │              Subsystem: sftp                      │  │   │
│  │  │         internal-sftp / sftp-server               │  │   │
│  │  └──────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│         ┌────────────────────┼────────────────────┐             │
│         │                    │                    │             │
│    ┌────▼────┐          ┌────▼────┐         ┌────▼────┐        │
│    │ user1   │          │ user2   │         │ user3   │        │
│    │ (chroot)│          │ (chroot)│         │ (full)  │        │
│    │/home/   │          │/data/   │         │         │        │
│    │ user1/  │          │ user2/  │         │         │        │
│    └─────────┘          └─────────┘         └─────────┘        │
└─────────────────────────────────────────────────────────────────┘
```

**1. Базовая настройка (chroot для группы):**

```bash
# Создать группу для SFTP пользователей
groupadd sftpusers

# Создать пользователя
useradd -m -g sftpusers -s /usr/sbin/nologin sftpuser1
passwd sftpuser1

# Настроить директорию для chroot
# ВАЖНО: директория chroot должна принадлежать root
mkdir -p /home/sftpuser1/upload
chown root:root /home/sftpuser1
chmod 755 /home/sftpuser1

# Директория для записи пользователем
chown sftpuser1:sftpusers /home/sftpuser1/upload
chmod 755 /home/sftpuser1/upload
```

**2. Конфигурация sshd_config:**

```bash
# /etc/ssh/sshd_config

# Заменить Subsystem sftp
# Было: Subsystem sftp /usr/lib/openssh/sftp-server
Subsystem sftp internal-sftp

# Настройки для группы sftpusers
Match Group sftpusers
    ChrootDirectory %h
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
    PermitTunnel no
    AllowAgentForwarding no

# Или для конкретного пользователя
Match User sftpuser1
    ChrootDirectory /data/sftp/%u
    ForceCommand internal-sftp -l INFO
    AllowTcpForwarding no
    X11Forwarding no
```

```bash
# Проверить конфиг
sshd -t

# Перезапустить
systemctl restart sshd
```

**3. Chroot в отдельную директорию:**

```bash
# Структура для нескольких пользователей
mkdir -p /data/sftp/{user1,user2,user3}

# Для каждого пользователя
for user in user1 user2 user3; do
    useradd -g sftpusers -d /data/sftp/$user -s /usr/sbin/nologin $user
    passwd $user
    
    # Директории
    chown root:root /data/sftp/$user
    chmod 755 /data/sftp/$user
    
    mkdir /data/sftp/$user/upload
    chown $user:sftpusers /data/sftp/$user/upload
    chmod 755 /data/sftp/$user/upload
done
```

**4. Аутентификация по ключам:**

```bash
# На клиенте - сгенерировать ключ
ssh-keygen -t ed25519 -f ~/.ssh/sftp_key

# Создать директорию для ключей (внутри chroot!)
# Вариант 1: Если chroot = /home/user
mkdir -p /home/sftpuser1/.ssh
cat client_public_key.pub >> /home/sftpuser1/.ssh/authorized_keys
chown -R sftpuser1:sftpusers /home/sftpuser1/.ssh
chmod 700 /home/sftpuser1/.ssh
chmod 600 /home/sftpuser1/.ssh/authorized_keys

# Вариант 2: AuthorizedKeysFile вне chroot
# /etc/ssh/sshd_config
Match Group sftpusers
    ChrootDirectory %h
    ForceCommand internal-sftp
    AuthorizedKeysFile /etc/ssh/sftp_keys/%u
```

```bash
# Создать файлы ключей
mkdir -p /etc/ssh/sftp_keys
cat user1_public.pub > /etc/ssh/sftp_keys/user1
chmod 600 /etc/ssh/sftp_keys/user1
```

**5. SFTP-only (без shell) с ограничениями:**

```bash
# /etc/ssh/sshd_config

# Глобальные настройки
PasswordAuthentication no
PubkeyAuthentication yes

Match Group sftpusers
    PasswordAuthentication yes          # Разрешить пароль для SFTP
    ChrootDirectory /data/sftp/%u
    ForceCommand internal-sftp -l VERBOSE -f LOCAL3
    AllowTcpForwarding no
    X11Forwarding no
    PermitTunnel no
    AllowAgentForwarding no
    # Ограничение по IP
    # AllowUsers sftpuser1@192.168.1.*

# Логирование
# internal-sftp -l VERBOSE записывает в syslog
# -f LOCAL3 - facility для rsyslog

# /etc/rsyslog.d/sftp.conf
local3.*    /var/log/sftp.log
```

**6. Квоты и ограничения:**

```bash
# Квоты на диск (через файловую систему)
# Включить квоты
apt install quota
# /etc/fstab: добавить usrquota,grpquota к опциям монтирования
mount -o remount /data

# Установить квоту пользователю (100MB soft, 150MB hard)
setquota -u sftpuser1 100000 150000 0 0 /data
quota -u sftpuser1

# Или через XFS
xfs_quota -x -c 'limit bsoft=100m bhard=150m sftpuser1' /data
```

**7. Скрипт создания SFTP пользователя:**

```bash
#!/bin/bash
# create-sftp-user.sh

USERNAME=$1
PASSWORD=$2
SFTP_ROOT="/data/sftp"
GROUP="sftpusers"

if [ -z "$USERNAME" ] || [ -z "$PASSWORD" ]; then
    echo "Usage: $0 <username> <password>"
    exit 1
fi

# Создать пользователя
useradd -g $GROUP -d $SFTP_ROOT/$USERNAME -s /usr/sbin/nologin $USERNAME
echo "$USERNAME:$PASSWORD" | chpasswd

# Создать директории
mkdir -p $SFTP_ROOT/$USERNAME/{upload,download}
chown root:root $SFTP_ROOT/$USERNAME
chmod 755 $SFTP_ROOT/$USERNAME

chown $USERNAME:$GROUP $SFTP_ROOT/$USERNAME/upload
chmod 755 $SFTP_ROOT/$USERNAME/upload

chown $USERNAME:$GROUP $SFTP_ROOT/$USERNAME/download
chmod 755 $SFTP_ROOT/$USERNAME/download

echo "SFTP user $USERNAME created"
echo "Connect: sftp $USERNAME@$(hostname)"
```

**8. Клиентские команды:**

```bash
# Подключение
sftp user@server
sftp -P 2222 user@server                    # Нестандартный порт
sftp -i ~/.ssh/sftp_key user@server         # С ключом

# Команды внутри sftp
sftp> ls                    # Список файлов (удалённый)
sftp> lls                   # Список файлов (локальный)
sftp> cd /upload            # Сменить директорию
sftp> lcd /local/path       # Сменить локальную директорию
sftp> put file.txt          # Загрузить файл
sftp> put -r folder/        # Загрузить директорию
sftp> get file.txt          # Скачать файл
sftp> get -r folder/        # Скачать директорию
sftp> rm file.txt           # Удалить файл
sftp> mkdir newdir          # Создать директорию
sftp> bye                   # Выход

# Однострочные команды
sftp user@server:/path/file.txt ./local/
sftp user@server <<< 'put localfile.txt'

# Batch mode
sftp -b commands.txt user@server

# commands.txt:
# cd /upload
# put *.csv
# bye
```

**9. Автоматизация с SSHFS:**

```bash
# Монтирование SFTP как файловая система
apt install sshfs

# Монтировать
sshfs user@server:/data /mnt/sftp -o IdentityFile=~/.ssh/sftp_key

# С опциями
sshfs user@server:/data /mnt/sftp \
    -o IdentityFile=~/.ssh/sftp_key \
    -o reconnect \
    -o ServerAliveInterval=15 \
    -o allow_other

# Размонтировать
fusermount -u /mnt/sftp

# В fstab
# user@server:/data /mnt/sftp fuse.sshfs noauto,x-systemd.automount,_netdev,users,IdentityFile=/home/user/.ssh/sftp_key 0 0
```

**10. Мониторинг и логирование:**

```bash
# Просмотр активных сессий
ss -tnp | grep ssh
who

# Логи
tail -f /var/log/auth.log | grep sftp
tail -f /var/log/sftp.log  # Если настроено отдельно

# Аудит файлов (auditd)
auditctl -w /data/sftp -p rwxa -k sftp_access
ausearch -k sftp_access

# Fail2ban для SFTP
# /etc/fail2ban/jail.local
[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 3600
```

**11. Troubleshooting:**

```bash
# Проблема: Permission denied
# Проверить права на chroot директорию
ls -la /data/sftp/user1
# Должно быть: root:root, 755

# Проблема: Не работает chroot
# Проверить sshd_config
sshd -T | grep -i chroot
sshd -T | grep -i sftp

# Проблема: Нет доступа к файлам
# Проверить владельца директорий внутри chroot
ls -la /data/sftp/user1/

# Debug подключения
sftp -vvv user@server

# На сервере
journalctl -u sshd -f
tail -f /var/log/auth.log
```

**Ключевые моменты:**
- Chroot директория должна принадлежать root
- `internal-sftp` лучше чем `sftp-server` для chroot
- Используйте ключи вместо паролей где возможно
- Логируйте все операции для аудита
- Настройте квоты для защиты от переполнения диска


