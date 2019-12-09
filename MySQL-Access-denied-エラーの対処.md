#### 事象
MySQLをインストール後、railsからMySQLにアクセスできない。また、sudoしないと、mysqlコマンドでDBにログインできない。

エラーメッセージ：
```
MySQL: ERROR 1698 (28000): Access denied for user 'root'@'localhost'
```

#### 対処法
1. sudo mysql -u root
2. mysql.userのpluginカラム値を更新
```
mysql> select user, host, plugin from mysql.user;
+------------------+-----------+-----------------------+
| user             | host      | plugin                |
+------------------+-----------+-----------------------+
| root             | localhost | auth_socket           |
| mysql.session    | localhost | mysql_native_password |
| mysql.sys        | localhost | mysql_native_password |
| debian-sys-maint | localhost | mysql_native_password |
+------------------+-----------+-----------------------+
4 rows in set (0.00 sec)
 
mysql> update mysql.user set plugin = 'mysql_native_password';
Query OK, 1 row affected (0.01 sec)
Rows matched: 4  Changed: 1  Warnings: 0

mysql> select user, host, plugin from mysql.user;
+------------------+-----------+-----------------------+
| user             | host      | plugin                |
+------------------+-----------+-----------------------+
| root             | localhost | mysql_native_password |
| mysql.session    | localhost | mysql_native_password |
| mysql.sys        | localhost | mysql_native_password |
| debian-sys-maint | localhost | mysql_native_password |
+------------------+-----------+-----------------------+
4 rows in set (0.00 sec)

mysql> exit
```
3. sudo service mysql stop
4. sudo service mysql start
5. (sudoなしで) mysql -u root