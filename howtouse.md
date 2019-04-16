## TCC 基本使用
* 添加Dogtcc库

   > 基础库

        <dependency>
            <groupId>top.dogtcc</groupId>
            <artifactId>common</artifactId>
            <version>1.0.2-RELEASE</version>
        </dependency>
* 被调用方继承TccHandler抽象类，按需重写ITccHandler接口

       public interface ITccHandler {
             void before(DogTcc tcc, DogCall call) throws Exception;
             void cancel(TccContext context, DogTcc tcc, DogCall call) throws Exception;
             void confirm(TccContext context,DogTcc tcc, DogCall call) throws  Exception;
             void exceptionHandler( DogTcc tcc, DogCall call,Exception e) throws Exception;
       }

       @RestController
       public class ServerController  extends TccHandler

       


  > 实现类需为自动注入的java类 
* 标注事务
  > 事务发起方

         @DogTccAnnotation()
         public void someTransaction(){  remoteCall1.insert(...);   
            remoteCall2.insert(...)  }

  > 被调用方：

         @RestController
         public class ServerController {

            @RequestMapping("/insert")
            @DogCallAnnotation(TccHandlerClass = ServerController .class)
            public String insert(@RequestBody Orderdao order) {
                     ...
            }
         }

## 使用数据库框架
* 添加Dogtcc库
   > 基础库

        <dependency>
            <groupId>top.dogtcc</groupId>
            <artifactId>common</artifactId>
            <version>1.0.2-RELEASE</version>
        </dependency>
* 使用Dogtcc自带的数据库框架

  > spring mongodb 集成库

        <dependency>
            <groupId>top.dogtcc.database.spring</groupId>
            <artifactId>mongo</artifactId>
            <version>1.0.2-RELEASE</version>
        </dependency>

  > spring spring-boot-starter-data-jpa 集成库

        <dependency>
            <groupId>top.dogtcc.database.spring</groupId>
            <artifactId>jpa</artifactId>
            <version>1.0.2-RELEASE</version>
        </dependency>
* 修改Repository
  > mysql 事务
  
      repository 继承 DogJpaRepository<T, ID>

  > monogo 事务
     
      repository 继承 DogMongoRepository<T, ID>

* 标注事务
  > 事务发起方

         @DogTccAnnotation()

  > 被调用方：
         
         @RestController
         public class ServerController {
         
              @Autowired
              OrderRepository orderRepository ;

              @DogCallAnnotation(TccHandlerClass = DbTccHandler.class)
              public void insertToMysql(Order order){
                      orderRepository.save(order); 
              }
         }

## 高级
### 回调的使用

* 方法参数的使用被 @DogCallAnnotation标注的框架方法，在confirm和cancel回调时，可通过如下方法获取方法参数：
      

      @Override
      public    void cancel(TccContext context, DogTcc tcc, DogCall call) {  
           Object[] args = context.getArgs();
      }

   
 
* 调用上下文的使用，有些时候，需要将某些数据绑定到调用方法上，方便调用方法在回调(confirm和cancel)时读取，可以通过下面方法实现
       
   > 存入

       @DogTccAnnotation
       @DogCallAnnotation(TccHandlerClass = xxxxxx.class)
       public String test() throws Exception{
           Map<Object,Object> callContextData = new HashMap<>();
           callContextData.put(xx,xxx);
           putDatas(callContextData);
       }


   > 获取

       @Override
       public void confirm(TccContext context, DogTcc tcc, DogCall call) {
           super.confirm(context, tcc, call);
           Map<Object,Object>  callContextData = context.getContext(); 
       }

* 锁的使用
  
   >  调用的时候 [使用时，请将UUID.randomUUID().toString()换成代表锁唯一性的string]


       @DogTccAnnotation
       @DogCallAnnotation(TccHandlerClass = CommonController.class)
       public String test() throws Exception{
            TccLock lock = new TccLock(UUID.randomUUID().toString());
            Set<TccLock> locks = new HashSet<>();
            locks.add(lock);
            lock(locks);
      }

   >  回调的时候

      @Override
      public void confirm(TccContext context, DogTcc tcc, DogCall call) {
          super.confirm(context, tcc, call);
          context.getLockList()
      }

### 错误通知

   > 实现IErrorLog接口，并配置为bean

      public interface IErrorLog {
            void  confirmError(DogTcc dogTran, DogCall call, TccContext context);
            void  cancelError(DogTcc dogTran, DogCall call, TccContext context);
     }
  
   > 默认实现:通过ApplicationAutoConfig 文件注入IErrorLog 的实现Bean

       public abstract class AbstractErrorLog implements ErrorLogMXBean, IErrorLog { ... }

 ---
       @Configuration
       @EnableAspectJAutoProxy
       @PropertySource(value = {"classpath:application.properties"})
       @ConfigurationProperties(prefix = "dog.application")
       public class ApplicationAutoConfig {       

          @Bean
          @ConditionalOnMissingBean(IErrorLog.class)
          public IErrorLog errorLog(){
             return  new AbstractErrorLog() {};
          }
      }

### 数据组件的掉线恢复

   > 重写 IbufferData 接口，并配置为bean

     public interface IDataBuffer {
          void buffData(TccLock lock, Object object);
          Object getData(TccLock lock);
          void clearData(TccLock lock);
     }

  > 默认实现中，未将buff数据写盘，只是简单的写入内存，如果需要实现宕机后的恢复，需要用户实现buff数据落盘，或者由第三方中间件托管
