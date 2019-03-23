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
*   测试用例
    * 链式调用：Server1 调用 Server2 ,Server3 ; Server2 调用 Server3
    * 单次调用：Server1 调用 Server3
    * 为了降低业务对框架性能测试的影响，Server2 和 Server3 的业务代码为空。
    * Server2 中有一个Call单元（有回滚需求的方法）

      > Call定义请见： https://github.com/sunpengChina/dog/wiki/DogTcc-architecture
    * Server3 中有两个Call单元
*   性能报告
    * 非线程5000次非TCC事务调用：   11325ms
    * 非线程5000次TCC事务单次调用： 34133ms
    * 10线程，各500次循环，共5000次链式,TCC事务调用：39631ms
    * 10线程，各500次循环，共5000次链式,非TCC事务调用：6458ms
    * 10线程，各500次循环，共5000次,TCC事务单次调用：35566ms
    * 10线程，各500次循环，共5000次,非TCC事务单次调用：2884ms
*   结论
    * 单个事务的响应时间在3ms左右