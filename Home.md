## Первичная настройка

### Установка git
Git for Windows Portable ("thumbdrive edition") необходимо скачать по адресу https://git-scm.com/download/win
* 32-bit Git for Windows Portable.
* 64-bit Git for Windows Portable.

Для удобной работы в командной строке, нужно настроить переменные среды **path**  
Добавьте путь `%Папка установки%\PortableGit\cmd`

**Настройка работы через прокси-сервер**  
`git config --global http.proxy http://proxy:8080`

**Просмотр настроек прокси-сервера**  
`git config --get http.proxy`


## Установка и обновление проекта Robot
### Скачать проект Robot  
`git clone https://github.com/dmigorg/Robot.git`  
создаст каталог **Robot** в текущей папке

### Обновить проект Robot
Перейдите в каталог **Robot** и запустите команду  
`git pull`