#### 目的
WSLのUbuntu側でもDockerコマンドを利用できるようにする。

#### Dockerインストール手順
1. Docker for WindowsのSettingsで「Expose daemon on tcp://localhost:2375 without TLS」にチェックをいれる。
2. Ubuntu(WSL)で下記コマンドを実行し、Windows側Dockerにアクセスできるようにする
```
echo "export DOCKER_HOST=tcp://localhost:2375" >> ~/.bashrc && source ~/.bashrc
```
3. sudo apt udpate
4. curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
5. 
```
sudo -E add-apt-repository "deb [arch=amd64] \
https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) \
stable"
```
6. sudo apt-get install -y docker-ce docker-ce-cli containerd.io
7. docker --version
8. docker ps -a

No8のコンテナ一覧の結果は、Windows側で実行した結果と同じ。

#### docker-composeインストール手順
1. [公式サイト](https://docs.docker.com/compose/install/)にある通りに実行。
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.25.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
2. 権限付与
```
sudo chmod +x /usr/local/bin/docker-compose
```
3. docker-compose --version


