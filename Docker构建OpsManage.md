要求具备一定docker基础：
构建步骤：
```
$ mkdir -p /data/opsmanage
```
$ cd /data/opsmanage
$ git clone https://github.com/welliamcao/OpsManage.git
$ vim Dockerfile
FROM centos:latest
RUN yum install -y wget git zlib zlib-devel readline-devel sqlite-devel bzip2-devel openssl-devel gdbm-devel libdbi-devel ncurses-libs kernel-devel libxslt-devel libffi-devel python-devel mysql-devel zlib-devel sshpass libtool make
RUN cd /usr/local/src && wget --no-check-certificate https://github.com/pypa/pip/archive/1.5.5.tar.gz -O pip-1.5.5.tar.gz && wget --no-check-certificate https://pypi.python.org/packages/f7/94/eee867605a99ac113c4108534ad7c292ed48bf1d06dfe7b63daa51e49987/setuptools-28.0.0.tar.gz#md5=9b23df90e1510c7353a5cf07873dcd22
RUN cd /usr/local/src && tar -xzvf setuptools-28.0.0.tar.gz && tar -xzvf pip-1.5.5.tar.gz && cd setuptools-28.0.0 && python setup.py install && cd ../pip-1.5.5 && python setup.py install
#COPY requirements.txt /usr/local/src
#RUN cd /usr/local/src && pip install -r requirements.txt
RUN mkdir -p /etc/ansible/ && echo -ne "[defaults]\nlibrary = /usr/share/ansible/my_modules/\nhost_key_checking = False\n" > /etc/ansible/ansible.cfg
#COPY ansible.cfg /etc/ansible/ansible.cfg
RUN pip install django==1.8.17 Celery==3.1.23 django-celery==3.1.17 celery-with-redis djangorestframework paramiko ansible==2.3.1 supervisor redis MySQL-python DBUtils anyjson amqp
EXPOSE 8000
:wq 保存退出

2、Docker build构建基础镜像：
$ docker build -t django-rest:base .
注：第一次构建时间会很长，要注意等待或者是否出错

3、修改OpsManage setting.py配置文件里面的MySQL与Redis设置
$ vim /data/opsmanage/OpsManage/OpsManage/settings.py

4、Docker run运行刚刚构建的镜像
$ docker run -it --name=opsmanage -v /data/opsmanage/OpsManage:/mnt/OpsManage -p 8000:8000 django-rest:base python /mnt/OpsManage/manage.py runserver 0.0.0.0:8000