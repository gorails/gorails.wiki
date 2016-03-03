## O que será instalado

* Nginx
* Unicorn
* Rbenv
* Rails 4.2.5.2
* PostgreSQL

### Rbenv

Bem pessoalmente já utilizei o RVM para desenvolver, mas minhas lembranças com ele não foram muito boas, as vezes tinha alguma dificuldade para configurar e o rvm não e muito clean e colocava alguns lixos no sistema. Hoje eu prefiro utilizar o RBENV.
Mas primeiro vamos, instalar algumas dependências:

```shell
$ sudo apt-get update
$ sudo apt-get install curl git-core build-essential zlib1g-dev libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libcurl4-openssl-dev libxml2-dev libxslt1-dev python-software-properties
```
Agora , vamos instalar rbenv em seu diretório home e adicionar alguns comandos para o seu .bashrc
```shell
$ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
```
Agora, vamos reiniciar o shell e ter certeza de que o Rbenv esta instalado corretamente.
```shell
$ exec $SHELL
$ type rbenv
#=> "rbenv is a function"
```