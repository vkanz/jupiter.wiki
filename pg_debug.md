# Отладка

[pgAdmin4 - документация](https://www.pgadmin.org/docs/pgadmin4/development/debugger.html)

* Включить отладочный плагин:
в файле `postgresql.conf` прописать
`shared_preload_libraries = '$libdir/plugin_debugger.dll'`
и перезагрузить сервер.

* Direct Debugging
`pgAdmin4 -> procedure -> right-click -> Debugging -> Debug`
* In-context Debugging
`pgAdmin4 -> procedure -> right-click -> Debugging -> Set breakpoint`
