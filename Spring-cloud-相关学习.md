# Spring Cloud入门
---
> 前言:
微服务化的核心就是将传统的一站式应用,根据业务拆分成一个个的小服务.彻底的去耦合.每一个微服务提供单个业务功能服务.一个服务只做一件事.技术角度,就是一个个小而独立的处理过程.类似于进程,能够单独启动或者销毁,拥有自己的数据库.

简介:
SpringCloud微服务的一站式式解决方案.是一种基于Http的Restful风格的调用技术.这也是他与dubbo(基于RPC的远程方法调用技术)的不同之处.在我们创建spring cloud之前先回顾spring boot的项目结构以及通过传统maven项目创建过程.........
##1:spring boot创建:
>所谓spring boot其实就是一个启动工具.我们使用传统的创建maven项目的方式依然可以.只要遵从spring boot开发的约定即可.如下:
1.1创建maven项目

    引入如下依赖: 有了这个依赖,就说明这个项目是spring boot项目
```java
<!--一个工程使用这个作为父类,那么他就可以作为spring boot 项目启动  -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>1.5.9.RELEASE</version>
        <relativePath />
    </parent>
```
   >  继承了spring boot父工程依赖后,再声明引入spring boot启动相关依赖,如:
       ``` <!--读取属性配置文件依赖,这样spring将会创建读取文件的上下文 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-configuration-processor</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
```
有些时候项目已经有了parent依赖.此时使用如下方式
  ```
  <dependencyManagement>
        <dependencies>
            <dependency>
                <!-- Import dependency management from Spring Boot -->
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>1.5.9.RELEASE</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
    </dependencies>
​```
> 注、dependencyManagement与dependencies区别
　　dependencyManagement里只是声明依赖，并不实现引入，因此子项目需要显式的声明需要用的依赖。如果不在子项目中声明依赖，是不会从父项目中继承下来的；只有在子项目中写了该依赖项，并且没有指定具体版本，才会从父项目中继承该项，并且version和scope都读取自父pom;另外如果子项目中指定了版本号，那么会使用子项目中指定的jar版本。
　　dependencies即使在子模块中不写该依赖项，那么子模块仍然会从父项目中继承该依赖项（全部继承）。
来源： https://www.cnblogs.com/atai/p/6027335.html
##1.2 创建启动工具 

        **@SpringBootApplication 表明使用此类作为spring boot启动类以及初始化配置类
        @SpringBootApplication 包含了@EnableAutoConfiguration 以及@ComponentScan 源码如下:**
```java
/**
 * Indicates a {@link Configuration configuration} class that declares one or more
 * {@link Bean @Bean} methods and also triggers {@link EnableAutoConfiguration
 * auto-configuration} and {@link ComponentScan component scanning}. This is a convenience
 * annotation that is equivalent to declaring {@code @Configuration},
 * {@code @EnableAutoConfiguration} and {@code @ComponentScan}.
 *
 * @author Phillip Webb
 * @author Stephane Nicoll
 * @since 1.2.0
 */
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan(excludeFilters = {
        @Filter(type = FilterType.CUSTOM, classes = TypeExcludeFilter.class),
        @Filter(type = FilterType.CUSTOM, classes = AutoConfigurationExcludeFilter.class) })
public @interface SpringBootApplication {
    
}
@SpringBootApplication    //
public class EurekaServer7001_App {
​
    public static void main(String[] args) {
​
        SpringApplication.run(EurekaServer7001_App.class, args);
    }
​
}
```
---
遵从spring boot的项目结构的约定即可成功创建spring boot项目.接下来创建spring cloud项目.........
2:创建一个Spring cloud应用
在创建Spring cloud应用之前必须要会使用spring boot .它主要是在spring boot之上进行开发.推荐使用的版本依赖:
spring boot 1.5.9 + spring cloud Dalston.SR1 这两者结合.如下:
    <!--一个工程使用这个作为父类,那么他就可以作为spring boot 项目启动  -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>1.5.9.RELEASE</version>
        <relativePath />
    </parent>
    <!--引入spring cloud 相关依赖-->
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-dependencies</artifactId>
        <version>Dalston.SR1</version>
        <type>pom</type>
        <scope>import</scope>
    </dependency>
 其他版本结合不稳定很容易报错.
