# Ansible и Бекапирование - Вопросы для собеседования

## Ansible

### Вопрос 1: Объясните архитектуру Ansible

**Ответ:**

**Ansible** - agentless система автоматизации IT.

```
┌─────────────────────────────────────────────────────────────┐
│                     Control Node                             │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │  Playbooks  │  │  Inventory  │  │    ansible.cfg      │ │
│  │   (.yml)    │  │  (hosts)    │  │   (конфигурация)    │ │
│  └──────┬──────┘  └──────┬──────┘  └─────────────────────┘ │
│         │                │                                   │
│         └────────┬───────┘                                   │
│                  │                                           │
│         ┌────────▼────────┐                                 │
│         │  Ansible Engine │                                 │
│         │  - Modules      │                                 │
│         │  - Plugins      │                                 │
│         └────────┬────────┘                                 │
│                  │                                           │
└──────────────────┼───────────────────────────────────────────┘
                   │ SSH / WinRM
                   │
     ┌─────────────┼─────────────┐
     │             │             │
┌────▼────┐  ┌────▼────┐  ┌────▼────┐
│ Managed │  │ Managed │  │ Managed │
│ Node 1  │  │ Node 2  │  │ Node 3  │
└─────────┘  └─────────┘  └─────────┘
```

**Ключевые компоненты:**

**1. Control Node:**
- Машина с Ansible
- Python + SSH client
- Playbooks, inventory, roles

**2. Managed Nodes:**
- Целевые серверы
- Требуется только Python + SSH
- Без агентов!

**3. Inventory:**
- Список хостов
- Группы
- Variables

**4. Playbooks:**
- YAML файлы
- Описывают желаемое состояние
- Состоят из plays и tasks

**5. Modules:**
- Единицы работы (apt, file, copy, etc.)
- Идемпотентные
- 3000+ встроенных модулей

**6. Roles:**
- Переиспользуемые компоненты
- Стандартная структура
- Ansible Galaxy

**Execution flow:**
```
1. Parse inventory
2. Load playbook
3. For each play:
   - Connect to hosts (SSH)
   - Gather facts
   - Execute tasks
   - Copy module to host
   - Run module
   - Return results
   - Remove temp files
```

**Ключевые моменты:**
- Agentless - только SSH
- Идемпотентность - безопасно повторять
- Push-based (можно и pull с ansible-pull)
- Python на managed nodes

---

### Вопрос 2: Как написать playbook в Ansible?

**Ответ:**

**Базовая структура playbook:**
```yaml
---
# site.yml
- name: Configure web servers
  hosts: webservers
  become: yes
  vars:
    http_port: 80
    app_user: www-data
  
  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present
        update_cache: yes
      tags: [packages, nginx]

    - name: Copy nginx config
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: '0644'
      notify: Restart nginx

    - name: Ensure nginx is running
      service:
        name: nginx
        state: started
        enabled: yes

  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
```

**Inventory (hosts):**
```ini
# inventory/hosts

[webservers]
web1.example.com ansible_host=192.168.1.10
web2.example.com ansible_host=192.168.1.11

[dbservers]
db1.example.com ansible_host=192.168.1.20

[all:vars]
ansible_user=deploy
ansible_ssh_private_key_file=~/.ssh/deploy_key

[webservers:vars]
http_port=80

[production:children]
webservers
dbservers
```

**Или YAML inventory:**
```yaml
# inventory/hosts.yml
all:
  children:
    webservers:
      hosts:
        web1.example.com:
          ansible_host: 192.168.1.10
        web2.example.com:
          ansible_host: 192.168.1.11
      vars:
        http_port: 80
    dbservers:
      hosts:
        db1.example.com:
          ansible_host: 192.168.1.20
  vars:
    ansible_user: deploy
```

**Переменные:**
```yaml
# group_vars/webservers.yml
http_port: 80
document_root: /var/www/html
nginx_worker_processes: auto

# host_vars/web1.example.com.yml
nginx_worker_connections: 2048
```

