# Подключаемся к PostgreSQL Openserver
Открываем  консоль или (Мои закладки/Git-Bash) и вводим

`psql -U postgres`

Создаём базу

`CREATE DATABASE fotball;`

Переходим в базу football

`\c football;`

Создаём таблицу Groups

`CREATE TABLE Groups(
  Id serial NOT NULL PRIMARY KEY,
  Name varchar(1)
);`

Заполняем таблицу добавляем c Группа А и Группа B

`INSERT INTO groups(name) VALUES ('A');`

`INSERT INTO groups(name) VALUES ('B');`

`INSERT INTO groups(name) VALUES ('C');`

`INSERT INTO groups(name) VALUES ('D');`

`INSERT INTO groups(name) VALUES ('E');`

`INSERT INTO groups VALUES (DEFAULT,'F');`

`INSERT INTO groups VALUES (DEFAULT,'G');`

`INSERT INTO groups VALUES (DEFAULT,'H');`

Создаём таблицу Comands

`CREATE TABLE Commands(
  Id serial NOT NULL,
  Id_group integer NOT NULL ,
  Country char(50),
  info text
);`

Добавляем команды в таблицу commands

`INSERT INTO commands VALUES (DEFAULT, 1, 'Россия', 'Зборная России по Футболу капитан Такой-то.');`

Проверяем вставленные данные в разных консолях

`SELECT * from commands;`

если не корректная кодировка удаляем данные с таблицы

`DELETE from commands where id=1;`

выставляем кодировку

`\encoding WIN866;`

Добавляем команды в таблицу commands

`INSERT INTO commands VALUES (DEFAULT, 1, 'Россия', 'Зборная России по Футболу капитан Такой-то.');`

Проверяем вставленные данные в разных консолях

`SELECT * from commands;`
