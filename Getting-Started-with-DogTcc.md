## What is DogTcc ?

## Quickstart
*    准备zookeeper

     >**wget https://raw.githubusercontent.com/wiki/sunpengChina/dog/zookeeper-3.4.13.zip**
     
     >**unzip zookeeper-3.4.13.zip**

     >**cd zookeeper-3.4.13/bin**

     >**./zkServer.sh  start**
2. 执行zk bin目录下的zkCli 。在客户端中执行 create /dog "dog"  ； 作为我们样例需要的工作空间。
3. DownLoad 代码，在代码根目录 mvn clean install
4. 依次启动 eureka ,Server1,Server2,Server3 
5. 在浏览器中测试：   
*    http://127.0.0.1:8081/chainTcc                一次链式事务调用，检验你的系统是否正常部署
*    http://127.0.0.1:8081/noTcc1000               无事务调用，1000次的时间
*    http://127.0.0.1:8081/singleTcc100            调用100次简单事务单元的时间
*    http://127.0.0.1:8081/singleTcc1000thread     多线程调用100次简单事务单元的时间
*    http://127.0.0.1:8081/chainTcc1000thread      多线程调用100次链式事务单元的时间
  