引入此依赖后则项目可以进行后续的spring cloud的集成开发

Eureka入门
简介:
Eureka是Netflix的一个子模块,也是核心模块之一.Eureka是一个基于rest的服务,用于定位服务.以实现云端中间层服务发现和故障转移.服务注册与发现对于微服务架构来说是非常重要的.有了服务的注册与发现,只要使用服务的标识符,就可以访问到服务.而不需要修改服务调用的配置文件.功能类似于dubbo的注册中心,比如zookeeper
Eureka服务注册中心:
1:引入相关依赖:

        <!--eureka-server 将项目作为服务注册中心,需引入此依赖-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-eureka-server</artifactId>
        </dependency>
2:application.yml文件

server:
  port: 7001
​
eureka:
  instance:
    hostname: localhost         #eureka服务端实例名称
  client:
    registerWithEureka: false #false表示7001不向注册中心注册自己
    fetchRegistry: false      #false表示自己就是注册中心,我的职责就是维护服务实例.并不需要去检索服务
    serviceUrl:                #设置与eureka server交互的地址查询和注册服务
      defaultZone: http://${eureka.instance.hostname}:${server.port}/eureka/   
3创建启动类

        @EnableEurekaServer	//标注后变为 EurekaServer服务器启动类,接受其他微服务注册进来
@SpringBootApplication
@EnableEurekaServer //标注后变为 EurekaServer服务器启动类,接受其他微服务注册进来
public class EurekaServer7001_App {
​
    public static void main(String[] args) {
​
        SpringApplication.run(EurekaServer7001_App.class, args);
    }
​
}
4:测试


Eureka客户端
1:引入Eureka相关依赖    

            将Eureka服无提供者注册到Eurekaserver要引入如下两个依赖
        <!--spring-cloud-starter-eureka -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-eureka</artifactId>
        </dependency>
        <!--spring-cloud-starter-config -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-config</artifactId>
        </dependency>
2:修改application.yml文件

#eureka客户端
eureka:                                                     
  client:   #客户端注册进eureka服务列表                                                
    serviceUrl:     #这里填写的是服务注册中心地址
      defaultZone: http://localhost:7001/eureka/  
3:编写启动类

        @EnableEurekaClient // 添加此注解表名自己现在是Eureka客户端
@SpringBootApplication
@EnableEurekaClient // 添加此注解表名自己现在是Eureka客户端
public class APPSpringbootApplication_8001 {
​
    public static void main(String[] args) {
        SpringApplication.run(APPSpringbootApplication_8001.class, args);
    }
​
}
4修改application名字.以及实例名称

spring:
  application:
    name: eureka-client   #配置应用程序名称                                  
#eureka客户端
eureka:                                                     
  client:   #客户端注册进eureka服务列表                                                
    serviceUrl:     #这里填写的是服务注册中心地址
      defaultZone: http://localhost:7001/eureka/ #单机版 
  instance:
    instance-id: microservicecloud-dept8001       #自定义服务名称信息   
    prefer-ip-address: true   #访问路径可以显示ip地址
5测试显示如图,说明服务注册成功


6 监控

    当我们点击实例名称的时候出现监控信息:此时需要引入相关依赖
<!-- actuator监控信息完善 来自spring boot中提供-->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
pom中插件配置如下:
<build>
<finalName>${project.artifactId}</finalName>
    <resources>
        <resource>
            <directory>src/main/resources</directory>
            <filtering>true</filtering>
        </resource>
    </resources>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-resources-plugin</artifactId>
            <configuration>
                <delimiters>
                    <delimit>$</delimit>
                </delimiters>
            </configuration>
        </plugin>
    </plugins>
</build>
yml配置如下
#监控info
info: 
  app.name: atguigu-microservicecloud
  company.name: www.atguigu.com
  build.artifactId: $project.artifactId$
  build.version: $project.version$
点击后页面显示info如下:

