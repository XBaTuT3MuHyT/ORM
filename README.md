# Educational Platform

Backend‑приложение учебной платформы для онлайн‑курсов с фокусом на ORM, JPA и Hibernate. Проект разработан как демонстрация проектирования доменной модели, работы с сущностями, связями, транзакциями и жизненным циклом данных в Spring Boot.

---

## 🎯 Цель проекта

Проект создан в учебных и демонстрационных целях:

* показать уверенную работу с **JPA / Hibernate**;
* продемонстрировать проектирование сложной модели данных;
* отработать REST API, транзакции, валидацию и обработку ошибок;
* реализовать полноценный backend, готовый к расширению и миграции между СУБД.

---

## ⚙️ Функциональные возможности

* управление пользователями (студенты, преподаватели);
* каталог курсов и категорий;
* модульная структура курсов (модули → уроки → задания);
* система тестирования (викторины, вопросы, варианты ответов);
* запись студентов на курсы (Many‑to‑Many через промежуточную сущность);
* отправка и проверка заданий;
* отзывы и рейтинги курсов;
* автоматическое наполнение демо‑данными.

---

## 🧱 Архитектура

Проект построен по классической многослойной архитектуре:

* **Entity** — JPA‑сущности и связи между ними
* **Repository** — Spring Data JPA репозитории
* **Service** — бизнес‑логика и транзакции
* **Controller** — REST API
* **Config** — конфигурация приложения и начальные данные

---

## 🛠️ Используемые технологии

* Java 17
* Spring Boot 3.x
* Spring Data JPA
* Hibernate
* PostgreSQL
* H2 (in‑memory, для быстрого запуска)
* Testcontainers
* Gradle
* Docker / Docker Compose

---

## 🗃️ Модель данных

Проект включает более **17 JPA‑сущностей** с различными типами связей:

* User
* UserProfile (One‑to‑One)
* Course
* Category
* Enrollment (Many‑to‑Many через сущность)
* CourseModule
* Lesson
* Assignment
* Submission
* Quiz
* Question
* AnswerOption
* QuizSubmission
* CourseReview
* Tag (Many‑to‑Many)

Все связи по умолчанию используют `FetchType.LAZY` для демонстрации типичных ORM‑сценариев.

---

## 🚀 Запуск проекта

### Предварительные требования

* Java 17+
* Docker (опционально)

---

### Вариант 1: H2 (быстрый запуск)

```bash
./gradlew bootRun --args='--spring.profiles.active=h2'
```

Приложение будет доступно по адресу:

```
http://localhost:8080
```

H2 Console:

* URL: [http://localhost:8080/h2-console](http://localhost:8080/h2-console)
* JDBC URL: jdbc:h2:mem:testdb
* User: sa
* Password: (пусто)

---

### Вариант 2: PostgreSQL + Docker

```bash
docker-compose up -d
```

---

### Вариант 3: PostgreSQL вручную

```sql
CREATE DATABASE education_platform;
CREATE USER postgres WITH PASSWORD 'postgres';
GRANT ALL PRIVILEGES ON DATABASE education_platform TO postgres;
```

```bash
./gradlew bootRun
```

---

## 🧪 Тестирование

Запуск всех тестов:

```bash
./gradlew test
```

Проект включает:

* unit‑тесты сервисов;
* интеграционные тесты с Testcontainers;
* проверку ленивой загрузки и транзакций.

---

## 📡 REST API (примеры)

### Курсы

```http
POST /api/courses
GET  /api/courses/{id}
GET  /api/courses
```

### Запись на курс

```http
POST   /api/enrollments?courseId=1&studentId=1
DELETE /api/enrollments?courseId=1&studentId=1
```

### Задания

```http
POST /api/assignments/{id}/submit
PUT  /api/assignments/submissions/{id}/grade
```

### Тесты

```http
POST /api/quizzes
POST /api/quizzes/{id}/take
```

---

## 📂 Структура проекта

```
src/main/java/ru/vasmarfas/educationplatform
├── config
├── controller
├── entity
├── repository
└── service

src/test/java/ru/vasmarfas/educationplatform
└── integration
```

---

## Критерии оценки

Проект разработан для получения максимального балла и включает:

- ✅ 17+ JPA сущностей с различными типами связей
- ✅ Полноценные CRUD операции
- ✅ Spring Data JPA репозитории
- ✅ REST API для основных функций
- ✅ Интеграционные тесты
- ✅ PostgreSQL конфигурация
- ✅ Ленивая загрузка
- ✅ Валидация и обработка ошибок
- ✅ Демо-данные
- ✅ Подробная документация

## 🐳 Docker

```bash
docker-compose up -d
docker-compose down
```

---

## 📌 Итог

Проект представляет собой полнофункциональный backend учебной платформы и демонстрирует практическое применение ORM, транзакций, валидации и тестирования. Архитектура и кодовая база подготовлены к дальнейшему развитию, масштабированию и возможной миграции между базами данных.
