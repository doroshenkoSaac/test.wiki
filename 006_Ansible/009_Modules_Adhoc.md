**Модули** - строительные блоки любого ansible скрипта

Используются как для выполнения команд на хостах и так и сбора с них информации

![ansible6-1](uploads/088f690c9c3bb4b49606f657c6d93b8c/ansible6-1.png)

В Ansible "из коробки" втроено большое количество модулей, посмотреть на них:

`ansible-doc -l`

Или на официальном сайте

<https://docs.ansible.com/ansible/2.9/modules/list_of_all_modules.html>

Доп модули ставяться через Ansible Galaxy

---

**Ad-hoc команды** - это команды для быстрого выполения скрипта, если его не нужно сохранить для дальнейшего использования

По сути это выподнение одного модуля из коммандной строки

В основном используюся

* для получения какой либо информации с сервера, например ip серверов
* для тестирования отделных команд
* если быстро нужно что то выполнить, например перезапуск какого то сервиса

Одна ad-hoc команда может использовать только один модуль, если нужно использовать больше - нужно уже писать playbook

Структура:

`ansible -i файл инвентаря + -m название модуля, по необходимости дополнительные аргументы + название группы можно указать на всех - all`

Подробнее: `ansible --help`

**Примеры:**

_Модуль setup_ - собирает факты об удаленных хостах

<https://docs.ansible.com/ansible/2.9/modules/setup_module.html#setup-module>

`ansible -i hosts.ini -m setup demo`

_Модуль shell_ - выполняет команды shell на клиентах, запускает команды через shell (/bin/sh)

<https://docs.ansible.com/ansible/2.9/modules/shell_module.html#shell-module>

`ansible -i hosts.ini -m shell -a 'uptime' demo`

С этим модулем будет работать переменные окружение, такие как $HOME, и операции, такие как "<", ">", "|", ";" и "&"

_Модуль command_ - похож на модуль shell, но не обработываются выше указанные переменные и конструкции, т.к. команда выполняется без прохождения через оболочку /bin/sh. Поэтому переменные определенные в оболочке и перенаправления - конвееры работать не будут

`ansible -i hosts.ini -m command -a 'hostnamectl' demo`

Рекомендуется использовать модули shell и command только когда нет готовых модулей для вашей задачи, например если нужно создать файл лучше использовать специальный модуль file

_Модуль file -_ управление файлами

<https://docs.ansible.com/ansible/latest/collections/ansible/builtin/file_module.html>

`ansible -i hosts.ini -m file -a 'path=~/test_file state=touch' demo`

Идем на клиент и проверям создался ли файле

_Модуль copy_ - копирование файлов

<https://docs.ansible.com/ansible/latest/collections/ansible/builtin/copy_module.html>

создаем файл на сервере

`touch file.txt`

`ansible -i hosts.ini -m copy -a 'src=file.txt dest=/home/ubuntu/ mode=777' demo`

Повторяем но меняем права

`ansible -i hosts.ini -m copy -a 'src=file.txt dest=/home/ubuntu/ mode=600' demo`

_Модуль apt_

<https://docs.ansible.com/ansible/latest/collections/ansible/builtin/apt_module.html>

`ansible -i hosts.ini -m apt -a 'name=nginx state=latest' demo`

выдаст ошибку, т.к. установка софта - нужно повышение привилегий, для этого используем парамет `-become`

`ansible -i hosts.ini -m apt -a 'name=nginx state=latest' demo -b`

Теперь удалим

`ansible -i hosts.ini -m apt -a 'name=nginx state=absent' demo -b`