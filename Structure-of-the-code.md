*    core模块

     *   annotation包  标注定义
     *   aop包         切面定义 
     *   common包      通用接口定义，和Applicationutil,方便获取ApplicationContent
     *   entry包       DogTcc和DogCall实体定义，BytePack网络传输对象定义
     *   event包       和消息中心交互中的消息回调事件定义
     *   jmx包         和消息中心交互中的异常的定义，异步和同步接口的定义
     *   listener包    tcc监听器接口定义
     *   log包         日志清理，错误报告的接口和默认实现定义
     *   tccserver包   listener的默认实现，DogTcc框架异步调用的核心类
     *   util包        工具类，包含一个辅助线程类，定义了一个序列化接口和默认实现
     *   ApplicationAutoConfig  自动化注入类
*    zookeeper模块

     *  connection包  连接池的定义
     *  util 工具类
     *  watcher包  zookeeper的watcher实现包
     *  ConnectableMessage  可连接类 implements Connectable, Closeable 
     *  SimultaneousMessage 同步方法实现类，继承ConnectableMessage  
     *  ZooKeeperMessage    异步方法实现类，继承SimultaneousMessage
*    spring模块

     * application包  启动类
     * feign包        调用方，事务插入切面类
     * web包          服务方，事务截获类
*    protostuff模块

     * ProtostuffUtills 基于protostuff的序列化类