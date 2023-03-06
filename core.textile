# Оглавление:
* Регистрация/авторизация;
* Создание групп;
* Установка связи между группами и пользователями.

## Регистрация/авторизация
### Регистрация
Для создания пользователя необходимо отправить на адрес /auth/users/ POST запрос, в нем передать username, password, email. Например:
<pre><code>{
    "email": "ilukha@mail.ru",
    "username": "ilukha",
    "password": "novikov123"
}</code></pre>

Пример отправки запроса в JS:
<pre><code>var formdata = new FormData();
formdata.append("username", "ilukha");
formdata.append("password", "novikov123");
formdata.append("email", "ilukha@mail.ru");

var requestOptions = {
  method: 'POST',
  body: formdata,
  redirect: 'follow'
};

fetch("http://127.0.0.1:8000/auth/users/", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));</code></pre>


В ответе будут содержаться следующие данные:
<pre><code>{
    "email": "ilukha@mail.ru",
    "username": "ilukha",
    "id": 3
}</code></pre>

### Авторизация
Для авторизации пользователя необходимо отправить POST запрос на адрес "/auth/jwt/create" содержащий логин и пароль, например:
<pre><code>{
    "username": "ilukha",
    "password": "novikov123"
}</code></pre>

Пример отправки запроса в JS:
<pre><code>var formdata = new FormData();
formdata.append("username", "ilukha");
formdata.append("password", "novikov123");

var requestOptions = {
  method: 'POST',
  body: formdata,
  redirect: 'follow'
};

fetch("http://127.0.0.1:8000/auth/jwt/create", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));</code></pre>

В ответе будут содержаться refresh token, необходимый для обновления еще не истекшей сессии, и access token, который необходимо передавать 
в header всех запросов требующих авторизацию:
<pre><code>{
    "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTY3ODE4MDkyNCwianRpIjoiNGIzNzZlMGI5MDg2NDJhYThlNDViODQzN2FjZDQ2YzQiLCJ1c2VyX2lkIjozfQ.jvM_O0rnBwhJsOHjpGe_-_dP29cxOpaEvLX51wZ2_UY",
    "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjc4MTgwOTI0LCJqdGkiOiJhMDhjMDllNDFiMzc0YTM1OWRmMTI1NWI2N2RmZGFlZiIsInVzZXJfaWQiOjN9.6wj-IqFV-GsL9uN_fmpfzLSCXPGt1Rh5bfi6SoTJGOY"
}</code></pre>

### Изменение информации о пользователе:
Для изменения информации о пользователе необходимо отправить PUT запрос от авторизованного пользователя на адрес "/auth/users/me/"
Например:
<pre><code>{
    "email": "asdasd@mail.ru",
}</code></pre>

Пример на JS:
<pre><code>var myHeaders = new Headers();
myHeaders.append("Authorization", "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjc4MTc2MjQ0LCJqdGkiOiIyMWViMzlhMzVhZGI0Yzg4OWQzN2M1MzYzY2FhYzRlMCIsInVzZXJfaWQiOjF9.6OC3LXE_l2h2QQrYSBkAg_XlIaS2dfqip18Zb_JaF2g");

var formdata = new FormData();
formdata.append("email", "asdasd@mail.ru");

var requestOptions = {
  method: 'PUT',
  headers: myHeaders,
  body: formdata,
  redirect: 'follow'
};

fetch("http://127.0.0.1:8000/auth/users/me/", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));</code></pre>


## Группы
У модели Group есть следующие поля:
    name - Название, символьное поле, максимальная длина - 50, **Обязательное**
    description - Описание, текстовое поле, максимальная длина - 600 **Необязательное**
    is_active = Активность, Булевое поле, по умолчанию True **Необязательное**
    user_created = Пользователь создатель, ForeignKey на User, проставляется автоматически в соответствии с пользователем отправляющим запрос на создание группы
    date_created = Дата создания, заполняется автоматически текущей датой

### Получение Групп
Для получения списка групп, которые связаны с текущим пользователем необходимо отправить GET запрос на "/api/group/", в headers запроса передать данные токена, пример на JS:
<pre><code>var myHeaders = new Headers();
myHeaders.append("Authorization", "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjc4MTc2MjQ0LCJqdGkiOiIyMWViMzlhMzVhZGI0Yzg4OWQzN2M1MzYzY2FhYzRlMCIsInVzZXJfaWQiOjF9.6OC3LXE_l2h2QQrYSBkAg_XlIaS2dfqip18Zb_JaF2g");

var raw = "";

var requestOptions = {
  method: 'GET',
  headers: myHeaders,
  body: raw,
  redirect: 'follow'
};

fetch("http://127.0.0.1:8000/api/group/", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));</code></pre>

В ответ будет получен список групп, к которым привязан пользователь:
<pre><code>[
    {
        "id": 3,
        "name": "TEST",
        "description": "",
        "is_active": false,
        "user_created": 1,
        "date_created": "2023-03-06"
    },
    {
        "id": 4,
        "name": "TEST",
        "description": "",
        "is_active": false,
        "user_created": 1,
        "date_created": "2023-03-06"
    }
]</code></pre>

