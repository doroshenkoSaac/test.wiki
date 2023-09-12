**Сначала поставим в VS Code плагин Ansible**

Playbook - по сути это набор модулей в виде тасков (заданий) записанных в yml формате, которые возможно использовать много раз

Также это документация, посмотрев на него, можно понять конфигурацию серверов

Структура playbook-a

![ansible7-1](uploads/875cc55134c4d9b92b327371be444bef/ansible7-1.png)

Каждый task - это аналог Ad-hoc комманды, name - имя команды, которая будет выводить в консоль

Создадим простой playbook аналог ad-hoc комманды - ping Создаем файл <span dir="">\~</span>/ansible/play.yml

```plaintext
---
 - name: Ping clients
   hosts: demo

   tasks:
   - name: Task ping
     ping: 
```

Хорошей практикой считается вывести все дополнительные настройки из файла `hosts.ini` в отдельный каталог `group_vars` и файлом соответствующим имени группы хостов в файле `hosts.ini`

![1](uploads/7e8438b625b5c7818612e95be96ef26e/1.png)

Запускаем плейбук на исполнение:

`ansible-playbook -i hosts.ini play.yam`

Добавил еще 2 таска по обновление кеша репозиториев и обновлению системы, т.к. эти задачи требуют `sudo`, добавим `become: yes` для task-ов

```plaintext
---
- name: ping hosts
  hosts: demo
  become: yes
  
  tasks: 
  - name: pinging
    ping:

  - name: Repo cache update
    apt: 
      update_cache: yes
 
  - name: Upgrade OS
    apt:
      upgrade: "yes"
```

Запускаем и проверям что отработал

`ansible-playbook play.yam`

Смотрим в логах apt что обновление системы прошло

`tail -n 30 /var/log/apt/history.log`

---

**Установим несколько программ на наш сервер**

Но перенесем`become: yes` на уровень всего playbook-а, так удобней

```plaintext
- name: Config admin tools
  hosts: demo
  become: yes

  tasks:
  - name: "Install atop"
    apt:
      name: atop
      state: latest
      update_cache: yes

  - name: "Install MC"
    apt:
      name: mc
      state: latest
      update_cache: yes
```

Запускаем

`ansible-playbook -i hosts.ini play.yam`

Проверяем что все установилось

Если запустить еще раз - видим что нет никаких изменений, т.к. ansible увидел что atop и mc уже установлен и задачу установки не запустил т.е. у нас есть проверка состояния

---

**Переменные**

В Ansible переменные хранят значения, которые могут использоваться в playbook-ах

Объявляем переменные при помощи `vars:` и вызываем ее при помощи констукции name:

`"{{ имя переменной }}"`

```plaintext
- name: Config system soft
  hosts: demo
  
  vars:
    soft: 
      - curl
      - net-tools

  tasks:

  - name: "Instal soft"
    apt:
      name: "{{ soft }}"
      state: latest
      update_cache: yes
    become: yes
```
У ansible есть множество переменных, которые он собирает с клиентов и которые можно использовать для своих задач

Посмотреть на них

`ansible -m setup all`

Например на основе этой переменной можно построить условие какой модуль использовать для установки ПО

`ansible -m setup all | grep ansible_pkg_mgr`

---

**Отладка**

Вывод результата выполнение task-а в консоль - по умолчанию, в случае успешного выполнения не выводиться

Если запустить одиночную ad-hoc команду - выводиться

При помощи конструкции `register: out` регистрируем вывод нашей команды (out - это просто имя переменной, может быть любым)

Замет при помощи команды `- debug:` выводим результат task-а на консоль

```plaintext
- name: User configuration
  hosts: demo
  become: yes 

  tasks:
   - name: Create user
     vars:
       user: actpro
     user: 
       name: "{{ user }}"
       state: present
     register: out
   - debug:
       var: out    
```

Убеждаемся что пользователь создался

`id actpro`

**Handlers**

https://docs.ansible.com/ansible/latest/user_guide/playbooks_handlers.html

Иногда нужно, чтобы задача выполнялась только тогда, когда на машине вносятся изменения.

Например, вам может потребоваться перезапустить службу, если задача обновляет конфигурацию этой службы, но не в том случае, если конфигурация не изменилась.

