## 传统TCC概念


![](https://raw.githubusercontent.com/wiki/sunpengChina/dog/oldtcc1.jpg)

### 系统构成

* 上图我们可以看到以下几个组件

  事务发起方(MainService)

  事务管理器(TransactionManager)

  事务服务方(Server)

* 以下几个过程
  
  prepare  -> try

  commit   -> confirm
  
  rollback -> cancel

### 执行流程

   1.  事务管理器向资源管理器发送prepare命令
   
   2.  资源管理器执行try操作，并将结果返回给事务管理器

   3.  事务管理器根据Try结果，如果各个资源管理器Try成功，则向各个资源管理器发送Commit,否则发送Cancel

### 系统存在的问题

   1. 事务管理器单节点
 