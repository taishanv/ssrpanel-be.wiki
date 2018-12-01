使用新版本之前 请一定要先 `docker-compose down`

ubuntu、debian的系统 执行 `curl -fsSL get.docker.com | sh`

centos的系统 使用 [vinga](https://github.com/kszym2002/ssrpanel-be/wiki/Centos%E5%AE%89%E8%A3%85docker-ce%E6%95%99%E7%A8%8B) 大佬的方法进行安装

安装docker-compose 执行

`curl -L "https://github.com/docker/compose/releases/download/1.23.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

`chmod +x /usr/local/bin/docker-compose`

centos 安装docker-compose 执行

`yum -y install epel-release`

`yum -y install python-pip`

`pip install docker-compose`


下载 [caddy.zip](https://github.com/taishanv/ssrpanel-be/releases/download/nginx/caddy.zip) 并且解压

`wget https://github.com/taishanv/ssrpanel-be/releases/download/caddy/caddy.zip`

`unzip caddy.zip -d caddy`

docker-compose 使用说明

进入实例目录
`cd /root/caddy`

部署全部容器
`docker-compose up -d`

只部署ssrmu容器
`docker-compose up -d ssrmu`

查询全部容器log
`docker-compose logs`

查询部分容器log
`docker-compose logs v2ray/ssrmu`

重启全部容器
`docker-compose restart`

重启部分容器
`docker-compose restart v2ray/ssrmu/caddy`

更新容器到最新
`docker-compose down`
`docker-compose pull`
`docker-compose up -d`
卸载全部容器
`docker-compose down`

配置修改
v2ray

`vi /v2ray/config.json`

已经配置好 WS方式 端口990 WS路径为/panda 传入端口7781
勿更改990端口，此端口不在公网出现不占用你公网端口
传入端口修改后 请记得之后出现这个端口都要相应更改
WS路径更改的 请相应更新 ……/caddy/caddyfile 配置下proxy /panda v2ray:990

`vi /varay/config.properties`

v2ray.grpc.port=7781 与修改后的传入端口一致
v2ray.alter-id=16 与前端一致
node.id=1 与前端ID一致
node.traffic-rate=1.0 与前端流量比一致
数据库部分修改成自己的
docker-compose.yml

当你的传入端口发生改变 请修改
ports:
- "7781:7781"
caddy

证书由caddy帮你完成签发，你无需配置证书

`vi /caddy/caddyfile`

只需修改网址和邮箱即可

`http://xx.xx {`
`redir https://xx.xx{url}`
`}`
`xx.xx`
`{`
  `root /srv/www`
  `tls x@gmail.com`
  `proxy /panda v2ray:990 {`
    `websocket`
    `header_upstream -Origin`
  `}`
`}`

ssrmu

`vi /ssrmu/user-config.json`

"redirect": ["127.0.0.1:443"] 默认反代443端口 访问ssr端口自动跳转2048小游戏

需要单端口多用户 自行修改配置

`vi /ssrmu/usermysql.json`

修改成自己的数据库
dns.conf
可以自定义成自己喜欢的DNS