7 服务的发现(非重点了解即可)

    讲完服务的注册之后接着就是服务的发现,其实服务的发现仅仅是为了让使用者知道服务的相关信息
    对外暴露服务信息接口，供外部查询注册中心的微服务进行调用
    @Autowired
    private  DiscoveryClient client;
    @RequestMapping(value = "/dept/discovery", method = RequestMethod.GET)
    public Object discovery() {
        
        //获取所有的服务名
        List<String> list = client.getServices();
        System.out.println("**********"+list);
        //获取名称为XXX的实例
        List<ServiceInstance> srvList = client.getInstances("MICROSERVICECLOUD-DEPT");
        for (ServiceInstance element : srvList) {
            System.out.println(element.getServiceId() + "\t" + element.getHost() + "\t" + element.getPort() + "\t"
                    + element.getUri());
        }
        return this.client;
        
    }
    使用此注解:@EnableDiscoveryClient //让服务被发现 
    在存在@EnableEurekaClient 的基础之上 @EnableDiscoveryClient 可以省略 注解源码如下:
/**
 * Convenience annotation for clients to enable Eureka discovery configuration
 * (specifically). Use this (optionally) in case you want discovery and know for sure that
 * it is Eureka you want. All it does is turn on discovery and let the autoconfiguration
 * find the eureka classes if they are available (i.e. you need Eureka on the classpath as
 * well).
 *
 * @author Dave Syer
 * @author Spencer Gibb
 */
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@EnableDiscoveryClient
public @interface EnableEurekaClient {
​
}
@SpringBootApplication
@EnableEurekaClient // 添加此注解表名自己现在是Eureka客户端
//@EnableDiscoveryClient //服务发现
public class APPSpringbootApplication_8001 {
​
    public static void main(String[] args) {
        SpringApplication.run(APPSpringbootApplication_8001.class, args);
    }
​
}

显示如上说明成功发现服务
8.Eureka的自我保护:

    在服务启动后,一段时间内没有心跳反应则Eureka会产生自我保护.如下所示


Eureka进阶
Eureka集群
    其实Eureka集群的配置相对简单.分别创建Eureka服务端eureka7001 eureka7002,eureka7003
    主要就是yml配置文件的配置.
    defaultZone: http://eureka7002:7002/eureka/,http://eureka7001:7001/eureka/ #eureka服务集群
server:
  port: 7001
​
eureka:
  instance:
    hostname: eureka7001 #eureka服务端实例名称
  client:
    registerWithEureka: false #false表示7001不向注册中心注册自己
    fetchRegistry: false  #false表示自己就是注册中心,我的职责就是维护服务实例.并不需要去检索服务
    serviceUrl:
      defaultZone: http://eureka7002:7002/eureka/,http://eureka7003:7003/eureka/ #eureka服务集群
    
      
server:
  port: 7002
​
eureka:
  instance:
    hostname: eureka7002 #eureka服务端实例名称
  client:
    registerWithEureka: false #false表示7001不向注册中心注册自己
    fetchRegistry: false  #false表示自己就是注册中心,我的职责就是维护服务实例.并不需要去检索服务
    serviceUrl:
      defaultZone: http://eureka7001:7001/eureka/,http://eureka7003:7003/eureka/ #eureka服务集群
server:
  port: 7003
  
eureka:
  instance:
    hostname: eureka7003 #eureka服务端实例名称
  client:
    registerWithEureka: false #false表示7001不向注册中心注册自己
    fetchRegistry: false  #false表示自己就是注册中心,我的职责就是维护服务实例.并不需要去检索服务
    serviceUrl:
      defaultZone: http://eureka7002:7002/eureka/,http://eureka7001:7001/eureka/ #eureka服务集群
然后在Eureka客户端配置三个服务端的地址即可
#eureka客户端
eureka:                                                     
  client:   #客户端注册进eureka服务列表                                                
    serviceUrl:     #这里填写的是服务注册中心地址
      defaultZone: http://eureka7001.com:7001/eureka/,http://eureka7002.com:7002/eureka/,http://eureka7003.com:7003/eureka/   
Eureka+Ribbon实现负载均衡
Spring 提供两辆种服务调度方式：Ribbon+restful和Feign。Ribbon就是一个基于客户端的负载均衡器， Ribbon提供了很多在HTTP和TCP客户端之上的控制. 
Feign内部也已经使用了Ribbon, 所以只要使用了@FeignClient注解


这里开始使用新项目表述:
创建过程同上述步骤:
1创建父工程my-heart ,打包方式为pom
2创建子项目 my-heart-Eureka7001这是Eureka-server,作为服务注册中心,主要需引入如下依赖
        <!--eureka-server 将项目作为服务注册中心,需引入此依赖 -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-eureka-server</artifactId>
        </dependency>
