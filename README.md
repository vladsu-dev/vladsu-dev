<p align="center">
  <img src="assets/header.svg" alt="Владислав Субарев — Python backend-разработчик" width="100%" />
</p>

Разрабатываю API на **FastAPI и Django**, пишу Telegram-ботов и интеграции с внешними сервисами. Ищу стажировку или позицию junior Python-разработчика. Живу в Санкт-Петербурге, рассматриваю удалённую и гибридную работу.

**Стек** · Python, PostgreSQL, SQLAlchemy, Alembic, Pydantic, pytest, Docker Compose, Git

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

## Образование

Учусь в ГУАП на направлении «Информатика и вычислительная техника» и на программе «Профессия Python-разработчик» в Skillbox.
