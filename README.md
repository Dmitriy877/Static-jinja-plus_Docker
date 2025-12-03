# StaticJinjaPlus Docker

Набор dockerfile для создания image образов библиотеки Static-jinja-plus

Содержит следующие версии:

* 0.1.0, 0.1.1 - именные версии приложения
* latest, slim - последние именные версии приложения
* develop - версия согласно последнему коммитуё

# Создание Image образов

Для создания образа запустите команду создания необходимого образа, например:

```sh
docker build -f Dockerfile.ubuntu.latest -t static-jinja-plus:latest .
```


