## Quickstart
* Demo 说明

     demo 分为4个模块，eureka 为注册中心;backendforfront为事务发起方;inventoryServer为商品服务;OrderServer为订单服务

     访问：http://127.0.0.1:8081/buy/100/88/99 将同时往Mongodb的商品表和OrderServer的订单表插入一条数据
 
* Demo 源码 
     > https://github.com/sunpengChina/dogdemo.git  [v1.0 release 版]
*    准备zookeeper
     >wget https://raw.githubusercontent.com/wiki/sunpengChina/dog/zookeeper-3.4.13.zip
     
     >解压文件         unzip zookeeper-3.4.13.zip

     >进入zk目录       cd zookeeper-3.4.13/bin

     >启动zk服务器    ./zkServer.sh  start

     >打开zk客户端     ./zkCli.sh  

     >在zk 客户端中执行 create /dog "dog" ,创建Dogtcc的工作目录

*   准备数据库
    > 准备mongodb数据库

       安装mongodb

    > 准备mysql数据库

       安装mysql; 并执行 s2b.sql脚本

*   修改模块数据库连接的配置
  
    修改各模块 application.properties 中关于zk,mysql,mongodb的链接配置

*   启动服务

*   测试：http://127.0.0.1:8081/buy/100/88/99

 


  