application.yml配置如下
server:
  port: 7001
​
spring:
  application:
    name: myheart-eureka7001
​
eureka:
  instance:
    hostname: eureka7001 #eureka服务端实例名称
  client:
    registerWithEureka: false #false表示7001不向注册中心注册自己
    fetchRegistry: false  #false表示自己就是注册中心,我的职责就是维护服务实例.并不需要去检索服务
    serviceUrl:
      defaultZone: http://${eureka.instance.hostname}:${server.port}/eureka/  #设置与eureka单机版 server交互的地址查询和注册服务
    
在对应的启动类上加上注解@EnableEurekaServer 如下:
@SpringBootApplication
@EnableEurekaServer
public class App_Eureka7001 {
​
    public static void main(String[] args) {
        SpringApplication.run(App_Eureka7001.class, args);
    }
}
3创建my-heart-Eureka7002,my-heart-Eureka7003 需引入如下依赖
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-eureka</artifactId>
        </dependency>
application.yml配置如下:其中my-heart-Eureka7002对应7002 my-heart-Eureka7003对应7003端口,其余一样.
server:
  port: 7002
spring:
  application:
    name: myheart
#eureka客户端
eureka:                                                     
  client:   #客户端注册进eureka服务列表                                                
    serviceUrl:     #这里填写的是服务注册中心地址
      defaultZone: http://localhost:7001/eureka/ #单机版
  instance:
    instance-id: my-heart-client7002       #自定义服务名称信息   
    prefer-ip-address: true   #访问路径可以显示ip地址
在对应的启动类上加上注解@EnableEurekaClient 如下:
@SpringBootApplication
@EnableEurekaClient
@RestController
public class App_Eureka7002 {
​
    public static void main(String[] args) {
        SpringApplication.run(App_Eureka7002.class, args);
    }
​
    @Value("${server.port}")
    String port;
    @Value("${eureka.instance.instance-id}")
    String name;
​
    @RequestMapping("hi")
    public String sayHello() {
​
        return "my instance name is" + name + " my port is :" + port;
    }
​
}
4创建子项目 my-heart-EurekaRibbon7004,主要引入Ribbon依赖.如下:
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-ribbon</artifactId>
        </dependency>
application.yml配置如下
server:
  port: 7004
spring:
  application:
    name: myheart-ribbon
eureka:                                                     
  client:   #客户端注册进eureka服务列表                                                
    serviceUrl:     #这里填写的是服务注册中心地址
      defaultZone: http://localhost:7001/eureka/ #单机版
  instance:
    instance-id: myheart-ribbon       #自定义服务名称信息   
    prefer-ip-address: true   #访问路径可以显示ip地址
在启动类上加上注解 @EnableEurekaClient表名自己是Eureka客户端,然后再引入RestTemplate
加上@LoadBalanced注解开启负载均衡.最终实现Ribbon+RestTemplate实现客户端负载均衡
@SpringBootApplication
@EnableEurekaClient
@RestController
public class App_Ribbon7004 {
​
    public static void main(String[] args) {
        SpringApplication.run(App_Ribbon7004.class, args);
    }
​
    /**
     * 
     *  注入RestTemplate模板 
     *  微服务:根据业务拆分成一个个小的系统,然而在使用过程中,我们可能根据需要将单个小服务进行集群部署,来保证高可用.这时就可以使用这种方法
     * 
     * @return
     */
    @Bean
    @LoadBalanced//开启负载均衡
    public RestTemplate restTemplate() {
​
        return new RestTemplate();
    }
    
    @RequestMapping(value = "hi")
    public String sayHello() {
        System.out.println("hello");
        return restTemplate().getForObject("http://myheart/hi", String.class);
    }
​
}
​
Eureka+Feign实现负载均衡
Feign是一个声明式的伪Http客户端，它使得写Http客户端变得更简单。使用Feign，只需要创建一个接口并注解。它具有可插拔的注解特性，可使用Feign 注解和JAX-RS注解。Feign支持可插拔的编码器和解码器。Feign默认集成了Ribbon，并和Eureka结合，默认实现了负载均衡的效果
· Feign 采用的是基于接口的注解
· Feign 整合了ribbon，具有负载均衡的能力
· 整合了Hystrix，具有熔断的能力

