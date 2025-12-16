# КриптоПРО - Справочник команд и вопросы для собеседования

## Введение

**КриптоПРО CSP** — российский криптопровайдер, реализующий криптографические алгоритмы ГОСТ. Используется для:
- Электронной подписи (ЭЦП)
- Шифрования данных
- Работы с сертификатами
- Аутентификации

```
┌─────────────────────────────────────────────────────────────┐
│                    КриптоПРО CSP                             │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ Сертификаты │  │ Контейнеры  │  │ Ключи       │         │
│  │ (certmgr)   │  │ (csptest)   │  │ (cryptcp)   │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
│                                                              │
│  Хранилища:                                                 │
│  - HDIMAGE (жёсткий диск)                                   │
│  - Rutoken, eToken (токены)                                 │
│  - FLASH (флешки)                                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Основные пути

```bash
# Исполняемые файлы
/opt/cprocsp/bin/amd64/          # Основные утилиты (certmgr, csptest, cryptcp)
/opt/cprocsp/sbin/amd64/         # Административные утилиты (cpconfig)

# Конфигурация
/etc/opt/cprocsp/                # Конфигурационные файлы
/var/opt/cprocsp/                # Данные (ключи, сертификаты)

# Логи
/var/log/cprocsp/                # Логи КриптоПРО
```

---

## Команды для работы с сертификатами (certmgr)

### Просмотр сертификатов

```bash
# Вывести список всех сертификатов
/opt/cprocsp/bin/amd64/certmgr -list

# Вывести сертификаты из конкретного хранилища
/opt/cprocsp/bin/amd64/certmgr -list -store uMy        # Личные сертификаты пользователя
/opt/cprocsp/bin/amd64/certmgr -list -store uRoot      # Корневые сертификаты пользователя
/opt/cprocsp/bin/amd64/certmgr -list -store mRoot      # Корневые сертификаты машины
/opt/cprocsp/bin/amd64/certmgr -list -store mCA        # Промежуточные CA машины

# Подробная информация о сертификате
/opt/cprocsp/bin/amd64/certmgr -list -dn "CN=Иванов Иван"
```

**Расшифровка хранилищ:**
| Хранилище | Описание |
|-----------|----------|
| uMy | Личные сертификаты пользователя |
| uRoot | Доверенные корневые CA пользователя |
| uCA | Промежуточные CA пользователя |
| mMy | Личные сертификаты машины |
| mRoot | Доверенные корневые CA машины |
| mCA | Промежуточные CA машины |

### Установка сертификатов

```bash
# Установить сертификат из файла в личное хранилище
/opt/cprocsp/bin/amd64/certmgr -inst -file ./certificate.cer -store uMy

# Установить корневой сертификат
/opt/cprocsp/bin/amd64/certmgr -inst -file ./root-ca.cer -store mRoot

# Установить сертификат и привязать к контейнеру
/opt/cprocsp/bin/amd64/certmgr -inst -file ./test.cer -cont '\\.\HDIMAGE\test'

# Установить сертификат из контейнера (автоматическая привязка)
/opt/cprocsp/bin/amd64/certmgr -inst -cont '\\.\HDIMAGE\test'

# Установить цепочку сертификатов
/opt/cprocsp/bin/amd64/certmgr -inst -file ./chain.p7b
```

### Экспорт сертификатов

```bash
# Экспорт сертификата из контейнера в файл
/opt/cprocsp/bin/amd64/certmgr -export -cont '\\.\HDIMAGE\test' -dest ./test.cer

# Экспорт сертификата по CN
/opt/cprocsp/bin/amd64/certmgr -export -dn "CN=Иванов Иван" -dest ./ivanov.cer

# Экспорт с закрытым ключом (PFX) - требует пароль
/opt/cprocsp/bin/amd64/certmgr -export -pfx -dn "CN=test" -dest ./test.pfx
```

### Удаление сертификатов

```bash
# Удаление сертификата по CN
/opt/cprocsp/bin/amd64/certmgr -delete -dn "CN=test"

# Удаление по отпечатку (thumbprint)
/opt/cprocsp/bin/amd64/certmgr -delete -certificate -thumbprint "A1B2C3D4E5..."

# Удаление всех сертификатов из хранилища
/opt/cprocsp/bin/amd64/certmgr -delete -all -store uMy

# Удаление всех сертификатов (осторожно!)
/opt/cprocsp/bin/amd64/certmgr -delete -all
```

---

## Команды для работы с контейнерами (csptest)

### Просмотр контейнеров

```bash
# Вывести список всех контейнеров
/opt/cprocsp/bin/amd64/csptest -keyset -enum_cont -verifycontext -fqcn

# Краткий список
/opt/cprocsp/bin/amd64/csptest -keyset -enum_cont -verifycontext

# Только контейнеры на HDIMAGE
/opt/cprocsp/bin/amd64/csptest -keyset -enum_cont -verifycontext | grep HDIMAGE
```

### Проверка контейнера

```bash
# Проверить контейнер (наличие ключей)
/opt/cprocsp/bin/amd64/csptest -keys -check -cont '\\.\HDIMAGE\test'

# Подробная информация о контейнере
/opt/cprocsp/bin/amd64/csptest -keyset -cont '\\.\HDIMAGE\test' -info

# Проверка пароля контейнера
/opt/cprocsp/bin/amd64/csptest -passwd -cont '\\.\HDIMAGE\test'
```

### Копирование контейнера

```bash
# Копирование контейнера
/opt/cprocsp/bin/amd64/csptest -keycopy \
    -contsrc '\\.\HDIMAGE\test' \
    -contdest '\\.\HDIMAGE\test_copy'

# Копирование на другой носитель
/opt/cprocsp/bin/amd64/csptest -keycopy \
    -contsrc '\\.\HDIMAGE\test' \
    -contdest '\\.\FAT12_D\test'