**Условия и циклы:**
```yaml
tasks:
  # Условие
  - name: Install package on Debian
    apt:
      name: nginx
      state: present
    when: ansible_os_family == "Debian"

  - name: Install package on RedHat
    yum:
      name: nginx
      state: present
    when: ansible_os_family == "RedHat"

  # Цикл
  - name: Create users
    user:
      name: "{{ item.name }}"
      groups: "{{ item.groups }}"
      state: present
    loop:
      - { name: 'alice', groups: 'admin' }
      - { name: 'bob', groups: 'developers' }

  # Цикл с with_items (legacy)
  - name: Install packages
    apt:
      name: "{{ item }}"
      state: present
    with_items:
      - nginx
      - postgresql
      - redis
```

**Запуск:**
```bash
# Базовый запуск
ansible-playbook -i inventory/hosts site.yml

# С дополнительными переменными
ansible-playbook -i inventory/hosts site.yml -e "http_port=8080"

# Проверка (dry-run)
ansible-playbook -i inventory/hosts site.yml --check

# Конкретные хосты
ansible-playbook -i inventory/hosts site.yml --limit web1.example.com

# Конкретные теги
ansible-playbook -i inventory/hosts site.yml --tags "nginx"

# Verbose
ansible-playbook -i inventory/hosts site.yml -vvv
```

**Ключевые моменты:**
- Используйте `become: yes` для sudo
- Handlers вызываются notify только при изменениях
- Tags для выборочного запуска
- `--check` для безопасного тестирования

---

### Вопрос 3: Как организовать roles в Ansible?

**Ответ:**

**Структура role:**
```
roles/
└── nginx/
    ├── defaults/
    │   └── main.yml        # Переменные по умолчанию (низкий приоритет)
    ├── vars/
    │   └── main.yml        # Переменные (высокий приоритет)
    ├── tasks/
    │   └── main.yml        # Основные задачи
    ├── handlers/
    │   └── main.yml        # Handlers
    ├── templates/
    │   └── nginx.conf.j2   # Jinja2 шаблоны
    ├── files/
    │   └── index.html      # Статические файлы
    ├── meta/
    │   └── main.yml        # Зависимости role
    └── README.md
```

**tasks/main.yml:**
```yaml
---
- name: Install nginx
  apt:
    name: nginx
    state: present
  notify: Restart nginx

- name: Copy nginx config
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: Restart nginx

- name: Copy site config
  template:
    src: site.conf.j2
    dest: /etc/nginx/sites-available/{{ site_name }}
  notify: Reload nginx

- name: Enable site
  file:
    src: /etc/nginx/sites-available/{{ site_name }}
    dest: /etc/nginx/sites-enabled/{{ site_name }}
    state: link
  notify: Reload nginx

- name: Ensure nginx is running
  service:
    name: nginx
    state: started
    enabled: yes
```

**defaults/main.yml:**
```yaml
---
nginx_worker_processes: auto
nginx_worker_connections: 1024
nginx_keepalive_timeout: 65
site_name: default
document_root: /var/www/html
```

**handlers/main.yml:**
```yaml
---
- name: Restart nginx
  service:
    name: nginx
    state: restarted

- name: Reload nginx
  service:
    name: nginx
    state: reloaded
```

**templates/nginx.conf.j2:**
```nginx
user www-data;
worker_processes {{ nginx_worker_processes }};
pid /run/nginx.pid;

events {
    worker_connections {{ nginx_worker_connections }};
}

http {
    sendfile on;
    keepalive_timeout {{ nginx_keepalive_timeout }};
    
    include /etc/nginx/sites-enabled/*;
}
```

**meta/main.yml (зависимости):**
```yaml
---
dependencies:
  - role: common
  - role: firewall
    vars:
      firewall_allowed_ports:
        - 80
        - 443
```

**Использование role:**
```yaml
# site.yml
---
- name: Configure web servers
  hosts: webservers
  become: yes
  
  roles:
    - common
    - nginx
    - { role: app, tags: ['app'] }
    - role: monitoring
      vars:
        prometheus_port: 9090

# Или с include_role
- name: Configure servers
  hosts: all
  tasks:
    - name: Apply base configuration
      include_role:
        name: common
      
    - name: Configure web on webservers
      include_role:
        name: nginx
      when: inventory_hostname in groups['webservers']
```

