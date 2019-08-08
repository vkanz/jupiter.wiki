# Guid

* [Документация](https://www.postgresql.org/docs/current/uuid-ossp.html)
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
