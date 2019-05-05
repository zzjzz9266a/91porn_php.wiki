### 1. 首先需要把docker容器运行起来
```
docker run -d --name 91porn \
-p 80:80 -p 6800:6800 -p 8080:8080 \
-v [YOUR DIRECTORY]:/root/91porn/videos \
zzjzz9266a/91porn-crawler
```
### 2. 进入容器内部运行php代码，或者用docker exec命令
```
docker exec -it 91porn php /root/91porn/91porn.php
//或者
docker exec -it 91porn php /root/91porn/91all.php
```

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/1557031973563.jpg?Expires=1557035637&OSSAccessKeyId=TMP.AgGMTz6EJzdCyHNIOg8lUovh5GhUXn_X19joioct4CAWgtI2AJNYxojZ0QorADAtAhQJg8okZMTcBB4s_MrIteBFPEWdawIVAPPPtOKDLnh0zYyACD3Cuv06n37G&Signature=RII2AGuIYFF%2BCNW%2BPQQl2vu%2FKTc%3D)

只要出现提交aria2成功，就可以到web管理页面查看下载进度了

![](https://pic2.zhimg.com/80/v2-59b84e61f6c4b6d86747edcbe7391943_hd.jpg)

### 3. 群晖用户需要ssh连接，如果嫌麻烦的话，可以直接设为定时任务

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/1557031425782.jpg?Expires=1557035621&OSSAccessKeyId=TMP.AgGMTz6EJzdCyHNIOg8lUovh5GhUXn_X19joioct4CAWgtI2AJNYxojZ0QorADAtAhQJg8okZMTcBB4s_MrIteBFPEWdawIVAPPPtOKDLnh0zYyACD3Cuv06n37G&Signature=Hqtmpn8Hv4MwkZafYwrF%2BAKZMQQ%3D)

不过还是建议进入终端运行，可以看到实时进度