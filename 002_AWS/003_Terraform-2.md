**Реализуем следующую схему при помощи terrafrom**

![vpc](uploads/313a671a5ca8e98c2df12ee61640bb86/vpc.png)

<https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc>

```plaintext
provider "aws" {
  region     = "eu-central-1"
  access_key = "AKIAVJGFFCOQ33Q6VKMV"
  secret_key = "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"
}

resource "aws_vpc" "actpro-vpc" {
     cidr_block = "10.0.0.0/16"
      tags = {
        Name = "ActPRO-NET"
  }
}
```

Создам две подсети публичную и приватную

<https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/subnet>

```plaintext
resource "aws_subnet" "front-end-net" {
  vpc_id     = aws_vpc.actpro-vpc.id
  cidr_block = "10.0.1.0/24"

  tags = {
    Name = "Public-net"
  }
}

resource "aws_subnet" "back-end-net" {
  vpc_id     = aws_vpc.actpro-vpc.id
  cidr_block = "10.0.2.0/24"

  tags = {
    Name = "Private-net"
  }
}
```

Создаем еще одну сеть и после удалим ее - мосмотрим как удаляются ресурсы

```plaintext
resource "aws_subnet" "Test-net-3" {
  vpc_id     = aws_vpc.actpro-vpc.id
  cidr_block = "10.0.2.0/24"

  tags = {
    Name = "Test-3"
  }
}
```

Если мы зайдем в созданную VPC - увидим что за нас была создана таблица маршрутизации

![tf1](uploads/67f15c5cceadc809f001bfd7aae68017/tf1.png)

Используя которую нельзя выйти в интернет

![tf2](uploads/85bd5f5cc8b973da13aaa3ba9fcf0f90/tf2.png)

Чтобы исправить это создаем маршрутизатор - Internet GW

<https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/internet_gateway>

```plaintext
resource "aws_internet_gateway" "Actpro-gw" {
  vpc_id = aws_vpc.actpro-vpc.id

  tags = {
    Name = "Actpro-gw"
  }
}
```

Создаем таблицу маршрутизации в которой трафик будет идти через созданный нами IGW

<https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table>

```plaintext
resource "aws_route_table" "Actpro-RT" {
  vpc_id = aws_vpc.actpro-vpc.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.Actpro-gw.id
  } 

  tags = {
    Name = "Actpro-RT-Front"
  }
}
```

Пока к нашей таблице маршрутизации не привязана не одна сеть - нужно привязать front

![tf3](uploads/67f3afde5227c7ab5909652df90944c1/tf3.png)

Присоединение сети Front (с доступом в интернет) к нашей таблице маршрутизации <https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table_association>

```plaintext
resource "aws_route_table_association" "a-front-net" {
  subnet_id      = aws_subnet.front-end-net.id
  route_table_id = aws_route_table.Actpro-RT.id
}
```

Создаем Security Group и разрешим в ней порты 22 и 80

<https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group>

```plaintext
resource "aws_security_group" "actpro-sg" {
  name        = "ssh-web"
  description = "Allow 22 and 80 ports traffic"
  vpc_id      = aws_vpc.actpro-vpc.id

  ingress {
    description      = "SSH from VPC"
    from_port        = 22
    to_port          = 22
    protocol         = "tcp"
    cidr_blocks      = ["0.0.0.0/0"]
  }

  ingress {
    description      = "WEB from VPC"
    from_port        = 80
    to_port          = 80
    protocol         = "tcp"
    cidr_blocks      = ["0.0.0.0/0"]
  }

  egress {
    from_port        = 0
    to_port          = 0
    protocol         = "-1"
    cidr_blocks      = ["0.0.0.0/0"]
  }

  tags = {
    Name = "ssh-web-sg"
  }
}
```

Создание инстанса

<https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance#network-and-credit-specification-example>

Запрашиваем при помощи data образ с которого будем разворачивать инстанс

```plaintext
data "aws_ami" "ubuntu-latest" {
  most_recent = true

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-focal-20.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  owners = ["099720109477"] # Canonical 
}
```

Добавляем инстанс

```plaintext
resource "aws_instance" "web-server" {
  ami           = data.aws_ami.ubuntu-latest.id
  instance_type = "t2.micro"
  subnet_id = aws_subnet.front-end-net.id
  vpc_security_group_ids = [aws_security_group.actpro-sg.id]
  associate_public_ip_address = true

  key_name = "terraform-key"
  

  tags = {
    Name = "web-server"
  }
}
```

Выведем публичный IP нашего инстанса

```plaintext
output "ec2_public_ip" {
  value = aws_instance.web-server.public_ip
}
```

Для того чтобы вывести все значения просто:

`value = aws_instance.web-server` 

В выводе должно быть значение публичного IP

`Changes to Outputs: ec2_public_ip = "123.123.xxx.xxx"`

<https://www.terraform.io/language/state>

<https://www.terraform.io/language/resources/provisioners/syntax>

*Если создаем свое vpc, у него должны быть subnet, internet gateway(шлюз), и route table(таблица маршрут для выхода в интр или...)*