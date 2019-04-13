## What is DogTcc ?
*    DogTcc是什么 

     DogTcc是一个基于注解的高性能分布式事务TCC框架。单事务损耗可达到2ms/事务，支持链式调用，损耗线性增长。

     DogTcc实现了分布式环境下的可重入锁

     DogTcc实现了幂等操作

     DogTcc的dbcore库实现了基于数据库的TCC,用户可以无侵入的使用数据库，实现回回滚。
*   DogTcc不是什么

    DogTcc不是一个RPC框架，DogTcc不是如SpringCloud和dubbo,但是你可以将DogTcc和RPC框架整合使用，1.0.1-RELEASW版本提供SpringCloud
的整合包。
