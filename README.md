<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
  <img src="assets/header-light.svg" alt="Владислав Субарев — Python backend-разработчик. Санкт-Петербург, удалённо или гибрид." width="100%" />
</picture>

Привет! Меня зовут Владислав, я Python-разработчик из Санкт-Петербурга. Делаю backend на FastAPI и Django, пишу Telegram-ботов и небольшие инструменты для работы с AI-агентами. Ищу стажировку или junior-позицию; готов работать удалённо или в гибриде.

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

Базовый стек — Python, FastAPI, Django и PostgreSQL. Ещё использую SQLAlchemy и Alembic, Docker и Docker Compose, Redis, pytest и GitHub Actions. Для небольших инструментов и плагинов берусь за TypeScript и Node.js.

## Избранные проекты

### [ScopeLeash — проверка границ для AI-агентов](https://github.com/vladsu-dev/scopeleash)

ScopeLeash — мой open-source инструмент для DeepSeek Harness. Перед началом работы он записывает, что агенту разрешено менять и сколько ему отведено, а после завершения сравнивает реальный Git diff с этой договорённостью и показывает **PASS** или **FAIL** без участия нейросети. Область можно расширить, но только с указанной причиной; результат проверки сохраняется как квитанция. Мне хотелось, чтобы обещания агента можно было проверить, а не принимать на веру. Есть CLI и плагин, пакет опубликован в npm.

