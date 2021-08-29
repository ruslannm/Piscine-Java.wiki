Welcome to the Piscine-Java wiki!
1. Установка версии JDK 
a) export JAVA_HOME=/Library/Java/JavaVirtualMachines/temurin-8.jdk/Contents/Home
b) source ~/.zshrc 
c) java --version

2. Установка PostrgeSQL в Docker
docker run --name postgresql-container -p 5432:5432 -e POSTGRES_PASSWORD=123456 -d postgres

3. Установка pgadmin4
a) Скачать образ:
docker pull dpage/pgadmin4
b) Запустить контейнер (при необходимости поменять порт):
docker run --rm -p 81:80 --name pgadmin4 -e "PGADMIN_DEFAULT_EMAIL=mail@mail.ru" -e "PGADMIN_DEFAULT_PASSWORD=123456" 
-d dpage/pgadmin4
c) Подключиться http://local_IP:81/
