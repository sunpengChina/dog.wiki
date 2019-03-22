*  测试机配置

   * Cpu
    >cpu family	: 6 
    >model	: 63
    >model name	: Intel(R) Xeon(R) CPU E5-2620 v3 @ 2.40GHz
   * 操作系统
    >Linux version 3.10.0-327.el7.x86_64
   * 内存
    >4G
*   启动配置
    * zookeeper 默认配置启动
    * 注册中心 和 Server1 Server2 Server3

      > 启动参数：-Xms256m -Xmx512m

*   性能报告
    * 100个线程在大小为10的线程池中执行多调用TCC事务，平均时间 700ms
    * 100个线程在大小为10的线程池中执行单调用TCC事务, 平均时间 300ms
*   结论
    * 单个事务的响应时间在3ms左右