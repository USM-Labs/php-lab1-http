# Лабораторная работа №1. HTTP

## Цель работы

- Понять, что происходит, когда пользователь открывает сайт.
- Научиться находить и анализировать HTTP-запросы в браузере.
- Разобраться в назначении методов GET, POST, PUT, DELETE.

## Условие выполнения

Работа выполнялась в браузере с использованием инструментов разработчика (DevTools), вкладка Network.

## Ход работы и результаты

### Задание 1. Анализ HTTP-запросов. Часть 1

#### 1) Анализ запроса к странице https://en.wikipedia.org/wiki/HTTP

URL запроса: https://en.wikipedia.org/wiki/HTTP

Метод запроса: GET  
Почему используется именно этот метод для загрузки страницы: метод GET применяется для получения представления ресурса по URL. Он предназначен для чтения данных и не должен изменять состояние ресурса на сервере.

Статус ответа: 200 \
Что означает статус ответа: статус код показывает результат обработки запроса сервером. Примеры: 200 OK - запрос выполнен успешно; 301 или 302 - перенаправление; 404 Not Found - ресурс не найден; 500 Internal Server Error - внутренняя ошибка сервера.

Заголовки запроса и ответа: content-type, age, accept-bytes, cache-control, date, server, Host, Accept-Encoding, Connection, Sec-Fetch-User, Referer, и прочие.  
Какие заголовки присутствуют и какую информацию они содержат: флаги, время, статус, параметры, cookie

Запрос (request headers):
- Host - доменное имя сервера назначения
- User-Agent - идентификатор клиента (браузер, ОС)
- Accept - какие типы данных клиент готов принять
- Accept-Language - предпочтительные языки
- Accept-Encoding - поддерживаемые алгоритмы сжатия
- Connection - управление соединением
- Cookie - cookie клиента (если есть)

Ответ (response headers):
- Content-Type - тип данных ответа (например, text/html)
- Content-Encoding - сжатие (например, gzip, br)
- Cache-Control и Expires - политика кеширования
- ETag и Last-Modified - валидация кеша
- Set-Cookie - установка cookie (если используется)
- Server - информация о серверном ПО (может отсутствовать)

Есть ли тело запроса или ответа: для GET тело запроса обычно отсутствует. Тело ответа присутствует и содержит HTML документ страницы (и связанные данные, если они включены в ответ).

#### 2) Дополнительные запросы при загрузке страницы

Какие еще запросы были отправлены при загрузке страницы и почему: помимо основного HTML обычно загружаются CSS (оформление), JavaScript (логика), изображения, шрифты, а также запросы к API (динамические данные). Это необходимо для корректного отображения и работы страницы.

#### Скриншот

<img src="./images/screenshot1-wiki-http.png" alt="screenshot of wiki/http" style="height:256px">

#### 4) Анализ запроса к несуществующей странице

URL: https://en.wikipedia.org/wiki/HTTPdsfdfs

Статус ответа: 404 \
Какой статус ответа вы получили и почему: типичный результат - 404 Not Found, так как ресурс с указанным путём отсутствует. Некоторые сайты могут возвращать страницу ошибки с пользовательским оформлением, но смысл остается тем же - запрошенный ресурс не найден.

#### Скриншот

<img src="./images/screenshot2-bad-wiki-http.png" alt="screenshot of wiki/http" style="height:256px">

### Задание 2. Анализ HTTP-запросов. Часть 2

#### 1) Поиск на странице Special:Search

Страница: https://en.wikipedia.org/wiki/Special:Search  
Запрос: Jeffrey Epstein

URL запроса: https://en.wikipedia.org/w/index.php?search=Jeffrey+Epstein&title=Special%3ASearch&profile=advanced&fulltext=1&ns0=1

Метод запроса: GET \
Почему используется именно этот метод: поиск возвращает результаты и не должен изменять данные на сервере. Параметры поиска удобно передавать в URL, чтобы ссылку можно было воспроизвести или передать.

Query Parameters: search=Jeffrey+Epstein&title=Special:Search&profile=advanced&fulltext=1&ns0=1  
Какие параметры передаются и для чего:
- search=Jeffrey+Epstein - строка поиска
- title=Special:Search - указание страницы поиска
- profile=advanced - продвинутый поведение
- fulltext=1&ns0=1 - поиск по всей строке и её упоминаниях не только в заголовках статей, но и в наполнении

