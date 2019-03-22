## DogTcc流程图
### 术语约定
1.  服务
*  传统的RPC服务，通过某端口和IP暴露自身的服务。
*  一个服务中可以包含0到任意个Call。 
2.  Tcc事务
*  多个远程调用的集合，这些远程调用中所包含的Call要么全部成功，要么全部失败。
*  一个Tcc事务可以调用一个服务多次，也可以调用多个服务，这些服务中可以包含Call,也可以不包含。
3.  Call
* 在DogTcc中,Call称为一个回滚单元,为一个需要被回滚的具体方法。
* 每个子服务可有多个回滚单元，也可以没有。
4. Try
*  在DogTcc中，Tcc事务发起者发起的调用链中的方法执行称为Try。
5. Tcc的状态
*  Tcc 发起时，Tcc的状态为 Try 
*  Tcc 发起节点的try调用结束时，Tcc 发起者根据Try的状态，设置Tcc的状态为 Confirm 或者 Cancel 
*  Tcc 的Call所在的服务节点，收到Tcc的Confirm或者Cancel状态后，回滚/confirm 本地操作后，并通知消息中间件。Tcc发起者在消息中间件中删除Tcc事务，此时Tcc状态为 Cleared
### Tcc事务流程图
![](https://raw.githubusercontent.com/wiki/sunpengChina/dog/dogtcc.jpg)
#### 说明
*    红色为无TCC时的调用流程，服务A调用服务B和一些其他服务，服务B调用服务C。
*    蓝色为Call方法上注入的消息流，负责监控Try的执行结果进行确认和回滚，结束后通知消息中间件确认和回滚结束。
*    绿色为Tcc发起者方法上注入的消息流，负责在调用链结束后向中间件发送try结果，结果由Call方法监控。并监控所有Call的确认和回滚后负责清理Tcc消息。
*    紫色为历史记录接口和失败通知接口。