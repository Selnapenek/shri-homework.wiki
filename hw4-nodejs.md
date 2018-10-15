# Решение четверго домашнего задания ШРИ2018 / nodejs

Для запуска используйте: 
<br><code>cd server</code><br>
<code>npm install</code><br>
<code>npm start<code><br>

Сервер слушает 8000 порт, обрабатывает и два get запроса на роутах:
<ul>
<li>http://localhost:8000/status - возвращает время работы сервера с момента запуска в формате hh:mm:ss</li>
<li>http://localhost:8000/api/events - возвращает events.json, при наличии корректного параметра type - возрващает отфильтованный events.json по типу событий (info/critical)</li>
<li>В остальных случаях отправляет 404 или 400 (если параметр /api/events?type - не корректен) ошибку</li>
</ul>


