# SkyPro Курсовая работа по DRF. Трекер полезных привычек

[![Python](https://img.shields.io/badge/Python-3.14+-blue.svg)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-6.1+-green.svg)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/DRF-3.18+-red.svg)](https://www.django-rest-framework.org/)
[![Ruff](https://img.shields.io/badge/Ruff-0.17+-purple.svg)](https://docs.astral.sh/ruff/)

Бэкенд SPA-приложения для трекинга полезных привычек по книге Джеймса Клира «Атомные привычки». Хорошая привычка описывается одним предложением: «я буду [ДЕЙСТВИЕ] в [ВРЕМЯ] [МЕСТО]». За полезную привычку пользователь вознаграждает себя приятной привычкой или любой другой наградой, а бот в Telegram напоминает, когда пора её выполнить.

## 🚀 Возможности программы

- **Кастомный пользователь** `CustomUser` с авторизацией по email и полем `tg_chat_id` для напоминаний
- **JWT-авторизация** (`djangorestframework-simplejwt`): все эндпоинты закрыты, открыты только регистрация и получение токенов
- **Модель привычки** `Habit`: место, время, действие, признак приятной привычки, связанная привычка, периодичность, вознаграждение, время на выполнение, признак публичности
- **CRUD своих привычек** на `ModelViewSet`: создатель назначается автоматически, чужие привычки недоступны
- **Список публичных привычек** всех пользователей только для чтения
- **Пагинация** `LimitOffsetPagination`: по 5 привычек, ответ с `count`, `next`, `previous`, `results`
- **Валидаторы** правил из книги (`habits/validators.py`), в том числе при частичном изменении привычки
- **Напоминания в Telegram**: периодическая задача Celery раз в минуту отправляет напоминания через Bot API с учётом периодичности
- **CORS** (`django-cors-headers`): разрешённые домены фронтенда задаются в `.env`
- **Документация API** (`drf-spectacular`): Swagger и Redoc, все эндпоинты описаны вручную с параметрами, ответами и ошибками
- **Тесты** на все эндпоинты, валидаторы и задачи (`APITestCase`), Telegram подменяется моком, отчёт покрытия в `coverage.txt`
- **Админ-панель** для пользователей, привычек и периодических задач
- **Docker Compose**: Django на Gunicorn, PostgreSQL, Redis, Celery, celery-beat и Nginx запускаются одной командой
- **Деплой на сервер**: все сервисы в Docker, Nginx в контейнере за общим Traefik, лимиты памяти, автоперезапуск
- **CI/CD на GitHub Actions**: линт → тесты → сборка образа → деплой по SSH, секреты в GitHub Secrets

## 📋 Содержание

- [Технологии](#технологии)
- [Установка](#установка)
- [Конфигурация](#конфигурация)
  - [Безопасность и секреты](#секреты)
- [Деплой на сервер](#деплой)
  - [Подготовка сервера](#подготовка-сервера)
  - [CI/CD на GitHub Actions](#ci-cd)
  - [Обслуживание сервера](#обслуживание)
- [Использование](#использование)
- [Разработка](#разработка)
  - [Структура проекта](#структура-проекта)
  - [Линтеры и форматирование](#линтеры)
- [To do](#to-do)
- [Команда проекта](#команда-проекта)

<div id="технологии"></div>

## Технологии

| Компонент | Технология |
|-----------|------------|
| **Язык** | Python 3.14 |
| **Фреймворк** | Django 6.1 |
| **API** | Django REST framework 3.18 |
| **Авторизация** | Simple JWT |
| **CORS** | django-cors-headers |
| **Документация API** | drf-spectacular (OpenAPI 3, Swagger, Redoc) |
| **Очередь задач** | Celery, django-celery-beat |
| **Брокер** | Redis |
| **Уведомления** | Telegram Bot API, requests |
| **База данных** | PostgreSQL |
| **Управление зависимостями** | uv |
| **Контейнеризация** | Docker, Docker Compose |
| **WSGI-сервер** | Gunicorn |
| **Веб-сервер** | Nginx |
| **CI/CD** | GitHub Actions, GitHub Container Registry |
| **Линтинг** | Ruff |
| **Типизация** | MyPy |
| **Pre-commit** | pre-commit |

<div id="установка"></div>

## Установка

```bash
git clone https://github.com/matt-motik/spcw-matt-atom-habbit.git
cd spcw-matt-atom-habbit
cp .env.template .env
```

Заполните `.env` (см. [Конфигурация](#конфигурация)), затем выберите способ запуска.

### 🐳 Запуск через Docker Compose

Нужны Docker и Docker Compose v2 (команда `docker compose`).

```bash
docker compose up -d --build
```

Одна команда собирает образ и запускает все части проекта. API и документация: http://localhost:8080/api/docs/

| Сервис | Образ | Что делает | Доступ |
|--------|-------|------------|--------|
| `db` | `postgres:18` | База данных, данные в томе `postgres_data` | только внутри сети Docker (`expose`) |
| `redis` | `redis:8` | Брокер Celery, данные в томе `redis_data` (AOF) | только внутри сети Docker (`expose`) |
| `migrate` | `atom-habits` | Применяет миграции, собирает статику в том `static_data` и завершается | — |
| `web` | `atom-habits` | Django на Gunicorn, 2 воркера | только внутри сети Docker (`expose`) |
| `celery` | `atom-habits` | Celery worker, отправляет напоминания в Telegram | — |
| `celery-beat` | `atom-habits` | Планировщик: раз в минуту ставит задачу напоминаний | — |
| `nginx` | `nginx:1.30-alpine` | Раздаёт статику из `static_data`, остальное проксирует в `web` | http://localhost:8080/ (порт задаётся `NGINX_PORT`) |

Порядок запуска задан через `depends_on` и healthcheck: `migrate` ждёт, пока PostgreSQL примет подключения, а `web`, `celery` и `celery-beat` стартуют только после успешных миграций и готовности Redis. Конфиг Nginx: [`deploy/nginx/default.conf`](deploy/nginx/default.conf).

Хосты базы и Redis внутри Docker подставляет `docker-compose.yml` (`DB_HOST=db`, `CELERY_BROKER_URL=redis://redis:6379/0`), поэтому один и тот же `.env` подходит и для Docker, и для запуска без него. Пользователь и база PostgreSQL создаются из `DB_NAME`, `DB_USER`, `DB_PASSWORD` при первом запуске, когда том ещё пустой. Если позже изменить их в `.env`, на уже созданную базу это не повлияет.

> ⚠️ Docker Compose подставляет переменные в значения `.env`, поэтому символ `$` в `SECRET_KEY` и паролях нужно либо не использовать, либо удваивать (`$$`).

Команды:

```bash
docker compose ps -a                                   # состояние сервисов
docker compose logs -f web celery celery-beat          # логи
docker compose exec web python manage.py createsuperuser
docker compose down                                    # остановить, данные в томах сохраняются
docker compose down -v                                 # остановить и удалить тома вместе с данными
```

После изменения кода или зависимостей образ пересобирается: `docker compose up -d --build`.

### 💻 Локальный запуск без Docker

```bash
uv sync --all-groups
```

Установите и запустите Redis (брокер для Celery):

```bash
# Arch, Manjaro
sudo pacman -S redis && sudo systemctl start redis

# Ubuntu, Debian
sudo apt install redis-server

# Astra Linux
sudo apt install redis-server && sudo systemctl start redis-server

# ALT Linux
sudo apt-get install redis && sudo systemctl start redis

# РЕД ОС, ROSA Linux
sudo dnf install redis && sudo systemctl start redis
```

Создайте базу данных PostgreSQL:

```bash
psql -U postgres -h localhost -c "CREATE DATABASE spcw_atom_habits;"
```

Затем:

```bash
uv run python manage.py migrate
uv run python manage.py createsuperuser
uv run python manage.py runserver
```

<div id="конфигурация"></div>

## ⚙️ Конфигурация

### Переменные окружения

Скопируйте `.env.template` в `.env` и заполните:

```bash
cp .env.template .env
```

| Переменная | Описание | По умолчанию |
|------------|----------|--------------|
| **SECRET_KEY** | Секретный ключ Django | - |
| **DEBUG** | Режим отладки | False |
| **ALLOWED_HOSTS** | Разрешённые хосты | localhost,127.0.0.1 |
| **DB_NAME** | Имя базы данных PostgreSQL | - |
| **DB_USER** | Пользователь PostgreSQL | - |
| **DB_PASSWORD** | Пароль PostgreSQL | - |
| **DB_HOST** | Хост PostgreSQL | - |
| **DB_PORT** | Порт PostgreSQL | - |
| **CORS_ALLOWED_ORIGINS** | Домены фронтенда, которым разрешены запросы к API, через запятую | - |
| **CSRF_TRUSTED_ORIGINS** | Доверенные домены для CSRF, через запятую | - |
| **TELEGRAM_BOT_TOKEN** | Токен бота от [@BotFather](https://t.me/BotFather) | - |
| **TELEGRAM_API_URL** | Адрес Telegram Bot API | https://api.telegram.org |
| **CELERY_BROKER_URL** | Адрес брокера Redis для Celery | redis://localhost:6379/0 |
| **CELERY_RESULT_BACKEND** | Адрес Redis для хранения результатов задач | redis://localhost:6379/0 |
| **NGINX_PORT** | Порт Nginx на хосте при запуске через Docker | 8080 |
| **APP_HOST** | Только на сервере: домен проекта для маршрута Traefik | - |

### 🤖 Бот в Telegram

1. Создайте бота у [@BotFather](https://t.me/BotFather) командой `/newbot` и сохраните токен в `TELEGRAM_BOT_TOKEN`.
2. Каждый пользователь пишет боту `/start`: без этого бот не может писать первым.
3. Свой chat ID пользователь узнаёт у [@userinfobot](https://t.me/userinfobot) или в ответе `https://api.telegram.org/bot<TOKEN>/getUpdates` (поле `message.chat.id`) и указывает его в `tg_chat_id` при регистрации или в профиле.

<div id="секреты"></div>

### 🔒 Безопасность и секреты

- `.env` в `.gitignore` и `.dockerignore`: не попадает ни в репозиторий, ни в образ
- наружу открыт только Nginx; PostgreSQL, Redis и Gunicorn доступны лишь внутри сети Docker (`expose`)
- приложение в контейнере работает от непривилегированного пользователя `app`
- на сервере `.env` собирается при каждом деплое из секрета GitHub `ENV_FILE` с правами `600` и вручную не правится (см. [CI/CD](#ci-cd))

<div id="деплой"></div>

## 🚀 Деплой на сервер

Проект развёрнут на VPS (Ubuntu 26.04, 2 ядра, 2 ГБ памяти) рядом с другими проектами:

- Swagger — http://habits.153.51.160.144.sslip.io/api/docs/, админка — http://habits.153.51.160.144.sslip.io/admin/
- по IP без домена тоже открывается этот проект: `http://<IP-сервера>/api/docs/`

```text
Интернет ──► UFW (22, 80, 443) ──► Traefik :80 (vps-edge)
                                    │  Host: habits.<IP>.sslip.io или любой неизвестный хост
                                    ▼
                                   nginx (контейнер, сеть proxy)
                                    ├── /static/ ──► том static_data
                                    └── /        ──► web (Gunicorn, 2 воркера)
                                                      ├── db (PostgreSQL)
                                                      ├── redis
                                                      ├── celery
                                                      └── celery-beat
```

Порт 80 сервера занимает общий [Traefik](https://github.com/matt-motik/vps-edge): он принимает весь HTTP-трафик и по имени хоста отправляет запрос в нужный проект. Сам проект портов на хосте не открывает, его `nginx` подключён к сети Docker `proxy`. Все сервисы, включая Nginx, работают в Docker. На сервере используется тот же `docker-compose.yml`, что и локально, с дополнением `docker-compose.prod.yml`:

| Что меняет `docker-compose.prod.yml` | Зачем |
|--------------------------------------|-------|
| `image: ghcr.io/matt-motik/spcw-matt-atom-habbit:latest` | Образ собирает GitHub Actions, сервер его только скачивает |
| Лимиты памяти: `db` 384m, `web` 384m, `celery` 256m, `celery-beat` 128m, `redis` 128m (`--maxmemory 64mb`), `nginx` 64m | Один сервис не может занять всю память сервера |
| `celery`: `extra_hosts` с адресом `api.telegram.org` | Сервер в РФ, основной IP Telegram Bot API недоступен |
| `nginx`: `ports: !reset []`, сеть `proxy`, лейблы Traefik | Порт 80 у Traefik; маршрут `Host(APP_HOST)` и маршрут по умолчанию с приоритетом 1 для запросов по IP |

**Telegram с сервера в РФ.** Часть адресов Telegram из российских сетей недоступна, и напоминания падают с `ConnectionError`. Поэтому в `docker-compose.prod.yml` для `celery` имя `api.telegram.org` привязано к адресу, который отвечает. Сертификат при этом проверяется как обычно. Проверить, какие адреса доступны:

```bash
curl -sS -m 10 -o /dev/null -w "%{http_code}\n" https://api.telegram.org/                                         # основной адрес
curl -sS -m 10 -o /dev/null -w "%{http_code}\n" --resolve api.telegram.org:443:149.154.167.220 https://api.telegram.org/  # адрес из extra_hosts
```

Если перестанет отвечать и он, надёжный вариант — прокси за пределами РФ: его адрес указывается в `TELEGRAM_API_URL`, код менять не нужно.

Автоперезапуск: Docker включён в автозагрузку, у контейнеров `restart: unless-stopped`, после перезагрузки сервера всё поднимается само.

<div id="подготовка-сервера"></div>

### 🖥️ Подготовка сервера

Нужен сервер с Ubuntu, пользователь с `sudo` и вход по SSH-ключу. Ниже пользователь — `matt`, проект — `/opt/atom-habits`.

**1. SSH и фаервол.** Вход только по ключу, открыты только SSH, HTTP и HTTPS:

```bash
ssh-copy-id <пользователь>@<IP-сервера>               # локально: свой ключ на сервер
```

На сервере в `/etc/ssh/sshd_config` (или файле в `/etc/ssh/sshd_config.d/`) выставить `PasswordAuthentication no`, затем:

```bash
sudo systemctl reload ssh
sudo apt update && sudo apt upgrade -y
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

**2. Docker и Compose:**

```bash
sudo apt install -y docker.io docker-compose-v2 docker-buildx
sudo usermod -aG docker matt                           # docker без sudo, нужен и для деплоя из CI
```

Перезайти по SSH, чтобы группа применилась, и проверить:

```bash
docker compose version && systemctl is-enabled docker
```

**Traefik.** Входная точка сервера ставится один раз на все проекты, инструкция — в репозитории [vps-edge](https://github.com/matt-motik/vps-edge). Он создаёт сеть `proxy`, поэтому запускается до первого деплоя проекта.

**3. Каталог проекта:**

```bash
sudo mkdir /opt/atom-habits && sudo chown matt:matt /opt/atom-habits
git clone https://github.com/matt-motik/spcw-matt-atom-habbit.git /opt/atom-habits
```

**4. Ключ для CI.** Отдельная пара ключей только для GitHub Actions, создаётся локально:

```bash
ssh-keygen -t ed25519 -C "github-actions-atom-habits" -f ~/.ssh/atom_habits_deploy -N ""
ssh-copy-id -i ~/.ssh/atom_habits_deploy.pub matt@<IP-сервера>
ssh -i ~/.ssh/atom_habits_deploy -o IdentitiesOnly=yes matt@<IP-сервера> 'echo ok'
```

Приватная часть (`cat ~/.ssh/atom_habits_deploy`, целиком со строками `BEGIN` и `END`) кладётся в секрет `SSH_PRIVATE_KEY`.

**5. Секреты GitHub.** Settings → Secrets and variables → Actions → **New repository secret** (или `gh secret set <ИМЯ>`):

| Секрет | Значение |
|--------|----------|
| `SSH_HOST` | IP сервера |
| `SSH_USER` | `matt` |
| `SSH_PRIVATE_KEY` | приватный ключ из пункта 4 |
| `ENV_FILE` | содержимое прод-`.env` целиком |

`ENV_FILE` заполняется по [`.env.template`](.env.template) с отличиями для сервера:

```text
SECRET_KEY=<новый ключ>
DEBUG=False
ALLOWED_HOSTS=<IP-сервера>,habits.<IP-сервера>.sslip.io
CSRF_TRUSTED_ORIGINS=http://<IP-сервера>,http://habits.<IP-сервера>.sslip.io
DB_PASSWORD=<новый пароль>
TELEGRAM_BOT_TOKEN=<токен бота>
APP_HOST=habits.<IP-сервера>.sslip.io
```

Сгенерировать ключ и пароль без символа `$`:

```bash
openssl rand -hex 32
openssl rand -hex 24
```

`DB_PASSWORD` задаётся один раз: PostgreSQL создаёт пользователя при первом запуске, пока том пустой. Если потом поменять пароль в секрете, приложение перестанет подключаться к базе.

**6. Первый деплой.** Actions → **CI/CD** → **Run workflow** → ветка → **Run workflow**. После успешного запуска проверить:

```bash
curl -I http://habits.<IP-сервера>.sslip.io/api/docs/                   # 200
curl -I http://habits.<IP-сервера>.sslip.io/static/admin/css/base.css  # 200, text/css
curl -I http://<IP-сервера>/api/docs/                                  # 200, маршрут по умолчанию
```

<div id="ci-cd"></div>

### 🔄 CI/CD на GitHub Actions

Workflow: [`.github/workflows/ci.yml`](.github/workflows/ci.yml). Каждый этап запускается, только если предыдущий прошёл:

| Этап | Что делает |
|------|------------|
| `lint` | `ruff check`, `ruff format --check`, `mypy` |
| `test` | Поднимает PostgreSQL 18, проверяет, что миграции не забыты (`makemigrations --check`), запускает тесты. Запросы к Telegram подменены моками, Redis не нужен |
| `build` | Собирает Docker-образ. При релизе публикует его в `ghcr.io/matt-motik/spcw-matt-atom-habbit` с тегами `latest` и SHA коммита |
| `deploy` | По SSH на сервере: переключает `/opt/atom-habits` на коммит, собирает `.env` из `ENV_FILE`, скачивает образ, перезапускает сервисы, удаляет старые образы |

| Событие | lint | test | build | публикация образа | deploy |
|---------|:----:|:----:|:-----:|:-----------------:|:------:|
| push в любую ветку, PR в `develop` и `main` | ✅ | ✅ | ✅ | — | — |
| push в `develop` или `main` (мерж PR) | ✅ | ✅ | ✅ | ✅ | ✅ |
| ручной запуск (**Run workflow**) | ✅ | ✅ | ✅ | ✅ | ✅ |

- Деплой идёт после мержа в `develop` и в `main`: в учебном проекте сервер один, и рабочая ветка `develop` сразу проверяется на нём.
- Ручной запуск нужен, чтобы проверить деплой из своей ветки до PR. Кнопка **Run workflow** видна, только когда workflow есть в ветке по умолчанию.
- Деплои не идут параллельно (`concurrency`), следующий ждёт окончания предыдущего.
- Для входа в GHCR используется встроенный `GITHUB_TOKEN`, отдельный секрет не нужен. На сервере после `pull` выполняется `docker logout`.
- Миграции и `collectstatic` выполняет сервис `migrate` при каждом деплое.

<div id="обслуживание"></div>

### 🛠️ Обслуживание сервера

На сервере в `/opt/atom-habits` удобно один раз указать оба compose-файла, тогда команды короче:

```bash
cd /opt/atom-habits
export COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml
```

```bash
docker compose ps -a                                   # состояние сервисов
docker compose logs -f web celery celery-beat          # логи
docker stats --no-stream                               # память по контейнерам
docker compose restart web                             # перезапуск одного сервиса
docker compose exec web python manage.py createsuperuser
docker compose exec db pg_dump -U <DB_USER> <DB_NAME> > backup.sql  # бэкап базы
```

Полностью убрать проект с сервера (Traefik и другие проекты продолжают работать):

```bash
docker compose down -v --rmi all                       # контейнеры, тома с базой и образы
```

<div id="использование"></div>

## 💻 Использование

### Запуск программы

Через Docker (все сервисы сразу, см. [Установка](#установка)):

```bash
docker compose up -d --build
```

API доступно по адресу http://localhost:8080/

Без Docker:

```bash
uv run python manage.py runserver
```

API доступно по адресу http://127.0.0.1:8000/

Для напоминаний в отдельных терминалах запустите worker и beat:

```bash
uv run celery -A config worker -l INFO
uv run celery -A config beat -l INFO
```

### 📘 Документация API

| URL | Описание |
|-----|----------|
| `/api/docs/` | Swagger UI: описание и проверка запросов |
| `/api/redoc/` | Redoc: описание API |
| `/api/schema/` | Схема OpenAPI 3 (`?format=json` — в JSON) |

Документация открыта без авторизации. Чтобы выполнять запросы из Swagger, получите токен в `POST /users/token/`, нажмите **Authorize** и вставьте `access`.

### 🔐 Авторизация

Все эндпоинты, кроме регистрации и получения токенов, требуют заголовок:

```
Authorization: Bearer <access>
```

| Метод | URL | Описание |
|-------|-----|----------|
| POST | `/users/register/` | Регистрация (без авторизации) |
| POST | `/users/token/` | Получение пары `access` / `refresh` по email и паролю (без авторизации) |
| POST | `/users/token/refresh/` | Обновление `access` по `refresh` (без авторизации) |
| GET / PUT / PATCH | `/users/me/` | Свой профиль, здесь же задаётся `tg_chat_id` |

### 🌐 Эндпоинты API

| Метод | URL | Описание |
|-------|-----|----------|
| GET | `/habits/` | Список своих привычек с пагинацией |
| POST | `/habits/` | Создание привычки |
| GET | `/habits/<id>/` | Просмотр своей привычки |
| PUT / PATCH | `/habits/<id>/` | Изменение своей привычки |
| DELETE | `/habits/<id>/` | Удаление своей привычки |
| GET | `/habits/public/` | Список публичных привычек всех пользователей, только чтение |

Пример создания полезной привычки со связанной приятной:

```json
{
  "action": "гулять вокруг квартала",
  "time": "20:00",
  "place": "на улице",
  "related_habit": 1,
  "periodicity": 1,
  "duration": 120,
  "is_public": true
}
```

| Поле | Описание |
|------|----------|
| `action` | Действие глаголом несовершенного вида, чтобы читалось после «я буду»: «делать 10 приседаний» |
| `time` | Время выполнения, `ЧЧ:ММ`, по часовому поясу проекта (Europe/Moscow) |
| `place` | Место вместе с предлогом: «дома», «в парке», «на кухне» |
| `is_pleasant` | Приятная привычка — вознаграждение за полезную |
| `related_habit` | ID своей приятной привычки |
| `reward` | Вознаграждение, если нет связанной привычки |
| `periodicity` | Раз в сколько дней выполнять, от 1 до 7, по умолчанию 1 |
| `duration` | Время на выполнение в секундах, не больше 120 |
| `is_public` | Привычку видят все пользователи в `/habits/public/` |
| `owner`, `created_at`, `last_reminder` | Только чтение: создатель, дата создания, дата последнего напоминания |

### 📄 Пагинация

Списки `/habits/` и `/habits/public/` выводятся по 5 привычек. Параметры: `?limit=10` — сколько привычек вернуть (не больше 50), `?offset=5` — сколько пропустить.

```json
{
  "count": 12,
  "next": "http://127.0.0.1:8000/habits/?limit=5&offset=5",
  "previous": null,
  "results": []
}
```

### ✅ Валидация

| Правило | Ошибка |
|---------|--------|
| Нельзя одновременно указать `reward` и `related_habit` | `non_field_errors` |
| Время на выполнение — не больше 120 секунд | `duration` |
| Связанной может быть только приятная привычка | `related_habit` |
| Связанной может быть только своя привычка и не она сама | `related_habit` |
| У приятной привычки нет `reward` и `related_habit` | `non_field_errors` |
| Выполнять привычку хотя бы раз в 7 дней: `periodicity` от 1 до 7 | `periodicity` |
| С приятной привычки, к которой привязаны полезные, нельзя снять признак `is_pleasant` | `is_pleasant` |

При `PATCH` недостающие поля берутся из сохранённой привычки: например, к привычке со связанной привычкой нельзя добавить `reward`.

### 👥 Права доступа

| Действие | Создатель | Другой пользователь |
|----------|-----------|--------------------|
| Создание привычки | ✅ | ✅ |
| Список `/habits/` | свои | свои |
| Просмотр, изменение, удаление | ✅ | ❌ `404` |
| Список `/habits/public/` | ✅ | ✅ только чтение |

Право `IsOwner` описано в `habits/permissions.py`.

### ⏱️ Напоминания в Telegram

Celery настроен в `config/celery.py`, все настройки берутся из `settings.py` с префиксом `CELERY_`. Таймзона Celery совпадает с таймзоной проекта: `CELERY_TIMEZONE = TIME_ZONE = "Europe/Moscow"`.

| Задача | Запуск | Что делает |
|--------|--------|------------|
| `habits.tasks.send_habit_reminders` | celery-beat, каждую минуту | Отправляет в Telegram напоминания о полезных привычках, время которых наступило |

- Напоминание приходит, если время привычки сегодня уже наступило, с прошлого напоминания прошло не меньше `periodicity` дней и у создателя указан `tg_chat_id`. Приятные привычки отдельно не напоминаются, они указываются в напоминании о полезной.
- Если worker пропустил нужную минуту, напоминание придёт при следующем запуске в тот же день. Дата отправки сохраняется в `last_reminder`.
- Если Telegram вернул ошибку, задача не падает: ошибка пишется в лог без токена, а напоминание повторится при следующем запуске.
- Расписание задаётся в `CELERY_BEAT_SCHEDULE`. Beat работает с `DatabaseScheduler`: при запуске расписание сохраняется в базу, задачи видны и редактируются в админке в разделе **Periodic tasks**.

Пример напоминания:

```text
Напоминание: я буду гулять вокруг квартала в 20:00 на улице.
На выполнение — 120 сек.
После этого можно: принимать ванну с пеной.
```

## 👤 Админ-панель

Админка доступна по адресу: /admin

Зарегистрированные модели: CustomUser, Habit. Периодические задачи celery-beat — в разделе **Periodic tasks**.

<div id="разработка"></div>

## Разработка

<div id="структура-проекта"></div>

### Структура проекта
<!-- СЕКЦИЯ_AUTO_STRUCTURE: СТАРТ -->
<details>
<summary>📁 Структура проекта (развёрнуть)</summary>

*Этот раздел генерируется автоматически.*

```text
spcw-matt-atom-habbit/
├── config/
│   ├── __init__.py
│   ├── asgi.py
│   ├── celery.py
│   ├── schema.py
│   ├── settings.py
│   ├── tests.py
│   ├── urls.py
│   └── wsgi.py
├── deploy/
│   └── nginx/
│       └── default.conf
├── docs/
│   └── api/
├── habits/
│   ├── migrations/
│   │   ├── 0001_initial.py
│   │   ├── 0002_habit_last_reminder_alter_habit_action_and_more.py
│   │   └── __init__.py
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── paginators.py
│   ├── permissions.py
│   ├── serializers.py
│   ├── services.py
│   ├── tasks.py
│   ├── tests.py
│   ├── urls.py
│   ├── validators.py
│   └── views.py
├── users/
│   ├── migrations/
│   │   ├── 0001_initial.py
│   │   └── __init__.py
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── managers.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── coverage.txt
├── docker-compose.prod.yml
├── docker-compose.yml
├── Dockerfile
├── manage.py
├── pyproject.toml
├── README.md
├── readme_gen.py
└── uv.lock
```

</details>
<!-- СЕКЦИЯ_AUTO_STRUCTURE: КОНЕЦ -->

<div id="линтеры"></div>

### 🔍 Линтеры и форматирование

Проект использует `ruff` для линтинга и форматирования, `mypy` для проверки типов.

### Проверка кода

```bash
# Линтинг
uv run ruff check habits/ users/ config/

# Автоисправление ошибок
uv run ruff check --fix habits/ users/ config/

# Форматирование
uv run ruff format habits/ users/ config/

# Проверка типов
uv run mypy habits/ users/ config/
```

### 🧪 Тесты

Для тестовой базы пользователю PostgreSQL нужно право на создание БД: `ALTER USER "<DB_USER>" CREATEDB;`

```bash
# Запуск тестов
uv run python manage.py test

# Тесты с подсчётом покрытия
uv run coverage run manage.py test
uv run coverage report

# Тесты, отчёт покрытия в coverage.txt и обновление README
uv run python readme_gen.py
```

<!-- СЕКЦИЯ_AUTO_TEST: СТАРТ -->
<details>
<summary>📊 Результаты тестов и покрытие (развёрнуть)</summary>

### 📊 Результаты тестов

```
Ran 54 tests in 15.387s
OK
```

### 📈 Покрытие

```text
Name                    Stmts   Miss  Cover
-------------------------------------------
config/__init__.py          2      0   100%
config/celery.py            6      0   100%
config/schema.py           10      0   100%
config/settings.py         38      0   100%
config/tests.py            15      0   100%
config/urls.py              4      0   100%
habits/__init__.py          0      0   100%
habits/admin.py             7      0   100%
habits/apps.py              5      0   100%
habits/models.py           22      0   100%
habits/paginators.py        4      0   100%
habits/permissions.py       8      0   100%
habits/serializers.py       9      0   100%
habits/services.py         35      0   100%
habits/tasks.py            13      0   100%
habits/tests.py           227      0   100%
habits/urls.py              7      0   100%
habits/validators.py       48      1    98%
habits/views.py            27      0   100%
users/__init__.py           0      0   100%
users/admin.py              6      0   100%
users/apps.py               5      0   100%
users/managers.py          21      0   100%
users/models.py            16      0   100%
users/serializers.py       35      2    94%
users/tests.py             82      0   100%
users/urls.py               4      0   100%
users/views.py             23      0   100%
-------------------------------------------
TOTAL                     679      3    99%
```

> 📄 Отчёт покрытия также сохранён в [`coverage.txt`](coverage.txt)


</details>
<!-- СЕКЦИЯ_AUTO_TEST: КОНЕЦ -->

### Pre-commit hooks

```bash
# Установить hooks (выполняется автоматически перед каждым коммитом)
uv run pre-commit install

# Проверить все файлы вручную
uv run pre-commit run --all-files
```

<!-- СЕКЦИЯ_AUTO_API: СТАРТ -->
<details>
<summary>📚 Документация API (развёрнуть)</summary>

*Этот раздел генерируется автоматически из docstring.*

| Модуль | Функция/Класс | Краткое описание |
|--------|---------------|------------------|
| [**`config/schema.py`**](docs/api/config/schema.md) | | |
| | [🔧 id_parameter](docs/api/config/schema.md#id_parameter) | Описание ID объекта в пути запроса. |
| [**`habits/admin.py`**](docs/api/habits/admin.md) | | |
| | [📦 HabitAdmin](docs/api/habits/admin.md#HabitAdmin) | Настройки админки для привычек. |
| [**`habits/apps.py`**](docs/api/habits/apps.md) | | |
| | [📦 HabitsConfig](docs/api/habits/apps.md#HabitsConfig) | Конфигурация приложения привычек. |
| [**`habits/models.py`**](docs/api/habits/models.md) | | |
| | [📦 Habit](docs/api/habits/models.md#Habit) | Привычка: я буду [действие] в [время] [место]. Место пишется с предлогом: «дома», «в парке». |
| | [📦 Habit.Meta](docs/api/habits/models.md#Habit-Meta) | Мета-параметры модели Habit. |
| [**`habits/paginators.py`**](docs/api/habits/paginators.md) | | |
| | [📦 HabitPaginator](docs/api/habits/paginators.md#HabitPaginator) | Списки привычек: по 5 на страницу, не больше 50 за запрос. |
| [**`habits/permissions.py`**](docs/api/habits/permissions.md) | | |
| | [📦 IsOwner](docs/api/habits/permissions.md#IsOwner) | Пользователь является создателем привычки. |
| | [⚙️ IsOwner.has_object_permission](docs/api/habits/permissions.md#IsOwner-has_object_permission) | Проверяет, что привычка принадлежит текущему пользователю. |
| [**`habits/serializers.py`**](docs/api/habits/serializers.md) | | |
| | [📦 HabitSerializer](docs/api/habits/serializers.md#HabitSerializer) | Сериализатор привычки. Создатель подставляется автоматически. |
| | [📦 HabitSerializer.Meta](docs/api/habits/serializers.md#HabitSerializer-Meta) | Мета-параметры сериализатора привычки. |
| [**`habits/services.py`**](docs/api/habits/services.md) | | |
| | [🔧 send_telegram_message](docs/api/habits/services.md#send_telegram_message) | Отправляет сообщение через Telegram Bot API. Возвращает True, если Telegram его принял. |
| | [🔧 is_reminder_due](docs/api/habits/services.md#is_reminder_due) | Возвращает True, если с прошлого напоминания прошло не меньше дней, чем периодичность привычки. |
| | [🔧 get_habits_to_remind](docs/api/habits/services.md#get_habits_to_remind) | Полезные привычки, время которых уже наступило сегодня и по которым пора напомнить. |
| | [🔧 build_reminder](docs/api/habits/services.md#build_reminder) | Текст напоминания: что, когда и где сделать и чем себя вознаградить. |
| [**`habits/tasks.py`**](docs/api/habits/tasks.md) | | |
| | [🔧 send_habit_reminders](docs/api/habits/tasks.md#send_habit_reminders) | Отправляет в Telegram напоминания о привычках, время которых наступило. Возвращает число отправленных. |
| [**`habits/validators.py`**](docs/api/habits/validators.md) | | |
| | [🔧 validate_duration](docs/api/habits/validators.md#validate_duration) | Время на выполнение — от 1 до 120 секунд. |
| | [🔧 validate_periodicity](docs/api/habits/validators.md#validate_periodicity) | Привычку нужно выполнять хотя бы раз в 7 дней. |
| | [📦 HabitValidator](docs/api/habits/validators.md#HabitValidator) | Базовый валидатор привычки: при частичном изменении недостающие поля берутся из объекта. |
| | [⚙️ HabitValidator.validate](docs/api/habits/validators.md#HabitValidator-validate) | Проверка, которую реализует конкретный валидатор. |
| | [📦 RewardOrRelatedHabitValidator](docs/api/habits/validators.md#RewardOrRelatedHabitValidator) | Нельзя одновременно указать вознаграждение и связанную привычку. |
| | [⚙️ RewardOrRelatedHabitValidator.validate](docs/api/habits/validators.md#RewardOrRelatedHabitValidator-validate) | Проверяет, что заполнено не больше одного из двух полей. |
| | [📦 RelatedHabitValidator](docs/api/habits/validators.md#RelatedHabitValidator) | Связанной может быть только своя приятная привычка, но не она сама. |
| | [⚙️ RelatedHabitValidator.validate](docs/api/habits/validators.md#RelatedHabitValidator-validate) | Проверяет признак приятной привычки, владельца и ссылку на саму себя. |
| | [📦 PleasantHabitValidator](docs/api/habits/validators.md#PleasantHabitValidator) | У приятной привычки нет вознаграждения и связанной привычки. |
| | [⚙️ PleasantHabitValidator.validate](docs/api/habits/validators.md#PleasantHabitValidator-validate) | Проверяет приятную привычку и запрет снимать признак, если она уже к чему-то привязана. |
| [**`habits/views.py`**](docs/api/habits/views.md) | | |
| | [📦 HabitViewSet](docs/api/habits/views.md#HabitViewSet) | CRUD привычек текущего пользователя. |
| | [⚙️ HabitViewSet.get_queryset](docs/api/habits/views.md#HabitViewSet-get_queryset) | Возвращает только привычки текущего пользователя. |
| | [⚙️ HabitViewSet.perform_create](docs/api/habits/views.md#HabitViewSet-perform_create) | Делает текущего пользователя создателем привычки. |
| | [📦 PublicHabitListAPIView](docs/api/habits/views.md#PublicHabitListAPIView) | Список публичных привычек без возможности изменения. |
| [**`manage.py`**](docs/api/manage.md) | | |
| | [🔧 main](docs/api/manage.md#main) | Run administrative tasks. |
| [**`users/admin.py`**](docs/api/users/admin.md) | | |
| | [📦 CustomUserAdmin](docs/api/users/admin.md#CustomUserAdmin) | Настройки админки для пользователей. |
| [**`users/apps.py`**](docs/api/users/apps.md) | | |
| | [📦 UsersConfig](docs/api/users/apps.md#UsersConfig) | Конфигурация приложения пользователей. |
| [**`users/managers.py`**](docs/api/users/managers.md) | | |
| | [📦 CustomUserManager](docs/api/users/managers.md#CustomUserManager) | Менеджер пользователей, использующий email вместо username. |
| | [⚙️ CustomUserManager.create_user](docs/api/users/managers.md#CustomUserManager-create_user) | Создаёт и сохраняет обычного пользователя. |
| | [⚙️ CustomUserManager.create_superuser](docs/api/users/managers.md#CustomUserManager-create_superuser) | Создаёт и сохраняет суперпользователя. |
| [**`users/models.py`**](docs/api/users/models.md) | | |
| | [📦 CustomUser](docs/api/users/models.md#CustomUser) | Кастомная модель пользователя с авторизацией по email. |
| | [📦 CustomUser.Meta](docs/api/users/models.md#CustomUser-Meta) | Мета-параметры модели CustomUser. |
| [**`users/serializers.py`**](docs/api/users/serializers.md) | | |
| | [📦 UserProfileSerializer](docs/api/users/serializers.md#UserProfileSerializer) | Сериализатор профиля текущего пользователя. |
| | [📦 UserProfileSerializer.Meta](docs/api/users/serializers.md#UserProfileSerializer-Meta) | Мета-параметры сериализатора профиля. |
| | [📦 UserRegisterSerializer](docs/api/users/serializers.md#UserRegisterSerializer) | Сериализатор регистрации пользователя. |
| | [📦 UserRegisterSerializer.Meta](docs/api/users/serializers.md#UserRegisterSerializer-Meta) | Мета-параметры сериализатора регистрации. |
| | [⚙️ UserRegisterSerializer.validate_email](docs/api/users/serializers.md#UserRegisterSerializer-validate_email) | Проверяет, что пользователь с таким email ещё не зарегистрирован. |
| | [⚙️ UserRegisterSerializer.validate](docs/api/users/serializers.md#UserRegisterSerializer-validate) | Проверяет пароль стандартными валидаторами Django. |
| | [⚙️ UserRegisterSerializer.create](docs/api/users/serializers.md#UserRegisterSerializer-create) | Создаёт пользователя с хешированным паролем. |
| [**`users/views.py`**](docs/api/users/views.md) | | |
| | [📦 UserRegisterAPIView](docs/api/users/views.md#UserRegisterAPIView) | Регистрация нового пользователя. Доступна без авторизации. |
| | [📦 UserTokenObtainPairView](docs/api/users/views.md#UserTokenObtainPairView) | Получение пары JWT-токенов. Доступно без авторизации. |
| | [📦 UserTokenRefreshView](docs/api/users/views.md#UserTokenRefreshView) | Обновление access-токена по refresh. Доступно без авторизации. |
| | [📦 UserProfileAPIView](docs/api/users/views.md#UserProfileAPIView) | Просмотр и изменение профиля текущего пользователя. |
| | [⚙️ UserProfileAPIView.get_object](docs/api/users/views.md#UserProfileAPIView-get_object) | Возвращает текущего пользователя. |

> 📘 **Полная документация** доступна в папке [`docs/api`](docs/api).

</details>
<!-- СЕКЦИЯ_AUTO_API: КОНЕЦ -->

<div id="to-do"></div>

## To do

- [x] Структура проекта, `pyproject.toml`, `.gitignore`, uv, линтеры, pre-commit
- [x] Настройки через `.env`, шаблон `.env.template`
- [x] PostgreSQL, CORS, JWT, drf-spectacular, Celery и celery-beat
- [x] Приложение users, модель `CustomUser` с email как `USERNAME_FIELD` и полем `tg_chat_id`
- [x] Регистрация, получение и обновление токенов, свой профиль
- [x] Приложение habits, модель `Habit`
- [x] Валидаторы привычки, в том числе при частичном изменении
- [x] CRUD своих привычек, `IsOwner`
- [x] Список публичных привычек
- [x] Пагинация по 5 привычек (`limit` / `offset`)
- [x] Ручные описания эндпоинтов, параметров и ошибок в документации
- [x] Отправка сообщений через Telegram Bot API
- [x] Периодическая задача напоминаний с учётом периодичности
- [x] Тесты эндпоинтов, валидаторов и задач, покрытие 80%+
- [x] README и документация
- [x] Docker Compose: Django на Gunicorn, PostgreSQL, Redis, Celery, celery-beat, Nginx
- [x] CI/CD на GitHub Actions: линт, тесты, сборка образа, деплой по SSH
- [x] Деплой на VPS, инструкции в README

<div id="команда-проекта"></div>

## Команда проекта

- Matvey Bakirov — [mabakirov@gmail.com](mailto:mabakirov@gmail.com) — Back-End Engineer
