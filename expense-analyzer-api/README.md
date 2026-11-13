# Expense Analyzer — JSON API (backend для мобильного приложения)

## Запуск

```bash
pip install -r requirements.txt
python api.py
```

Сервер поднимется на `http://0.0.0.0:5000` — доступен и с компьютера
(`127.0.0.1:5000`), и с телефона в той же Wi-Fi сети по IP компьютера.

**Как узнать IP компьютера в локальной сети:**
- Windows: `ipconfig` → строка "IPv4-адрес"
- macOS/Linux: `ifconfig` или `ip addr` → обычно `192.168.х.х`

## Эндпоинты

### `GET /api/health`
Проверка, что сервер жив.
```json
{"status": "ok"}
```

### `POST /api/analyze-transactions`
Основной эндпоинт — принимает список трат, введённых вручную в приложении
(JSON, не файл).

Тело запроса:
```json
{
  "transactions": [
    {"date": "2026-09-01", "description": "Pyaterochka", "amount": 1250.50},
    {"date": "2026-09-05", "description": "Uber", "amount": 340.00}
  ]
}
```

Пример через curl:
```bash
curl -X POST -H "Content-Type: application/json" -d '{
  "transactions": [
    {"date": "2026-09-01", "description": "Pyaterochka", "amount": 1250.50}
  ]
}' http://127.0.0.1:5000/api/analyze-transactions
```

Ответ (одинаковый формат для обоих эндпоинтов анализа):
```json
{
  "total": 1590.5,
  "by_category": [
    {"category": "Groceries", "amount": 1250.5},
    {"category": "Transport", "amount": 340.0}
  ],
  "by_week": [
    {"week": 36, "amount": 1590.5}
  ],
  "top_transactions": [
    {"date": "2026-09-01", "description": "Pyaterochka", "amount": 1250.5, "category": "Groceries"}
  ]
}
```

### `POST /api/analyze` (оставлен для совместимости)
Старый способ — загрузка CSV/Excel файла (`multipart/form-data`, поле
`statement`). Приложение теперь им не пользуется, но эндпоинт работает,
если понадобится в будущем.

Ошибки возвращаются в JSON с соответствующим HTTP-кодом:
- `400` — некорректные данные (пустой список, не хватает полей)
- `422` — не удалось проанализировать (например, неверный формат даты)

## Категоризация Skynet

`skynet_categorizer.py` загружает серверный `model.joblib` при первом обращении. Модель получает только описание расхода. Она применяет одинаковую нормализацию при обучении и предсказании, включая транслитерацию кириллицы и снятие словацкой диакритики. Например, `Lidl` и `ЛИДЛ` дают одинаковый ответ.

- `GET /api/categories` возвращает категории из артефакта модели.
- В ответах анализа и разбора свободного текста `category_source` равен `ml` при принятом прогнозе и `ml_low_confidence` при ответе «Не уверен / Прочее». `category_confidence` содержит вероятность наиболее вероятной категории.
- Для однозначного сокращения известного продавца `category_source` равен `merchant_prefix`. Значение `category_confidence: 1.0` в этом случае означает однозначное совпадение в справочнике.
- Мобильный экран сейчас использует `src/localAnalyzer.js`. Серверную модель можно проверить через Flask API. Для её использования в мобильном приложении потребуется подключить клиент к API.

### Категории

В модели 24 категории. `Zdravie` включает медицину, клиники и аптеки. `Krasa` включает салоны, уход, косметику и парфюмерию. `Drogeria` используется для обычных дрогери и бытовой химии. `Online sluzby` объединяет стриминг, цифровые подписки и онлайн-сервисы. Для физических товаров, купленных на маркетплейсах, остаётся `Online nakupovanie`.

При импорте старых исправлений `Lekaren` преобразуется в `Zdravie`, `Zdravie a krasa` — в `Krasa`, а `Streaming a online sluzby` — в `Online sluzby`. Если старая метка после преобразования противоречит текущей разметке, запись появляется в аудите конфликтов.

### `POST /api/feedback`

Принимает JSON с полями `description` и `category`, например `{"description":"Kaufland Košice","category":"Potraviny"}`. Сервер дописывает исправление в `corrections.csv`. Для обучения передай отдельный снимок этого файла. Проверка категорий и конфликтов выполняется при импорте.

