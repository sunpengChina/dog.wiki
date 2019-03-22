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
*  在DogTcc中，Tcc事务发起服务，发起的调用链中的方法执行称为Try。
### Tcc事务流程图
![](https://raw.githubusercontent.com/wiki/sunpengChina/dog/dogtcc.jpg)
#### 说明
1. 红色为无TCC时的调用流程，服务A调用服务B和一些其他服务，服务B调用服务C。