# [Как установить PostgreSQL на Ubuntu 18.04](https://timeweb.com/ru/community/articles/kak-ustanovit-postgresql-na-ubuntu-18-04-1)
Шаг 1: установка PostgreSQL

`$ sudo apt update`

`$ sudo apt install postgresql postgresql-contrib`

Шаг 2: использование ролей и баз данных
переключаемся на аккаунт postgres

`$ sudo -i -u postgres`

переходим в консоль PostgreSQL:

`$ psql`

Для того, чтобы выйти из нее, надо ввести:

`\q`

Во-вторых, можно выполнить нужную команду от аккаунта postgres без переключения аккаунтов, а с использованием sudo.
Например, попасть в консоль PostgreSQL можно всего одной командой, которая приведена ниже:

`$ sudo -u postgres psql`

 Для более детального изучения я рекомендую обратиться к [официальной документации](https://timeweb.com/go?url=https%3A%2F%2Fwww.postgresql.org%2Fdocs%2F&hash=c57a9a71f9c6611b3414b70093044ae48695d6ae) на английском языке либо к ее [русскому](https://timeweb.com/go?url=https%3A%2F%2Fpostgrespro.ru%2Fdocs%2Fpostgresql&hash=ef4d52e6bdce863faf74a8853003a0854be0d9c7) переводу.