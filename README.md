<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
  <img src="assets/header-light.svg" alt="Владислав Субарев — Python backend-разработчик. Санкт-Петербург, удалённо или гибрид." width="100%" />
</picture>

Разрабатываю API на **FastAPI и Django**, пишу Telegram-ботов, интеграции с внешними сервисами и инструменты для AI-агентов. Ищу стажировку или junior-позицию Python-разработчика.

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

**Также:** Alembic, Pydantic, Docker Compose, Redis, Node.js, GitHub Actions.

## Избранные проекты

### [ScopeLeash · проверяемые границы для AI-агентов](https://github.com/vladsu-dev/scopeleash)

Open-source CLI и плагин для DeepSeek Harness, который превращает договорённость о задаче в проверяемый контракт. До начала работы фиксируются намерение, разрешённые и запрещённые пути и бюджеты, а после завершения `scopeleash check` сравнивает реальный Git diff с разрешением и выносит **PASS** или **FAIL** без участия языковой модели. Расширение области возможно только с записанной причиной, а закрытая работа сохраняется как квитанция.

`Node.js 22+` · `zero runtime dependencies` · `57 тестов` · [npm](https://www.npmjs.com/package/scopeleash) `0.1.2` · MIT

[Релиз v0.1.2](https://github.com/vladsu-dev/scopeleash/releases/tag/v0.1.2) · [README на русском](https://github.com/vladsu-dev/scopeleash/blob/main/README.ru.md) · [Модель безопасности](https://github.com/vladsu-dev/scopeleash/blob/main/docs/SECURITY-MODEL.md)

### [Beauty Booking · запись в салон красоты через Telegram](https://github.com/vladsu-dev/beauty-booking)

Telegram-бот, Mini App и Django-админка для салона: клиент выбирает услугу, мастера и время, переносит и отменяет визиты, а администратор ведёт расписание, цены, клиентов и рассылки. Запись защищена от пересечений, цена и длительность фиксируются в визите, согласия и редакции документов версионируются. Очередь уведомлений и рассылок работает через Redis, а при его недоступности каталог читается из PostgreSQL. В репозитории — честный [аудит и список оставшихся рисков](https://github.com/vladsu-dev/beauty-booking/blob/main/docs/AUDIT.md) и [план развития](https://github.com/vladsu-dev/beauty-booking/blob/main/docs/ROADMAP.md).

`Python 3.13` · `Django 5.2` · `PostgreSQL 16` · `Redis 7` · `Docker Compose` · `79 тестов` · CI · MIT

### [SUCCESS COACH · персональный Telegram-коуч на DeepSeek](https://github.com/vladsu-dev/success-coach)

Бот ведёт человека от диагностики к SMART-цели и стратегии, а затем сопровождает на следующих сессиях. Модель лишь предлагает изменения состояния, а детерминированное ядро проверяет переходы и подтверждения. Долговременная память хранится в SQLite в зашифрованном виде, поиск идёт по HMAC-индексу. Есть защита роли, идемпотентная обработка обновлений и Docker-образ с непривилегированным пользователем. Подробности — в [архитектуре](https://github.com/vladsu-dev/success-coach/blob/main/docs/ARCHITECTURE.md).

`Python 3.12+` · `aiogram 3` · `DeepSeek API` · `SQLite` · `Docker` · `251 офлайн-тест` · ruff, mypy strict · CI · MIT

### [Student Task Manager · веб-планировщик учебных заданий](https://github.com/vladsu-dev/student-task-manager)

Учебный планировщик с REST API, Swagger-документацией и адаптивным интерфейсом без сборщика. Задачи фильтруются по предмету, статусу, приоритету и срокам; есть поиск без учёта регистра для кириллицы, выгрузка CSV с защитой от формул и атомарное восстановление из JSON-копии. Проект вырос из курсовой работы, [материалы защиты](https://github.com/vladsu-dev/student-task-manager/blob/main/docs/defense.md) и презентация сохранены в репозитории.

`Python 3.13+` · `FastAPI` · `SQLAlchemy 2` · `SQLite` · `pytest` · `46 тестов` · CI · MIT

[Материалы защиты](https://github.com/vladsu-dev/student-task-manager/tree/main/docs) · [Скриншот интерфейса](https://github.com/vladsu-dev/student-task-manager/blob/main/docs/screenshots/app_desktop.png)

## Командный проект

### [«Авача» · API для гонки на Камчатке](https://github.com/St3pAn1ndzy/kamchatka_race_back/tree/develop)

На хакатоне Skillbox вместе с командой разрабатывал backend для зрителей и организаторов гонки. Мой вклад — **31 из 35 pull requests объединены**: справочники и миграции PostgreSQL, публичные роуты, админ-аутентификация, назначение GPS-трекеров, судейские отметки, импорт маршрутов KML/GPX, тесты и документация.

<details>
<summary>Мой вклад в «Авачу» · 35 pull requests, 31 merged</summary>

- **Справочники и доменные модели:** сезоны и дисциплины ([#34](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/34)), FAQ ([#10](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/10)), события расписания ([#11](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/11)), местоположение зрителя ([#15](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/15)), сохранённые и общие события ([#16](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/16), [#29](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/29)), обратная связь ([#28](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/28)).
- **API и админка:** публичные роуты новостей, расписания и FAQ ([#19](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/19)), вход и защита админки ([#25](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/25), [#54](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/54)), статусы гонки ([#31](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/31)), здоровье оборудования ([#32](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/32)), свежесть трекинга ([#36](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/36)), прогресс этапа ([#39](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/39)), карта ([#46](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/46)).
- **Трекеры и судейство:** назначение GPS-трекеров участникам ([#40](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/40)), создание и корректировка судейских отметок с причиной и аудитом изменений ([#41](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/41), [#49](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/49)), тесты результатов ([#45](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/45)).
- **Маршруты:** импорт KML/GPX с предпросмотром ([#63](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/63)) и замена трассы с сохранением GPS-истории и пересчётом прогресса ([#64](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/64)).
- **Надёжность и документация:** изоляция тестовых ресурсов ([#50](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/50)), тесты аудита и статусов ([#58](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/58)), демосценарий трекера ([#66](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/66)), руководство администратора и инструкции запуска ([#57](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/57), [#68](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/68)).

</details>

## Другие проекты

- **[Трекер привычек · Telegram и FastAPI](https://github.com/vladsu-dev/habit-tracker-bot)**. Бот напоминает о привычках по местному времени, принимает отметки прямо в сообщении и позволяет исправить их до полуночи. Рассылка вынесена в отдельный процесс; на PostgreSQL проверено, что два одновременных запроса на создание одной привычки оставляют одну запись. [Логика напоминаний](https://github.com/vladsu-dev/habit-tracker-bot/blob/main/app/reminders.py) · [Тесты блокировок](https://github.com/vladsu-dev/habit-tracker-bot/blob/main/tests/test_reminders.py) · [Интеграционный тест](https://github.com/vladsu-dev/habit-tracker-bot/blob/main/tests/test_service.py)
- **[Django CRM · от первого обращения до договора](https://github.com/vladsu-dev/django-crm)**. В учебной CRM разграничены права оператора, менеджера и маркетолога, реализованы загрузка и скачивание договоров и отчёт по рекламным кампаниям: сколько обращений привело к сделкам и на какую сумму заключены договоры. Стек: Django, PostgreSQL, pytest, Pylint.
- **[File Sync · синхронизация с Яндекс Диском](https://github.com/vladsu-dev/yandex-disk-file-sync)**. Консольная утилита и клиент REST API: сравнивает файлы по хешам и загружает изменения, а перенос лишних файлов в корзину откладывает до следующей успешной синхронизации.
- **«Миронико» · сайт логистической компании** *(закрытый проект)*. Сделал предпросмотр на FastAPI и статическую сборку из общих шаблонов Jinja2; тексты и контакты вынесены в JSON. Исходники не публикуются.
- **[MovieBot · Telegram-бот для поиска фильмов](https://github.com/vladsu-dev/moviebot)**. Учебный проект: внешний API, подборки, навигация и история запросов каждого чата в SQLite.

## Эксперименты

### [dsh-copilot-bridge-experimental · мост к GitHub Copilot для DeepSeek Harness](https://github.com/vladsu-dev/dsh-copilot-bridge-experimental)

Экспериментальный host-плагин с двумя инструментами: `copilot_delegate` отправляет один текстовый запрос в GitHub Copilot, а `copilot_quota` показывает план и доступные квоты. Использует **неофициальные** endpoint'ы Copilot и не публикуется в npm; 24 офлайн-теста работают на mock fetch и дочернем CLI-фикстуре, в репозитории прямо описаны ограничения и возможные риски по условиям использования.

`TypeScript` · `Node.js 22+` · `24 теста` · CI · MIT · [README](https://github.com/vladsu-dev/dsh-copilot-bridge-experimental#readme)

## Учебные проекты Hyperskill

Восемь проектов курсов «Python Developer» и «Основы Python с практическими проектами»: **48 автотестов**. В каждом репозитории есть README с инструкцией запуска, MIT-лицензия и CI.

| Проект | Стек | Тесты | Что реализовано |
|---|---|---:|---|
| [Bike Shop](https://github.com/vladsu-dev/bike-shop) | Django, SQLite | 5 | Каталог велосипедов и оформление заказов: проверка остатков, списание рам, сёдел, покрышек и корзин в одной транзакции |
| [HyperNews Portal](https://github.com/vladsu-dev/hypernews-portal) | Django, JSON | 6 | Лента новостей по датам, поиск по заголовкам без учёта регистра, создание статей с CSRF-защитой |
| [Hypercar Service Center](https://github.com/vladsu-dev/hypercar-service-center) | Django, threading | 7 | Приоритетная очередь клиентов, талоны и расчёт времени ожидания |
| [Web Scraper](https://github.com/vladsu-dev/web-scraper) | requests, BeautifulSoup | 6 | Сбор описаний книг с рейтингом Five stars и сохранение в текстовые файлы; зависимости закреплены в `requirements.txt` |
| [Flashcards](https://github.com/vladsu-dev/flashcards) | Python | 7 | Карточки «термин — определение», статистика ошибок, импорт и экспорт JSON, журнал диалога |
| [Bill Splitter](https://github.com/vladsu-dev/bill-splitter) | Python | 6 | Деление счёта между друзьями и режим случайного «счастливчика» |
| [Кредитный калькулятор](https://github.com/vladsu-dev/credit-calculator) | Python | 6 | Аннуитетные и дифференцированные платежи, переплата, проверка параметров |
| [Corner Shop Calculator](https://github.com/vladsu-dev/corner-shop-calculator) | Python | 5 | Доход магазина, расходы и чистая прибыль |

## Сертификаты Hyperskill

- Python Developer
- Python Core
- Python OOP
- Python Fundamentals with Practical Projects
- Databases with SQL and Python
- Introduction to SQL
- SQL for Backend Developers
- Introduction to Django

## Образование

Учусь в ГУАП на направлении «Информатика и вычислительная техника» и на программе «Профессия Python-разработчик» в Skillbox.

## Контакты

[![Email](https://img.shields.io/badge/Email-vladsubarev@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:vladsubarev@gmail.com)
[![Telegram](https://img.shields.io/badge/Telegram-@Vlad__s__u__b__a__r__u-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/Vlad_s_u_b_a_r_u)