**Ansible Galaxy:**
```bash
# Установить role
ansible-galaxy install geerlingguy.nginx

# Из requirements.yml
# requirements.yml
roles:
  - name: geerlingguy.nginx
    version: 4.0.0
  - name: geerlingguy.postgresql
    version: 3.0.0

collections:
  - name: community.general
    version: 6.0.0

ansible-galaxy install -r requirements.yml
```

**Ключевые моменты:**
- defaults для переопределяемых переменных
- vars для фиксированных переменных
- meta для зависимостей
- Galaxy для community roles

---

### Вопрос 4: Какие best practices в Ansible?

**Ответ:**

**1. Структура проекта:**
```
ansible-project/
├── ansible.cfg
├── inventory/
│   ├── production/
│   │   ├── hosts
│   │   ├── group_vars/
│   │   └── host_vars/
│   └── staging/
│       ├── hosts
│       └── group_vars/
├── roles/
│   ├── common/
│   ├── nginx/
│   └── app/
├── playbooks/
│   ├── site.yml
│   ├── webservers.yml
│   └── dbservers.yml
├── files/
├── templates/
├── library/             # Custom modules
├── filter_plugins/      # Custom filters
└── requirements.yml     # Galaxy dependencies
```

**2. ansible.cfg:**
```ini
[defaults]
inventory = inventory/production
roles_path = roles:~/.ansible/roles
remote_user = deploy
private_key_file = ~/.ssh/deploy_key
host_key_checking = False
retry_files_enabled = False
stdout_callback = yaml

[privilege_escalation]
become = True
become_method = sudo
become_user = root

[ssh_connection]
pipelining = True
control_path = /tmp/ansible-ssh-%%h-%%p-%%r
```

**3. Идемпотентность:**
```yaml
# Плохо - не идемпотентно
- name: Add line to file
  shell: echo "line" >> /etc/config

# Хорошо - идемпотентно
- name: Add line to file
  lineinfile:
    path: /etc/config
    line: "line"
    state: present
```

**4. Используйте переменные:**
```yaml
# Плохо - hardcoded
- name: Install nginx
  apt:
    name: nginx=1.18.0

# Хорошо - переменная
- name: Install nginx
  apt:
    name: "nginx={{ nginx_version }}"
```

**5. Теги для гибкости:**
```yaml
tasks:
  - name: Install packages
    apt:
      name: "{{ packages }}"
    tags: [packages, install]

  - name: Configure app
    template:
      src: config.j2
      dest: /etc/app/config
    tags: [config]
```

**6. Handlers вместо restart в tasks:**
```yaml
# Плохо
- name: Copy config
  copy:
    src: nginx.conf
    dest: /etc/nginx/nginx.conf

- name: Restart nginx
  service:
    name: nginx
    state: restarted

# Хорошо
- name: Copy config
  copy:
    src: nginx.conf
    dest: /etc/nginx/nginx.conf
  notify: Restart nginx

handlers:
  - name: Restart nginx
    service:
      name: nginx
      state: restarted
```

**7. Используйте vault для секретов:**
```bash
# Создать encrypted файл
ansible-vault create secrets.yml

# Редактировать
ansible-vault edit secrets.yml

# Запуск с vault
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --vault-password-file=~/.vault_pass
```

```yaml
# secrets.yml (зашифрованный)
db_password: supersecret
api_key: abc123
```

**8. Тестирование:**
```bash
# Syntax check
ansible-playbook site.yml --syntax-check

# Dry run
ansible-playbook site.yml --check --diff

# Molecule для unit tests
molecule init role -r nginx
molecule test
```

**9. Документация:**
```yaml
# Описание переменных в defaults/main.yml
---
# nginx_worker_processes: Number of worker processes
# Default: auto (uses number of CPUs)
nginx_worker_processes: auto

# nginx_worker_connections: Max connections per worker
# Recommended: 1024-4096
nginx_worker_connections: 1024
```

**Ключевые моменты:**
- Всегда используйте `--check` перед production
- Vault для всех секретов
- Roles для переиспользования
- Теги для гибкого запуска

---

## BorgBackup

### Вопрос 5: Объясните архитектуру BorgBackup

**Ответ:**

