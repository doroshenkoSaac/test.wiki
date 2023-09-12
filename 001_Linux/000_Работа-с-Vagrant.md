**Vagrant** (с англ. — «бродяга») — свободное и открытое программное обеспечение для создания и конфигурирования виртуальной среды разработки. Является обёрткой для программного обеспечения виртуализации, например VirtualBox

![vagrant](uploads/77868ca84331bbeab19f541b2db86d01/vagrant.png)

Он позволяет автоматизировать создание и конфигурацию повторяемых и переносимых окружений для разработки - **т.е. позволяет добавиться единой среды (ОС, зависимостей, наличия библиотек, одинаковой версионности т.д.) локально у разработчика и у продуктовых серверов!**

**Избегаем ситуаций - разработчик: "не знаю, на моем ноутбуке все работает"**

Начиная с версии 1.1 Vagrant больше не привязан к VirtualBox и работает также и с другими средствами виртуализации, например, VMware Workstation, а также поддерживает облачные среды, например Amazon EC2. Инструмент написан на Ruby; при этом его можно использовать в проектах, создаваемых на других языках программирования.

Основной профит от использования:

1. Изолированность - избегаются возможные конфликты с другими окружениями например, основной системой
2. Повторяемость - пересоздать рабочую среду можно за считанные минуты набрав буквально одну команду. Любое изменение распространяется сразу для всех
3. Переносимость - окружение разворачивается под любой системой одним универсальным способом

Во многом его работа опирается на виртуализацию, для которой, по умолчанию, используется VirtualBox. Но в отличие от обычной работы с виртуальной машиной Vagrant создает виртуальную машину доступную только в терминальном режиме, **при этом сама разработка продолжается на хост-машине, а запуск кода на выполнение происходит внутри машины. Vagrant прозрачно прокидывает код внутрь машины и позволяет его запускать.**

Установка:

<https://www.vagrantup.com/downloads>

для Ubuntu

```plaintext
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
```

```plaintext
sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"
```

```plaintext
sudo apt-get update && sudo apt-get install vagrant
```

Первым шагом в настройке виртуальной машины с помощью Vagrant является создание Vagrantfile, который будет содержать все необходимые настройки, это файл на языке **Ruby**, который описывает, как настроить и подготовить виртуальную машину

```plaintext
mkdir vagrant_demo && cd vagrant_demo
vagrant init ubuntu/focal64
```

В результате выполнения этой команды Vagrant создаст файл Vagrantfile

Кроме создания файла, Vagrant скачает на вашу машину образ (image) операционной системы, хранящийся под именем `ubuntu/focal64`. В данном случае речь идет про Ubuntu 20.04

Вместо создания виртуальной машины с нуля, Vagrant предлагает вам воспользоваться базовыми образами для использования "**шаблонов**" виртуальной машины. Эти базовые образы в Vagrant называются **"Vagrant box"**

<https://app.vagrantup.com/boxes/search>

Vagrant box хранятся для каждого пользователя отдельно. Каждый проект создает новую копию "бокса" и никогда не изменяет исходный образ. Это означает, что если у вас есть два проекта, в которых используется один образ Vagrant box, добавление файлов на одной виртуальной машине не повлияет на другую

**Важно! Дальнейшая работы должна происходить в каталоге где находится Vagrantfile**

Просмотре справки по командам

vagrant --help

Старт выполняется командой

`vagrant up`

Она создает виртуальную машину и запускает ее. Если машина уже была создана (предыдущими запусками), то произойдет только старт.

В этот момент уже можно начинать работать с кодом, лежащим в той же папке, что и Vagrantfile. Все изменения автоматически оказываются внутри запущенной виртуальной машины.

Для входа внутрь используется команда

`vagrant ssh`

После выполнения терминал подключается к машине в домашнюю директорию пользователя по умолчанию. В Vagrant это пользователь с именем `vagrant`, который может делать sudo без пароля

Существует возможность обмениваться файлами с хост-системой через папку `/vagrant`. Именно она является общей между хостовой и гостевой машиной

`echo "hello from vagrant" > /vagrant/hello`

Файл hello появится в каталоге <span dir="">\~</span>/vagrant/ubuntu-test хост-системы. В гостевой системе доступ к каталогу /vagrant/ имеет только пользователь vagrant

Остановка виртуальной машины

`vagrant halt`

Отобразить загруженные Vagrant box-ы

<div>

<div>

`vagrant box list`

Физически все виртуалки лежат не рядом с Vagrantfile, а в каталоге <span dir="">\~</span>/VirtualBox VMs/

</div>
</div>Посмотреть состояния всех виртуальных машин

<div>

<div>

`vagrant global-status`

Если ВМ удалялась не через Vagrant, она может остаться в global-status. Лечится это так:

<div>

<div>

`vagrant global-status --prune`

</div>
</div>
</div>
</div>Полностью все удалить

`vagrant destroy`

