**<span dir="">Инфраструктуры как код (IaC)</span>**<span dir=""> - позволяет создать инфраструктуру, обеспечивающую автоматическое, быстрое и повторяющееся предоставление доступа.</span>

<span dir="">Это ключевой компонент DevOps, так же, как управление версиями, непрерывная интеграция и непрерывное развертывание.</span>

<span dir="">Инфраструктура как код может помочь в решении следующих задач:</span>

* <span dir="">Увеличение скорости: автоматизация выполняется быстрее, чем вручную с использованием интерфейса для развертывания ресурсов.</span>
* <span dir="">Повышение надежности: при большом размере инфраструктуры можно легко настроить ресурс в неправильной последовательности. Благодаря IaC ресурсы всегда предоставляются и настраиваются в точности так, как заявлено.</span>
* <span dir="">Поддержка экспериментов, тестирования и оптимизации: поскольку "инфраструктура как код" значительно ускоряет и упрощает подготовку новой инфраструктуры, можно вносить экспериментальные изменения и тестировать их</span>

**Terraform** - это инструмент для создания декларативного кода, который позволяет использовать язык высокого уровня, называемый HCL (HashiCorp Configuration Language) для описания нужной облачной или локальной инфраструктуры "конечного состояния"

![terraform](uploads/65fcab1648840e314e11f98fd4edbd8a/terraform.png)

Провайдеры — это плагины для работы с API того или иного сервиса.

<https://registry.terraform.io/browse/providers>

Устанавливаем:

<https://learn.hashicorp.com/tutorials/terraform/install-cli>

Добавляем функцию автодополнения

`touch \\\~/.bashrc`

`terraform -install-autocomplete`

Проверяем версию:

`terraform --version`

**Автоматизация создание ресурсов на AWS**

Создаем каталог для файлов проекта:

`mkdir terraform/aws`

Документация по работе с провайдером AWS

<https://registry.terraform.io/providers/hashicorp/aws/latest/docs>

Создаем файл конфигурации нашей инфраструктуры:

`touch aws.tf`

Открываем его в Visual Studio Code

`. code`

Добавляем плагин в Visual Studio Code для работы с Terraform

<https://marketplace.visualstudio.com/items?itemName=HashiCorp.terraform>

Создаем аутентификацию с AWS для этого добавим пользователя:

Web консоль AWS >AIM > Users > Add user

C доступом: <span dir="">Access key - Programmatic access</span> > AdministratorAccess

Запоминаем <span dir="">Access key ID</span> and <span dir="">Secret access key</span>

