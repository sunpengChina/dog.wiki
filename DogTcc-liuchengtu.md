### 流程图

### Tcc事务调用流程图
![](https://raw.githubusercontent.com/wiki/sunpengChina/dog/dogtcc1.jpg)

### Tcc事务传递流程图
![](https://raw.githubusercontent.com/wiki/sunpengChina/dog/dogtcc.jpg)
#### 说明
*    红色为无TCC时的调用流程，服务A调用服务B和一些其他服务，服务B调用服务C。
*    蓝色为Call方法上注入的消息流，负责监控Try的执行结果进行确认和回滚，结束后通知消息中间件确认和回滚结束。
*    绿色为Tcc发起者方法上注入的消息流，负责在调用链结束后向中间件发送try结果，结果由Call方法监控。并监控所有Call的确认和回滚后负责清理Tcc消息。
*    紫色为历史记录接口和失败通知接口。