#### Скриншот

<img src="./images/screenshot3-wiki-jeff.png" alt="screenshot of wiki/http" style="height:256px">

### Задание 3. Анализ HTTP-запросов. Часть 3

Выбранный сайт: https://github.com

URL запроса: https://github.com/ \
Метод: GET \
Статус ответа: 200 \
Заголовки запроса и ответа: / \
Дополнительные запросы: CSS, JS, изображения, шрифты, API запросы

#### Скриншот

<img src="./images/screenshot4-github.png" alt="screenshot of wiki/http" style="height:256px">

### Задание 4. Составление HTTP-запросов

#### 1) GET запрос к http://sandbox.usm.com с заголовком User-Agent

Что такое User-Agent и для чего он используется: User-Agent - заголовок, который идентифицирует клиент (браузер или приложение). Он используется для аналитики, совместимости, диагностики, а также для применения сервером различного поведения для разных клиентов.

Пример (cURL):
```bash
curl -i -X GET http://sandbox.usm.com -H "User-Agent: Maxim Splavski"
```

Пример (сырой HTTP):
```http
GET / HTTP/1.1
Accept: */*
Accept-Encoding: deflate, gzip
Host: sandbox.usm.com
User-Agent: Maxim Splavski
```

#### 2) POST запрос к http://sandbox.usm.com/cars с параметрами make, model, year

Пример (application/x-www-form-urlencoded):
```bash
curl -i -X POST http://sandbox.usm.com/cars?make=Toyota&model=Yaris&year=2020 -H "User-Agent: Maxim Splavski" -H "Content-Type: application/json" -H "Content-Length: 0"
```

Пример (сырой HTTP):
```http
POST /cars?make=Toyota&model=Yaris&year=2020 HTTP/1.1
Accept: */*
Accept-Encoding: deflate, gzip
Host: sandbox.usm.com
User-Agent: Maxim Splavski
Content-Type: application/json
Content-Length: 0
```

Какие еще методы HTTP запросов существуют и для чего они используются:
- GET - получение ресурса
- POST - отправка данных и создание ресурса или запуск обработки
- PUT - полная замена ресурса по идентификатору
- PATCH - частичное изменение ресурса
- DELETE - удаление ресурса
- HEAD - получение заголовков без тела
- OPTIONS - получение информации о поддерживаемых методах и настройках CORS
- TRACE - диагностический метод, обычно отключается

#### 3) PUT запрос к http://sandbox.usm.com/cars/1 с JSON

Пример (cURL):
```bash
curl -i -X PUT "http://sandbox.usm.com/cars/1" -H "User-Agent: Maxim Splavski" -H "Content-Type: application/json" --data '{"make":"Toyota","model":"Corolla","year":2021}'
```

В чем разница между PATCH и PUT запросами:
- PUT обычно передает полное представление ресурса и предполагает замену (полную) ресурса
- PATCH передает только изменения и применяется для частичного обновления

#### 4) Один из возможных вариантов ответа сервера и ситуации для кодов

Входной запрос:
```http
POST /cars HTTP/1.1
Host: sandbox.com
Content-Type: application/json
User-Agent: John Doe
model=Corolla&make=Toyota&year=2020
```

Один из возможных вариантов ответа (пример):
```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{"error":"Invalid request body format"}
```

Предположения по ситуациям возврата кодов:
- 200 OK - запрос успешно обработан, но сервер не создавал новый ресурс (например, операция идемпотентна по логике сервера, или ресурс уже существует и возвращается его представление)
- 201 Created - ресурс успешно создан в результате POST
- 400 Bad Request - некорректные данные, несоответствие Content-Type и тела, отсутствуют обязательные поля, неверные типы значений
- 401 Unauthorized - требуется аутентификация и она не предоставлена
- 403 Forbidden - аутентификация есть, но нет прав на выполнение операции
- 404 Not Found - неверный путь или отсутствует обработчик маршрута
- 500 Internal Server Error - ошибка в обработке на стороне сервера (исключение, сбой БД, ошибка конфигурации)