### Создание групп
Для того чтобы создать Группу, необходимо отправить POST запрос на "/api/group/", в headers запроса передать данные токена, пример на JS:
<pre><code>var myHeaders = new Headers();
myHeaders.append("Authorization", "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjc4MTc2MjQ0LCJqdGkiOiIyMWViMzlhMzVhZGI0Yzg4OWQzN2M1MzYzY2FhYzRlMCIsInVzZXJfaWQiOjF9.6OC3LXE_l2h2QQrYSBkAg_XlIaS2dfqip18Zb_JaF2g");

var formdata = new FormData();
formdata.append("name", "TTTEEESSSTTT");
formdata.append("description", "TTTETETETTETKLNASLKALSKDJLKAJSFLKJASFLKJASLFJLASFJLASKFJLKASFJLKJAFSLKASJFLKAJFS");

var requestOptions = {
  method: 'POST',
  headers: myHeaders,
  body: formdata,
  redirect: 'follow'
};

fetch("http://127.0.0.1:8000/api/group/", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));</code></pre>

### Получение детальной информации о группе
Для получения детальной информации о группе необходимо отправить GET запрос на адрес "/api/group/<int:pk>/", где <int:pk> целое число - идентификатор группы в БД. Для отправки этого запроса пользователь должен быть авторизован и иметь привязку к данной группе.

Пример успешного ответа:
<pre><code>{
    "id": 6,
    "name": "TTTEEESSSTTT",
    "description": "TTTETETETTETKLNASLKALSKDJLKAJSFLKJASFLKJASLFJLASFJLASKFJLKASFJLKJAFSLKASJFLKAJFS",
    "is_active": true,
    "user_created": 1,
    "date_created": "2023-03-06"
}</code></pre>

Пример ответа если, пользователь не привязан к передаваемой группе:
<pre><code>{
    "detail": "Страница не найдена."
}</code></pre>

### Изменение информации о группе
Для изменения информации о группе авторизованный участник группы должен отправить PUT запрос на адрес "/api/group/<int:pk>/", где <int:pk> целое число - идентификатор группы в БД.

### Удаление группы
Вместо полного удаления группы из БД подразумевается проставление is_active = False, через PUT запрос

## Связь пользователя с группой

### Создание связи
При создании группы автоматически создается между группой и пользователем, создавшим ее.

Для добавления связей между пользователем и группой необходимо направить POST запрос на адрес "/api/user_group_relation/create/", содержащий id пользователя и группы, например:
<pre><code>{
    "user": 3,
    "group": 4
}</code></pre>

Пример на JS:
<pre><code>var myHeaders = new Headers();
myHeaders.append("Authorization", "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjc4MTc2MjQ0LCJqdGkiOiIyMWViMzlhMzVhZGI0Yzg4OWQzN2M1MzYzY2FhYzRlMCIsInVzZXJfaWQiOjF9.6OC3LXE_l2h2QQrYSBkAg_XlIaS2dfqip18Zb_JaF2g");

var formdata = new FormData();
formdata.append("user", "3");
formdata.append("group", "4");

var requestOptions = {
  method: 'POST',
  headers: myHeaders,
  body: formdata,
  redirect: 'follow'
};

fetch("http://127.0.0.1:8000/api/user_group_relation/create/", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));</code></pre>

### Получение списка пользователей группы
Для получения списка пользователей привязанных к группе необходимо направить запрос на "/api/user_group_relation/<int:group_id>/users/", где group_id - id группы.

Пример запроса на JS:
<pre><code>var myHeaders = new Headers();
myHeaders.append("Authorization", "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjc4MTc2MjQ0LCJqdGkiOiIyMWViMzlhMzVhZGI0Yzg4OWQzN2M1MzYzY2FhYzRlMCIsInVzZXJfaWQiOjF9.6OC3LXE_l2h2QQrYSBkAg_XlIaS2dfqip18Zb_JaF2g");

var formdata = new FormData();

var requestOptions = {
  method: 'GET',
  headers: myHeaders,
  body: formdata,
  redirect: 'follow'
};

fetch("http://127.0.0.1:8000/api/user_group_relation/4/users/", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));</code></pre>

Пример ответа:
<pre><code>[
    {
        "user": {
            "first_name": "",
            "last_name": "",
            "username": "nur"
        },
        "group": 4
    },
    {
        "user": {
            "first_name": "",
            "last_name": "",
            "username": "ilukha"
        },
        "group": 4
    }
]</code></pre>

### Детальная информация по привязке группы к пользователю
Для получения детальной информации по группе необходимо направить GET запрос на "api/user_group_relation/<int:pk>/", где pk - id связи пользователь-группа

### Удаление привязки группы к пользователю
Для удаления связки группа-пользователь необходимо направить DELETE запрос на "api/user_group_relation/<int:pk>/", где pk - id связи пользователь-группа