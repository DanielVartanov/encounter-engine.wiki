# Введение:
Первое с чем я столкнулся, это то, что инструкция по Ubuntu мне просто не подошла, по ходу дела вылазили ошибки и я так и не смог запустить у себя на VDS данную прогу. Пришлось много гуглить и тыкаться методом проб и ошибок, но спустя какоето время, таки удалось получить рабочую версию, итак по порядку:

# Шаг 1
## УСТАНОВКА RUBY ON RAILS 3

**Ну сначала ставим пакеты необходимые для сборки и компилляции:**
`sudo apt-get install build-essential bison openssl curl git-core zlib1g zlib1g-dev libssl-dev libyaml-dev libsqlite3-0 libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev git-core libmysqlclient15-dev`

**Создаем нужные дирректории и устанавливаем RVM:**
`mkdir -p ~/.rvm/src/ && cd ~/.rvm/src && rm -rf ./rvm/ && git clone git://github.com/wayneeseguin/rvm.git && cd rvm && ./install`

**Устанавливаем руби, рельсы и прочие гемы в RVM:**
* `rvm install 1.9.2`
* `rvm list`
* `rvm 1.9.2`
* `rvm 1.9.2 --default`
* `rvm system`
* `gem install tzinfo builder memcache-client rack rack-test rack-mount erubis mail text-format thor bundler i18n mysql execjs therubyracer`
* `gem install rails --pre`
* `gem 'execjs'`
* `gem 'therubyracer'`

**Возвращаемся в корень**
`cd --`

# Шаг 2
## Устанавливаем код движка и доставляем Ruby

**Качаем код движка:**

`git clone git://github.com/DanielVartanov/encounter-engine.git`

**Устанавливаем и запускаем необходимые пакеты Ruby**
* `sudo gem install bundler`
* `cd encounter-engine`
* `rvm install ruby-2.0.0-p247`
* `rvm use ruby`
* `bundle install`

**Обновляем базу:**

`bundle exec rake db:migrate`

**Запускаем и наслаждаемся:**

`bundle exec merb`


P.S. На убунту так и не смог поднять, постоянно выдавало :

_Installing linecache (0.43)_
_Gem::Installer::ExtensionBuildError: ERROR: Failed to build gem native extension._

Как разберусь попробую дополнить руководство