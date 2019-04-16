*   在pom文件中添加
___
        <dependency>
            <groupId>org.dog.serialize</groupId>
            <artifactId>protostuff</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.dog</groupId>
            <artifactId>core</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.dog.intercept</groupId>
            <artifactId>spring</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.dog.message</groupId>
            <artifactId>zookeeper</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>

*  application.properties 中添加
___
    dog.zookeeper.connectString = 127.0.0.1:2181
    dog.zookeeper.sessionTimeout = 100000
    dog.zookeeper.application = default
    dog.zookeeper.path = /dog
    dog.zookeeper.recoveryperiod = 120
    dog.zookeeper.initialdeplay = 60
    dog.application.applicationname = server2
    dog.zookeeper.poolsize = 2

*  修改springboot 启动类标注
___
    @SpringBootApplication(scanBasePackages = {"org.dog.core","org.dog.intercept","org.dog.message","org.dog.test.server2"})
    @Configuration
    @EnableEurekaClient
    public class Server2Application {
        public static void main(String[] args) {
            SpringApplication.run(Server2Application.class, args);
        }
    }
>  org.dog.test.server2修改为自己jar包所在的路径；如果Application在根路径，则只需添加"org.dog"即可

*    TCC调用方标注 @DogTccAnnotation
___
    @DogTccAnnotation(name = "chainTcc")
    public  String chainTcc()throws Exception{
        client2.tran(new TranD("abc","efg"));
        client3.tran(new TranD("hig","lmn"));
        return  "OK";
    }
> name为事务名，可以随便起，每个服务中的事务命名不重复即可

*   被调用方的本地方法标注 @DogCallAnnotation
___
    @DogCallAnnotation(Name = "insertMysql",RollbackClass = MysqlServer.class)
    public String insertMysql(String value){
        System.out.println("insertMysql");
        return  value;
    }
>  方法所在类必须为可自动注入的Java Bean,如被标注为@Component
>  name为本地调用名，可以随便起，每个服务中的call name 不重复即可

*   标注@DogCallAnnotation的方法所在类需要集成AbstractTryCompleteHandler类，或者实现TryCompleteHandler接口，并修改接口实现。
___
    @Component
    public class MysqlServer extends AbstractTryCompleteHandler {
        public void cancel(Object[] args) {
            String value = (String) args[0];
            System.out.println("cancel tcc:"+value);
        }
        public void confirm(Object[] args) {
            String value = (String) args[0];
            System.out.println("confirm tcc:"+value);
        }
    }
>  confirm和cancel方法中的Object[] 即为被标注方法被调用时候的参数。所以cancel(Object[] args)中的args[0]就是insertMysql(String value)中的value