# Копирование с токена на HDIMAGE
/opt/cprocsp/bin/amd64/csptest -keycopy \
    -contsrc '\\.\Aktiv Rutoken ECP 00 00\test' \
    -contdest '\\.\HDIMAGE\test'
```

### Удаление контейнера

```bash
# Удаление контейнера по имени
/opt/cprocsp/bin/amd64/csptest -keyset -deletekeyset -container 'test'

# Принудительное удаление
/opt/cprocsp/bin/amd64/csptest -keyset -deletekeyset -container 'test' -verifycontext

# Удаление с указанием полного пути
/opt/cprocsp/bin/amd64/csptest -keyset -deletekeyset -cont '\\.\HDIMAGE\test' -verifycontext
```

### Изменение пароля контейнера

```bash
# Сменить пароль контейнера
/opt/cprocsp/bin/amd64/csptest -passwd -cont '\\.\HDIMAGE\test' -change

# Установить пустой пароль (не рекомендуется для production)
/opt/cprocsp/bin/amd64/csptest -passwd -cont '\\.\HDIMAGE\test' -change <<< $'\n\n'
```

---

## Электронная подпись (cryptcp)

### Подписание файлов

```bash
# Создание отсоединённой подписи (detached)
/opt/cprocsp/bin/amd64/cryptcp -sign -dn "CN=Иванов Иван" \
    -der ./document.pdf ./document.pdf.sig

# Создание присоединённой подписи (attached)
/opt/cprocsp/bin/amd64/cryptcp -sign -dn "CN=Иванов Иван" \
    -attached -der ./document.pdf ./document.pdf.sig

# Подписание с использованием SHA256
/opt/cprocsp/bin/amd64/cryptcp -sign -dn "CN=Иванов Иван" \
    -hashAlg 1.2.643.7.1.1.2.2 \
    -der ./document.pdf ./document.pdf.sig

# Добавление штампа времени (TSP)
/opt/cprocsp/bin/amd64/cryptcp -sign -dn "CN=Иванов Иван" \
    -tsp http://tsp.example.com \
    -der ./document.pdf ./document.pdf.sig
```

### Проверка подписи

```bash
# Проверка отсоединённой подписи
/opt/cprocsp/bin/amd64/cryptcp -verify \
    -f ./document.pdf \
    ./document.pdf.sig

# Проверка присоединённой подписи
/opt/cprocsp/bin/amd64/cryptcp -verify ./document.pdf.sig

# Извлечение данных из присоединённой подписи
/opt/cprocsp/bin/amd64/cryptcp -verify \
    -extracted ./document.pdf \
    ./document.pdf.sig
```

### Тестовая подпись (csptest)

```bash
# Быстрая проверка подписания
/opt/cprocsp/bin/amd64/csptest -sfsign -sign \
    -in ./test.txt \
    -out ./test.sig \
    -my "CN=Иванов Иван"

# Проверка подписи
/opt/cprocsp/bin/amd64/csptest -sfsign -verify \
    -in ./test.txt \
    -signature ./test.sig
```

---

## Шифрование (cryptcp)

```bash
# Шифрование файла для получателя
/opt/cprocsp/bin/amd64/cryptcp -encr \
    -dn "CN=Получатель" \
    ./secret.txt ./secret.enc

# Расшифровка файла
/opt/cprocsp/bin/amd64/cryptcp -decr \
    ./secret.enc ./secret.txt

# Шифрование для нескольких получателей
/opt/cprocsp/bin/amd64/cryptcp -encr \
    -dn "CN=Получатель1" \
    -dn "CN=Получатель2" \
    ./secret.txt ./secret.enc
```

---

## Системная информация и диагностика

### Версия и лицензия

```bash
# Проверка версии КриптоПРО
/opt/cprocsp/bin/amd64/csptest -keyset -verifycontext | sed -n 's/.* Ver:*\([0-9.]\+\).*/\1/p'

# Или более простой способ
/opt/cprocsp/bin/amd64/cpverify -v

# Информация о лицензии
/opt/cprocsp/sbin/amd64/cpconfig -license -view

# Установка лицензии
/opt/cprocsp/sbin/amd64/cpconfig -license -set "XXXXX-XXXXX-XXXXX-XXXXX-XXXXX"
```

### Криптопровайдеры

```bash
# Просмотр доступных криптопровайдеров
/opt/cprocsp/sbin/amd64/cpconfig -defprov -view_type

# Установка провайдера по умолчанию
/opt/cprocsp/sbin/amd64/cpconfig -defprov -setdef -provtype 80 -provname "Crypto-Pro GOST R 34.10-2012 KC1 CSP"
```

### Считыватели

```bash
# Список доступных считывателей (физических)
/opt/cprocsp/bin/amd64/list_pcsc

# Список настроенных считывателей в КриптоПРО
/opt/cprocsp/sbin/amd64/cpconfig -hardware reader -view

# Альтернативный способ
/opt/cprocsp/bin/amd64/csptest -card -enum

# Добавление считывателя HDIMAGE
/opt/cprocsp/sbin/amd64/cpconfig -hardware reader -add HDIMAGE store

# Добавление USB-токена
/opt/cprocsp/sbin/amd64/cpconfig -hardware reader -add "Aktiv Rutoken ECP" pcsc
```

---

## Установка КриптоПРО на Linux

### Debian/Ubuntu

```bash
# Скачать дистрибутив с официального сайта
# https://cryptopro.ru/products/csp/downloads

# Распаковать
tar -xf linux-amd64_deb.tgz
cd linux-amd64_deb

# Установка
sudo ./install.sh

# Или отдельные пакеты
sudo dpkg -i lsb-cprocsp-base*.deb
sudo dpkg -i lsb-cprocsp-rdr*.deb
sudo dpkg -i lsb-cprocsp-kc1*.deb
sudo dpkg -i lsb-cprocsp-capilite*.deb

