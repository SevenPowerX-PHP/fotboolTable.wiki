# Подключаемся к PostgreSQL Openserver
Открываем  консоль или (Мои закладки/Git-Bash) и вводим

`psql -U postgres`

Всё.

`psql -U username -d myDataBase -a -f myInsertFile `

Ну конечно можно http://open-server.ru/docs/#start-stop-skripty, 
сделайте sql запрос в батнике послестартовом и всё. 
Класть сюда - \userdata\start.tpl.bat

Сам sql запрос в файл положите. Как вызывать в интернете по разному есть примеры:

`psql -U username -d myDataBase -a -f myInsertFile`

1. ` export PGPASSWORD=<password>`

2. `psql -h <host> -d <schema> -U <user_name> -p <port> -a -w -f <file>.sql`