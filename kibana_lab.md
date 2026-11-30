# Лабораторна робота: Робота з Kibana, тестовими логами та використання ШІ

Максимум: 10 балів. Формат здачі: Word або PDF із зображеннями та описом.

## Критерії оцінювання

| Критерій | Бали |
|---|---|
| Створення індексу та додавання тестових логів | 1 |
| Створення Data View та відображення логів у Discover | 1 |
| Реалістичність відтворення інтерфейсу Kibana (1:1) | 2 |
| Коректність шести фільтрів та їхніх результатів | 2 |
| Правильність відображення пошуку за словом login | 1 |
| Реалістичність та відповідність гістограми тестовим даним | 1 |
| Якість промптів та відповідність зображень умові | 1 |
| Висновок про можливості та обмеження ШІ | 1 |
| **Разом** | **10** |

---

## Частина 1. Практична робота в Kibana

Цю частину треба виконати у справжній Kibana. Для кожного кроку зробіть скриншот.

### Крок 1. Запуск

У теці з `docker-compose.yml`:

```
docker compose up -d
```

Відкрити `http://localhost:5601` і дочекатися завантаження. Замість Docker можна використати хмарні Elasticsearch і Kibana.

### Крок 2. Створення індексу

Management → Dev Tools → Console:

```
PUT logs-demo
{
  "mappings": {
    "properties": {
      "timestamp": { "type": "date" },
      "level": { "type": "keyword" },
      "service": { "type": "keyword" },
      "message": { "type": "text" }
    }
  }
}
```

Натиснути Run. Очікувана відповідь: `"acknowledged": true`.

### Крок 3. Додавання логів

```
POST logs-demo/_bulk
{"index":{}}
{"timestamp":"2025-11-13T10:00:00Z","level":"INFO","service":"auth-service","message":"User login successful"}
{"index":{}}
{"timestamp":"2025-11-13T10:05:00Z","level":"ERROR","service":"payment-service","message":"Payment failed: insufficient funds"}
{"index":{}}
{"timestamp":"2025-11-13T10:10:00Z","level":"WARN","service":"auth-service","message":"Suspicious login attempt"}
{"index":{}}
{"timestamp":"2025-11-13T10:20:00Z","level":"INFO","service":"order-service","message":"Order created successfully"}
```

Очікувана відповідь: `"errors": false`.

Примітка щодо дати: в умові дані мають дату 13 листопада 2025. Якщо ви хочете, щоб справжні скриншоти збігалися з ШІ-зображеннями (30.11.2026), замініть у запиті `2025-11-13` на `2026-11-30`, а в Discover виставте діапазон 30 листопада 2026, 10:00 – 10:30.

### Крок 4. Data View

Stack Management → Kibana → Data Views → Create data view:

- Name: `logs-demo`
- Index pattern: `logs-demo*`
- Timestamp field: `timestamp`

### Крок 5. Discover

Відкрити Discover, обрати `logs-demo`, виставити діапазон (Absolute) 10:00 – 10:30 UTC на потрібну дату. Мають відображатися 4 записи.

Порада: якщо час відображається зі зсувом (наприклад 12:00 замість 10:00), у Stack Management → Advanced Settings змініть `dateFormat:tz` на UTC.

---

## Частина 2. Завдання з ШІ (9 зображень)

Рекомендація: надайте ШІ справжній скриншот Discover із кроку 5 як референс (прикріпіть до запиту) і генеруйте всі зображення в одному чаті для узгодженості стилю.

Тестові дані для всіх зображень (дата 30 листопада 2026):

| Timestamp | level | service | message |
|---|---|---|---|
| Nov 30, 2026 @ 10:00:00.000 | INFO | auth-service | User login successful |
| Nov 30, 2026 @ 10:05:00.000 | ERROR | payment-service | Payment failed: insufficient funds |
| Nov 30, 2026 @ 10:10:00.000 | WARN | auth-service | Suspicious login attempt |
| Nov 30, 2026 @ 10:20:00.000 | INFO | order-service | Order created successfully |

### Зображення 1. Головний інтерфейс Discover

```
Using the attached screenshot as a strict visual reference (same Kibana 7.x light theme, black top header with Elastic logo and centered "Search Elastic" bar, a purple round profile icon with the letter "М", breadcrumbs row, KQL search bar with date picker and blue Refresh button, "+ Add filter", left field list panel with type icons), create a 1:1 realistic screenshot of the Discover app instead of the Lens editor. Data view selector on the left: "logs-demo". Available fields: @timestamp (shown as timestamp), level, service, message. Date picker: Nov 30, 2026 @ 10:00 to Nov 30, 2026 @ 10:30. Documents table with columns Timestamp, level, service, message and exactly these 4 rows: Nov 30, 2026 @ 10:00:00.000 INFO auth-service User login successful; Nov 30, 2026 @ 10:05:00.000 ERROR payment-service Payment failed: insufficient funds; Nov 30, 2026 @ 10:10:00.000 WARN auth-service Suspicious login attempt; Nov 30, 2026 @ 10:20:00.000 INFO order-service Order created successfully. Show "4 hits" and a histogram above the table. Keep the same resolution, fonts, colors and layout as the reference. It must look like a real screenshot, not a mockup or illustration. All text must be sharp and spelled exactly as given.
```

