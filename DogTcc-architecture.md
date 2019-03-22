## DogTcc流程图


![](https://raw.githubusercontent.com/wiki/sunpengChina/dog/dogtcc.jpg)
___
### 术语约定
1.  Tcc事务
*  多个远程调用的集合。该集合可以调用一个服务多次，也可以调用多个服务。
2.   Call
* 在DogTcc中,Call被称为一个回滚单元
* 回滚单元为一个有具体参数的具体方法
* 每个子服务可有多个回滚单元