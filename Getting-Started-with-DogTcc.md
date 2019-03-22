## What is DogTcc ?
*    DogTcc是什么 

     DogTcc是一个高性能分布式事务TCC框架。
     
     DogTcc提供了最先进的设计框架，也许1.0-SNAPSHOT版本他的代码不是最优美的， 但是他的框架是最先进的。他提供一些功能的默认实现，如事务的消息接口，然而开发者可提供自己实现，通过springboot的bean依赖进来。

     DogTcc是一个基于注解的框架，你可以通过配置将DogTcc集成进自己的业务。

     感谢于他的框架设计，也许你不信，他比绝大多数商业产品要快。20ms/事务 ,或者更快，这取决于你电脑的性能。


*   DogTcc不是什么

    DogTcc不是一个RPC框架，DogTcc不是如SpringCloud和dubbo,但是你可以将DogTcc和RPC框架整合使用，1.0-SNAPSHOT版本已提供SpringCloud
的整合包。

    DogTcc不提供消息等幂功能。或者说，消息的等幂是分布式事务场景的基本要求，如果在未上分布式之前，你的消息就不支持等幂，那么我可以说，你现在的问题不是分布式事务，而是等幂本身。非等幂在商业环境中是不安全的，如果原先就不是安全的，那么更别提分布式事务中的安全了。**记住分布式事务框架解决的是分布式调用中的安全性，而不是调用中的安全性**。

    DogTcc不是分布式锁，虽然我知道分布式锁在分布式事务中的重要性，但是为了遵循专业的事，专业的人去做，DogTcc不是分布式锁，然后他确使用了分布式锁。
> 这里说的安全性，指的是数据一致性

## Quickstart
*    准备zookeeper
     >wget https://raw.githubusercontent.com/wiki/sunpengChina/dog/zookeeper-3.4.13.zip
     
     >解压文件         unzip zookeeper-3.4.13.zip

     >进入zk目录       cd zookeeper-3.4.13/bin

     >启动zk服务器    ./zkServer.sh  start

     >打开zk客户端     ./zkCli.sh  

     > 在zk 客户端中执行 create /dog "dog"
   
* 下载源码 
     >https://github.com/sunpengChina/dog.git
     
     >进入源码根目录，编译源码 mvn clean install

*  启动服务
     > 启动springCloud配置中心: cd jar -jar eureka/target/eureka-1.0-SNAPSHOT.jar
    
     > 启动服务Server1:jar -jar Server1/target/Server1-1.0-SNAPSHOT.jar

     > 启动服务Server2:jar -jar Server2/target/Server2-1.0-SNAPSHOT.jar

     > 启动服务Server3:jar -jar Server3/target/Server3-1.0-SNAPSHOT.jar

*  在浏览器中测试   
     > http://127.0.0.1:8081/chainTcc                一次链式事务调用，检验你的系统是否正常部署

     > http://127.0.0.1:8081/noTcc1000               1000次无事务调用的时间

     > http://127.0.0.1:8081/singleTcc100            100次简单事务单元的时间

     > http://127.0.0.1:8081/singleTcc1000thread     多线程100次简单事务单元的时间

     > http://127.0.0.1:8081/chainTcc1000thread      多线程100次链式事务单元的时间
  