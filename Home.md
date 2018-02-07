

ZConsole是一个通过jmx管理jvm，排查jvm问题的web应用。

目前已经实现的功能：
1. 远程连接开启了jmx端口的jvm；
2. 连接与ZConsole部署在一台服务器上的jvm，无需开启jmx端口,对于没有开启jmx，还无法重启的应用，将ZMBean部署上去排查问题是非常方便的；
3. 实现了jconsole里面MBean标签的全部功能，可以查看Mbean属性，执行MBean方法，订阅通知
4. 曲线图实时展示jvm各分区内存的最大值、已经申请的内存、已经使用的内存、以及初始内存情况；


# 如何运行

* ZConsole 是一个springboot项目，启动类为com.zqz.Bootstart。
启动后访问地址：
http://ip:8080/jvm/list.html#

## java服务器端配置
###远程服务器接入

java应用启动时加上如下参数：
```
  -Djava.rmi.server.hostname=jvm虚拟机所在的服务器的ip 
  -Dcom.sun.management.jmxremote
  -Dcom.sun.management.jmxremote.port=8999
  -Dcom.sun.management.jmxremote.ssl=false
  -Dcom.sun.management.jmxremote.authenticate=false
```
然后再首页上直接配置这个jvm的jmx端口和ip即可；

###本地jvm接入，

将ZConsole与要监控的jvm虚拟机部署在一台服务器上即可；
  