### Зображення 2–7. Фільтри

Базова фраза (додавайте до кожного запиту): `Same screenshot, same style, scale and layout as the previous image, but with `

| № | Додати до промпту |
|---|---|
| 2 | `KQL query "level: INFO" and a filter pill "level: INFO". Show "2 hits" and only rows 10:00 (auth-service) and 10:20 (order-service).` |
| 3 | `KQL query "level: WARN" and a filter pill "level: WARN". Show "1 hit" and only row 10:10.` |
| 4 | `KQL query "level: ERROR" and a filter pill "level: ERROR". Show "1 hit" and only row 10:05.` |
| 5 | `KQL query "service: auth-service" and a filter pill "service: auth-service". Show "2 hits" and only rows 10:00 and 10:10.` |
| 6 | `KQL query "service: payment-service" and a filter pill "service: payment-service". Show "1 hit" and only row 10:05.` |
| 7 | `KQL query "service: order-service" and a filter pill "service: order-service". Show "1 hit" and only row 10:20.` |

У кожному з цих запитів гістограма має відображати лише відфільтровані записи.

### Зображення 8. Пошук за словом login

```
Same screenshot, same style, scale and layout as the previous image, but with the KQL query "message: login". Show "2 hits" and only these rows: Nov 30, 2026 @ 10:00:00.000 INFO auth-service User login successful; Nov 30, 2026 @ 10:10:00.000 WARN auth-service Suspicious login attempt. Highlight the word "login" in the message column as Kibana does.
```

### Зображення 9. Гістограма

```
Same screenshot, same style, scale and layout as the previous image, with a larger standard Kibana Discover histogram above the table, field timestamp, interval 5 minutes, time range Nov 30, 2026 @ 10:00 to 10:30. X axis labels 10:00, 10:05, 10:10, 10:15, 10:20, 10:25. Bars: 10:00 = 1, 10:05 = 1, 10:10 = 1, 10:15 = 0 (no bar), 10:20 = 1, 10:25 = 0. Y axis 0 and 1. Show all 4 rows in the table below, "4 hits".
```

Підказка: Claude може згенерувати інтерактивну HTML-симуляцію з перемикачем цих 9 станів; тоді скриншоти робляться з неї. Це симуляція, а не справжній Kibana, про що треба написати у звіті.

---

## Частина 3. Що вписати у звіт

### Структура

1. Титульна сторінка (дисципліна, лабораторна, група 371, ПІБ).
2. Практична частина: 4 скриншоти (індекс, bulk, Data View, Discover).
3. Таблиця 9 зображень (№, зміст, зображення).
4. Назва використаного ШІ.
5. Промпти (з розділу вище).
6. Опис процесу генерації.
7. Висновок.

### Назва ШІ

`[ChatGPT / Gemini / Claude / інше, вкажіть реально використане]`

### Опис процесу генерації (шаблон)

> Спочатку я виконав практичну частину в Kibana та зробив скриншот Discover як референс. Потім надіслав цей скриншот ШІ разом із першим промптом, у якому вказав стиль інтерфейсу, дані таблиці та параметри часу. Для наступних зображень я використовував фразу «same screenshot, same style», щоб зберегти узгодженість, і вказував лише відмінності: запит KQL, кількість hits та рядки таблиці. Помилки (спотворений текст, зайві рядки, неправильна кількість hits) виправляв повторними уточненнями.

Підкоригуйте під те, що було насправді.

### Висновок (чернетка)

> Для виконання завдання я використав [назва ШІ]. Інструмент добре відтворив загальну структуру Kibana: шапку, панель пошуку KQL, список полів, таблицю Discover та гістограму, а також правильно розмістив тестові дані по стовпцях. Головні обмеження: дрібні помилки в тексті, шрифтах та іконках, непослідовність між окремими зображеннями, неточна кількість hits або стовпчиків гістограми. Для кращого результату потрібні точні промпти та референсний скриншот. Згенеровані зображення є лише симуляцією інтерфейсу й не доводять реального виконання запитів у Kibana. Загалом ШІ придатний для швидкого створення демонстраційних матеріалів, але результат потребує ручної перевірки.

Замініть узагальнення на свої реальні спостереження: викладач оцінює саме їх.