创建子项目 my-heart-EurekaFeign7005 引入Feign所需相关依赖
        <!--ribbon  -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-ribbon</artifactId>
        </dependency>
        <!-- feign -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-feign</artifactId>
        </dependency>
application.yml 配置如下:
server:
  port: 7005
spring:
  application:
    name: myheart-feign
eureka:                                                     
  client:   #客户端注册进eureka服务列表                                                
    serviceUrl:     #这里填写的是服务注册中心地址
      defaultZone: http://localhost:7001/eureka/ #单机版
  instance:
    instance-id: myheart-feign       #自定义服务名称信息   
    prefer-ip-address: true  #访问路径可以显示ip地址
启动类上加上注解@EnableFeignClients //开启feign
@SpringBootApplication
@EnableEurekaClient 
@EnableFeignClients //开启feign
public class App_Feign7005 {
​
    public static void main(String[] args) {
        SpringApplication.run(App_Feign7005.class, args);
    }
}
创建接口UserService
/**
 *  Feign是一个声明式的伪Http客户端，它使得写Http客户端变得更简单。
 *  使用Feign，只需要创建一个接口并注解。
 *  它具有可插拔的注解特性，可使用Feign 注解和JAX-RS注解。
 *  Feign支持可插拔的编码器和解码器。Feign默认集成了Ribbon，并和Eureka结合，默认实现了负载均衡的效果。
 * 
 * @author 34745
 *
 */
@FeignClient(value = "myheart-f")
public interface UserService {
​
    @RequestMapping(value = "/hi")
    String say();
​
}
创建Controoler层
@RestController
public class ActionController {
​
    @Autowired
    private UserService userService;
​
    @RequestMapping(value = "/hi")
    public String say() {
​
        return userService.say();
    }
}
另外创建两个项目my-heart-Eureka7012 my-heart-Eureka7013 分别对应端口号 7012 7013
application.yml如下
server:
  port: 7012
spring:
  application:
    name: myheart-f
#eureka客户端
eureka:                                                     
  client:   #客户端注册进eureka服务列表                                                
    serviceUrl:     #这里填写的是服务注册中心地址
      defaultZone: http://localhost:7001/eureka/ #单机版
  instance:
    instance-id: client-feign7012       #自定义服务名称信息   
    prefer-ip-address: true   #访问路径可以显示ip地址
最后运行 my-heart-Eureka7001  my-heart-Eureka7012  my-heart-Eureka7013 my-heart-EurekaFeign7005
这样就实现了负载均衡
Zuul路由管理
1:路由管理实例:

同样道理.新建项目my-heart-EurekaZuul7009 引入zuul相关依赖
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-zuul</artifactId>
        </dependency>
application.yml如下
server:
  port: 7009
spring:
  application:
    name: myheart-zuul7009
#eureka客户端
eureka:                                                     
  client:   #客户端注册进eureka服务列表                                                
    serviceUrl:     #这里填写的是服务注册中心地址
      defaultZone: http://localhost:7001/eureka/ #单机版
  instance:
    instance-id: myheart-zuul7009       #自定义服务名称信息   
    prefer-ip-address: true   #访问路径可以显示ip地址
​
#zuul: #zuul路由配置
#  routes:
#    api-a:
#      path: /api-a/**
#      serviceId: myheart-install  #对应的ribbon的application名称
    
