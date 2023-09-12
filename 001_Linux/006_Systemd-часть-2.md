## Создание юнитов

На практике может понадобиться при установки ПО

Например - установки трекинг системы YouTrack:

<https://www.jetbrains.com/help/youtrack/standalone/Install-YouTrack-JAR-as-Service-Linux.html#installation>

Для примера создадим тестовый юнит test.service.

```plaintext
vim /etc/systemd/system/test.service
```

 Добавим в него содержимое:

 

```plaintext
[Unit]
Description=test service

[Service]
Type=oneshot
ExecStart=/bin/echo "Hello World!"
RemainAfterExit=yes
```

Выполним переконфигурацию и запустим наш тестовый юнит

`systemctl daemon-reload`

`systemctl start test.service`

`systemctl status test.service`

**Анализ ошибок с помощью journalctl**

Еще одна важная функция systemd — логи запущенных юнитов, идеально смотреть логи после каждой перезагрузки сервера

Для просмотра логов последней загрузки: `journalctl -b`

Логи всех загрузок: `journalctl`

Отобразить список последних загрузок: `journalctl --list-boots`

Посмотреть все логи загрузки определённой службы: `journalctl -u nginx`

Посмотреть логи загрузки определённой службы в текущей загрузке: `journalctl -b -u nginx`

Будет полезна фильтрация логов по уровню ошибок. Всего существует 8 уровней:

* 0 — EMERG (самая критическая ошибка, служба неработоспособна);
* 1 — ALERT (требует вмешательства);
* 2 — CRIT (критическая ошибка);
* 3 — ERR (ошибка);
* 4 — WARNING (предупреждение);
* 5 — NOTICE (следует обратить внимание);
* 6 — INFO (информационное сообщение);
* 7 — DEBUG

Отобразим все сообщения WARNING по идентификатору «4»: `journalctl -p 4 -b`

Посмотреть последние 10 записей: `journalctl -n 10`

В реальном времени: `journalctl -f`

**_Для наглядности, поиграемся в Nginx._**

Сначало убедимся, что служба работоспособна, затем её поломаем, изменив название главного конфигурационного файла и перезапустим Nginx.

`systemctl status nginx.service`

`mv /etc/nginx/nginx.conf /etc/nginx/nginx.conf.default`

`systemctl stop nginx.service`

`systemctl start nginx.service`

Получим сообщение об ошибке. Без nginx.conf служба не может быть запущена:

`Job for nginx.service failed because the control process exited with error code. See "systemctl status nginx.service" and "journalctl -xe" for details.`

Обратимся к логам:`journalctl -xe`

#### Работа с таймерами

Таймеры — это специальные триггеры, позволяющие запускать любые сервисы по расписанию, либо при наступлении какого-либо события. В отличие от cron, в systemd есть разделение сервис/действие: таймер лишь управляет сервисом, который уже выполняет само действие (например, какой-то скрипт).

В процессе установки ОС создаются несколько таймеров, являющихся частью процедур обслуживания системы. Соответствующие таймеры вызывают различные служебные задачи, вроде обновления системных баз данных, очистки временных директорий, ротации лог-файлов и так далее.\
Получения списка всех таймеров

`systemctl list-units | grep timer`

`systemctl status *timer`

**Домашнее задание**

<https://habr.com/ru/company/ruvds/blog/512868/>

**Создание таймера:**

Для начала создадим unit-файл, который и будет запускать таймер

vim `/etc/systemd/system/monitor.service`

```plaintext
# This service unit is for testing timer units
#

[Unit]
Description=Logs system statistics to the systemd journal
Wants=monitor.timer

[Service]
Type=oneshot
ExecStart=/usr/bin/free

[Install]
WantedBy=multi-user.target
```

Проверяем работу

`systemctl status monitor.service`

`journalctl -u monitor.service`

Создаем сам таймер

**<span dir="">Rundeck</span>** <span dir="">- это инструмент автоматизации с открытым исходным кодом, имеет веб-интерфейс, с помощью которого можно легко настраивать, отслеживать и контролировать задания.</span>

<span dir="">Может выполнять такие задачи, как перезапуск сервера приложений или интеграция различных тестов. \[Помимо автоматического планирования, Rundeck также может использоваться для ручного управления</span>

<https://www.rundeck.com/open-source>