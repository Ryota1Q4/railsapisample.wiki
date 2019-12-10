1. sudo apt udpate
2. curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
3. 
'''
sudo -E add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) \
stable"
'''
4.sudo apt-get install -y docker-ce docker-ce-cli containerd.io
5. 

Docker for WindowsのSettingsで「Expose daemon on tcp://localhost:2375 without TLS」にチェックをいれる。
2. Ubuntuで下記コマンドを実行し、Windows側Dockerにアクセスできるようにする
```
echo "export DOCKER_HOST=tcp://localhost:2375" >> ~/.bashrc && source ~/.bashrc
```

