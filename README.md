<p align="center">
  <img src="banner.svg" alt="Привет. Я Михаил Михайлусов — Python Backend &amp; AI Developer" width="100%">
</p>

<p align="center">
  Создаю надежные backend-системы и интегрирую AI в реальные продукты.
</p>

<p align="center">
  <a href="https://t.me/dontgoingforyou"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="mailto:mishael000@yandex.ru"><img src="https://img.shields.io/badge/mishael000@yandex.ru-555555?style=flat-square" alt="Почта"></a>
  <img src="https://img.shields.io/badge/Воронеж,_Россия-555555?style=flat-square" alt="Воронеж, Россия">
</p>

---

## Обо мне

> Backend- и AI-разработчик с опытом полного цикла создания продуктов: от проектирования архитектуры и БД до настройки CI/CD и вывода в продакшн.
>
> Специализируюсь на построении надежных систем (модульные монолиты, микросервисы), внедрении AI-функций (RAG, MCP-серверы, pgvector) и обеспечении отказоустойчивости инфраструктуры.

---

## Технологический стек

- **Языки:** <img src="https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python&logoColor=white" alt="Python" style="pointer-events: none;" /> <img src="https://img.shields.io/badge/TypeScript-5.x-blue?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" style="pointer-events: none;" /> <img src="https://img.shields.io/badge/SQL-Advanced-orange?style=flat-square" alt="SQL" style="pointer-events: none;" />
- **Backend:** <img src="https://img.shields.io/badge/FastAPI-Production-green?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" style="pointer-events: none;" /> <img src="https://img.shields.io/badge/Django-DRF-green?style=flat-square&logo=django&logoColor=white" alt="Django" style="pointer-events: none;" /> <img src="https://img.shields.io/badge/Celery-Async-orange?style=flat-square" alt="Celery" style="pointer-events: none;" />
- **Базы данных и брокеры:** <img src="https://img.shields.io/badge/PostgreSQL-15+-blue?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" style="pointer-events: none;" /> <img src="https://img.shields.io/badge/Redis-Cache/PubSub-red?style=flat-square&logo=redis&logoColor=white" alt="Redis" style="pointer-events: none;" /> <img src="https://img.shields.io/badge/Apache_Kafka-Event_Driven-black?style=flat-square&logo=apache-kafka&logoColor=white" alt="Kafka" style="pointer-events: none;" />
- **AI & Интеграции:** <img src="https://img.shields.io/badge/RAG-Semantic_Search-blue?style=flat-square" alt="RAG" style="pointer-events: none;" /> <img src="https://img.shields.io/badge/MCP-Model_Context_Protocol-green?style=flat-square" alt="MCP" style="pointer-events: none;" /> <img src="https://img.shields.io/badge/LLM_API-OpenAI/Anthropic-orange?style=flat-square" alt="LLM API" style="pointer-events: none;" />
- **DevOps & Инфраструктура:** <img src="https://img.shields.io/badge/Docker-Containerization-blue?style=flat-square&logo=docker&logoColor=white" alt="Docker" style="pointer-events: none;" /> <img src="https://img.shields.io/badge/GitLab_CI-CD-orange?style=flat-square&logo=gitlab&logoColor=white" alt="GitLab CI" style="pointer-events: none;" /> <img src="https://img.shields.io/badge/Linux-Advanced-yellow?style=flat-square&logo=linux&logoColor=white" alt="Linux" style="pointer-events: none;" />
- **Качество кода:** <img src="https://img.shields.io/badge/pytest-90%25_coverage-green?style=flat-square&logo=pytest&logoColor=white" alt="pytest" style="pointer-events: none;" /> <img src="https://img.shields.io/badge/mypy-Strict_typing-blue?style=flat-square" alt="mypy" style="pointer-events: none;" /> <img src="https://img.shields.io/badge/ruff-Linter-orange?style=flat-square" alt="ruff" style="pointer-events: none;" />

---

## Мои проекты

### [Atrium](https://github.com/Dontgoingforyou/atrium)
Портал для небольшой команды: документы, задачи, чат, календарь и доска специалистов. Вход локальный: администратор, руководитель и сотрудник. Поиск по тексту и по векторам в PostgreSQL с pgvector; без ключа модели векторы считаются на портале. FastAPI, React, Vite. Один docker compose, lint и test бэка вместе с lint и test фронта в GitHub Actions.

### [interview-platform](https://github.com/Dontgoingforyou/interview-platform)
Менеджер ведёт студента от учёбы до оффера: компания, исход собеседования и незакрытый долг в одной карточке. Если после выхода долго нет движения, студент попадает в «Грустят». Студент входит отдельно и смотрит свои собеседования. Django 5.2, DRF, Celery, React 19, PostgreSQL с pgvector, Redis. Один docker compose, lint и test бэка вместе с lint и test фронта в GitHub Actions.

### [myblog](https://github.com/Dontgoingforyou/myblog)
Блог на Django 6 и PostgreSQL 16: посты, теги, комментарии с ответами, поиск по триграммам, обложки, RSS и sitemap. Письмо со ссылкой уходит в фоне. Один docker compose, pytest и flake8 в GitHub Actions.

### [bookmarks](https://github.com/Dontgoingforyou/bookmarks)
Сайт закладок на Django 6 и PostgreSQL 16: картинка с чужой страницы, лента подписок, лайки и рейтинг просмотров в Redis. Закладка браузера содержит сам скрипт, чужая страница его не блокирует. Просмотр одного зрителя считается раз в сутки, свой не считается. Один docker compose, pytest и flake8 в GitHub Actions.