Смотрим в документации раздел [Static Credentials](https://registry.terraform.io/providers/hashicorp/aws/latest/docs#static-credentials) и записываем данные в файл `aws.tf`

<https://registry.terraform.io/providers/hashicorp/aws/latest/docs>

```plaintext
provider "aws" {
  region     = "eu-central-1"
  access_key = "AKIXXXXXXXXXXXXXXX"
  secret_key = "3AkQwFI8w6XsICuxxxxxxxxxxxxxx"
}
```

Добавляем EC2 инстанс:

<https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance#network-and-credit-specification-example>

```plaintext
resource "aws_instance" "web" {
  ami           = "ami-05f7491af5eef733a"
  instance_type = "t2.micro"

  tags = {
    Name = "Web-Server"
  }
}
```

Инициализируем рабочий каталог:

`terraform init`

<span dir="">Команда используется для инициализации рабочего каталога, содержащего файлы конфигурации</span>, находиться в этом же каталоге `.terraform`

<span dir="">Это первая команда, которую следует запустить после написания новой конфигурации Terraform</span>

Cоздаеv план выполнения

`terraform plan`

По умолчанию создание плана состоит из:

* Чтение текущего состояния уже существующих объектов, чтобы убедиться, что состояние Terraform актуально.
* Сравнение текущей конфигурации с предыдущим состоянием и выявление любых различий.
* Предложение набора действий по изменению

Сама по себе команда плана фактически не выполнит предлагаемые изменения, поэтому можно использовать эту команду, чтобы проверить, соответствуют ли предлагаемые изменения ожидаемым, прежде чем применять изменения.

Выполняем действия предложенные в плане

`terraform apply`

Чтобы не подтверждать каждый раз, можно использовать команду

`terraform apply --auto-approve` 

Проверяем создание инстанса в консоле

**При запуске еще раз комманды apply ничего не произойдет - в этом и преимущество terraform по сравнению с другими системами управления конфигурациями, например если бы мы запустили повторно ansible playbook с таким же функционалом, он бы нам созда еще один инстанс в дополнение к уже существующему!**

Это достигается за счет файла сохраненного состояния `terraform.tfstate` в текущем каталоге

Создаем второй сервер (добавляем еще одну ресурсную запись):

```plaintext
resource "aws_instance" "web2" {
  ami           = "ami-05f7491af5eef733a"
  instance_type = "t2.micro"

  tags = {
    Name = "Web-Server2"
  }
}
```

Также можно было просто уже к существующей секции по добавлению инстанса добавить парамент

`count = "2"`

**Terraform - единый источник правды для нашей инфраструктуры!**

Добаляем тег в ручную через AWS console

`terraform apply`

Приведет состояние - на описанное в Terraform

**Но при таком создании мы не можем залогиниться, т.к. не указывали ключи для ssh**

Вытягиваем публичный ключ

`ssh-keygen -y -f AWS-key.pem`

Если ключа нет - генерируем новый `ssh-keygen` и добавить его при помощи terraform

```plaintext
resource "aws_key_pair" "deployer" {
  key_name   = "aws_rsa"
  public_key = "ssh-rsa......"
}
```

Но можно создать из веб интерфейса EC2 > Network & Security > Key pairs > Create key pair

![tf0](uploads/077d42239a37a1902803319d26271cb8/tf0.png)

И после указать параметр `key_name= "terraform-key"` при создании инстанса

```plaintext
resource "aws_instance" "web" {
  ami           = "ami-05f7491af5eef733a" # здесь захардкожено
  instance_type = "t2.micro"
  count = 1
  key_name= "terraform-key" # такое же название как и в амазон веб мордочке(конкретного региона)

  tags = {
    Name = "Web-Server"
  }
}
```

<https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/key_pair>

**Для удаления инстансов -** можно удалить код описания инстанса или поставить `count = 0`

**Чтобы удалить все**: `terraform destroy`

Данные для подключения к AWS не нужно хранить в основных файлы т.к. по ошибке мы можете синхронизировать выши изменения во внешний git репозиторий и если он публичный к ним получат доступ другие пользователи!

<https://registry.terraform.io/providers/hashicorp/aws/latest/docs#environment-variables>


**Прописываем в .bashrc**
```plaintext
export AWS_ACCESS_KEY_ID="anaccesskey"
export AWS_SECRET_ACCESS_KEY="asecretkey"
export AWS_DEFAULT_REGION="us-west-2"
```

Как вариант записать в bashrc пользователя, чтобы они экспортировались при запуске bash

**Cоздание web сервера:**

```plaintext
provider "aws" {
  region     = "eu-central-1"
  access_key = "AKIAVJGFFCOQUPIDQFCU"
  secret_key = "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"
}


resource "aws_instance" "web" {
  ami           = "ami-05f7491af5eef733a"
  instance_type = "t2.micro"
  count = 1
  key_name = "terraform-key"
  vpc_security_group_ids = [aws_security_group.main.id]
  user_data = <<EOF
#!/bin/bash
apt update -y
apt install nginx -y
EOF

  tags = {
    Name = "Web-Server"
  }
}

resource "aws_security_group" "main" {
 egress {
    from_port        = 0
    to_port          = 0
    protocol         = "-1"
    cidr_blocks      = ["0.0.0.0/0"]
  }
 
 ingress {
    description      = "WEB from VPC"
    from_port        = 80
    to_port          = 80
    protocol         = "tcp"
    cidr_blocks      = ["0.0.0.0/0"]
  }
}
```