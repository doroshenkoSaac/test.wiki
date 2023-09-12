**Docker Compose** - инструмент позволяющий одновременно запускать приложения состоящие из нескольких контейнеров, на основе определений, задаваемых в файле YAML, в котором описываются все компоненты приложения - контейнеры, сети, тома и т.д.

Это удобно т.к. в реальной жизни не встречается проект состоящий всего из одного контейнера, если фонт, бек и другие компоненты и все это крутится на разных контейнерах - т.е. проект состоит из нескольких микросервисов

Особенности:

* Все описывается в docker-compose.yaml
* При запуске, создается сеть для проекта
* Дает возможность обращаться к контейнерам друг к другу по именам

Пример `docker-compose.yml`

В официальной документации:

https://docs.docker.com/compose/

---

**Установка**

https://docs.docker.com/compose/install/

---

**Про версионность файлов docker compose**

Есть 2 версии файлов 2 и 3

ver3 - заточена под работу с кластером Docker Swarm

ver2 - предидущая версия, но активно используется, т.к. в ней сохранился функционал который выпили из 3-й, например проверка состояния работы приложения в контейнере (helthcheck)

Кому интересно, тут подробней

https://runebook.dev/ru/docs/docker/compose/compose-file/compose-versioning/index#version-3

---

Файл docker-compose.yml обычно начинается с определения версии,

Далее идет блок services, где настраиваются службы (по факту это контейнеры), являющиеся частью приложения и настраивается переадресация портов с помощью директивы ports

Директива volumes создаст общий том для хоста и контейнера. Контейнер будет предоставлен доступ к локальной папке html, а том будет располагаться в каталоге /usr/share/nginx/html внутри контейнера, который заменит корневой каталог документов Nginx по умолчанию

Запустим его

`docker-compose up -d`

Проверяем что контейнер запустилcя, работает и создалась новая сеть

`docker container ls`

`docker network ls`

Посмотрим логи

`docker-compose logs webhost`

После остановки пропадет как контейнер так и сеть

`docker-compose down`

---

Создадим файл dockercompose.yaml для нашего приложения состоящего из двух контейнеров nginx и app-node

```
version: "2.4"
services:
  todo:
    image: todo
    container_name: db
    ports:
      - 3000:3000
    restart: always

  proxy:
    image: proxy
    container_name: proxy
    depends_on:
      - todo
    ports:
      - 80:80
    links:
      - todo
    restart: always
```

Compose создаем за нас сеть для описанных в нем контейнеров, т.е. нам не нужно создавать ее вручную и привязывать к ней контейнеры при их создании (опция --network)

https://docs.docker.com/compose/networking/

`docker network ls`

`docker network inspect NET-NAME`

---

**Использование проверок**

```
version: "2"
services:
  todo:
    image: todo
    container_name: todo
    ports:
      - 3000:3000
    restart: always

  proxy:
    image: proxy
    container_name: proxy
    depends_on:
      - todo
    ports:
      - 80:80
    links:
      - todo
    healthcheck:
      test: curl -sS http://127.0.0.1 || echo 1
      interval: 10s
      timeout: 5s
      retries: 3  
    restart: always
 
```

При запуске выдаст ошибку, т.к. версия 2 не поддерживает проверки - это к важности указания версии Меняем на

version: "2.4"

Запускаем

`docker-compose up -d`

Проверяем состояние

`docker container inspect proxy -f {{.State.Health.Status}}`

Так же состояние выводится чере

`docker ps`

Останавливаем

docker-compose down

меняем строку `test: "curl http://localhost:8080/"`

Запускаем

`docker-compose down`

Проверяем состояние

`docker container inspect proxy -f {{.State.Health.Status}}`

**Использование томов в compose**

```
version: "2.4"
services:
  webhost:
    image: nginx:alpine
    container_name: webhost
    ports:
      - 80:80
    volumes:
      - ./html:/usr/share/nginx/html
```

**Web UI для Docker**

Их на самом деле много, на мой взгляд, самый удобный и функциональный

https://www.portainer.io/

Устанавливается как обычный контейнер

https://hub.docker.com/r/portainer/portainer-ce

<span dir="">`docker volume create portainer_data`</span>

<span dir="">`docker run -d -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce`</span>

Идем на `ip-host:9000`