**BorgBackup** - дедуплицирующая система бекапов.

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Machine                           │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    Borg Client                       │   │
│  │  - Chunking                                          │   │
│  │  - Deduplication                                     │   │
│  │  - Compression                                       │   │
│  │  - Encryption                                        │   │
│  └─────────────────────────┬───────────────────────────┘   │
└────────────────────────────┼────────────────────────────────┘
                             │ SSH
                             │
┌────────────────────────────▼────────────────────────────────┐
│                    Backup Server                             │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  Borg Repository                     │   │
│  │                                                       │   │
│  │  ├── config                                          │   │
│  │  ├── data/                                           │   │
│  │  │   ├── 0/                                          │   │
│  │  │   │   └── [chunks]                                │   │
│  │  │   └── ...                                         │   │
│  │  ├── index.*                                         │   │
│  │  └── hints.*                                         │   │
│  │                                                       │   │
│  │  Archives:                                            │   │
│  │  - backup-2024-01-15                                  │   │
│  │  - backup-2024-01-16                                  │   │
│  │  - backup-2024-01-17                                  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

**Ключевые возможности:**

**1. Дедупликация:**
- Content-defined chunking
- Уникальные chunks хранятся один раз
- Эффективно для повторяющихся данных

**2. Сжатие:**
- lz4 (быстрый, умеренное сжатие)
- zstd (хороший баланс)
- lzma (максимальное сжатие)

**3. Шифрование:**
- AES-256-CTR + HMAC-SHA256
- Authenticated encryption
- Клиентское шифрование (сервер не видит данные)

**4. Append-only mode:**
- Защита от ransomware
- Клиент может только добавлять

**Ключевые моменты:**
- Дедупликация экономит место
- Encryption by default
- Incremental backups по природе
- Эффективен для VM и databases

---

### Вопрос 6: Как использовать BorgBackup?

**Ответ:**

**Инициализация репозитория:**
```bash
# Локальный репозиторий
borg init --encryption=repokey /backup/borg

# Удалённый репозиторий
borg init --encryption=repokey ssh://backup@server/path/to/repo

# Режимы шифрования:
# repokey - ключ в репозитории
# keyfile - ключ на клиенте
# none - без шифрования
```

**Создание бекапа:**
```bash
# Базовый бекап
borg create /backup/borg::backup-{now} /home /etc

# С исключениями
borg create \
    --exclude '*.tmp' \
    --exclude '/home/*/.cache' \
    --exclude-caches \
    /backup/borg::backup-{now} \
    /home /etc /var/www

# С компрессией
borg create \
    --compression zstd,3 \
    /backup/borg::backup-{now} \
    /home

# С прогрессом и статистикой
borg create \
    --progress \
    --stats \
    /backup/borg::backup-{now} \
    /home
```

**Список и просмотр:**
```bash
# Список архивов
borg list /backup/borg

# Информация об архиве
borg info /backup/borg::backup-2024-01-15

# Содержимое архива
borg list /backup/borg::backup-2024-01-15

# Информация о репозитории
borg info /backup/borg
```

**Восстановление:**
```bash
# Полное восстановление
cd /restore
borg extract /backup/borg::backup-2024-01-15

# Конкретные файлы/директории
borg extract /backup/borg::backup-2024-01-15 home/user/documents

# Dry-run
borg extract --dry-run /backup/borg::backup-2024-01-15

# Монтирование (FUSE)
mkdir /mnt/borg
borg mount /backup/borg::backup-2024-01-15 /mnt/borg
# Просмотр как файловая система
ls /mnt/borg
# Размонтировать
borg umount /mnt/borg
```

**Retention (удаление старых):**
```bash
# Prune с политикой хранения
borg prune \
    --keep-daily 7 \
    --keep-weekly 4 \
    --keep-monthly 6 \
    --keep-yearly 2 \
    /backup/borg

# С dry-run
borg prune --dry-run --list \
    --keep-daily 7 \
    /backup/borg

# Удалить конкретный архив
borg delete /backup/borg::backup-2024-01-10
```

**Проверка целостности:**
```bash
# Проверка репозитория
borg check /backup/borg

# Проверка с восстановлением
borg check --repair /backup/borg

# Проверка конкретного архива
borg check /backup/borg::backup-2024-01-15
```

