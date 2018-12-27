# Подключаемся к PostgreSQL Openserver
Открываем  консоль или (Мои закладки/Git-Bash) и вводим

`psql -U postgres`

Создаём базу

`CREATE DATABASE fotball;`

Переходим в базу football

`\c football;`

Создаём таблицу 

`CREATE TABLE Groups(
  Id serial NOT NULL PRIMARY KEY,
  Name varchar(1)
);`

Заполняем таблицу добавляем Группа А и Группа B

`INSERT INTO groups(name) VALUES ('A');`

`INSERT INTO groups(name) VALUES ('B');`