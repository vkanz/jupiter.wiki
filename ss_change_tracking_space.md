# Место, занимаемое таблицами CHANGE_TRACKING

<pre>
-- обновим статистику и получим обобщенную инфу
exec sp_spaceused null, 'true'
--
if (select object_id('tempdb..#data')) is not null drop table #data
if (select object_id('tempdb..#result')) is not null drop table #result

create table #data 
(
    name        sysname,
    rows        bigint,
    reserved    varchar(500),
    data        varchar(500),
    index_size    varchar(500),
    unused        varchar(500)
)

create table #result
(
    name        sysname,
    orig_name   sysname,
    rows        bigint,
    reserved_KB    bigint, --numeric(28, 2),
    data_KB        bigint, --numeric(28, 2),
    index_size_KB    bigint, --numeric(28, 2),
    unused_KB        bigint, --numeric(28, 2),
)

declare @name sysname
declare sel cursor local fast_forward for
    select 'sys.change_tracking_' + cast(object_id as sysname) name
    from sys.change_tracking_tables;

open sel
fetch next from sel into @name
while @@fetch_status = 0
begin
    insert into #data 
    exec sp_spaceused @name
    fetch next from sel into @name
end

insert into #result
select #data.name, object_name(it.parent_object_id) orig_name,
  rows, left(reserved, len(reserved) - 3),
  left(data, len(data) - 3),
  left(index_size, len(index_size) - 3),
  left(unused, len(unused) - 3) 
from #data -- order by rows desc
left join sys.internal_tables it on it.name collate database_default = #data.name collate database_default
where it.internal_type_desc = 'CHANGE_TRACKING'

select name, orig_name, rows, reserved_KB, data_KB, index_size_KB, unused_KB
from #result order by reserved_KB desc, data_KB desc, rows desc

drop table #data
drop table #result
</pre>