# Дополнительные компоненты
sudo dpkg -i cprocsp-curl*.deb         # для HTTPS с ГОСТ
sudo dpkg -i cprocsp-rdr-pcsc*.deb     # для токенов
sudo dpkg -i cprocsp-rdr-rutoken*.deb  # для Rutoken
```

### RHEL/CentOS

```bash
tar -xf linux-amd64_rpm.tgz
cd linux-amd64_rpm

sudo ./install.sh

# Или отдельно
sudo rpm -i lsb-cprocsp-base*.rpm
sudo rpm -i lsb-cprocsp-rdr*.rpm
sudo rpm -i lsb-cprocsp-kc1*.rpm
```

### Проверка установки

```bash
# Проверить что всё установлено
/opt/cprocsp/bin/amd64/csptest -keyset -verifycontext

# Должен вывести версию без ошибок
```

---

## Работа с токенами (Rutoken, eToken)

### Настройка Rutoken

```bash
# Установка драйверов
sudo apt install pcscd pcsc-tools libccid

# Запуск службы
sudo systemctl enable pcscd
sudo systemctl start pcscd

# Проверка что токен виден
pcsc_scan

# Добавление в КриптоПРО
/opt/cprocsp/sbin/amd64/cpconfig -hardware reader -add "Aktiv Rutoken ECP" pcsc
```

### Операции с токеном

```bash
# Просмотр контейнеров на токене
/opt/cprocsp/bin/amd64/csptest -keyset -enum_cont -verifycontext | grep Rutoken

# Копирование с токена на диск
/opt/cprocsp/bin/amd64/csptest -keycopy \
    -contsrc '\\.\Aktiv Rutoken ECP 00 00\container_name' \
    -contdest '\\.\HDIMAGE\container_name'

# Разблокировка токена (если заблокирован)
pkcs15-tool --unblock-pin
```

---

## Интеграция с приложениями

### Apache + mod_ssl с ГОСТ

```apache
# /etc/apache2/sites-available/gost-ssl.conf
<VirtualHost *:443>
    ServerName example.com
    
    SSLEngine on
    SSLCertificateFile /path/to/gost-cert.pem
    SSLCertificateKeyFile /path/to/gost-key.pem
    
    # Использование ГОСТ через engine
    SSLCryptoDevice cprocsp
</VirtualHost>
```

### Nginx + ГОСТ

```nginx
# Требуется сборка с поддержкой GOST engine
ssl_certificate /path/to/gost-cert.pem;
ssl_certificate_key /path/to/gost-key.pem;
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers GOST2012-GOST8912-GOST8912:HIGH:!aNULL:!MD5;
```

### curl с ГОСТ

```bash
# Если установлен cprocsp-curl
curl --engine cprocsp \
     --cert-type CERT_SHA1_HASH_PROP_ID:thumbprint \
     --key-type CERT_SHA1_HASH_PROP_ID:thumbprint \
     https://gost-server.example.com/

# Или с файлами сертификатов
curl --cacert /path/to/ca.crt \
     --cert /path/to/client.crt \
     --key /path/to/client.key \
     https://example.com/
```

---

## Troubleshooting

### Частые ошибки

**Ошибка 0x80090016 (NTE_BAD_KEYSET)**
```bash
# Контейнер не найден или повреждён
# Проверить наличие контейнера
/opt/cprocsp/bin/amd64/csptest -keyset -enum_cont -verifycontext

# Проверить права на /var/opt/cprocsp/
ls -la /var/opt/cprocsp/keys/$USER/
```

**Ошибка 0x8009000D (NTE_NO_KEY)**
```bash
# Закрытый ключ не найден
# Проверить связь сертификата с контейнером
/opt/cprocsp/bin/amd64/certmgr -list | grep -A5 "Container"
```

**Ошибка 0x80090019 (NTE_BAD_HASH)**
```bash
# Неверный алгоритм хэширования
# Проверить тип сертификата (ГОСТ-2001 vs ГОСТ-2012)
/opt/cprocsp/bin/amd64/certmgr -list | grep "Algorithm"
```

**Токен не виден**
```bash
# Проверить службу pcscd
sudo systemctl status pcscd
sudo systemctl restart pcscd

# Проверить USB
lsusb | grep -i rutoken
dmesg | tail -20

# Проверить права
sudo usermod -a -G plugdev $USER
# Перелогиниться
```

### Логирование

```bash
# Включить расширенное логирование
/opt/cprocsp/sbin/amd64/cpconfig -loglevel -set -mask 0xFFFFFFFF

