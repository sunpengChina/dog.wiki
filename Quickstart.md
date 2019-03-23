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

     > http://127.0.0.1:8081/noTcc5000               5000次无事务调用的时间

     > http://127.0.0.1:8081/singleTcc5000           5000次简单事务单元的时间

     > http://127.0.0.1:8081/chainTcc5000thread       10个线程各500次调用TCC链式事务，调用需要的时间

     > http://127.0.0.1:8081/chainNoTcc5000thread     10个线程各500次调用链式非TCC事务，调用需要的时间

     > http://127.0.0.1:8081/singleTcc5000thread      10个线程各500次调用非链式TCC事务，调用需要的时间

     > http://127.0.0.1:8081/singleNoTcc5000thread     10个线程各500次调用非链式非TCC事务，调用需要的时间
  