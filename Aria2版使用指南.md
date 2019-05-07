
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

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/aria2%E8%BF%9E%E6%8E%A5.jpg?Expires=1557247399&OSSAccessKeyId=TMP.AgE7zBn1vQgWKyzdg0yDawQuUTD5xlGXCK_-enlxyxkQFn7X9Rxcs6SsCaxrAAAwLAIUUP-tNrq4jOMcCyyFgZDPMHyrWpwCFDnTl0WZrmyFYMmb0nHfxmc9lqfj&Signature=kgOiscEUNxpplez859JUZhSS4II%3D)


### 4.运行项目
```
php 91porn.php
```
稍等片刻应该就可以看到视频地址已经被解析出来并提交到aria2

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/1557031973563.jpg?Expires=1557247655&OSSAccessKeyId=TMP.AgE7zBn1vQgWKyzdg0yDawQuUTD5xlGXCK_-enlxyxkQFn7X9Rxcs6SsCaxrAAAwLAIUUP-tNrq4jOMcCyyFgZDPMHyrWpwCFDnTl0WZrmyFYMmb0nHfxmc9lqfj&Signature=knwwwdLI%2BgODQc%2FO6bIOotNn5kA%3D)

这时再打开 `web管理` 的[`正在下载`](http://aria2.me/aria-ng/#!/downloading)，可以看到视频已经在下载了，并且还在源源不断的添加进来

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/1557244272606.jpg?Expires=1557247956&OSSAccessKeyId=TMP.AgE7zBn1vQgWKyzdg0yDawQuUTD5xlGXCK_-enlxyxkQFn7X9Rxcs6SsCaxrAAAwLAIUUP-tNrq4jOMcCyyFgZDPMHyrWpwCFDnTl0WZrmyFYMmb0nHfxmc9lqfj&Signature=2B2diSxE1Q3xA1SlRj5%2Be8W%2FEwU%3D)

打开 `videos` 文件夹，下载完成的视频就会放在这里

### 5.代理
很多时候运行崩溃：
```
Warning: file_get_contents(http://91porn.com/view_video.php?viewkey=ad95564d8d0c22773f01): failed to open stream: HTTP request failed!  in /Users/zhangzhijie/Desktop/temp/91porn_php/vendor/imangazaliev/didom/src/DiDom/Document.php on line 349

Fatal error: Uncaught RuntimeException: Could not load file http://91porn.com/view_video.php?viewkey=ad95564d8d0c22773f01 in /Users/zhangzhijie/Desktop/temp/91porn_php/vendor/imangazaliev/didom/src/DiDom/Document.php:358
Stack trace:
#0 /Users/zhangzhijie/Desktop/temp/91porn_php/vendor/imangazaliev/didom/src/DiDom/Document.php(241): DiDom\Document->loadFile('http://91porn.c...')
#1 /Users/zhangzhijie/Desktop/temp/91porn_php/vendor/imangazaliev/didom/src/DiDom/Document.php(69): DiDom\Document->load('http://91porn.c...', true, 'html')
#2 /Users/zhangzhijie/Desktop/temp/91porn_php/detailPage.php(33): DiDom\Document->__construct('http://91porn.c...', true, 'Accept-Language...')
#3 /Users/zhangzhijie/Desktop/temp/91porn_php/91porn.php(20): singlePage('http://91porn.c...', '\xE6\x88\x91\xE5\x92\x8C\xE8\x80\x81\xE5\xA9\x86\xE7\x9A\x84...')
#4 /Users/zhangzhijie/Desktop/temp/91porn_php/91porn.php(24): listPage()
#5 {main}
  thrown in /Users/zhangzhijie/Desktop/temp/91porn_php/vendor/imangazaliev/didom/src/DiDom/Document.php on line 358
```

或是 `aria2` 下载速度慢甚至下载中断，绝大多数都是因为 `91porn` 网站被墙，受 `GFW` 干扰严重，挂载代理以后情况会好很多

打开 `detailPage.php`文件第47行，把相应的代理地址填写上，此处使用`socks5`或者`http`代理均可，而且mac下的ss自带了http代理中转
``` php
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, $url);
curl_setopt($ch, CURLOPT_TIMEOUT,300);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt($ch, CURLOPT_HTTPHEADER, $header);

curl_setopt($ch, CURLOPT_PROXY, 'http://127.0.0.1:1087');	//代理地址
// curl_setopt($ch, CURLOPT_PROXY, 'socks5://127.0.0.1:1086');	//代理地址

$data = curl_exec($ch);
curl_close($ch);
return $data;
```
再打开aria2的 [web管理界面](http://aria2.me/aria-ng/#!/settings/aria2/http-ftp-sftp)，同样把代理地址填上，注意，aria2只支持`http代理`！！！

![](https://zzjtemp.oss-cn-beijing.aliyuncs.com/1557245697395.jpg?Expires=1557249338&OSSAccessKeyId=TMP.AgE7zBn1vQgWKyzdg0yDawQuUTD5xlGXCK_-enlxyxkQFn7X9Rxcs6SsCaxrAAAwLAIUUP-tNrq4jOMcCyyFgZDPMHyrWpwCFDnTl0WZrmyFYMmb0nHfxmc9lqfj&Signature=nFXQish4GNV0fa7CabBablFHLHU%3D)

至此，所有相关配置完成，不出意外的话应该可以跑满带宽下载视频了