
### 前言
* 本教程仅适用于`macos` 或 `linux` 系统下
* 群晖系统请参照[`Docker教程`](https://github.com/zzjzz9266a/91porn_php/wiki/Docker%E7%89%88%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)
* `windows` 下的 `php`、`nodejs` 与 `aria2`的安装方法请自行百度，原则上讲，只要这三者正确安装，本项目就能运行。
### 1.安装`nodejs`与`aria2`
`macos`下自带`php5.6`，高版本的系统自带了`php7`，所以只要正确安装`nodejs`与`aria2`即可
```
brew install nodejs aria2
```
`homebrew`是macos下的包管理工具，如果在linux下请自行寻找对应的包管理工具进行安装

### 2.下载项目
```
git clone https://github.com/zzjzz9266a/91porn_php.git
```
或者直接下载[https://github.com/zzjzz9266a/91porn_php/archive/aria2.zip](https://github.com/zzjzz9266a/91porn_php/archive/aria2.zip)

### 3.启动`aria2`
进入到项目目录下，`aria2.conf`配置文件就在这里，运行：
```
aria2c --conf-path=./aria2.conf -D
```
此时 `aria2` 已经在后台运行，打开 `aria2` 的[`web管理界面`](http://aria2.me/aria-ng)，连接上本机aria2服务，或者不连接也行，只不过看不到下载进度而已

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/aria2%E8%BF%9E%E6%8E%A5.jpg?v=1&Expires=1558497470&OSSAccessKeyId=TMP.AgGPwASm1-bpl4bX7Za58nzk8RGLB4-5AdnKPDXrDa161ng0XZoyqZJHQ7qaMC4CFQCoFMt-Epqoob1XhXW4zZPk7gpI3AIVAKIqgSyl8uq_Tq4HDsU1oT_n56c_&Signature=QbqwPElNf6gb1p58b6n4Kt9yjCQ%3D)


### 4.运行项目
```
php 91porn.php
```
稍等片刻应该就可以看到视频地址已经被解析出来并提交到aria2

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/1557031973563.jpg?v=2&Expires=1558497520&OSSAccessKeyId=TMP.AgGPwASm1-bpl4bX7Za58nzk8RGLB4-5AdnKPDXrDa161ng0XZoyqZJHQ7qaMC4CFQCoFMt-Epqoob1XhXW4zZPk7gpI3AIVAKIqgSyl8uq_Tq4HDsU1oT_n56c_&Signature=7OaC03bBG5bmMoeg%2BgHYAKj59pc%3D)

这时再打开 `web管理` 的[`正在下载`](http://aria2.me/aria-ng/#!/downloading)，可以看到视频已经在下载了，并且还在源源不断的添加进来

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/1557244272606.jpg?v=2&Expires=1558497545&OSSAccessKeyId=TMP.AgGPwASm1-bpl4bX7Za58nzk8RGLB4-5AdnKPDXrDa161ng0XZoyqZJHQ7qaMC4CFQCoFMt-Epqoob1XhXW4zZPk7gpI3AIVAKIqgSyl8uq_Tq4HDsU1oT_n56c_&Signature=Cv19b4RCOQmGj6fprNhzCRwGg5I%3D)

打开 `videos` 文件夹，下载完成的视频就会放在这里

### 5.配置代理
很多时候运行崩溃，或是 `aria2` 下载速度慢甚至下载中断，绝大多数都是因为 `91porn` 网站被墙，受 `GFW` 干扰严重，挂载代理以后情况会好很多

所有的配置项都在 `Config.php` 文件里，根据需要自行更改：

#### 91的主站地址：  

``` php
static $url = '91porn.com';
// static $url = '627.workarea7.live';  //免翻墙地址
// static $url = 'e528.mbaudet.cl';
```
**使用免翻墙地址可杜绝大多数报错情况**  
**使用免翻墙地址可杜绝大多数报错情况**  
**使用免翻墙地址可杜绝大多数报错情况**

#### 视频存放路径，默认放在项目的`videos`文件夹下
``` php
static $path = __DIR__.'/videos';
// static $path = '/Users/ooxx/Downloads/videos';
```

#### 代理（**推荐**），可支持`http`代理或`socks5`代理
``` php
// static $proxy = 'http://127.0.0.1:1087';
// static $proxy = 'socks5://127.0.0.1:1086';
```

#### 运行91all.php需要下载的列表地址以及页码数(只需要提取 "?" 以后的内容)
``` php
static $all_lists = [
  'category=top&viewtype=basic' => [1, 10],     //本月最热
  'category=mf&viewtype=basic' => [1, 5],       //收藏最多
  'category=md&viewtype=basic' => 4,            //收藏最多
];
```

#### 内存限制，越大越好
``` php
static $memory_limit = '512M';
```

再打开aria2的 [web管理界面](http://aria2.me/aria-ng/#!/settings/aria2/http-ftp-sftp)，同样把代理地址填上，注意，aria2只支持`http代理`！！！

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/1557245697395.jpg?v=4&Expires=1558497567&OSSAccessKeyId=TMP.AgGPwASm1-bpl4bX7Za58nzk8RGLB4-5AdnKPDXrDa161ng0XZoyqZJHQ7qaMC4CFQCoFMt-Epqoob1XhXW4zZPk7gpI3AIVAKIqgSyl8uq_Tq4HDsU1oT_n56c_&Signature=LBZ38Td5wh1emxigNQaBM%2Bwur8I%3D)

至此，所有相关配置完成，不出意外的话应该可以跑满带宽下载视频了

如有问题，可以加群

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/%E5%A4%A7%E8%B4%A7%E5%8F%B8%E6%9C%BA%E8%BD%A6%E6%8A%80%E4%BA%A4%E6%B5%81%E7%BE%A4%E7%BE%A4%E4%BA%8C%E7%BB%B4%E7%A0%81.png?v=5&Expires=1558497674&OSSAccessKeyId=TMP.AgGPwASm1-bpl4bX7Za58nzk8RGLB4-5AdnKPDXrDa161ng0XZoyqZJHQ7qaMC4CFQCoFMt-Epqoob1XhXW4zZPk7gpI3AIVAKIqgSyl8uq_Tq4HDsU1oT_n56c_&Signature=koXzQIRfWBt1jANj845ezeLxQAQ%3D)