### Аудит и обучение из корня репозитория

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r .\expense-analyzer-api\requirements.txt
.\.venv\Scripts\python.exe -X utf8 .\expense-analyzer-api\train.py --audit-only
.\.venv\Scripts\python.exe -X utf8 .\expense-analyzer-api\train.py --run-dir .\skynet\private\candidate
```

По умолчанию используется `skynet/sample_data_sk.csv`. Аудит сохраняется в `skynet/private/audit/`. Полный прогон сохраняет в указанную папку кандидата `model.joblib`, параметры и метрики в `report.json`, конфликты и статистику входов в `audit.json`, подготовленные примеры с источником, группой и разбиением в `training_data.csv`. Папка `skynet/private/` исключена из Git.

Для следующего прогона укажи локальные размеченные файлы и снимок журнала, которые есть в наличии. Новый каталог позволяет сравнить прогоны.

```powershell
.\.venv\Scripts\python.exe -X utf8 .\expense-analyzer-api\train.py --run-dir .\skynet\private\run-02 --labelled .\skynet\private\labelled.csv --corrections .\skynet\private\feedback-snapshot.csv
```

- Размеченные CSV и снимок исправлений должны содержать заголовок и поля `text,category`. Дополнительные поля `amount` и `corrected_at` допустимы. Используй UTF‑8 с BOM или без него и категории из исходного CSV.
- Поле `variant_of` в размеченном CSV позволяет указать полное описание из входных данных, чтобы варианты попадали в одну группу при проверке модели.
- В `audit.json` есть список конфликтующих описаний. После ручной проверки их можно вернуть в обучение через `--resolved-conflicts` и CSV `text,category` с выбранной категорией. Исходная база и журнал сохраняются без изменений.
- Встроенный `skynet/merchant_aliases.csv` задаёт проверяемые группы известных мерчантов. Для новых данных можно передать `--merchant-aliases` с CSV `text,merchant`. Используй тот же идентификатор для вариантов одного продавца. Группы проверяются на пересечение между частями обучения, калибровки и оценки. Нераспознанные варианты одного бренда могут остаться раздельными, поэтому для оценки новых мерчантов отчёт выделяет срез по заданным алиасам.
- `skynet/train.py` передаёт аргументы основному скрипту. Позиционные аргументы `BASE_CSV CANDIDATE_JOBLIB` поддерживаются. Команда `merge_corrections.py BASE_CSV CORRECTIONS_CSV` теперь создаёт только аудит и подготовленный CSV. Для обучения с исправлениями используй `train.py --corrections`.

### Локальная проверка и возврат к действующей модели

```powershell
$env:SKYNET_MODEL_PATH = (Resolve-Path .\skynet\private\merchant-prefixes\model.joblib).Path
.\.venv\Scripts\python.exe -X utf8 .\expense-analyzer-api\api.py
```

После остановки сервера сбрось переменную и запусти сервер повторно. По умолчанию он загружает `expense-analyzer-api/model.joblib`.

```powershell
Remove-Item Env:SKYNET_MODEL_PATH -ErrorAction SilentlyContinue
.\.venv\Scripts\python.exe -X utf8 .\expense-analyzer-api\api.py
```

Действующая модель с 24 категориями обучена в среде из `requirements.txt`. Чтобы воспроизвести этот артефакт в отдельном каталоге, запусти

```powershell
.\.venv\Scripts\python.exe -X utf8 .\expense-analyzer-api\train.py --run-dir .\skynet\private\merchant-prefixes --refit-all
```

`--refit-all` обучает выбранную конфигурацию на всех проверенных строках после расчёта метрик. В отчёте тестовые метрики относятся к модели, обученной без тестовых групп.

При обучении из размеченных названий продавцов строится справочник начальных фрагментов длиной от четырёх символов. Для `Kauf` и `кауф` он находит `Kaufland` и возвращает `Potraviny`. Фрагмент `Amaz` подходит к покупкам на Amazon и к онлайн-сервисам, поэтому возвращается «Не уверен / Прочее». Для продавца, которого ещё нет в базе, добавь полное название и категорию в размеченный CSV и укажи этого продавца в CSV алиасов. Начальные фрагменты будут построены при обучении. Метрики в отчёте относятся к ML-классификатору, а количество автоматически построенных фрагментов указано отдельно.

Проверка импорта и моделей после обучения

```powershell
Push-Location .\expense-analyzer-api
..\.venv\Scripts\python.exe -X utf8 -m unittest discover -s tests -v
Pop-Location
```

## АИ-ассистент: ввод трат свободным текстом

`ai_assistant.py` — понимает обычный человеческий текст и сам достаёт из него
дату, сумму, валюту, описание и категорию.

### `POST /api/parse-expense`

```bash
curl -X POST -H "Content-Type: application/json" -d '{
  "text": "потратил 20 евро на кофе вчера"
}' http://127.0.0.1:5000/api/parse-expense
```

Ответ:
```json
{
  "date": "2026-09-16",
  "description": "кофе",
  "amount": 20.0,
  "currency": "EUR",
  "category": "Dining",
  "category_source": "ml",
  "category_confidence": 0.43
}
```

Понимает русский, словацкий и английский вперемешку:
- "потратил 20 евро на кофе вчера"
- "minul som 15€ na taxi"
- "spent $8.50 on lunch today"
- "Kaufland 45.30 2026-09-01" (можно и как обычная запись)

Сумма, валюта, дата и описание извлекаются по правилам. Дату можно ввести явно в формате ГГГГ-ММ-ДД или словами вроде «вчера», `včera` и `yesterday`. Если дата отсутствует, используется текущая. Модель Skynet получает извлечённое описание и определяет категорию.

Если в тексте не нашлась сумма — вернётся ошибка `422` с тем, что удалось
разобрать (`"partial"`), чтобы приложение могло попросить уточнить сумму,
не теряя остальное.
