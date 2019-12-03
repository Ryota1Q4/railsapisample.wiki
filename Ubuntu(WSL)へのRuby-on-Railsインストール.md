Windows 10のWSLでUbuntu入れて、Rails等のインストールしたときのメモ

#### Rubyに必要なソフトのインストール
1. sudo apt-get update
2. sudo apt-get install git gcc build-essential libreadline-dev zlib1g-dev libssl-dev

#### rbenvのインストール
1. git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
2. echo 'export PATH="$HOME/.rbenv/bin:$HOME/.rbenv/shims:$PATH"' >> ~/.bash_profile
3. echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
4. exec $SHELL -l

#### ruby-buildのインストール
1. git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build

#### ruby 2.6.5のインストール
1. rbenv install 2.6.5
2. rbenv global 2.6.5
3. rbenv versions
4. ruby -v
5. gem list

#### rails のインストール
1. gem install rails

#### Mysqlのインストール
1. sudo apt-get install mysql-server mysql-client
2. sudo service mysql status
3. sudo service mysql start
4. sudo mysql_secure_installation
5. sudo mysql -u root -p
