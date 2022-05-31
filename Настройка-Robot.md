## Первичная настройка

### Установка git
Git for Windows Portable ("thumbdrive edition") необходимо скачать по адресу https://git-scm.com/download/win
* 32-bit Git for Windows Portable.
* 64-bit Git for Windows Portable.

Для удобной работы в командной строке, нужно настроить переменные среды **path**  
https://java.com/ru/download/help/path_ru.html  
Добавьте путь `%Папка установки PortableGit%\cmd`



**Настройка работы через прокси-сервер**  
`git config --global http.proxy http://proxy:8080`

**Просмотр настроек прокси-сервера**  
`git config --get http.proxy`


## Установка и обновление программы Robot
### Скачать программу Robot  
`git clone https://github.com/dmigorg/Robot.git`  
создаст каталог **Robot** в текущей папке

### Обновить программу Robot
Перейдите в папку **Robot** и запустите команду  
`git pull`

## Настройка программы Robot
### Настройка PHP
* Скачать [php 7.4](https://windows.php.net/download#php-7.4) 
* Скачать [phalcon 4.1.2](https://github.com/phalcon/cphalcon/releases/tag/v4.1.2)
* Скачать [psr 1.1.0](https://pecl.php.net/package/psr/1.1.0/windows)  

Переименуйте **php.ini-production** в **php.ini** и внесите следующие настройки:  
`extension=php_phalcon`  
`extension=psr`  
`extension=mbstring`  
`extension=gettext`  
`extension=openssl`  
`extension=pdo_pgsql`

Укажите **extension_dir**, указав полный путь до ext, если **PHP** не находится по пути c:\PHP

Укажите часовой пояс **date.timezone = Europe/Moscow**  
[Список поддерживаемых часовых поясов ](https://www.php.net/manual/ru/timezones.php)

Для удобной работы в командной строке, нужно настроить переменные среды **path**  
Добавьте путь `%Папка установки PHP%\`

### Настройка конфигурации 
Переименуйте файл **config.ini.sample** в **config.ini**  
Произведите настройку в блоках app, db, xmpp или mail, task

### Настройка Планировщика заданий 
Импортируйте **TaskScheduler sample.xml** в **Планировщик заданий**.  
По умолчанию настроено на ежечасное выполнение по будням с 8 до 15 часов, команда для выполнения `robot cron`

### Настройка задания для использования собственного скрипта 
Необходимо создать файл **custom.sql** в папке выбранного задания

### Настройка задания для использования другого адрес получателя
Необходимо создать файл **custom.ini** в папке выбранного задания и настроить параметр sender

Пример файла **custom.ini**:

`[remd]`

`recipient = to@yandex.ru`

