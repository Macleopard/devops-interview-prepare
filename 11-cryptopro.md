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

## Полезные ссылки

- Официальная документация: https://docs.cryptopro.ru/
- Форум: https://cryptopro.ru/forum
- Тестовый УЦ: https://testca.cryptopro.ru/
- Загрузка: https://cryptopro.ru/products/csp/downloads

