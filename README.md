<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
  <img src="assets/header-light.svg" alt="Владислав Субарев — Python backend-разработчик. Санкт-Петербург, удалённо или гибрид." width="100%" />
</picture>

Разрабатываю API на **FastAPI и Django**, пишу Telegram-ботов и интеграции с внешними сервисами. Ищу стажировку или junior-позицию Python-разработчика.

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

**Также:** Alembic, Pydantic, Docker Compose.

## Избранные проекты

### [«Авача» · сервис для гонки на Камчатке](https://github.com/St3pAn1ndzy/kamchatka_race_back/tree/develop)

На хакатоне Skillbox вместе с командой разрабатывал API для зрителей и организаторов гонки. Реализовал справочники сезонов и дисциплин от миграций PostgreSQL до обработчиков FastAPI. В админке работал над назначением GPS-трекеров участникам и исправлением судейских отметок с записью изменений в журнал.

<details>
<summary>Мой вклад в «Авачу» · 8 pull requests</summary>

- [Справочники гонки](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/34): модели сезонов и дисциплин в SQLAlchemy, связи этапов и участников, миграция Alembic, схемы Pydantic, репозитории, сервис и роуты FastAPI.
- [Публичное API](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/19): схемы ответов, запросы к базе и роуты для новостей, расписания и FAQ.
- Административные операции: [назначение трекеров участникам](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/40), [создание и корректировка судейских отметок](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/41), аудит изменений и обработка конфликтов при записи.
- Маршруты: [импорт KML/GPX с предпросмотром](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/63), [замена трассы](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/64) с сохранением GPS-истории и пересчётом прогресса.
- Подготовка к показу: [демосценарий трекера и SOS](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/66), [инструкции запуска и руководство по админке](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/68). Также работал над тестами API и сервисов на pytest.

</details>

### [Трекер привычек · Telegram и FastAPI](https://github.com/vladsu-dev/habit-tracker-bot)

Разработал бота, который напоминает о привычках по местному времени. Пользователь отмечает результат прямо в сообщении и может исправить его до полуночи. За день засчитывается одно выполнение, даже если нажать кнопку несколько раз.

Вынес рассылку в отдельный процесс. Пока Telegram отвечает, пользователь может войти в аккаунт или изменить настройки. Проверил на PostgreSQL, что при двух одновременных запросах на создание одной и той же привычки в базе появляется одна запись.

[Логика напоминаний](https://github.com/vladsu-dev/habit-tracker-bot/blob/main/app/reminders.py) · [Тесты блокировок](https://github.com/vladsu-dev/habit-tracker-bot/blob/main/tests/test_reminders.py) · [Интеграционный тест](https://github.com/vladsu-dev/habit-tracker-bot/blob/main/tests/test_service.py)

### [Django CRM · от первого обращения до договора](https://github.com/vladsu-dev/django-crm)

В учебной CRM разграничил права оператора, менеджера и маркетолога. Реализовал загрузку и скачивание договоров, а также отчёт по рекламным кампаниям. В нём видно, сколько обращений привело к сделкам и на какую сумму заключены договоры.

### [File Sync · синхронизация с Яндекс Диском](https://github.com/vladsu-dev/yandex-disk-file-sync)

Написал консольную утилиту и клиент REST API. Утилита сравнивает файлы по хешам и загружает изменения. Если сверка или загрузка прерывается, утилита откладывает перенос лишних файлов в корзину до следующей успешной синхронизации.

## Другие проекты

- **«Миронико»**. Для сайта логистической компании сделал предпросмотр на FastAPI и статическую сборку из общих шаблонов Jinja2. Тексты и контакты можно менять в JSON.
- **MovieBot**. Telegram-бот ищет фильмы через внешний API, показывает подборки и сохраняет историю запросов каждого чата в SQLite. [Код бота](https://github.com/vladsu-dev/moviebot)

## Учебные проекты Hyperskill

Восемь проектов курсов «Python Developer» и «Основы Python с практическими проектами»: **47 автотестов**, README на русском и инструкция по запуску в каждом репозитории. Для Django-проектов добавлены демо-данные и тесты бизнес-логики.

| Проект | Стек | Что реализовано |
|---|---|---|
| [Bike Shop](https://github.com/vladsu-dev/bike-shop) | Django, SQLite | Каталог велосипедов и оформление заказов: проверка остатков, атомарное списание рам, сёдел, покрышек и корзин |
| [HyperNews Portal](https://github.com/vladsu-dev/hypernews-portal) | Django, JSON | Лента новостей по датам, поиск по заголовкам, создание статей с CSRF-защитой |
| [Hypercar Service Center](https://github.com/vladsu-dev/hypercar-service-center) | Django, threading | Приоритетная очередь клиентов, талоны и расчёт времени ожидания |
| [Web Scraper](https://github.com/vladsu-dev/web-scraper) | requests, BeautifulSoup | Сбор описаний книг с рейтингом Five stars и сохранение в текстовые файлы |
| [Flashcards](https://github.com/vladsu-dev/flashcards) | Python | Карточки «термин — определение», статистика ошибок, импорт и экспорт JSON, журнал диалога |
| [Bill Splitter](https://github.com/vladsu-dev/bill-splitter) | Python | Деление счёта между друзьями и режим случайного «счастливчика» |
| [Кредитный калькулятор](https://github.com/vladsu-dev/credit-calculator) | Python | Аннуитетные и дифференцированные платежи, переплата, проверка параметров |
| [Corner Shop Calculator](https://github.com/vladsu-dev/corner-shop-calculator) | Python | Доход магазина, расходы и чистая прибыль |

## Образование

Учусь в ГУАП на направлении «Информатика и вычислительная техника» и на программе «Профессия Python-разработчик» в Skillbox.

## Контакты

[![Email](https://img.shields.io/badge/Email-vladsubarev@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:vladsubarev@gmail.com)
[![Telegram](https://img.shields.io/badge/Telegram-@Vlad__s__u__b__a__r__u-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/Vlad_s_u_b_a_r_u)
