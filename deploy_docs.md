#cloudlink-omega原仓库:https://github.com/cloudlink-omega

#测试服务器:centos:7

前提条件:golang版本>=1.24.5,docker已安装

创建目录

```shell

mkdir cloudlink-omega && cd cloudlink-omega

```

克隆cloudlink-omega经过修改后的仓库:

```shell

git clone https://gitcode.com/cl-bak-doc/backend

git clone https://gitcode.com/cl-bak-doc/accounts

git clone https://gitcode.com/cl-bak-doc/signaling

git clone https://gitcode.com/cl-bak-doc/storage

```

进入backend

```shell

cd backend

```

安装依赖

```shell

go build .

```

使用docker运行mariadb:

```shell

docker pull mariadb:latest

docker run -d \

  --name mariadb-container \

  -e MYSQL_ROOT_PASSWORD=@qwert123456 \

  -p 3306:3306 \

  mariadb:latest


//或者：docker run -d --name mariadb-container -e MYSQL_ROOT_PASSWORD=@qwert123456 -p 3306:3306 mariadb:latest
```

连接mariadb服务器:

```shell

docker exec -it mariadb-container mariadb -uroot -p@qwert123456

```

```sql

-- 创建数据库

CREATE DATABASE clomega;

```

按下ctrl+D退出实时容器终端

复制配置文件

```shell

cp .env.example .env

```

生成openssl私钥

```shell

openssl rand 32 | base64

```

填写配置文件

```shell

vim .env

```

填写示例:

```

SERVER_URL这一行填写你服务器访问的地址。例如我服务器的公网ip是1.2.3.4我在端口3000上运行则填写1.2.3.4:3000

API_URL填写账户服务器监听的接口，建议填0.0.0.0:你要开放的端口

API_DOMAIN建议填*

SERVER_SECRET填你刚才用openssl生成的密钥

PRIMARY_WEBSITE暂时未知建议不进行更改

SERVER_NAME个性化服务器信息可自定义例如[CN]-[GD]-[name]

ALLOWED_DOMAINS建议填*,除非你知道你在干什么并且了解怎么连接到服务端(此处在原版cloudlink中填*会出现的恶性bug已修复)

TURN_ONLY建议不更改

配置你的smtp邮件服务器地址:

  USE_EMAIL=false   #设置为true启动邮件服务器

  EMAIL_SERVER=     #不带ssl的smtp服务器地址

  EMAIL_PORT=       #smtp服务器端口

  EMAIL_USERNAME=   #用户名

  EMAIL_PASSWORD=   #授权密钥

HOSTED_PATH建议不更改

配置数据库:

  DB_USERNAME=root    #数据库用户名,这里使用刚才docker-run运行的mariadb用户名

  DB_PASSWORD=@qwert123456  #数据库密码

  DB_HOST=0.0.0.0    #建议填0.0.0.0访问mariadb数据库

  DB_PORT=3306       #端口

  DB_DATABASE=clomega   #数据库名称

  CONVERT_OLD_DB=false  #暂时不用管

  OLD_DB=clomega_old    #暂时不用管

```

退出vim编辑器

使用

    go run .

运行服务器

到了这一步，如果服务器能正常运行，说明你部署成功了，恭喜你!

