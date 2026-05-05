# WooCommerce + OpenSearch 

В репозитории находится Docker-развёртывание web-магазина (WordPress + WooCommerce) и конфигурация сбора логов в OpenSearch.

## Файлы:

### 1) Файлы конфигурации и log shipper

- `docker-compose.yml` — запуск сервисов `nginx`, `wordpress` (PHP), `mysql`, `fluent-bit`.
- `docker/nginx/default.conf` — конфиг Nginx (web-сервер).
- `docker/php/custom.ini` — конфиг PHP-логирования.
- `docker/fluent-bit/fluent-bit.conf` — log shipper (Fluent Bit) и маршрутизация логов в OpenSearch.
- `.env.example` — шаблон переменных окружения для подключения к OpenSearch.

### 2) Какие логи собираются

- `Nginx` — логи контейнера `wc_nginx`.
- `PHP/WordPress` — логи контейнера `wc_wordpress`.
- `MySQL` — логи контейнера `wc_mysql`.


## Скриншоты факта поступления логов в OpenSearch

### Nginx logs
![Nginx logs](screenshots/screenshot-2.png)

### MySQL logs
![MySQL logs](screenshots/screenshot-1.png)

### PHP logs
![PHP logs](screenshots/screenshot-3.png)

