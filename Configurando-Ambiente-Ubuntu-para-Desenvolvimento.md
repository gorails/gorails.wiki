## O que será instalado

* Rbenv
* Ruby
* PostgreSQL

* Rails 4.2.5.2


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

Hora de instalar o Ruby!
```shell
$ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
$ rbenv install 2.2.2
$ rbenv global 2.2.2
```

Esta parte demora um pouco. Va tomar um café!
Pronto?!
Vamos ver se tudo esta correto

```shell
$ ruby -v
ruby 2.1.2p95 (2014-05-08 revision 45877) [x86_64-linux]
```

Se não estiver funcionando provavelmente você vera isto:
```shell
$ ruby -v
The program 'ruby' can be found in the following packages:
 * ruby
 * ruby1.8
Try: apt-get install <selected package>
```
Isto não e bom. Revise as instruções acima não prossiga ate resolver este problema.

Um ultimo passo instale o bundler. Este e realmente rapido.
```shell
$ gem install bundler
```

Você irá me agradecer depois.

### PostgreSQL

Você pode utilizar outros bancos se você quiser como MySQL ou SQLlite porem o projeto já está usando Postgres e nos recomendamos ele.
```shell
$ sudo apt-get install postgresql postgresql-contrib
$ createuser --pwprompt
```

```shell
$ su postgres
$ psql
psql (9.3.5)
Type "help" for help.

postgres=# CREATE DATABASE yourapp_production;
```

