# Поиск текста с предпросмотром
<pre>
declare
  @search_text nvarchar(100) = '<искомый текст>';

SELECT SCHEMA_NAME(o.schema_id), OBJECT_NAME(o.object_id), o.type,
  substring(c.text, charindex(lower(@search_text), lower(c.text)) - 10, 100) txt
  FROM syscomments c 
INNER JOIN sys.objects o ON c.id = o.object_id
WHERE lower(c.text) like lower('%' + @search_text + '%')
</pre>
