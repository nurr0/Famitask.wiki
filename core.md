# На данной странице будут описан функционал и методы:
* Регистрации/авторизации;
* Создания групп;
* Установки связи между группами и пользователями.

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