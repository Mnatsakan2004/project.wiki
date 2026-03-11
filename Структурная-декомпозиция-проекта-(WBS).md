# 📚 BookShelf Tracker
## Task Backlog (Spiral Development Model)

Проект разрабатывается по спиральной модели.  
Каждая итерация включает анализ требований, проектирование, разработку и тестирование.

---

## График распределения меток и мейлстоунов
![alt](https://github.com/Mnatsakan2004/project/blob/master/chart.png)

# Task Estimation Model

## Priority

| Priority | Description |
|--------|-------------|
| P0 | Критически важная задача для функционирования системы |
| P1 | Важная функциональность |
| P2 | Дополнительная функциональность или улучшения |

---

## Size

| Size | Description |
|----|-------------|
| S | Простая задача |
| M | Средняя сложность |
| L | Сложная задача |

---

## Estimate

Estimate показывает **примерное время выполнения задачи**.

Оценка формируется на основе:

- сложности реализации
- объёма кода
- необходимости тестирования
- интеграции с другими компонентами

| Size | Estimate |
|----|-----------|
| S | 1–2 дня |
| M | 3–5 дней |
| L | 6–10 дней |

Estimate включает:

- разработку
- тестирование
- исправление ошибок
- интеграцию

---

# 🔵 Milestone: Architecture
📅 10.03.2026 – 20.03.2026

---

## TASK 1 — Project Requirements Analysis

### Goal
Определить функциональные и нефункциональные требования системы.

### Expected Results
- сформирован список требований
- описаны пользовательские сценарии
- создан документ требований

### Acceptance Criteria
- документ требований добавлен в репозиторий
- определены ключевые функции системы
- требования согласованы

Priority: **P0**  
Size: **M**  
Estimate: **4 days**

Start Date: **10.03.2026**  
End Date: **13.03.2026**

---

## TASK 2 — System Architecture Design

### Goal
Разработать архитектуру приложения.

### Expected Results
- определены основные компоненты системы
- выбраны технологии
- создана архитектурная схема

### Acceptance Criteria
- архитектурная диаграмма создана
- описаны взаимодействия компонентов

Priority: **P0**  
Size: **L**  
Estimate: **7 days**

Start Date: **11.03.2026**  
End Date: **17.03.2026**

Depends on: TASK 1

---

## TASK 3 — Database Design

### Goal
Разработать структуру базы данных.

### Expected Results
Созданы таблицы:

- Users
- Books
- UserBooks
- Reviews
- Tags
- BookTags

### Acceptance Criteria
- схема базы данных создана
- определены связи между таблицами

Priority: **P0**  
Size: **M**  
Estimate: **4 days**

Start Date: **14.03.2026**  
End Date: **18.03.2026**

Depends on: TASK 2

---

## TASK 4 — REST API Specification

### Goal
Определить структуру REST API.

### Expected Results
Список endpoints для взаимодействия frontend и backend.

### Acceptance Criteria
- описаны endpoints
- определены параметры запросов
- определены ответы API

Priority: **P0**  
Size: **M**  
Estimate: **4 days**

Start Date: **15.03.2026**  
End Date: **20.03.2026**

Depends on: TASK 2

---

# 🟢 Milestone: MVP
📅 21.03.2026 – 30.04.2026

---

## TASK 5 — User Registration and Authentication

### Goal
Реализовать регистрацию и авторизацию пользователей.

### Expected Results
Пользователь может создать аккаунт и войти в систему.

### Acceptance Criteria
- регистрация работает
- авторизация работает
- API защищён JWT

Priority: **P0**  
Size: **M**  
Estimate: **5 days**

Start Date: **21.03.2026**  
End Date: **26.03.2026**

---

## TASK 6 — User Profile

### Goal
Создать профиль пользователя.

### Expected Results
Пользователь может просматривать информацию о себе и свои книги.

### Acceptance Criteria
- профиль пользователя отображается
- данные пользователя загружаются из базы

Priority: **P1**  
Size: **S**  
Estimate: **2 days**

Start Date: **27.03.2026**  
End Date: **29.03.2026**

Depends on: TASK 5

---

## TASK 7 — Manual Book Adding

### Goal
Добавление книг вручную.

### Expected Results
Пользователь может добавить книгу с основной информацией.

### Acceptance Criteria
- книга сохраняется в базе
- книга отображается на полке

Priority: **P0**  
Size: **M**  
Estimate: **4 days**

Start Date: **30.03.2026**  
End Date: **03.04.2026**

---

## TASK 8 — Virtual Bookshelf

### Goal
Создать виртуальную книжную полку пользователя.

### Expected Results
Отображается список книг пользователя.

### Acceptance Criteria
- книги отображаются
- доступна сортировка

Priority: **P1**  
Size: **M**  
Estimate: **4 days**

Start Date: **04.04.2026**  
End Date: **08.04.2026**

Depends on: TASK 7

---

## TASK 9 — Reading Progress Tracking

### Goal
Реализовать отслеживание прогресса чтения.

### Expected Results
Пользователь может обновлять прогресс книги.

### Acceptance Criteria
- прогресс сохраняется
- отображается процент прочитанного

Priority: **P1**  
Size: **M**  
Estimate: **4 days**

Start Date: **09.04.2026**  
End Date: **13.04.2026**

Depends on: TASK 7

---

# 🟡 Milestone: Release 1.0
📅 01.05.2026 – 25.05.2026

---

## TASK 10 — Google Books API Integration

### Goal
Интегрировать Google Books API.

### Expected Results
Автоматическое получение информации о книгах.

### Acceptance Criteria
- API возвращает данные
- данные сохраняются в базе

Priority: **P1**  
Size: **L**  
Estimate: **7 days**

Start Date: **01.05.2026**  
End Date: **08.05.2026**

---

## TASK 11 — Book Search

### Goal
Добавить поиск книг.

### Expected Results
Пользователь может искать книги по названию или автору.

### Acceptance Criteria
- поиск работает
- результаты отображаются

Priority: **P1**  
Size: **M**  
Estimate: **3 days**

Start Date: **09.05.2026**  
End Date: **12.05.2026**

---

## TASK 12 — Barcode Scanner

### Goal
Добавить возможность сканирования штрих-кода книги.

### Expected Results
Книга автоматически добавляется после сканирования.

### Acceptance Criteria
- камера работает
- ISBN распознаётся

Priority: **P1**  
Size: **L**  
Estimate: **7 days**

Start Date: **13.05.2026**  
End Date: **20.05.2026**

---

## TASK 13 — Tags System

### Goal
Создать систему тегов.

### Expected Results
Пользователь может добавлять теги к книгам.

### Acceptance Criteria
- теги сохраняются
- фильтрация по тегам работает

Priority: **P2**  
Size: **M**  
Estimate: **4 days**

Start Date: **21.05.2026**  
End Date: **24.05.2026**

---

## TASK 14 — Reviews System

### Goal
Добавить рецензии на книги.

### Expected Results
Пользователь может писать отзывы и ставить рейтинг.

### Acceptance Criteria
- рецензии сохраняются
- рейтинг отображается

Priority: **P2**  
Size: **M**  
Estimate: **4 days**

Start Date: **22.05.2026**  
End Date: **26.05.2026**

---

# 🔴 Milestone: Release 2.0
📅 26.05.2026 – 10.06.2026

---

## TASK 15 — Recommendation System

### Goal
Разработать систему рекомендаций книг.

### Expected Results
Пользователь получает рекомендации.

### Acceptance Criteria
- рекомендации отображаются
- алгоритм использует теги и историю чтения

Priority: **P2**  
Size: **L**  
Estimate: **8 days**

Start Date: **27.05.2026**  
End Date: **05.06.2026**

---

## TASK 16 — Reading Statistics

### Goal
Добавить статистику чтения.

### Expected Results
Пользователь видит аналитику своей активности.

### Acceptance Criteria
- отображается количество прочитанных книг
- отображается количество страниц

Priority: **P2**  
Size: **M**  
Estimate: **4 days**

Start Date: **01.06.2026**  
End Date: **05.06.2026**

---

## TASK 17 — UI/UX Improvements

### Goal
Улучшить интерфейс приложения.

### Expected Results
Приложение становится удобнее и современнее.

### Acceptance Criteria
- улучшена навигация
- улучшен дизайн полки

Priority: **P2**  
Size: **M**  
Estimate: **4 days**

Start Date: **03.06.2026**  
End Date: **08.06.2026**