Ansible использует обработчики для решения этого варианта использования.

Обработчики — это задачи, которые запускаются только при получении уведомления.

```
---
# Install updates
- name: Pre configuration hosts
  hosts: demo
  become: yes
  # Описываем обработчик
  handlers:
  - name: Reboot servers
    ansible.builtin.reboot:
  tasks:
  - name: Run the equivalent of "apt-get update" as a separate step
    ansible.builtin.apt:
      update_cache: yes
  - name: Update all packages to their latest version
    ansible.builtin.apt:
      name: "*"
      state: latest
    notify:
      - Reboot servers   
```

Такого же поведения можно добиться при помощи `register:`

```
---
# Rename all hosts in cluster
- name: Rename hostname for web1
  hosts: demo
  become: yes
  tasks:
  - name: Set a hostname specifying strategy for web1
    ansible.builtin.hostname:
      name: web1
      use: systemd
    register: hostname
  - name: Reboot the machine
    ansible.builtin.reboot:
    when: hostname.changed
```

**Блоки**

Применяются для группировки задач (tasks) в единую логическую структуру, а также позволяют описывать дополнительные параметры целиком для блока и не для отдельной задачи

Разворачивем веб сервер с контентом

http://scoopthemes.com/templates/Coming-Soon-Template/

Скачиваем какою то заглушку Распаковываем ее

```plaintext
apt install unzip
unzip /home/ubuntu/ansible/Coming-Soon.zip 
```

Сгруппируем все задачи в рамках одного блока и сделаем become для всего блока, чтобы не применять его для каждой задачи

```plaintext
- name: Config Web servers
  hosts: demo
  
  tasks:
    - name: "Nginx config block"
      block:
        - name: "Install nginx"
          apt:
            name: nginx
            state: latest
            update_cache: yes

        - name: "Start Nginx Services"
          systemd:
            state: started
            name: nginx
        
        - name: Copy site 
          copy:
            src: "/home/ubuntu/ansible/Coming-Soon/"
            dest: "/var/www/html/"
            owner: root
            group: root
            mode: 0644
            backup: yes
      become: yes
```

**Роли**

Роли в Ansible используются для логического разделения плейбука. Они имеют строгий синтаксис и файловую структуру.

Таким образом, конфигурация становится более упорядоченной и понятной для дальнейшей поддержки.

https://docs.ansible.com/ansible/latest/user_guide/playbooks_reuse_roles.html

Другими словами роль - это некий набор task-ов, объедененных общим смыслом

Для ролей должна быть четкая файловая структура - создаем каталоги:

![ansible8-1](uploads/16a2f999575641561d233f2668193b06/ansible8-1.png)

Обязательный каталог только один - tasks, т.е. минимальная роль может состоять из одной папки tasks в которой содержиться только один файл main.yml - ansible будет выполнять инструкции находящиеся в этом файле

Остальные каталоги и файлы опциональны


**Ansible Galaxy** - это репозиторий готовых плейбуков и ролей

Это веб-сайт, на котором пользователи могут обмениваться ролями и использовать инструмент командной строки для установки, создания и управления ролями.

https://galaxy.ansible.com/home

Например Set up fail2ban in Debian-like systems 

https://galaxy.ansible.com/oefenweb/fail2ban

Смотрим что он из себя представляет

`cd ~/.ansible/roles/oefenweb.fail2ban/tasks`

---

**Немного про AWX - форк Ansible Tower**

https://github.com/ansible/awx

Графический интерфейс для управления и мониторинга работы Ansible. Является платным продуктом, однако в 2017 году, после приобретения Ansible, Inc. компанией RedHat, исходные коды Tower были опубликованы под свободной лицензией Apache. Новый проект получил название AWX Project, который ныне является кодовой основой для коммерческого продукта Tower

Имеет следующую функциональность:

* Визуальная панель состояния
* Списки доступа, группы и роли пользователей
* Централизованное логирование и аудит

![ansible8-2](uploads/67f09c9099e5524af37bd5995ac51096/ansible8-2.png)

---

При помощи Ansible можно создавать как и в Terraform инфраструктуру, например ресурсы AWS

https://docs.ansible.com/ansible/latest/collections/amazon/aws/ec2_module.html/