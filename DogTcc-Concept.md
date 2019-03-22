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

   1.  事务发起方向事务管理器注册服务

   2.  事务发起方向服务方发起prepare命令
   
   3.  事务服务方执行try操作

   4.  事务发起方将执行结果告诉事务管理器

   5.  事务管理器根据事务执行结果，向事务服务发送Confirm或者Cancel

### 系统存在的问题

   1. 需要自己实现事务管理器的集群。

   2. 链式调用延迟，可以想象，如果服务方又是事务发起方，那么对他的调用中，又将涉及新事务产生。事务的Confirm和Cancel怎么设计，将是对系统的挑战。
> 假设A调用B(B调用E,F)和C。对于B来说，如果不存在链式调用，E,F中有一个失败，另外一个回滚即可。而现在现在情况变了，在这个假设里，E,F服务的Confirm或Cancel还取决于C服务。这就大大增加了系统的复杂性，如果C服务有是链式调用，那么更加复杂，多级的等待将使系统变的不可用。另外链式调用中，事务的不断创建也是对性能的损耗。
 