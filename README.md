### Привет! Я Андрей, Java Backend разработчик.

Пишу на Java/Spring Boot. В прошлом — Flutter. 
Понимаю, как устроен фронт, поэтому проектирую API, которые не приходится переделывать.

### 🚀 Мои главные проекты

**[tickets-module](https://github.com/SokolovAndr/tickets-module)** — многомодульный Spring Boot сервис для продажи билетов.
**Стек:** Java 17, Spring Boot 3, Spring Security (JWT + Session), PostgreSQL, Redis, Docker, Testcontainers, OpenAPI, Hexagonal Architecture, **Apache Kafka (Event-Driven)**.
**Что внутри:** 6 Maven-модулей, чистый домен без зависимостей от Spring, две цепочки Security, кэширование через Redis, метрики Prometheus + Grafana, покрытие JaCoCo + SonarCloud. Выступает в роли **Продюсера** (отправляет события в Kafka при покупке/отмене/возврате заказа).

**[tickets-module-consumer](https://github.com/SokolovAndr/tickets-module-consumer)** — независимый микросервис (Consumer) для асинхронной обработки событий.
**Стек:** Java 17, Spring Boot 3, **Apache Kafka**, PostgreSQL, Docker, Liquibase, MapStruct.
**Что внутри:** Читает сообщения из топика `order-events-topic`, обрабатывает их и сохраняет в отдельную БД аудита. Реализован по **Гексагональной архитектуре** (чистый домен, порты и адаптеры). 

### 📈 Статистика активности

![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=SokolovAndr)

[![Telegram](https://img.shields.io/badge/-Telegram-blue?logo=telegram&logoColor=white)](https://t.me/Sokolovand1993)
[![Email](https://img.shields.io/badge/-Email-red?logo=gmail&logoColor=white)](mailto:korch45@yandex.ru)
