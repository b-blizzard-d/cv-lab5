# Лабораторная работа №5

**Тема:** контейнер с Apache, PHP, MariaDB и WordPress  
**Студент:** Metelska Daniela  
**Группа:** I2402  
**Командная строка:** `metelskadaniela@MacBook-Air-Metelska ~ %`

## Краткая цель

Цель работы - собрать образ, в котором одновременно запускаются Apache HTTP Server, PHP и MariaDB, а затем подготовить WordPress к работе с этой базой данных.

## Что находится в папке

- `Dockerfile` - описание итогового образа.
- `files/apache2/000-default.conf` - виртуальный хост Apache.
- `files/apache2/apache2.conf` - основной конфигурационный файл Apache.
- `files/php/php.ini` - измененные параметры PHP.
- `files/mariadb/50-server.cnf` - параметры MariaDB.
- `files/supervisor/supervisord.conf` - запуск Apache и MariaDB через Supervisor.
- `files/wp-config.php` - конфигурация WordPress.

## Выполнение работы

Сначала был подготовлен базовый `Dockerfile`, который устанавливает Apache, PHP, модуль PHP для Apache, расширение `php-mysql`, MariaDB и Supervisor.

В итоговый вариант добавлены два тома:

```dockerfile
VOLUME /var/lib/mysql
VOLUME /var/log
```

Первый том нужен для данных MariaDB, второй - для файлов журналирования.

WordPress добавляется в образ так:

```dockerfile
ADD https://wordpress.org/latest.tar.gz /var/www/html/
```

Затем в образ копируются подготовленные конфигурационные файлы:

```dockerfile
COPY files/apache2/000-default.conf /etc/apache2/sites-available/000-default.conf
COPY files/php/php.ini /etc/php/8.2/apache2/php.ini
COPY files/mariadb/50-server.cnf /etc/mysql/mariadb.conf.d/50-server.cnf
COPY files/supervisor/supervisord.conf /etc/supervisor/conf.d/supervisord.conf
COPY files/wp-config.php /var/www/html/wordpress/wp-config.php
```

## Команды запуска

Сборка образа:

```text
metelskadaniela@MacBook-Air-Metelska containers05 % docker build -t apache2-php-mariadb .
```

Запуск контейнера:

```text
metelskadaniela@MacBook-Air-Metelska containers05 % docker run -d -p 8000:80 --name apache2-php-mariadb apache2-php-mariadb
```

Проверка WordPress:

```text
metelskadaniela@MacBook-Air-Metelska containers05 % curl -I http://localhost:8000/wordpress/
HTTP/1.1 200 OK
Server: Apache/2.4.65 (Debian)
Content-Type: text/html; charset=UTF-8
```

## Настройка базы данных

В контейнере создается база и пользователь:

```sql
CREATE DATABASE wordpress;
CREATE USER 'wordpress'@'localhost' IDENTIFIED BY 'wordpress';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'localhost';
FLUSH PRIVILEGES;
```

Параметры подключения записаны в `files/wp-config.php`.

## Измененные параметры

В Apache:

- `ServerName localhost`;
- `ServerAdmin daniela.metelska@example.com`;
- `DirectoryIndex index.php index.html`.

В PHP:

- `memory_limit = 128M`;
- `upload_max_filesize = 128M`;
- `post_max_size = 128M`;
- `max_execution_time = 120`;
- `error_log = /var/log/php_errors.log`.

В MariaDB:

- включен путь для `log_error`;
- установлен `bind-address = 127.0.0.1`.

## Ответы на вопросы

**Какие конфигурационные файлы были изменены?**  
`000-default.conf`, `apache2.conf`, `php.ini`, `50-server.cnf`, `supervisord.conf`, а также был создан `wp-config.php`.

**Что делает `DirectoryIndex`?**  
Эта инструкция сообщает Apache, какой файл открывать первым при обращении к каталогу. Для WordPress приоритет должен быть у `index.php`.

**Для чего нужен `wp-config.php`?**  
Он хранит настройки WordPress, включая имя базы данных, пользователя, пароль и адрес сервера БД.

**Что означает `post_max_size`?**  
Это максимальный размер данных POST-запроса, например при отправке формы или загрузке файла.

**Какие недостатки есть у образа?**  
Контейнер объединяет веб-сервер и базу данных. Для учебной работы это удобно, но на практике лучше разделять сервисы. Еще один недостаток - учетные данные WordPress хранятся прямо в конфигурационном файле.

## Вывод

Работа показала, как собрать контейнер с несколькими процессами и подготовить окружение для WordPress. Самый важный вывод: такой подход помогает понять устройство сервисов, но для реального проекта лучше использовать несколько отдельных контейнеров.

## Источники

- Docker Documentation: Dockerfile, volumes.
- Apache HTTP Server Documentation.
- PHP Manual: php.ini directives.
- MariaDB Documentation.
