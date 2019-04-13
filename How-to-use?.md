## TCC 基本使用
* 添加Dogtcc库

   > 基础库

        <dependency>
            <groupId>top.dogtcc</groupId>
            <artifactId>common</artifactId>
            <version>1.0.1-RELEASE</version>
        </dependency>
* 本地继承TccHandler抽象类，按需重写ITccHandler接口

       public interface ITccHandler {
             void before(DogTcc tcc, DogCall call) throws Exception;
             void cancel(TccContext context, DogTcc tcc, DogCall call) throws Exception;
             void confirm(TccContext context,DogTcc tcc, DogCall call) throws  Exception;
             void exceptionHandler( DogTcc tcc, DogCall call,Exception e) throws Exception;
       }

       @Component
       public class XXXHandler extends TccHandler


  > 实现类 XXXHandler 需为自动注入的java类 
* 标注事务
  > 事务发起方

         @DogTccAnnotation()

  > 本地事务方：

         @DogCallAnnotation(TccHandlerClass = XXXHandler.class)
## 使用数据库框架
* 添加Dogtcc库
   > 基础库

        <dependency>
            <groupId>top.dogtcc</groupId>
            <artifactId>common</artifactId>
            <version>1.0.1-RELEASE</version>
        </dependency>
* 使用Dogtcc自带的数据库框架

  > spring mongodb 集成库

        <dependency>
            <groupId>top.dogtcc.database.spring</groupId>
            <artifactId>mongo</artifactId>
            <version>1.0.1-RELEASE</version>
        </dependency>

  > spring spring-boot-starter-data-jpa 集成库

        <dependency>
            <groupId>top.dogtcc.database.spring</groupId>
            <artifactId>jpa</artifactId>
            <version>1.0.1-RELEASE</version>
        </dependency>
* 修改Repository
  > mysql 事务
  
      repository 继承 DogJpaRepository<T, ID>

  > monogo 事务
     
      repository 继承 DogMongoRepository<T, ID>
## 高级使用


 
* 标注事务

