# JS скрипты для Postman 

Базовые Pre-скрипты
+ [Установка переменных окружения](#установка-переменных-окружения)
+ [Генерация временных данных](#генерация-временных-данных)
+ [Авторизация с Bearer Token](#авторизация-с-bearer-token)
+ [Базовая авторизация](#базовая-авторизация)

Базовые Post-скрипты
+ [Проверка статус-кода](#проверка-статус-кода)
+ [Проверка тела ответа JSON](#проверка-тела-ответа-json)
+ [Проверка заголовков](#проверка-заголовков)
+ [Парсинг HTML и проверка элементов](#парсинг-html-и-проверка-элементов)
+ [Извлечение данных из ответа](#извлечение-данных-из-ответа)
+ [Валидация схем](#валидация-схем)

   
Работа с OAuth 2.0
+ [Получение токена](#получение-токена)
+ [Обновление токена](#обновление-токена)

Генераторы персональных и платежных данных на JavaScript
+ [СНИЛС](#снилс)
+ [ИНН (физического лица)](#инн-физического-лица)
+ [ИНН (юридического лица)](#инн-юридического-лица)
+ [КПП](#кпп)
+ [ОГРН (физического лица/ИП)](#огрн-физического-лицаип)
+ [ОГРН (юридического лица)](#огрн-юридического-лица)
+ [БИК](#бик)
+ [Номер банковской карты](#номер-банковской-карты)
+ [Расчетный счет](#расчетный-счет)

## Базовые Pre-скрипты
### Установка переменных окружения
```javascript
// Установка базовых переменных
pm.environment.set("base_url", "https://api.example.com");
pm.environment.set("api_version", "v1");

// Генерация временного email
const randomEmail = `testuser+${Math.floor(Math.random() * 10000)}@example.com`;
pm.environment.set("random_email", randomEmail);
```
[Оглавление](#js-скрипты-для-postman)

### Генерация временных данных
```javascript
// Генерация случайной строки
function generateRandomString(length) {
    let result = '';
    const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
    for (let i = 0; i < length; i++) {
        result += chars.charAt(Math.floor(Math.random() * chars.length));
    }
    return result;
}

pm.environment.set("random_string", generateRandomString(10));
```
[Оглавление](#js-скрипты-для-postman)

### Авторизация с Bearer Token
```javascript
// Установка Bearer Token из переменной окружения
const token = pm.environment.get("auth_token");
if (token) {
    pm.request.headers.add({
        key: "Authorization",
        value: `Bearer ${token}`
    });
} else {
    console.log("Auth token not found");
}
```
[Оглавление](#js-скрипты-для-postman)

### Базовая авторизация
```javascript
// Basic Auth
const username = pm.environment.get("username");
const password = pm.environment.get("password");

if (username && password) {
    const base64Credentials = btoa(`${username}:${password}`);
    pm.request.headers.add({
        key: "Authorization",
        value: `Basic ${base64Credentials}`
    });
}
```
[Оглавление](#js-скрипты-для-postman)

## Базовые Post-скрипты

### Проверка статус-кода
```javascript
// Проверка что статус код 200
pm.test("Status code is 200", function() {
    pm.response.to.have.status(200);
});

// Проверка на диапазон статус кодов
pm.test("Successful POST request", function() {
    pm.expect(pm.response.code).to.be.oneOf([201, 202]);
});
```
[Оглавление](#js-скрипты-для-postman)

### Проверка тела ответа JSON
```javascript
// Проверка структуры JSON ответа
pm.test("Response has correct structure", function() {
    const response = pm.response.json();
    pm.expect(response).to.have.property("data");
    pm.expect(response.data).to.be.an("array");
});

// Проверка конкретных значений
pm.test("Check specific values", function() {
    const response = pm.response.json();
    pm.expect(response.user.name).to.eql("John Doe");
    pm.expect(response.user.age).to.be.a("number");
});
```
[Оглавление](#js-скрипты-для-postman)

### Проверка заголовков
```javascript
pm.test("Content-Type header is present", function() {
    pm.response.to.have.header("Content-Type");
});

pm.test("Content-Type is application/json", function() {
    pm.expect(pm.response.headers.get("Content-Type")).to.include("application/json");
});
```
[Оглавление](#js-скрипты-для-postman)

### Парсинг HTML и проверка элементов
```javascript
pm.test("HTML contains required elements", function() {
    const $ = cheerio.load(pm.response.text());
    pm.expect($("title").text()).to.include("Welcome");
    pm.expect($("form#login").length).to.eql(1);
    pm.expect($("input[name='email']").length).to.eql(1);
});
```
[Оглавление](#js-скрипты-для-postman)

### Извлечение данных из ответа
```javascript
// Сохранение токена из ответа
const response = pm.response.json();
if (response.token) {
    pm.environment.set("auth_token", response.token);
    console.log("Token saved to environment");
}

// Сохранение ID созданного ресурса
if (response.id) {
    pm.environment.set("created_resource_id", response.id);
}
```

[Оглавление](#js-скрипты-для-postman)

### Валидация схем
#### Базовый вариант с tv4 (встроенная библиотека)

```javascript
// Пример проверки JSON-схемы с использованием tv4 (встроен в Postman)
pm.test("Response matches JSON schema", function() {
    const response = pm.response.json();
    const schema = {
        "type": "object",
        "properties": {
            "id": {
                "type": "number"
            },
            "name": {
                "type": "string"
            },
            "email": {
                "type": "string",
                "format": "email"
            },
            "created_at": {
                "type": "string",
                "format": "date-time"
            },
            "is_active": {
                "type": "boolean"
            }
        },
        "required": ["id", "name", "email"]
    };
    
    const validationResult = tv4.validate(response, schema);
    
    if (!validationResult) {
        console.log("Validation errors:", tv4.error);
    }
    
    pm.expect(validationResult).to.be.true;
});
```

#### Вариант с Ajv (более современный)

```javascript
// Загрузка библиотеки Ajv (более мощная валидация)
const Ajv = require('ajv');
pm.sendRequest('https://cdnjs.cloudflare.com/ajax/libs/ajv/8.11.0/ajv.min.js', function(err, res) {
    if (err) {
        console.error('Failed to load Ajv', err);
        return;
    }
    
    eval(res.text()); // Загружаем Ajv в контекст
    
    const ajv = new Ajv();
    const response = pm.response.json();
    
    const schema = {
        "$schema": "http://json-schema.org/draft-07/schema#",
        "type": "object",
        "properties": {
            "data": {
                "type": "array",
                "items": {
                    "type": "object",
                    "properties": {
                        "id": { "type": "integer" },
                        "title": { "type": "string" },
                        "price": { 
                            "type": "number",
                            "minimum": 0
                        },
                        "tags": {
                            "type": "array",
                            "items": { "type": "string" },
                            "minItems": 1,
                            "uniqueItems": true
                        }
                    },
                    "required": ["id", "title", "price"]
                }
            },
            "meta": {
                "type": "object",
                "properties": {
                    "total": { "type": "integer" },
                    "page": { "type": "integer" },
                    "per_page": { "type": "integer" }
                },
                "required": ["total", "page"]
            }
        },
        "required": ["data"]
    };
    
    const validate = ajv.compile(schema);
    const valid = validate(response);
    
    if (!valid) {
        console.log("Validation errors:", validate.errors);
    }
    
    pm.expect(valid).to.be.true;
});
```

#### Динамическая загрузка схемы из переменной

```javascript
// Проверка схемы, загруженной из переменной окружения
pm.test("Response matches schema from environment", function() {
    const schemaString = pm.environment.get("response_schema");
    if (!schemaString) {
        throw new Error("Schema not found in environment variables");
    }
    
    const schema = JSON.parse(schemaString);
    const response = pm.response.json();
    
    const validationResult = tv4.validate(response, schema);
    
    if (!validationResult) {
        console.log("Validation errors:", tv4.error);
        pm.expect.fail(`Schema validation failed: ${tv4.error.message}`);
    }
    
    pm.expect(validationResult).to.be.true;
});
```

#### Проверка массива элементов

```javascript
// Проверка массива элементов на соответствие схеме
pm.test("All array items match schema", function() {
    const response = pm.response.json();
    pm.expect(response).to.be.an("array");
    
    const itemSchema = {
        "type": "object",
        "properties": {
            "id": { "type": "integer" },
            "name": { "type": "string" },
            "status": { 
                "type": "string",
                "enum": ["active", "pending", "deleted"]
            }
        },
        "required": ["id", "name"]
    };
    
    response.forEach((item, index) => {
        const isValid = tv4.validate(item, itemSchema);
        if (!isValid) {
            pm.expect.fail(`Item at index ${index} is invalid: ${tv4.error.message}`);
        }
    });
});
```
[Оглавление](#js-скрипты-для-postman)

## Работа с OAuth 2.0
### Получение токена
```javascript
// Отправка запроса на получение токена
const tokenRequest = {
    url: pm.environment.get("auth_url"),
    method: "POST",
    header: {
        "Content-Type": "application/x-www-form-urlencoded"
    },
    body: {
        mode: "urlencoded",
        urlencoded: [
            { key: "grant_type", value: "client_credentials" },
            { key: "client_id", value: pm.environment.get("client_id") },
            { key: "client_secret", value: pm.environment.get("client_secret") }
        ]
    }
};

pm.sendRequest(tokenRequest, function(err, res) {
    if (err) {
        console.log(err);
    } else {
        const response = res.json();
        pm.environment.set("access_token", response.access_token);
        pm.environment.set("refresh_token", response.refresh_token);
        console.log("Tokens updated");
    }
});
```
[Оглавление](#js-скрипты-для-postman)

### Обновление токена
```javascript
const refreshToken = pm.environment.get("refresh_token");
if (!refreshToken) {
    console.log("No refresh token available");
    return;
}

const refreshRequest = {
    url: pm.environment.get("auth_url"),
    method: "POST",
    header: {
        "Content-Type": "application/x-www-form-urlencoded"
    },
    body: {
        mode: "urlencoded",
        urlencoded: [
            { key: "grant_type", value: "refresh_token" },
            { key: "refresh_token", value: refreshToken },
            { key: "client_id", value: pm.environment.get("client_id") },
            { key: "client_secret", value: pm.environment.get("client_secret") }
        ]
    }
};

pm.sendRequest(refreshRequest, function(err, res) {
    if (err) {
        console.log(err);
    } else {
        const response = res.json();
        pm.environment.set("access_token", response.access_token);
        pm.environment.set("refresh_token", response.refresh_token);
        console.log("Tokens refreshed");
    }
});
```
[Оглавление](#js-скрипты-для-postman)

## Генераторы персональных и платежных данных на JavaScript
### СНИЛС
Генератор страхового номера индивидуального лицевого счета (СНИЛС)

```javascript
function generateSnils() {
    let base = '';
    for (let i = 0; i < 9; i++) {
        base += Math.floor(Math.random() * 10);
    }
    
    let sum = 0;
    for (let i = 0; i < 9; i++) {
        sum += parseInt(base[i]) * (9 - i);
    }
    
    let checkDigit;
    if (sum < 100) {
        checkDigit = sum;
    } else if (sum === 100 || sum === 101) {
        checkDigit = 0;
    } else {
        checkDigit = sum % 101;
        if (checkDigit === 100) {
            checkDigit = 0;
        }
    }
    
    checkDigit = checkDigit.toString().padStart(2, '0');
    return `${base}${checkDigit}`;
}
```
[Оглавление](#js-скрипты-для-postman)

### ИНН (физического лица)
Генератор ИНН для физического лица (12 цифр)

```javascript
function generateIndividualInn() {
    const region = Math.floor(Math.random() * 92 + 1).toString().padStart(2, '0');
    const inspection = Math.floor(Math.random() * 100).toString().padStart(2, '0');
    const base = region + inspection + Math.floor(Math.random() * 1000000).toString().padStart(6, '0');
    
    // Вычисление 11-й контрольной цифры
    let sum11 = 0;
    const weights11 = [7, 2, 4, 10, 3, 5, 9, 4, 6, 8];
    for (let i = 0; i < 10; i++) {
        sum11 += parseInt(base[i]) * weights11[i];
    }
    const digit11 = (sum11 % 11) % 10;
    
    // Вычисление 12-й контрольной цифры
    let sum12 = 0;
    const weights12 = [3, 7, 2, 4, 10, 3, 5, 9, 4, 6, 8];
    const base11 = base + digit11;
    for (let i = 0; i < 11; i++) {
        sum12 += parseInt(base11[i]) * weights12[i];
    }
    const digit12 = (sum12 % 11) % 10;
    
    return base + digit11 + digit12;
}
```
[Оглавление](#js-скрипты-для-postman)

### ИНН (юридического лица)
Генератор ИНН для юридического лица (10 цифр)

```javascript
function generateLegalEntityInn() {
    const region = Math.floor(Math.random() * 92 + 1).toString().padStart(2, '0');
    const inspection = Math.floor(Math.random() * 100).toString().padStart(2, '0');
    const base = region + inspection + Math.floor(Math.random() * 100000).toString().padStart(5, '0');
    
    // Вычисление контрольной цифры
    let sum = 0;
    const weights = [2, 4, 10, 3, 5, 9, 4, 6, 8];
    for (let i = 0; i < 9; i++) {
        sum += parseInt(base[i]) * weights[i];
    }
    const checkDigit = (sum % 11) % 10;
    
    return base + checkDigit;
}
```
[Оглавление](#js-скрипты-для-postman)

### КПП
Генератор Кода причины постановки на учет

```javascript
function generateKpp() {
    const region = Math.floor(Math.random() * 92 + 1).toString().padStart(2, '0');
    const inspection = Math.floor(Math.random() * 100).toString().padStart(2, '0');
    const reason = Math.floor(Math.random() * 100).toString().padStart(2, '0');
    const sequence = Math.floor(Math.random() * 1000).toString().padStart(3, '0');
    
    return `${region}${inspection}${reason}${sequence}`;
}
```
[Оглавление](#js-скрипты-для-postman)

### ОГРН (физического лица/ИП)
Генератор Основного государственного регистрационного номера для ИП (15 цифр)

```javascript
function generateOgrnIp() {
    const sign = '3';
    const year = (Math.floor(Math.random() * 23) + 0).toString().padStart(2, '0'); // 2000-2023
    const region = Math.floor(Math.random() * 92 + 1).toString().padStart(2, '0');
    const base = Math.floor(Math.random() * 10000000).toString().padStart(7, '0');
    const fullBase = sign + year + region + base;
    
    const checkDigit = (parseInt(fullBase) % 13 % 10).toString();
    
    return fullBase + checkDigit;
}
```
[Оглавление](#js-скрипты-для-postman)

### ОГРН (юридического лица)
Генератор Основного государственного регистрационного номера для юрлиц (13 цифр)

```javascript
function generateOgrn() {
    const sign = '1';
    const year = (Math.floor(Math.random() * 23) + 0).toString().padStart(2, '0'); // 2000-2023
    const region = Math.floor(Math.random() * 92 + 1).toString().padStart(2, '0');
    const base = Math.floor(Math.random() * 100000).toString().padStart(5, '0');
    const fullBase = sign + year + region + base;
    
    const checkDigit = (parseInt(fullBase) % 11 % 10).toString();
    
    return fullBase + checkDigit;
}
```
[Оглавление](#js-скрипты-для-postman)

### БИК
Генератор Банковского идентификационного кода

```javascript
function generateBik() {
    const country = '04'; // Россия
    const region = Math.floor(Math.random() * 92 + 1).toString().padStart(2, '0');
    const subdivision = Math.floor(Math.random() * 1000).toString().padStart(3, '0');
    const bankNumber = Math.floor(Math.random() * 100).toString().padStart(2, '0');
    
    return country + region + subdivision + bankNumber;
}
```
[Оглавление](#js-скрипты-для-postman)

### Номер банковской карты
Генератор номера банковской карты (16 цифр с проверкой по алгоритму Луна)

```javascript
function generateBankCardNumber() {
    let cardNumber = '';
    for (let i = 0; i < 15; i++) {
        cardNumber += Math.floor(Math.random() * 10);
    }
    
    // Алгоритм Луна для вычисления контрольной цифры
    let sum = 0;
    for (let i = 0; i < 15; i++) {
        let digit = parseInt(cardNumber[i]);
        if (i % 2 === 0) {
            digit *= 2;
            if (digit > 9) digit -= 9;
        }
        sum += digit;
    }
    
    const checkDigit = (10 - (sum % 10)) % 10;
    return cardNumber + checkDigit;
}
```
[Оглавление](#js-скрипты-для-postman)

### Расчетный счет
Генератор 20-значного расчетного счета

```javascript
function generateBankAccount() {
    const balanceAccount = Math.floor(Math.random() * 1000000000).toString().padStart(5, '0');
    const currencyCode = '810'; // Рубли
    const controlDigit = Math.floor(Math.random() * 10);
    const bankCode = Math.floor(Math.random() * 10000).toString().padStart(4, '0');
    const accountNumber = Math.floor(Math.random() * 100000000).toString().padStart(8, '0');
    
    return `${balanceAccount}${currencyCode}${controlDigit}${bankCode}${accountNumber}`;
}
```
[Оглавление](#js-скрипты-для-postman)