**Ключевые моменты:**
- `{now}` автоматически подставляет timestamp
- Prune сохраняет по политике, удаляет остальное
- Mount для быстрого доступа к файлам
- Check регулярно для проверки целостности

---

### Вопрос 7: Как автоматизировать BorgBackup?

**Ответ:**

**Скрипт бекапа:**
```bash
#!/bin/bash
# /usr/local/bin/borg-backup.sh

set -e

# Конфигурация
export BORG_REPO='ssh://backup@server/backup/borg'
export BORG_PASSPHRASE='your-passphrase'
BACKUP_PATHS="/home /etc /var/www /var/lib/postgresql"
EXCLUDE_FILE="/etc/borg/exclude.txt"

# Логирование
LOG_FILE="/var/log/borg/backup.log"
exec > >(tee -a "$LOG_FILE") 2>&1

echo "=== Backup started at $(date) ==="

# Создание бекапа
borg create \
    --verbose \
    --filter AME \
    --list \
    --stats \
    --show-rc \
    --compression zstd,3 \
    --exclude-caches \
    --exclude-from "$EXCLUDE_FILE" \
    ::'{hostname}-{now}' \
    $BACKUP_PATHS

backup_exit=$?

echo "=== Pruning old backups ==="

# Retention policy
borg prune \
    --list \
    --prefix '{hostname}-' \
    --show-rc \
    --keep-daily 7 \
    --keep-weekly 4 \
    --keep-monthly 6 \
    --keep-yearly 1

prune_exit=$?

# Проверка (раз в неделю)
if [ "$(date +%u)" = "7" ]; then
    echo "=== Running integrity check ==="
    borg check --show-rc
    check_exit=$?
else
    check_exit=0
fi

# Компактификация
echo "=== Compacting repository ==="
borg compact

# Результат
global_exit=$(( backup_exit > prune_exit ? backup_exit : prune_exit ))
global_exit=$(( global_exit > check_exit ? global_exit : check_exit ))

if [ ${global_exit} -eq 0 ]; then
    echo "=== Backup completed successfully at $(date) ==="
else
    echo "=== Backup completed with warnings/errors at $(date) ==="
fi

exit ${global_exit}
```

**Exclude файл:**
```
# /etc/borg/exclude.txt
*.tmp
*.cache
*.log
/home/*/.cache
/home/*/.local/share/Trash
/var/cache
/var/tmp
/tmp
*.pyc
__pycache__
node_modules
.npm
```

**Systemd timer:**
```ini
# /etc/systemd/system/borg-backup.service
[Unit]
Description=BorgBackup
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/borg-backup.sh
Nice=19
IOSchedulingClass=idle

# /etc/systemd/system/borg-backup.timer
[Unit]
Description=BorgBackup Timer

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
RandomizedDelaySec=1h

[Install]
WantedBy=timers.target
```

```bash
systemctl enable borg-backup.timer
systemctl start borg-backup.timer
```

**Мониторинг:**
```bash
# Healthchecks.io интеграция
#!/bin/bash
HC_URL="https://hc-ping.com/your-uuid"

# В начале скрипта
curl -fsS -m 10 --retry 5 -o /dev/null "$HC_URL/start"

# Основной бекап
/usr/local/bin/borg-backup.sh
EXIT_CODE=$?

# В конце
if [ $EXIT_CODE -eq 0 ]; then
    curl -fsS -m 10 --retry 5 -o /dev/null "$HC_URL"
else
    curl -fsS -m 10 --retry 5 -o /dev/null "$HC_URL/fail"
fi
```

**Ansible роль для Borg:**
```yaml
# roles/borgbackup/tasks/main.yml
---
- name: Install borgbackup
  apt:
    name: borgbackup
    state: present

- name: Create borg user
  user:
    name: borg
    home: /var/lib/borg
    shell: /bin/bash

- name: Copy backup script
  template:
    src: borg-backup.sh.j2
    dest: /usr/local/bin/borg-backup.sh
    mode: '0750'

- name: Copy exclude file
  copy:
    src: exclude.txt
    dest: /etc/borg/exclude.txt

- name: Copy systemd service
  template:
    src: borg-backup.service.j2
    dest: /etc/systemd/system/borg-backup.service

- name: Copy systemd timer
  copy:
    src: borg-backup.timer
    dest: /etc/systemd/system/borg-backup.timer

- name: Enable backup timer
  systemd:
    name: borg-backup.timer
    enabled: yes
    state: started
```

