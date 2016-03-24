# 更改root密码

  use mysql
  update user set password=password('Abcd1234') where user='root';

# 开启远程访问

  grant all privileges on *.* to 'root'@'%' identified by 'Abcd1234' with grant option;

# 创建新库

  CREATE SCHEMA `gogs` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci ;
  use gogs

#创建用户并开启远程访问

  grant all privileges on *.* to 'kuuyee'@'%' identified by '123456' with grant option;




#docker gogs

sudo docker run --name=gogs-data --entrypoint /bin/true gogs/gogs

sudo docker run -it --name=gogs --volumes-from gogs-data -p 10022:22 -p 7777:3000 gogs/gogs