`Node.js 22+` · `57 тестов` · [npm](https://www.npmjs.com/package/scopeleash) `0.1.2` · MIT

[Релиз v0.1.2](https://github.com/vladsu-dev/scopeleash/releases/tag/v0.1.2) · [README на русском](https://github.com/vladsu-dev/scopeleash/blob/main/README.ru.md) · [Как устроена проверка](https://github.com/vladsu-dev/scopeleash/blob/main/docs/SECURITY-MODEL.md)

### [Beauty Booking — запись в салон красоты через Telegram](https://github.com/vladsu-dev/beauty-booking)

Telegram-бот и мини-приложение для записи в салон красоты плюс Django-админка для владельца. Клиент выбирает услугу, мастера и время, может перенести или отменить визит; администратор ведёт расписание, цены, клиентов и рассылки. Записи не пересекаются по времени, а цена и длительность сохраняются в самом визите — изменение прайса не переписывает историю. Уведомления и рассылки работают через очередь на Redis. Подробности — в [README проекта](https://github.com/vladsu-dev/beauty-booking#readme).

`Python 3.13` · `Django 5.2` · `PostgreSQL 16` · `Redis 7` · `Docker Compose` · `79 тестов` · CI · MIT

### [SUCCESS COACH — персональный Telegram-коуч на DeepSeek](https://github.com/vladsu-dev/success-coach)

Telegram-бот, с которым можно пройти путь от короткой диагностики до SMART-цели и понятного плана действий. Мне было важно сделать его надёжным: модель предлагает, что изменить в состоянии пользователя, а код проверяет, допустим ли переход и подтвердил ли его человек. Долговременная память хранится в зашифрованной SQLite, поиск по ней устроен через HMAC-индекс. Обработка сообщений идемпотентна, а Docker-образ запускается не от root. Если интересны детали — они в [описании архитектуры](https://github.com/vladsu-dev/success-coach/blob/main/docs/ARCHITECTURE.md).

`Python 3.12+` · `aiogram 3` · `DeepSeek API` · `SQLite` · `Docker` · `251 офлайн-тест` · ruff, mypy strict · CI · MIT

### [Student Task Manager — веб-планировщик учебных заданий](https://github.com/vladsu-dev/student-task-manager)

Планировщик учебных заданий с REST API, Swagger и простым адаптивным интерфейсом без сборщика. Задачи можно фильтровать по предмету, статусу, приоритету и срокам, искать по-русски без учёта регистра, выгружать в CSV и восстанавливать из JSON-копии.

`Python 3.13+` · `FastAPI` · `SQLAlchemy 2` · `SQLite` · `pytest` · `46 тестов` · CI · MIT

[Скриншот интерфейса](https://github.com/vladsu-dev/student-task-manager/blob/main/docs/screenshots/app_desktop.png)

## Командный проект

### [«Авача» — API для гонки на Камчатке](https://github.com/St3pAn1ndzy/kamchatka_race_back/tree/develop)

На хакатоне Skillbox наша команда делала backend для зрителей и организаторов гонки. Я отвечал за справочники и миграции PostgreSQL, публичные роуты, вход в админку, привязку GPS-трекеров, судейские отметки, импорт маршрутов KML/GPX, тесты и документацию. Из 35 моих pull request принято 31.

<details>
<summary>Список моих pull request</summary>

- **Справочники и доменные модели:** сезоны и дисциплины ([#34](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/34)), FAQ ([#10](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/10)), события расписания ([#11](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/11)), местоположение зрителя ([#15](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/15)), сохранённые и общие события ([#16](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/16), [#29](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/29)), обратная связь ([#28](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/28)).
- **API и админка:** публичные роуты новостей, расписания и FAQ ([#19](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/19)), вход и защита админки ([#25](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/25), [#54](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/54)), статусы гонки ([#31](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/31)), здоровье оборудования ([#32](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/32)), свежесть трекинга ([#36](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/36)), прогресс этапа ([#39](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/39)), карта ([#46](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/46)), исправления админки ([#65](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/65)), маршрут этапа в админке ([#37](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/37)).
- **Трекеры и судейство:** назначение GPS-трекеров участникам ([#40](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/40)), создание и корректировка судейских отметок с причиной и аудитом изменений ([#41](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/41), [#49](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/49)), тесты результатов ([#45](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/45)).
- **Маршруты:** импорт KML/GPX с предпросмотром ([#63](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/63)) замена трассы с сохранением GPS-истории и пересчётом прогресса ([#64](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/64)) и загрузка файлов этапов ([#59](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/59)).
- **Надёжность и документация:** изоляция тестовых ресурсов ([#50](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/50)), тесты аудита и статусов ([#58](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/58)), демосценарий трекера ([#66](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/66)), руководство администратора и инструкции запуска ([#57](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/57), [#68](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/68)), игнорирование локальных файлов редакторов ([#24](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/24)), переход на синтаксис `| None` и исправление имени индекса ([#8](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/8)).

</details>

## Другие проекты

- **[Трекер привычек · Telegram и FastAPI](https://github.com/vladsu-dev/habit-tracker-bot)**. Бот напоминает о привычках по местному времени. Отметиться можно прямо в сообщении, а исправить отметку — до полуночи. Рассылка вынесена в отдельный процесс; на PostgreSQL проверено, что два одновременных запроса не создадут две одинаковые привычки. [Логика напоминаний](https://github.com/vladsu-dev/habit-tracker-bot/blob/main/app/reminders.py) · [Тесты блокировок](https://github.com/vladsu-dev/habit-tracker-bot/blob/main/tests/test_reminders.py) · [Интеграционный тест](https://github.com/vladsu-dev/habit-tracker-bot/blob/main/tests/test_service.py)
- **[Django CRM · от первого обращения до договора](https://github.com/vladsu-dev/django-crm)**. CRM с ролями и правами: оператор, менеджер и маркетолог видят разное. Есть загрузка и скачивание договоров и отчёт по рекламным кампаниям — сколько обращений дошло до сделки и на какую сумму заключены договоры. Стек: Django, PostgreSQL, pytest, 50 тестов.
- **[File Sync · синхронизация с Яндекс Диском](https://github.com/vladsu-dev/yandex-disk-file-sync)**. Небольшая консольная утилита. Сравнивает файлы по хешам и загружает только изменившиеся; лишние файлы отправляет в корзину не сразу, а после следующей успешной синхронизации — так меньше шансов потерять данные из-за ошибки.
- **«Миронико» · сайт логистической компании** *(закрытый проект)*. Делал многоязычный сайт на Flask и Jinja2: страницы собираются из шаблонов и текстов в JSON, есть форма заявки и автономная статическая сборка для предпросмотра. Исходники не публикуются.
- **[MovieBot · Telegram-бот для поиска фильмов](https://github.com/vladsu-dev/moviebot)**. Подборки фильмов, навигация и история запросов для каждого чата в SQLite; запросы к API с таймаутами, 9 тестов.
- **[Учебные проекты Hyperskill](https://github.com/vladsu-dev?tab=repositories&q=hyperskill)** — восемь небольших работ на Python и Django: от парсера книг и калькуляторов до каталога велосипедов и сервис-центра. В каждом репозитории есть README, тесты, CI и MIT; всего 48 тестов.

## Сертификаты

Все свои сертификаты я собрал в [одной папке на Яндекс Диске](https://disk.yandex.ru/d/zbsefUAeY9nccw). Там 8 сертификатов Hyperskill — Python Developer, Python Core, Python OOP, Python Fundamentals with Practical Projects, Databases with SQL and Python, Introduction to SQL, SQL for Backend Developers и Introduction to Django — и 3 сертификата Skillbox: «Первый шаг к ИТ-профессии», «Основы Python. Часть 1» и «Основы Python. Часть 2».

## Образование

Учусь в ГУАП на направлении «Информатика и вычислительная техника». Параллельно прохожу программу «Профессия Python-разработчик» в Skillbox.

## Контакты

Открыт к стажировкам и junior-позициям. Пишите в Telegram или на почту.

[![Email](https://img.shields.io/badge/Email-vladsubarev@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:vladsubarev@gmail.com)
[![Telegram](https://img.shields.io/badge/Telegram-@Vlad__s__u__b__a__r__u-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/Vlad_s_u_b_a_r_u)