**Ключевые моменты:**
- Храните BORG_PASSPHRASE безопасно
- Используйте systemd timers вместо cron
- Мониторинг через Healthchecks или Prometheus
- Регулярная проверка восстановления

---

### Вопрос 8: Как настроить append-only mode для защиты бекапов?

**Ответ:**

**Append-only mode** защищает от удаления/изменения бекапов с клиента (ransomware protection).

**Настройка на сервере:**
```bash
# ~/.ssh/authorized_keys на backup сервере
command="borg serve --append-only --restrict-to-path /backup/client1",restrict ssh-rsa AAAA... client1@machine

# Несколько клиентов
command="borg serve --append-only --restrict-to-path /backup/client1" ssh-rsa ... client1
command="borg serve --append-only --restrict-to-path /backup/client2" ssh-rsa ... client2
```

**Ограничения append-only:**
- Клиент может создавать архивы
- Клиент НЕ может удалять архивы
- Клиент НЕ может делать prune
- Prune делается только на сервере

**Скрипт на сервере для prune:**
```bash
#!/bin/bash
# /usr/local/bin/borg-prune-all.sh (на backup сервере)

for repo in /backup/*/; do
    echo "Pruning $repo"
    borg prune \
        --keep-daily 7 \
        --keep-weekly 4 \
        --keep-monthly 6 \
        "$repo"
done
```

**Wrapper script для клиента:**
```bash
#!/bin/bash
# Экспорт passphrase через env
export BORG_PASSPHRASE=$(cat /etc/borg/passphrase)
export BORG_REPO='ssh://borg@backup-server/backup/client1'

# Создание бекапа работает
borg create --stats ::'{hostname}-{now}' /data

# Prune НЕ работает (append-only)
# borg prune --keep-daily 7  # Ошибка!
```

**Проверка на сервере:**
```bash
# Список архивов от всех клиентов
for repo in /backup/*/; do
    echo "=== $repo ==="
    borg list "$repo"
done

# Disk usage
du -sh /backup/*/
```

**Альтернатива: restricted shell**
```bash
# Создать restricted user
useradd -m -s /bin/rbash borgclient
mkdir /home/borgclient/bin
ln -s /usr/bin/borg /home/borgclient/bin/

# .bashrc
export PATH=$HOME/bin
```

**Ключевые моменты:**
- Append-only критичен для production
- Prune только на сервере
- Используйте restrict-to-path
- Регулярный prune на сервере для экономии места

---

### Вопрос 9: Сравните BorgBackup с другими инструментами

**Ответ:**

| Характеристика | BorgBackup | Restic | Duplicity | rsync |
|----------------|------------|--------|-----------|-------|
| Дедупликация | Да | Да | Да | Нет |
| Шифрование | Да | Да | Да | Нет |
| Компрессия | Да | Нет (встр.) | Да | Нет |
| Инкрементальные | Да | Да | Да | Да (rsync) |
| Cloud storage | Через rclone | Встроенное | Да | Нет |
| Скорость | Быстрый | Быстрый | Медленный | Очень быстрый |
| Память | Умеренно | Мало | Много | Мало |

**Когда BorgBackup:**
- Локальные или SSH бекапы
- Нужна дедупликация
- Важна скорость
- Много повторяющихся данных

**Когда Restic:**
- Cloud storage (S3, B2, Azure)
- Минимальные зависимости
- Cross-platform

**Когда rsync:**
- Простая синхронизация
- Не нужно шифрование
- Максимальная скорость

**Пример с Restic (для сравнения):**
```bash
# Инициализация
restic init --repo s3:s3.amazonaws.com/bucket/backups

# Бекап
restic backup /home --exclude-caches

# Восстановление
restic restore latest --target /restore
```

**Ключевые моменты:**
- BorgBackup лучший для локальных/SSH бекапов
- Restic лучший для cloud storage
- Используйте подходящий инструмент для задачи


