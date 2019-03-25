## What is DogTcc ?
*    DogTcc是什么 

     DogTcc是一个基于注解的高性能分布式事务TCC框架。感谢于他的框架设计,可达到2ms/事务，支持链式调用，损耗线性增长。

*   DogTcc不是什么

    DogTcc不是一个RPC框架，DogTcc不是如SpringCloud和dubbo,但是你可以将DogTcc和RPC框架整合使用，1.0-SNAPSHOT版本已提供SpringCloud
的整合包。

    DogTcc不是分布式锁，虽然我知道分布式锁在分布式事务中的重要性，但是为了遵循专业的事，专业的人去做，DogTcc不是分布式锁，然后他确使用了分布式锁。
> 这里说的安全性，指的是数据一致性