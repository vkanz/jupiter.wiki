# Learning PostgreSQL

(см. [17 Practical psql Commands That You Don’t Want To Miss](http://www.postgresqltutorial.com/psql-commands/))
## Создание БД, схемы, пользователя (под администратором)

* Подключение под пользователем postgres (пароль был задан при установке)
<pre>>psql -U postgres </pre>
* Установка кодовой страницы (см. также ["Кириллица в psql под Windows"](https://iu5bmstu.ru/index.php/PostgreSQL_-_Кириллица_в_psql_под_Windows))
<pre>=# \! chcp 1251</pre>
* Создание БД Shturman3
<pre>=# create database "Shturman3"; </pre>
* Получение списка баз данных
<pre>=# \l</pre>
* Подключение к вновь созданной БД
<pre>=# \c Shturman3</pre>
* Создание схемы
<pre>=# create schema dbo;</pre>
* Получение списка схем
<pre>=# \dn</pre>
* Создание пользователя=роли
<pre>=# create user sa password 'Password';</pre>
* Получение списка пользователей
<pre>=# \du</pre>
* Выдача привилегий
<pre>=# grant all on all tables in schema dbo to sa;</pre>
* Назначение пользователя
<pre>=# alter schema dbo owner to sa;</pre>
* Отключение
<pre>=# \q</pre>
* или подключение другим пользователем
<pre>=# \c Shturman3 sa </pre>
* Подключение к другому хосту
<pre>>psql -h localhost -d Shturman3 -U sa</pre>

## Создание таблиц (под обычным пользователем)
* Запуск psql с подключением к конкретной БД под конкретным пользователем
<pre>> psql -d Shturman3 -U sa</pre>
* Создание таблицы в схеме dbo
<pre>=> create table dbo.Events_Types (Id int not null, Code varchar(20) not null, Name varchar(50) not null);</pre>
* Выход
<pre>=> \q</pre>

## Какие запросы делает psql?
If you want to know which queries does psql run when you do \dt+ or \d+ customers, just run it with -E

## Системные
* Кто подключен?
<pre>select pid, * from pg_stat_activity where datname = 'Shturman3'</pre>
* Убить все процессы, кроме своего
<pre>select pg_terminate_backend(pid) from pg_stat_activity where datname = 'Shturman3' and pid <> pg_backend_pid()</pre>

## Конфигурация

файлы  PostgreSQL\data\*.conf

По умолчанию - только локальное:
в файле postgresql.conf
#listen_adresses = 'localhost'
для удаленного задать маску, например '*'

Метод аутентификации - в файле pg_hba.conf
peer = OS auth
md5 = пароль

после изменения вызвать pg_reload_conf()