Vagrant может расширяться плагинами. Полный список можно найти на [wiki](https://github.com/hashicorp/vagrant/wiki/Available-Vagrant-Plugins)

Самый важный из этих плагинов - [vagrant-vbguest](https://github.com/dotless-de/vagrant-vbguest)

**Пример простого Vagrantfile:**

```plaintext
Vagrant.configure(2) do |config|
  # образ системы Ubuntu 20.04 LTS
  config.vm.box = "hashicorp/bionic64"
  # не проверять репозиторий на наличие обновлений
  config.vm.box_check_update = false

  config.vm.provider "virtualbox" do |vb|
    # имя виртуальной машины
    vb.name = "ubuntu-web"
    # объем оперативной памяти
    vb.memory = 2048
    # количество ядер процессора
    vb.cpus = 1
  end
  
  # hostname виртуальной машины
  config.vm.hostname = "ubuntu-web"
end
```

Запускаем и логинимся в созданную виртуальную машину

`vagrant up`

`vagrant ssh`

Проверяем примененную конфигурацию:

```plaintext
hostnamectl
free -h
cat /proc/cpuinfo
```

Можно создать из виртуалки свой box, сказав в каталоге с Vagrantfile:

<div>

<div>

`vagrant package`

</div>
</div>Появится файл package.box

Импорт бокса:

<div>

`vagrant box add myubuntu package.box`\
`vagrant box list`\
`vagrant box remove myubuntu`

</div>
<div>

Vagrant provides the ability to autocomplete commands.

`vagrant autocomplete install --bash`

**Настройка сети**

По умолчанию все виртуальные машины находятся в одной виртуальной LAN и видят друг друга

Добавим подключение типа сетевой мост:

```plaintext
Vagrant.configure(2) do |config|
......
  # настройка сети (сетевой мост на втором интерфейсе)
  config.vm.network "public_network", type: "dhcp", bridge: "wlp2s0",
    name: "wlp2s0"
......
```

Смотрим настройки сети

`ifconfig / ip addr`

Теперь у нас два сетевых интерфейса: eth0 (NAT, добавляется автоматически) и eth1 (сетевой мост, по нашему требованию). Виртуальная машина теперь является частью той же сети, что и хост-система и получает ip-адрес от роутера, на котором запущена служба DHCP.

Присвоение статического IP адреса

```plaintext
Vagrant.configure(2) do |config|
 ......
  # настройка сети (сетевой мост на втором интерфейсе)
  config.vm.network "public_network", ip: "192.168.88.100", bridge: "wlp2s0"
end
```

**Допускается создание нескольких виртуальных машин в одном Vagrantfile:**

```plaintext
Vagrant.configure(2) do |config|
  # образ системы Ubuntu 20.04 LTS
  config.vm.box = "hashicorp/bionic64"
  # не проверять репозиторий на наличие обновлений
  config.vm.box_check_update = false

  # ПЕРВАЯ ВИРТУАЛЬНАЯ МАШИНА
  config.vm.define "srv-web" do |subconfig|
    # имя виртуальной машины
    subconfig.vm.provider "virtualbox" do |vb|
      vb.name = "srv-web"
    end
    # hostname виртуальной машины
    subconfig.vm.hostname = "srv-web"
    # настройки сети
    subconfig.vm.network "public_network", ip: "192.168.0.150", bridge: "wlp2s0"
    # установка пакетов
    # subconfig.vm.provision "apache", type: "shell", inline: "apt-get install -y apache2"
  end

  # ВТОРАЯ ВИРТУАЛЬНАЯ МАШИНА
  config.vm.define "srv-db" do |subconfig|
    # имя виртуальной машины
    subconfig.vm.provider "virtualbox" do |vb|
      vb.name = "srv-db"
    end
    # hostname виртуальной машины
    subconfig.vm.hostname = "srv-db"
    # настройки сети
    subconfig.vm.network "public_network", ip: "192.168.0.151", bridge: "wlp2s0"
    # установка пакетов
    # subconfig.vm.provision "mysql", type: "shell", inline: "apt-get install -y mysql-server"
  end
  
  # обновление системы (для первой и второй)
  # config.vm.provision "update", type: "shell", inline: "apt-get update && apt-get upgrade -y"
end
```

Смотрим статус `vagrant status` Заходим по ssh на конкретную машину, указав ее имя `vagrant ssh srv-web` `vagrant ssh srv-db`

**Установка пакетов**

Для автоматической установки и настройки программного обеспечения предназначена настройка `config.vm.provision` Если в Vagrantfile несколько ВМ тогда используется параметр `subconfig.vm.provision`

```plaintext
Vagrant.configure(2) do |config|
  config.vm.box = "hashicorp/bionic64"
  config.vm.provision "nginx", type: "shell", inline: "echo Installing Nginx; apt-get install -y nginx"
end
```

Если команд много, их удобней вынести в отдельных shell script:

Содержание скрипта provision.sh:

```plaintext
echo 'Updating the system'
apt-get update
apt-get -y upgrade
echo 'Installing nginx web server'
apt-get install -y nginx
```

Добавляем его в Vagrantfile:

```plaintext
Vagrant.configure(2) do |config|
  config.vm.box = "hashicorp/bionic64"
  # для всех виртуальных машин машин
  # config.vm.provision "shell", path: "provision.sh" 
  # для конкретной виртуальной машины
  subconfig.vm.provision "shell", path: "provision.sh"
end
```

</div>\*\*Hashicorp stack\*\*

![hashicorp-stack](uploads/eba908d09da104de99d65fba4e8a2894/hashicorp-stack.png)