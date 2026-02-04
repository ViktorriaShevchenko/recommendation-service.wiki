## Базовый URL

http://localhost:8080

## Основные эндпоинты    
**1. Получение рекомендаций**
    
GET /recommendation/{userId}

**Параметры:**

userId (path, required) - UUID пользователя

Пример ответа:

json
{
  "user_id": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": [
    {
      "id": "147f6a0f-3b91-413b-ab99-87f081d60d5a",
      "name": "Invest 500",
      "text": "Откройте свой путь к успеху с индивидуальным инвестиционным счетом..."
    }
  ]
}

**2. Управление динамическими правилами**

Создание правила:

POST /rule

Content-Type: application/json

json
{
  "product_name": "Новый кредит",
  "product_id": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "product_text": "Описание нового кредитного продукта...",
  "rule": [
    {
      "query": "USER_OF",
      "arguments": ["DEBIT"],
      "negate": false
    }
  ]
}

Получение всех правил:

GET /rule

Удаление правила:

DELETE /rule/{productId}

**3. Статистика правил**    
    
GET /rule/stats

Пример ответа:

json
{
  "stats": [
    {
      "rule_id": "147f6a0f-3b91-413b-ab99-87f081d60d5a",
      "count": 15
    }
  ]
}

**4. Управление кэшами**    

POST /management/clear-caches

Пример ответа:

json
{
  "success": true,
  "message": "All caches cleared successfully"
}

**5. Информация о сборке**

GET /management/info

**6. Telegram Bot API**

Команды в Telegram:

/start - приветствие и инструкции

/recommend username - получение рекомендаций для пользователя

