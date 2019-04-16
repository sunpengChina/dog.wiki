### 流程图

### Tcc事务调用流程图
![](https://raw.githubusercontent.com/wiki/sunpengChina/dog/dogtcc1.jpg)

  1.  事务发起方[dogTcc]同步调用事务执行单元[dogCall，可以是本地单元，也可以是远程服务]
  2.  事务执行单元，将执行结果返回给事务发起方，同时订阅事务try完成事件。
  3.  事务发起方等待所有事务执行单元返回，获得try结果，并通知消息中间件，同时订阅事务回滚[指的是confirm或者cancel]完成事件。
  4.  消息中间件将事务try结果推送给事务执行单元，供执行单元执行回滚操作。
  5.  事务执行方，收到try完成事件，执行confirm或者cancel操作，并通知中间件回滚完成。
  6.  消息中间件等待所有事务执行方完成回滚操作,通知事务发起方。
  7.  事务发起方收到事务回滚完成事件。

### Tcc事务传递流程图
![](https://raw.githubusercontent.com/wiki/sunpengChina/dog/dogtcc.jpg)
#### 说明
*    事务发起方，通过将事务信息记录在远程调用协议里，将事务传递到下一个服务