zuul:
  prefix: /mck                      #所有路由前缀
  routes:                           #路由管理:
    myzuul:                         #第一个路由映射路径 myzuul
      path: /myzuul/**
      serviceId: myheart-install    #对应的客户端的application.name名称
其中zuul.prefix 指定路由前缀
       zuul.routes: 路由管理.后边可跟多个
启动类使用注解@EnableZuulProxy    //开启zuul的功能 如下:
@SpringBootApplication
@EnableEurekaClient
@EnableZuulProxy    //开启zuul的功能
public class App_Eureka_Zuul7009 {
​
    public static void main(String[] args) {
​
        SpringApplication.run(App_Eureka_Zuul7009.class, args);
    }
}
再创建一个客户端 my-heart-install 其依赖如上面的客户端
此时application.yml .主要就是将Eureka client注册进入Eureka service 然后配置一下port.以及application.name
server:
  port: 7014 
spring:
  application:
    name: myheart-install
#eureka客户端
eureka:                                                     
  client:   #客户端注册进eureka服务列表                                                
    serviceUrl:     #这里填写的是服务注册中心地址
      defaultZone: http://localhost:7001/eureka/ #单机版
  instance:
    instance-id: myheart-install7014       #自定义服务名称信息   
    prefer-ip-address: true   #访问路径可以显示ip地址
其中application.name是重点.是其他客户端调用的关键.只有配置此项.其他客户端才能调用.如上面zuul的 application.yml配置
zuul:
  prefix: /mck #所有路由前缀
  routes: #路由管理:
    myzuul: #第一个路由映射路径 myzuul
      path: /myzuul/**
      serviceId: myheart-install #对应的客户端的application.name名称
主启动类中定义一个简单的pai接口.如下
@SpringBootApplication
@RestController
@EnableEurekaClient
public class App_insatll {
​
    public static void main(String[] args) {
​
        SpringApplication.run(App_insatll.class, args);
    }
​
    @RequestMapping("ins")
    public User getMsg() {
​
        User user = new User();
        user.setUsername("mck");
​
        return user;
    }
}
启动项目 my-heart-Eureka7001,my-heart-EurekaZuul7009,my-heart-install 
测试:http://localhost:7009/mck/myzuul/ins 出现如下为成功

2:Zuul过滤器使用

引入:
我们对于Zuul的第一印象通常是这样的：它包含了对请求的路由和过滤两个功能，其中路由功能负责将外部请求转发到具体的微服务实例上，是实现外部访问统一入口的基础；而过滤器功能则负责对请求的处理过程进行干预，是实现请求校验、服务聚合等功能的基础。
然而实际上，路由功能在真正运行时，它的路由映射和请求转发都是由几个不同的过滤器完成的。其中，路由映射主要通过pre类型的过滤器完成，它将请求路径与配置的路由规则进行匹配，以找到需要转发的目标地址；而请求转发的部分则是由route类型的过滤器来完成，对pre类型过滤器获得的路由地址进行转发。
所以，过滤器可以说是Zuul实现API网关功能最为核心的部件，每一个进入Zuul的HTTP请求都会经过一系列的过滤器处理链得到请求响应并返回给客户端
实例:    自定义过滤器类需要继承ZuulFilter类并重写ZuulFilter方法
@Component // 交给Spring管理
public class MyFilter extends ZuulFilter {
    @Override
    public boolean shouldFilter() {
        // 这里可以写逻辑判断，是否要过滤，true表示执行此过滤器,false表示不执行
        return true;
    }
    /**
     * filterType：返回一个字符串代表过滤器的类型，在zuul中定义了四种不同生命周期的过滤器类型，具体如下： pre：路由之前
     * routing：路由之时 post： 路由之后 error：发送错误调用
     */
    @Override
    public String filterType() {
​
        return FilterConstants.PRE_TYPE;//这个不要忘记写,否则会报空指针异常
    }
    @Override
    public int filterOrder() {
        //执行顺序优先级.数值越小,先执行
        return 0;
    }
    // 过滤器的具体逻辑。可用很复杂，包括查sql，nosql去判断该请求到底有没有权限访问
    @Override
    public Object run() {
        System.out.println("==============================================================");
        RequestContext ctx = RequestContext.getCurrentContext();
        HttpServletRequest request = ctx.getRequest();
        System.out.println(String.format("%s >>> %s", request.getMethod(), request.getRequestURL().toString()));
        Object accessToken = request.getParameter("token");
        if (accessToken == null) {
            System.out.println("token is empty");
            ctx.setSendZuulResponse(false);
            ctx.setResponseStatusCode(401);
            try {
                ctx.getResponse().getWriter().write("token is empty");
            } catch (Exception e) {
            }
            return null;
        }else {
            ctx.setSendZuulResponse(true);//会进行路由，也就是会调用api服务提供者
            ctx.setResponseStatusCode(200);
            ctx.set("isOK",true);//可以把一些值放到ctx中，便于后面的filter获取使用
        }
        System.out.println("ok");
        return null;
    }
​
}
​


