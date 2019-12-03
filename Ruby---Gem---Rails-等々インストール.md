Windows 10のWSLでUbuntu入れて、Rails等のインストールしたときのメモ

#### Rubyに必要なソフトのインストール
*`$ sudo apt-get update`
*`$ sudo apt-get install git gcc build-essential libreadline-dev zlib1g-dev libssl-dev`

# rbenvのインストール
3. git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
4. echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
5. echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
6. exec $SHELL -l

# ruby-buildのインストール
7. git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build

# ruby 2.6.5のインストール
8. rbenv install 2.6.5
9. rbenv global 2.6.5