# Просмотр логов
tail -f /var/log/cprocsp/*.log

# Отключить логирование
/opt/cprocsp/sbin/amd64/cpconfig -loglevel -set -mask 0
```

### Диагностика

```bash
# Полная диагностика
/opt/cprocsp/bin/amd64/csptestf -absorb -certs

# Тест криптопровайдера
/opt/cprocsp/bin/amd64/csptest -speed

# Тест генерации ключей
/opt/cprocsp/bin/amd64/csptest -keyset -newkeyset -cont '\\.\HDIMAGE\test_key' -keytype exchange
```

---

## Скрипты автоматизации

### Бекап всех контейнеров

```bash
#!/bin/bash
# backup_containers.sh

BACKUP_DIR="/backup/cprocsp/$(date +%Y%m%d)"
mkdir -p "$BACKUP_DIR"

# Получить список контейнеров
containers=$(/opt/cprocsp/bin/amd64/csptest -keyset -enum_cont -verifycontext -fqcn | grep "\\\\")

for cont in $containers; do
    name=$(echo "$cont" | sed 's/.*\\//')
    echo "Backing up: $name"
    
    # Копируем контейнер
    /opt/cprocsp/bin/amd64/csptest -keycopy \
        -contsrc "$cont" \
        -contdest "\\\\.\HDIMAGE\\backup_$name" 2>/dev/null
    
    # Экспортируем сертификат
    /opt/cprocsp/bin/amd64/certmgr -export -cont "$cont" \
        -dest "$BACKUP_DIR/${name}.cer" 2>/dev/null
done

# Бекап директории с ключами
cp -r /var/opt/cprocsp/keys/ "$BACKUP_DIR/keys/"

echo "Backup completed: $BACKUP_DIR"
```

### Проверка срока действия сертификатов

```bash
#!/bin/bash
# check_cert_expiry.sh

WARNING_DAYS=30

/opt/cprocsp/bin/amd64/certmgr -list | grep -A20 "Subject" | while read line; do
    if [[ $line == *"Not valid after"* ]]; then
        expiry_date=$(echo "$line" | cut -d: -f2- | xargs)
        expiry_epoch=$(date -d "$expiry_date" +%s 2>/dev/null)
        now_epoch=$(date +%s)
        days_left=$(( (expiry_epoch - now_epoch) / 86400 ))
        
        if [ "$days_left" -lt "$WARNING_DAYS" ]; then
            echo "WARNING: Certificate expires in $days_left days ($expiry_date)"
        fi
    fi
done
```

---

## Вопросы для собеседования

### Вопрос 1: Чем отличается контейнер от сертификата?

**Ответ:**

| Контейнер | Сертификат |
|-----------|------------|
| Хранит закрытый ключ | Хранит открытый ключ + метаданные |
| Защищён паролем | Публичная информация |
| На носителе (HDIMAGE, токен) | В хранилище сертификатов |
| Нельзя восстановить | Можно получить из УЦ |
| csptest -keyset | certmgr -list |

Сертификат **связывается** с контейнером для подписания. Без контейнера (закрытого ключа) подписать нельзя.

### Вопрос 2: В чём разница между ГОСТ-2001 и ГОСТ-2012?

**Ответ:**

| ГОСТ Р 34.10-2001 | ГОСТ Р 34.10-2012 |
|-------------------|-------------------|
| 256-bit ключ | 256/512-bit ключ |
| Устаревший | Актуальный |
| Не для новых сертификатов с 2019 | Обязательный для ФОИВов |
| OID: 1.2.643.2.2.19 | OID: 1.2.643.7.1.1.1.1 (256-bit) |

### Вопрос 3: Как узнать к какому контейнеру привязан сертификат?

**Ответ:**
```bash
/opt/cprocsp/bin/amd64/certmgr -list
# В выводе смотрим строку "Container"
# PrivKey Link: Yes/No показывает есть ли связь
```

---

## Туннелирование с ГОСТ (stunnel + CryptoPro)

### Вопрос 4: Как настроить защищённый туннель между хостами с ГОСТ шифрованием?

**Ответ:**

Для создания TLS туннеля с ГОСТ используется **stunnel** с CryptoPro CSP.

**Архитектура:**
```
┌─────────────────────────────────────────────────────────────────┐
│                    ГОСТ TLS Tunnel                               │
│                                                                  │
│  Host A (Client)                     Host B (Server)            │
│  ┌─────────────────┐                ┌─────────────────┐        │
│  │  Application    │                │  Application    │        │
│  │  localhost:8080 │                │  0.0.0.0:8080   │        │
│  └────────┬────────┘                └────────▲────────┘        │
│           │                                   │                 │
│  ┌────────▼────────┐                ┌────────┴────────┐        │
│  │    stunnel      │   GOST TLS    │    stunnel      │        │
│  │  (client mode)  │◄─────────────►│  (server mode)  │        │
│  │  :9000 → :443   │               │  :443 → :8080   │        │
│  └────────┬────────┘                └────────┬────────┘        │
│           │                                   │                 │
│  ┌────────▼────────┐                ┌────────▼────────┐        │
│  │  CryptoPro CSP  │                │  CryptoPro CSP  │        │
│  │  (GOST engine)  │                │  (GOST engine)  │        │
│  └─────────────────┘                └─────────────────┘        │
└─────────────────────────────────────────────────────────────────┘
```

**1. Установка stunnel с поддержкой CryptoPro:**

```bash
# Установка зависимостей
apt install build-essential libssl-dev

# Скачать и собрать stunnel с CryptoPro
# (или использовать готовый пакет от CryptoPro)
wget https://www.stunnel.org/downloads/stunnel-5.70.tar.gz
tar xzf stunnel-5.70.tar.gz
cd stunnel-5.70

# Сборка с CryptoPro engine
./configure --with-ssl=/opt/cprocsp
make
make install

# Или установить stunnel-msspi от CryptoPro
# (включает поддержку ГОСТ через MS CryptoAPI)
apt install lsb-cprocsp-stunnel
```

**2. Генерация сертификатов:**

```bash
# Создать контейнер с ключом на сервере
/opt/cprocsp/bin/amd64/csptest -keyset -newkeyset \
    -cont '\\.\HDIMAGE\server_tunnel' \
    -provtype 80 \
    -keytype exchange

# Создать запрос на сертификат
/opt/cprocsp/bin/amd64/cryptcp -creatrqst \
    -cont '\\.\HDIMAGE\server_tunnel' \
    -dn "CN=tunnel-server.example.com,O=Company,C=RU" \
    -keyusage keyEncipherment \
    -extKeyUsage serverAuth \
    server.req

# Подписать в УЦ или тестовом УЦ CryptoPro
# https://testca.cryptopro.ru/

# Установить полученный сертификат
/opt/cprocsp/bin/amd64/certmgr -inst -file server.cer -cont '\\.\HDIMAGE\server_tunnel'

# Экспортировать для stunnel (PEM формат)
/opt/cprocsp/bin/amd64/certmgr -export -cont '\\.\HDIMAGE\server_tunnel' -dest server.pem

# Аналогично для клиента
/opt/cprocsp/bin/amd64/csptest -keyset -newkeyset \
    -cont '\\.\HDIMAGE\client_tunnel' \
    -provtype 80

# ... создать и установить клиентский сертификат
```

**3. Конфигурация stunnel (Server - Host B):**

```ini
# /etc/stunnel/stunnel.conf (Server)

# Общие настройки
setuid = stunnel
setgid = stunnel
pid = /var/run/stunnel/stunnel.pid
socket = l:TCP_NODELAY=1
socket = r:TCP_NODELAY=1

# Логирование
debug = 5
output = /var/log/stunnel/stunnel.log

# ГОСТ engine (CryptoPro)
engine = cprocsp
engineDefault = ALL

# TLS настройки
sslVersion = TLSv1.2
options = NO_SSLv2
options = NO_SSLv3

# Сервис
[gost-tunnel]
accept = 0.0.0.0:443
connect = 127.0.0.1:8080
cert = /etc/stunnel/server.pem
key = /etc/stunnel/server.key

# Или с контейнером CryptoPro
# cert = \\.\HDIMAGE\server_tunnel
# Взаимная аутентификация
verify = 2
CAfile = /etc/stunnel/ca-chain.pem

# ГОСТ cipher suites
ciphers = GOST2012-GOST8912-GOST8912:GOST2001-GOST89-GOST89
```

**4. Конфигурация stunnel (Client - Host A):**

```ini
# /etc/stunnel/stunnel.conf (Client)

setuid = stunnel
setgid = stunnel
pid = /var/run/stunnel/stunnel.pid

debug = 5
output = /var/log/stunnel/stunnel.log

# ГОСТ engine
engine = cprocsp
engineDefault = ALL

sslVersion = TLSv1.2

[gost-tunnel]
client = yes
accept = 127.0.0.1:9000
connect = server.example.com:443
cert = /etc/stunnel/client.pem
key = /etc/stunnel/client.key

# Проверка сертификата сервера
verify = 2
CAfile = /etc/stunnel/ca-chain.pem

# ГОСТ cipher suites
ciphers = GOST2012-GOST8912-GOST8912:GOST2001-GOST89-GOST89
```

**5. Systemd service:**

```ini
# /etc/systemd/system/stunnel.service
[Unit]
Description=TLS tunnel with CryptoPro GOST
After=network.target

[Service]
Type=forking
ExecStart=/usr/bin/stunnel /etc/stunnel/stunnel.conf
ExecStop=/bin/kill -TERM $MAINPID
Restart=on-failure
User=root
Group=root

# Для доступа к контейнерам CryptoPro
Environment="LD_LIBRARY_PATH=/opt/cprocsp/lib/amd64"

[Install]
WantedBy=multi-user.target
```

```bash
# Запуск
systemctl daemon-reload
systemctl enable stunnel
systemctl start stunnel

# Проверка
systemctl status stunnel
tail -f /var/log/stunnel/stunnel.log
```

**6. Проверка работы:**

```bash
# На сервере - запустить тестовое приложение
nc -l 8080

# На клиенте - подключиться через туннель
echo "test" | nc localhost 9000

# Или curl
curl http://localhost:9000/api/test

# Проверка TLS соединения
openssl s_client -connect server:443 -engine cprocsp -gost
```

---

### Вопрос 5: Как настроить VPN туннель с ГОСТ через CryptoPro IPsec?

**Ответ:**

**CryptoPro IPsec** обеспечивает ГОСТ-шифрование на сетевом уровне.

**Архитектура:**
```
┌─────────────────────────────────────────────────────────────────┐
│                    IPsec ГОСТ VPN                                │
│                                                                  │
│  Site A (192.168.1.0/24)         Site B (192.168.2.0/24)       │
│  ┌─────────────────────┐        ┌─────────────────────┐        │
│  │   Local Network     │        │   Local Network     │        │
│  │  192.168.1.0/24     │        │  192.168.2.0/24     │        │
│  └──────────┬──────────┘        └──────────┬──────────┘        │
│             │                               │                   │
│  ┌──────────▼──────────┐        ┌──────────▼──────────┐        │
│  │   IPsec Gateway     │        │   IPsec Gateway     │        │
│  │   10.0.0.1          │◄──────►│   10.0.0.2          │        │
│  │   (CryptoPro CSP)   │ ESP    │   (CryptoPro CSP)   │        │
│  │                     │ ГОСТ   │                     │        │
│  └─────────────────────┘        └─────────────────────┘        │
│                                                                  │
│  IKEv2 + ESP с ГОСТ-алгоритмами:                               │
│  - GOST R 34.10-2012 (подпись)                                 │
│  - GOST R 34.11-2012 (хэш)                                     │
│  - GOST R 34.12-2015 (шифрование)                              │
└─────────────────────────────────────────────────────────────────┘
```

**Использование strongSwan с CryptoPro:**

**1. Установка:**
```bash
# Установить strongSwan
apt install strongswan strongswan-pki libcharon-extra-plugins

# Установить плагин CryptoPro для strongSwan
# (из комплекта CryptoPro)
apt install cprocsp-ipsec
```

**2. Конфигурация /etc/swanctl/swanctl.conf (Site A):**
```yaml
connections {
    gost-vpn {
        local_addrs = 10.0.0.1
        remote_addrs = 10.0.0.2
        
        local {
            auth = pubkey
            certs = site-a.pem
            id = "CN=site-a.example.com"
        }
        remote {
            auth = pubkey
            id = "CN=site-b.example.com"
        }
        
        children {
            net-net {
                local_ts = 192.168.1.0/24
                remote_ts = 192.168.2.0/24
                esp_proposals = gost-esp
                start_action = start
            }
        }
        
        version = 2
        proposals = gost-ike
    }
}

proposals {
    gost-ike {
        # ГОСТ алгоритмы для IKE
        encryption = gost-ctr
        hash = streebog512
        prf = prfstreebog512
        dh_group = gost3410-2012-512
    }
    gost-esp {
        # ГОСТ алгоритмы для ESP
        encryption = gost-ctr
        hash = streebog256
    }
}

secrets {
    private-site-a {
        file = site-a.key
    }
}
```

**3. Альтернатива: OpenVPN с ГОСТ через CryptoPro:**

```bash
# Установить OpenVPN
apt install openvpn

# Сгенерировать ключи через CryptoPro
/opt/cprocsp/bin/amd64/csptest -keyset -newkeyset \
    -cont '\\.\HDIMAGE\openvpn_server' -provtype 80

# Создать сертификат для OpenVPN
/opt/cprocsp/bin/amd64/cryptcp -creatrqst \
    -cont '\\.\HDIMAGE\openvpn_server' \
    -dn "CN=vpn.example.com" \
    -extKeyUsage serverAuth \
    vpn_server.req

# Экспортировать в PEM
/opt/cprocsp/bin/amd64/certmgr -export \
    -cont '\\.\HDIMAGE\openvpn_server' \
    -dest /etc/openvpn/server.pem
```

```ini
# /etc/openvpn/server.conf
port 1194
proto udp
dev tun

# Сертификаты
ca ca.pem
cert server.pem
key server.key

# ГОСТ engine для OpenSSL
engine cprocsp

# Cipher и auth
cipher GOST89
auth GOST94

# Сеть
server 10.8.0.0 255.255.255.0
push "route 192.168.2.0 255.255.255.0"

# Настройки
keepalive 10 120
persist-key
persist-tun
user nobody
group nogroup
```

---

### Вопрос 6: Как настроить nginx/Apache с ГОСТ TLS?

**Ответ:**

**Nginx с CryptoPro:**

```bash
# Пересобрать nginx с OpenSSL GOST engine
# Или использовать готовый пакет от CryptoPro

# /etc/nginx/nginx.conf
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    # ГОСТ engine
    ssl_engine cprocsp;
    
    server {
        listen 443 ssl;
        server_name example.com;
        
        # Сертификат ГОСТ
        ssl_certificate /etc/nginx/ssl/server-gost.pem;
        ssl_certificate_key /etc/nginx/ssl/server-gost.key;
        
        # Или из контейнера CryptoPro
        # ssl_certificate_key engine:cprocsp:\\.\HDIMAGE\nginx;
        
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers GOST2012-GOST8912-GOST8912:HIGH:!aNULL:!MD5;
        ssl_prefer_server_ciphers on;
        
        location / {
            proxy_pass http://backend;
        }
    }
}
```

**Apache с CryptoPro:**

```apache
# /etc/apache2/sites-available/gost-ssl.conf
<VirtualHost *:443>
    ServerName example.com
    
    SSLEngine on
    SSLCryptoDevice cprocsp
    
    SSLCertificateFile /etc/apache2/ssl/server-gost.pem
    SSLCertificateKeyFile /etc/apache2/ssl/server-gost.key
    SSLCACertificateFile /etc/apache2/ssl/ca-gost.pem
    
    SSLProtocol TLSv1.2
    SSLCipherSuite GOST2012-GOST8912-GOST8912:GOST2001-GOST89-GOST89
    
    # Клиентская аутентификация (опционально)
    SSLVerifyClient require
    SSLVerifyDepth 2
    
    ProxyPass / http://localhost:8080/
    ProxyPassReverse / http://localhost:8080/
</VirtualHost>
```

**Проверка ГОСТ соединения:**

```bash
# OpenSSL с ГОСТ engine
openssl s_client -connect example.com:443 -engine cprocsp

# Или через CryptoPro
/opt/cprocsp/bin/amd64/csptest -tls -host example.com -port 443

# curl с ГОСТ
curl --engine cprocsp https://example.com/
```

**Ключевые моменты:**
- stunnel - простейший способ создать ГОСТ туннель
- IPsec с ГОСТ требует специальных плагинов
- Nginx/Apache требуют пересборки с ГОСТ engine
- Все стороны должны иметь совместимые сертификаты ГОСТ

---

## ViPNet

### Вопрос 7: Что такое ViPNet и какие продукты входят в линейку?

**Ответ:**

**ViPNet** — российская платформа для защиты информации от компании "ИнфоТеКС". Обеспечивает шифрование, VPN, межсетевое экранирование и PKI.

**Архитектура ViPNet:**
```
┌─────────────────────────────────────────────────────────────────┐
│                      ViPNet Network                              │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                 ViPNet Administrator                     │   │
│  │            (Центр управления сетью)                     │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │   │
│  │  │ Ключевой    │  │ Удостоверя- │  │   Журнал    │    │   │
│  │  │ центр (КЦ)  │  │ ющий центр  │  │   событий   │    │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘    │   │
│  └───────────────────────────┬─────────────────────────────┘   │
│                              │ Защищённый канал                 │
│              ┌───────────────┼───────────────┐                 │
│              │               │               │                 │
│  ┌───────────▼───────────┐  ┌▼─────────────┐ ┌▼─────────────┐ │
│  │  ViPNet Coordinator   │  │ViPNet Client│ │ViPNet Client│ │
│  │  (VPN-шлюз/firewall)  │  │  (Windows)  │ │  (Linux)    │ │
│  │                       │  │             │ │             │ │
│  │  - Маршрутизация      │  │ - Шифрование│ │ - Шифрование│ │
│  │  - NAT traversal      │  │ - Firewall  │ │ - Firewall  │ │
│  │  - Firewall           │  │ - Деловая   │ │             │ │
│  │                       │  │   почта     │ │             │ │
│  └───────────────────────┘  └─────────────┘ └─────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

**Основные продукты ViPNet:**

| Продукт | Назначение |
|---------|------------|
| **ViPNet Administrator** | Центр управления защищённой сетью |
| **ViPNet Coordinator** | VPN-шлюз и межсетевой экран |
| **ViPNet Client** | Клиент для рабочих станций |
| **ViPNet CSP** | Криптопровайдер (аналог CryptoPro CSP) |
| **ViPNet PKI Service** | Инфраструктура открытых ключей |
| **ViPNet SafeDisk** | Шифрование дисков |
| **ViPNet Terminal** | Доступ с мобильных устройств |

**Отличия от CryptoPro:**

| Характеристика | ViPNet | CryptoPro |
|----------------|--------|-----------|
| Основное | VPN + PKI комплекс | Криптопровайдер |
| VPN | Встроенный | Через stunnel/IPsec |
| Firewall | Встроенный | Нет |
| Управление | Централизованное | Локальное |
| Протокол | Проприетарный + IPsec | Стандартный TLS/IPsec |
| Деловая почта | Встроенная | Нет |

---

### Вопрос 8: Как работает ViPNet Coordinator?

**Ответ:**

**ViPNet Coordinator** — VPN-шлюз и межсетевой экран.

**Режимы работы:**
```
┌─────────────────────────────────────────────────────────────────┐
│                  ViPNet Coordinator Modes                        │
│                                                                  │
│  1. Режим сервера (Server):                                     │
│     - Центральный узел сети                                     │
│     - Маршрутизация между сегментами                           │
│     - Постоянный IP-адрес                                       │
│                                                                  │
│  2. Режим шлюза (Gateway):                                      │
│     - Защита локальной сети                                     │
│     - NAT для внутренних узлов                                  │
│     - Firewall правила                                          │
│                                                                  │
│  3. Режим туннеля:                                              │
│     - Соединение удалённых сетей                               │
│     - Site-to-Site VPN                                          │
└─────────────────────────────────────────────────────────────────┘
```

**Основные команды (Linux):**
```bash
# Статус службы
systemctl status vipnet
systemctl status iplir

# Просмотр состояния
iplircfg -s

# Список узлов сети
iplircfg -a

# Проверка соединения с узлом
iplir_ping <node_id>

# Журнал событий
tail -f /var/log/vipnet/iplir.log

# Перезапуск службы
systemctl restart iplir

# Статистика трафика
iplircfg -stat
```

**Конфигурационные файлы:**
```bash
# Основные директории
/etc/vipnet/              # Конфигурация
/var/lib/vipnet/          # Ключи и данные
/var/log/vipnet/          # Логи

# Ключевые файлы
/etc/vipnet/iplir.conf    # Основная конфигурация
/etc/vipnet/firewall.conf # Правила firewall
/var/lib/vipnet/keys/     # Ключевая информация
```

**Пример iplir.conf:**
```ini
[General]
NodeId = 0x1A0E0001
NodeName = coordinator-1
NetworkId = 6670

[Network]
Interface = eth0
IP = 192.168.1.1
Mask = 255.255.255.0
Gateway = 192.168.1.254

[Tunnel]
Enabled = yes
LocalNet = 192.168.1.0/24
RemoteNode = 0x1A0E0002
RemoteNet = 192.168.2.0/24

[Firewall]
DefaultPolicy = DROP
LogDropped = yes
```

---

### Вопрос 9: Как настроить Site-to-Site VPN на ViPNet Coordinator?

**Ответ:**

**Схема Site-to-Site:**
```
┌─────────────────────────────────────────────────────────────────┐
│                   Site-to-Site VPN                               │
│                                                                  │
│  Офис A                              Офис B                     │
│  192.168.1.0/24                      192.168.2.0/24             │
│  ┌─────────────────┐                ┌─────────────────┐        │
│  │   LAN Офис A    │                │   LAN Офис B    │        │
│  │  192.168.1.x    │                │  192.168.2.x    │        │
│  └────────┬────────┘                └────────┬────────┘        │
│           │                                   │                 │
│  ┌────────▼────────┐                ┌────────▼────────┐        │
│  │  Coordinator A  │   ViPNet VPN   │  Coordinator B  │        │
│  │  10.0.0.1       │◄──────────────►│  10.0.0.2       │        │
│  │  Node: 1A0E0001 │   Шифрованный  │  Node: 1A0E0002 │        │
│  └────────┬────────┘     туннель    └────────┬────────┘        │
│           │                                   │                 │
│           └───────────────┬───────────────────┘                 │
│                           │                                     │
│                      Internet                                   │
└─────────────────────────────────────────────────────────────────┘
```

**Шаги настройки:**

**1. В ViPNet Administrator:**
```
1. Создать структуру сети
   - Добавить сетевые узлы (Coordinators)
   - Задать связи между узлами
   
2. Настроить туннели
   - Указать защищаемые подсети
   - Настроить маршрутизацию

3. Сформировать ключевые дистрибутивы
   - Экспортировать DST-файлы
   - Передать на Coordinators
```

**2. На Coordinator A:**
```bash
# Импорт дистрибутива ключей
iplircfg -import /path/to/coordinator-a.dst

# Настройка туннеля
cat >> /etc/vipnet/iplir.conf << 'EOF'
[Tunnel_OfficeB]
Enabled = yes
RemoteNode = 0x1A0E0002
LocalNetwork = 192.168.1.0/24
RemoteNetwork = 192.168.2.0/24
EOF

# Настройка firewall
cat >> /etc/vipnet/firewall.conf << 'EOF'
# Разрешить трафик в туннель
[Rule_OfficeB]
Action = ACCEPT
Source = 192.168.1.0/24
Destination = 192.168.2.0/24
Protocol = any
EOF

# Перезапуск
systemctl restart iplir
```

**3. Проверка:**
```bash
# Состояние туннеля
iplircfg -tunnel

# Пинг удалённого узла
iplir_ping 0x1A0E0002

# Пинг хоста за туннелем
ping 192.168.2.100

# Трассировка
traceroute 192.168.2.100

# Статистика туннеля
iplircfg -stat tunnel
```

---

### Вопрос 10: Как настроить ViPNet Client?

**Ответ:**

**ViPNet Client** — клиентское ПО для защиты рабочих станций.

**Установка (Linux):**
```bash
# Скачать пакет с официального сайта
# или из репозитория организации

# Debian/Ubuntu
dpkg -i vipnet-client_*.deb
apt install -f

# RHEL/CentOS
rpm -i vipnet-client_*.rpm
yum install -y --nogpgcheck vipnet-client_*.rpm

# Проверка
systemctl status vipnet-client
```

**Импорт ключей:**
```bash
# Импорт дистрибутива (DST-файл)
vipnet-client-import /path/to/keys.dst

# Или через GUI
vipnet-client-gui

# Проверка импорта
vipnet-client-status
```

**Основные команды:**
```bash
# Статус клиента
vipnet-client-status

# Список защищённых узлов
vipnet-client-nodes

# Проверка связи с узлом
vipnet-client-ping <node_id>

# Обновление ключей
vipnet-client-update

# Просмотр журнала
vipnet-client-log

# Экспорт логов
vipnet-client-log --export /path/to/logs.zip
```

**Конфигурация firewall (персональный):**
```bash
# Просмотр правил
vipnet-client-firewall --list

# Добавить правило
vipnet-client-firewall --add \
    --action allow \
    --direction in \
    --protocol tcp \
    --port 22 \
    --source any

# Удалить правило
vipnet-client-firewall --delete <rule_id>

# Режимы работы firewall
vipnet-client-firewall --mode block    # Блокировать всё кроме ViPNet
vipnet-client-firewall --mode allow    # Разрешить всё
vipnet-client-firewall --mode filter   # По правилам
```

**Windows (GUI):**
```
1. Установить ViPNet Client из дистрибутива
2. Импортировать ключи (DST-файл)
3. Настроить в "Защищённая сеть":
   - Список узлов
   - Сетевые фильтры
   - Режим работы
4. Деловая почта:
   - Настроить адресную книгу
   - Обмен защищёнными сообщениями
```

---

### Вопрос 11: Как диагностировать проблемы ViPNet?

**Ответ:**

**1. Проверка службы:**
```bash
# Статус
systemctl status iplir
systemctl status vipnet-client

# Журнал systemd
journalctl -u iplir -f
journalctl -u vipnet-client -f
```

**2. Логи:**
```bash
# Основные логи
/var/log/vipnet/iplir.log           # Coordinator
/var/log/vipnet/client.log          # Client
/var/log/vipnet/firewall.log        # Firewall события
/var/log/vipnet/tunnel.log          # Туннели

# Просмотр ошибок
grep -i error /var/log/vipnet/*.log
grep -i "connection failed" /var/log/vipnet/*.log
```

**3. Диагностика сети:**
```bash
# Проверка связи с узлом
iplir_ping 0x1A0E0001
iplir_ping 0x1A0E0002

# Статус туннелей
iplircfg -tunnel

# Статистика
iplircfg -stat
iplircfg -stat tunnel
iplircfg -stat firewall

# Список активных соединений
iplircfg -connections
```

**4. Типичные проблемы:**

| Проблема | Возможная причина | Решение |
|----------|-------------------|---------|
| Нет связи с узлом | Firewall блокирует | Проверить порты UDP 55777, TCP 80/443 |
| Туннель не поднимается | Ключи не синхронизированы | Переимпорт DST-файлов |
| Медленная работа | MTU проблемы | Настроить MTU (обычно 1400) |
| Разрыв соединения | NAT timeout | Настроить keepalive |
| Ошибка ключей | Истёк срок | Обновить ключи через Administrator |

**5. Сетевые требования:**
```
Порты ViPNet:
- UDP 55777 - основной протокол ViPNet
- TCP 80, 443 - fallback через HTTP/HTTPS
- TCP 5000-5100 - управление
- UDP 500, 4500 - IPsec (если используется)

Firewall правила (внешний):
iptables -A INPUT -p udp --dport 55777 -j ACCEPT
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

**6. Проверка ключей:**
```bash
# Информация о ключах
iplircfg -keys

# Срок действия
iplircfg -keys --expiry

# Список сертификатов
iplircfg -certs
```

---

### Вопрос 12: Сравнение ViPNet и CryptoPro

**Ответ:**

| Критерий | ViPNet | CryptoPro |
|----------|--------|-----------|
| **Основное назначение** | VPN-сеть + PKI | Криптопровайдер |
| **VPN** | Встроенный, проприетарный | Через сторонние (stunnel, strongSwan) |
| **Firewall** | Встроенный персональный и шлюзовой | Нет |
| **Управление** | Централизованное (Administrator) | Локальное на каждом узле |
| **PKI** | Встроенный УЦ | Интеграция с внешними УЦ |
| **Протокол** | Собственный + IPsec | Стандартный TLS/IPsec |
| **Совместимость** | Только с ViPNet узлами | С любым ПО через PKCS#11/CryptoAPI |
| **Деловая почта** | Встроенная | Нет (через внешние клиенты) |
| **Сертификация** | ФСБ, ФСТЭК | ФСБ, ФСТЭК |
| **Цена** | Комплексное решение (дороже) | Компонентный подход |

**Когда выбрать ViPNet:**
- Нужна полноценная защищённая сеть
- Централизованное управление критично
- Требуется встроенный VPN и firewall
- Закрытый контур с контролируемыми узлами

**Когда выбрать CryptoPro:**
- Интеграция с существующими системами
- Нужен только криптопровайдер
- Работа с внешними УЦ (госуслуги, ЭДО)
- Гибкость в выборе VPN-решения

**Совместное использование:**
```
ViPNet (сеть) + CryptoPro CSP (криптопровайдер для приложений)

Пример:
- ViPNet Coordinator для VPN между офисами
- CryptoPro CSP на рабочих станциях для ЭЦП документов
- Оба сертифицированы ФСБ
```

---

## Полезные ссылки

### КриптоПРО
- Официальная документация: https://docs.cryptopro.ru/
- Форум: https://cryptopro.ru/forum
- Тестовый УЦ: https://testca.cryptopro.ru/
- Загрузка: https://cryptopro.ru/products/csp/downloads

### ViPNet
- Официальный сайт: https://infotecs.ru/
- Документация: https://infotecs.ru/support/documentation/
- Техподдержка: https://infotecs.ru/support/
- Обучение: https://infotecs.ru/education/

