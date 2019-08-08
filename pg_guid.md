# Guid

* [Документация](https://www.postgresql.org/docs/current/uuid-ossp.html)
* Проверка доступных расширений `select * from pg_extension;`
* Проверка установленных расширений `select * from pg_available_extensions;`
* Установка расширения `create extension "uuid-ossp"`
* Использование
<pre>
select uuid_generate_v4()
create table t(id integer, id2 uuid not null default uuid_generate_v4())
insert into t values (1)
select * from t
drop table t
</pre>
* Удаление расширения `drop extension "uuid-ossp"`
