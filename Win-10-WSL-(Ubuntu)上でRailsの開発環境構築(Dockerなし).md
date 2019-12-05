#### 目的
Windows 10のWSL(Ubuntu)にRailsの開発環境を構築する。ここではDockerを使用しない。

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
1. sudo apt-get install mysql-server mysql-client libmysqlclient-dev
2. sudo service mysql status
3. sudo service mysql start
4. sudo mysql_secure_installation
5. sudo mysql -u root -p

#### Node.jsのインストール
1. sudo apt install -y nodejs npm
2. sudo npm install n -g
3. sudo n stable
4. sudo apt purge -y nodejs npm
5. exec $SHELL -l
6. node -v

#### Yarnのインストール（hadoopのyarnとは違うので）
1. curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
2. echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
3. sudo apt update
4. sudo apt install yarn
5. yarn --version

#### プロジェクトのひな型作成
1. rails new hello -d mysql
2. gem install mysql2 -v '0.5.3' --source 'https://rubygems.org/'
3. rails new hello -d mysql
