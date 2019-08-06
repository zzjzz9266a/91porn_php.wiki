阅读本教程前最好先看一下aria2版本的[使用简介](https://github.com/zzjzz9266a/91porn_php/wiki/Aria2%E7%89%88%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)，方便错误排查

### 1. 首先需要把docker容器运行起来
```
docker run -d --name 91porn \
-p 80:80 -p 6800:6800 -p 8080:8080 \
-v [YOUR DIRECTORY]:/root/91porn/videos \
-e "PROXY=127.0.0.1:1087" \
zzjzz9266a/91porn-crawler
```
端口说明：
* 80：`Web管理界面`
* 6800：`aria2`对外接口
* 8080：视频文件web下载（可有可无）

代理：
* PROXY：只能用http代理，且必须是宿主的ip，不能是 `127.0.0.1`

### 2. 进入容器内部运行php代码，或者用 `docker exec` 命令
```
docker exec -it 91porn php /root/91porn/91porn.php
//或者
docker exec -it 91porn php /root/91porn/91all.php
```

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/1557031973563.jpg?Expires=1557035637&OSSAccessKeyId=TMP.AgGMTz6EJzdCyHNIOg8lUovh5GhUXn_X19joioct4CAWgtI2AJNYxojZ0QorADAtAhQJg8okZMTcBB4s_MrIteBFPEWdawIVAPPPtOKDLnh0zYyACD3Cuv06n37G&Signature=RII2AGuIYFF%2BCNW%2BPQQl2vu%2FKTc%3D)

只要出现提交 `aria2` 成功，就可以到web管理页面查看下载进度了，地址为宿主机在网内的ip地址，对应之前的映射端口，类似`http://192.168.50.134:80`

![](https://pic2.zhimg.com/80/v2-59b84e61f6c4b6d86747edcbe7391943_hd.jpg)

### 3. 群晖用户需要ssh连接，如果嫌麻烦的话，可以直接设为定时任务

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/1557031425782.jpg?Expires=1557035621&OSSAccessKeyId=TMP.AgGMTz6EJzdCyHNIOg8lUovh5GhUXn_X19joioct4CAWgtI2AJNYxojZ0QorADAtAhQJg8okZMTcBB4s_MrIteBFPEWdawIVAPPPtOKDLnh0zYyACD3Cuv06n37G&Signature=Hqtmpn8Hv4MwkZafYwrF%2BAKZMQQ%3D)

不过还是建议进入终端运行，可以看到实时进度

### 4. 配合代理使用[ss-privoxy](https://github.com/zzjzz9266a/ss-privoxy)
因为 `aria2` 不支持 `socks5` 代理，所以ss的原生代理无法使用，需要转接一层变为http代理
```
docker run -d --name ss-privoxy -p 8118:8118  \
  -e "SERVER_ADDR={SS服务器地址}" \
  -e "METHOD={加密方法}" \
  -e "PASSWORD={SS密码}" \
  -e "SSPORT={SS端口号}" \
  -e "PROXYPORT=8118" zzjzz9266a/ss-privoxy
```
每一个环境变量都对应了使用ss的时候填写的内容，`PROXYPORT` 映射了到宿主的http代理端口；

容器启动以后将宿主的地址填到 `aria2` 的代理上，注意，不能填 `127.0.0.1` ，因为对aria2而言，`127.0.0.1` 指向的是 `91porn` 容器，而 `91porn` 容器上是没有代理的

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/1557034944991.jpg?Expires=1557038582&OSSAccessKeyId=TMP.AgGMTz6EJzdCyHNIOg8lUovh5GhUXn_X19joioct4CAWgtI2AJNYxojZ0QorADAtAhQJg8okZMTcBB4s_MrIteBFPEWdawIVAPPPtOKDLnh0zYyACD3Cuv06n37G&Signature=uLyngtYu8ewb55ql8KD04rlYfuw%3D)
