## Quickstart
* Demo 源码 
     > https://github.com/sunpengChina/dogdemo.git  [v1.0 release 版]
*    准备zookeeper
     >wget https://raw.githubusercontent.com/wiki/sunpengChina/dog/zookeeper-3.4.13.zip
     
     >解压文件         unzip zookeeper-3.4.13.zip

     >进入zk目录       cd zookeeper-3.4.13/bin

     >启动zk服务器    ./zkServer.sh  start

     >打开zk客户端     ./zkCli.sh  

     >在zk 客户端中执行 create /dog "dog" ,创建Dogtcc的工作目录
   
* 添加Dogtcc库

   > 基础库

        <dependency>
            <groupId>top.dogtcc</groupId>
            <artifactId>common</artifactId>
            <version>1.0.1-RELEASE</version>
        </dependency>

  > spring mongodb 集成库

        <dependency>
            <groupId>top.dogtcc.database.spring</groupId>
            <artifactId>mongo</artifactId>
            <version>1.0.1-RELEASE</version>
        </dependency>

  > spring spring-boot-starter-data-jpa 集成库

        <dependency>
            <groupId>top.dogtcc.database.spring</groupId>
            <artifactId>jpa</artifactId>
            <version>1.0.1-RELEASE</version>
        </dependency>
* 修改Repository
  > mysql 事务
  
      repository 继承 DogJpaRepository<T, ID>

  > monogo 事务
     
     repository 继承 DogMongoRepository<T, ID>
 
* 标注事务
  > 事务发起方

         @DogTccAnnotation()

  > 本地事务方：demo采用基于数据库的回滚，回滚类配置为DbTccHandler

         @DogCallAnnotation(TccHandlerClass = DbTccHandler.class)
* 启动服务
 


  