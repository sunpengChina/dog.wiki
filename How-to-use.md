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