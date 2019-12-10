1. Docker for WindowsのSettingsで「Expose daemon on tcp://localhost:2375 without TLS」にチェックをいれる。
2. Ubuntuで下記コマンドを実行し、Windows側Dockerにアクセスできるようにする
```
echo "export DOCKER_HOST=tcp://localhost:2375" >> ~/.bashrc && source ~/.bashrc
```

