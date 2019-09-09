一、clone代码：
```
$ cd /mnt
$ git clone https://github.com/welliamcao/OpsManage.git
```
二、构建代码
```
$ cd OpsManage
$ sh docker/build.sh
```
三、修改存储相关配置
```
$ vim conf/opsmanage.ini

修改下面配置
[db]
engine = mysql
host = db  #必须改成db
port = 3306
user = your_account
password = your_password
database = opsmanage


[redis]
host = redis #必须改成redis
port = 6379
password =
ansible_db = 3
celery_db = 4
default_db = 0


[amqp]
host = rabbitmq  #必须改成rabbitmq
port = 5672
user = guest
password = guest

其他配置视自己情况修改，如果没有可以设置enable = false
```
四、修改docker配置
```
$ cd /mnt/OpsManage/docker
$ vim docker-compose.yml
修改里面的db, ops_web两个service下面的变量值

MYSQL_USER="your_account"
MYSQL_PASSWORD="your_password"
MYSQL_ROOT_PASSWORD="your_root_password"

$ vim /mnt/OpsManage/OpsManage/settings.py文件里面的DEBUG设置为DEBUG = True
$ docker-compose up -d
```

五、浏览器访问http://ip:8000 默认账户密码是admin/admin