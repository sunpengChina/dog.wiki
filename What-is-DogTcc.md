## What is DogTcc ?
*    DogTcc是什么 

     DogTcc是一个基于注解的高性能分布式事务TCC框架。感谢于他的框架设计,可达到2ms/事务，支持链式调用，损耗线性增长。

     DogTcc实现了分布式环境下的可重入锁

     DogTcc实现了幂等操作

     可通过第三方库实现数据库的自动回滚 [将陆续开源数据库自动回滚支持]
*   DogTcc不是什么

    DogTcc不是一个RPC框架，DogTcc不是如SpringCloud和dubbo,但是你可以将DogTcc和RPC框架整合使用，1.0-SNAPSHOT版本已提供SpringCloud
的整合包。
