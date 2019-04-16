### 术语约定
1. 服务
*  通过某端口和IP暴露自身服务的一个进程

2. Call
*  Call为代码中的一个方法，只是这个方法标注了回调Handler,通过回调Handler,可以调用与该方法相对应的confirm或者cancel逻辑

2. Tcc事务
*  多个Call方法的集合，该集合内的Call要么全部成功，要么全部失败。[所有方法的回调要么都执行confirm,要么都执行cancel]

4. Try
*  Tcc事务发起后，Call中方法执行的过程

5. 回调
*  Tcc事务的try过程结束后，所有Call方法根据Try的结果，通过回调Handler，执行confirm或者cancel的过程

