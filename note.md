# 轻量级办公平台

#### 需要安装的包
    django==1.11.6
    django-crispy-forms
    django-import-export
    django-reversion
    django-formtools
    future
    httplib2
    six
    xlwt
    xlsxwriter
    mysqlclient
    pillow



###
基于django框架开发的轻量级办公平台，主要模块有：权限控制、资产（库存）管理、设备管理、客户信息管理和工单流程管理，其目的在于建立一套规范化、统一化和清晰化的标准服务流程，能够清晰的处理、记录和追踪服务流程，同时依赖于工单流程模块，建立技术服务文档共享库，让技术人员相互协作，分享经验，提升服务技术水平。
这套系统的开发主要是为了规范当前公司服务流程，改变服务混乱，项目多人多次服务无交接的问题，同时将公司资产（库存）和销售的设备一起做了集中管理和服务跟踪。

# 1 功能介绍
## 1.1 权限管理功能介绍

# 3 安装说明
 系统运行环境 centos7 python3.6 mysql 5.6, 系统需要安装 docker , docker-compose<br> 

进入项目目录<br>
$ cd gistandard <br>
$ mkdir -p /sandbox/nginx <br>
$ cp config/nginx.conf /sandbox/nginx/ <br>
$ cp -r media /sandbox <br>
$ vim /sandbox/nginx/nginx.conf <br>
修改nginx配置文件中 server标签下的 server_name 为你系统的地址IP 或域名（sandbox安装完成通过这个地址来访问）<br>
$ docker-compose up -d <br>
等等等等.....<br>
查看容器运行状态：<br>
$ docker-compose ps <br>
       Name                     Command               State         Ports       <br>
--------------------------------------------------------------------------------<br>
gistandard_mysql_1   docker-entrypoint.sh mysql ...   Up      3306/tcp          <br>
gistandard_web_1     bash -c uwsgi config/sandb ...   Up      0.0.0.0:80->80/tcp<br>

导入数据库：<br>
$ docker cp db_tools/data/basic_data.sql gistandard_mysql_1:/tmp <br>
$ docker-compose exec mysql bash<br>
$ mysql -uddadmin -p1234@abcd.com gistandard < /tmp/basic_data.sql <br>

导入数据库就可以正常访问系统了 <br>
http://your_ip   初始用户 admin  密码 !qaz@wsx <br>
