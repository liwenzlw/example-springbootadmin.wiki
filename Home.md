[掘金地址](https://juejin.im/post/5b7eda81518825430f3000e6)

# Quick Start
----

## 1. Spring Boot Admin是干什么的？

用来监控Spring Boot项目，可以通过Spring Boot Admin Client（via Http） 或者 使用Spring Cloud(例如：eureka，Consul)将项目注册到Spring Boot Admin进行管理

---


## 2. 通过Spring Boot Admin Client注册client application

### 2.1 Spring Boot Admin Server应用程序

#### 2.1.1 依赖：pom.xml

    <dependencies>
        <!-- @Start Spring boot Admin -->
        <dependency>
            <groupId>de.codecentric</groupId>
            <artifactId>spring-boot-admin-starter-server</artifactId>
            <version>2.0.2</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!-- @End Spring boot Admin -->
    </dependencies>

#### 2.1.2 在启动类上添加`@EnableAdminServer`注解

    @SpringBootApplication
    @EnableAdminServer
    public class ServerApplication {
        public static void main(String[] args) {
            SpringApplication.run(ServerApplication.class, args);
        }
    }

### 2.2 client application

#### 2.2.1. 依赖：pom.xml

    <dependencies>
        <dependency>
            <groupId>de.codecentric</groupId>
            <artifactId>spring-boot-admin-starter-client</artifactId>
            <version>2.0.2</version>
        </dependency>
        <!--@Start 为了保护endpoints -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        <!--@End为了保护endpoints -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>

#### 2.2.2 在SBA Client配置文件中添加Spring Boot Admin Server的服务器地址：application.yml

    #Spring Boot Admin Server的地址
    spring.boot.admin.client.url: "http://localhost:8080"
    #在Spring Boot 2中大多数的endpoints都没有通过http协议暴露，* 暴露所有
    management.endpoints.web.exposure.include: "*"
    spring.application.name: client1

#### 2.2.3 使actuator endpoints 可以访问

    @Configuration
    public static class SecurityPermitAllConfig extends WebSecurityConfigurerAdapter {
        @Override
        protected void configure(HttpSecurity http) throws Exception {
            http.authorizeRequests().anyRequest().permitAll()
                .and().csrf().disable();
        }
    }

### 2.3.效果图

![](https://user-gold-cdn.xitu.io/2018/8/24/165678db31878f08?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

---

## 3. 通过Spring Cloud Eureka 注册client application

### 3.1 Eureka Server

#### 3.1.1 依赖：pom.xml

    <parent>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-starter-parent</artifactId>
     <version>2.0.3.RELEASE</version>
     <relativePath/> <!-- lookup parent from repository -->
    </parent>
    
    <dependencies>
     <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
     </dependency>
    
     <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-test</artifactId>
      <scope>test</scope>
     </dependency>
    </dependencies>
    
    <dependencyManagement>
     <dependencies>
      <dependency>
       <groupId>org.springframework.cloud</groupId>
       <artifactId>spring-cloud-dependencies</artifactId>
       <version>Finchley.RELEASE</version>
       <type>pom</type>
       <scope>import</scope>
      </dependency>
     </dependencies>
    </dependencyManagement>
    <repositories>
     <repository>
      <id>spring-milestones</id>
      <name>Spring Milestones</name>
      <url>https://repo.spring.io/libs-milestone</url>
      <snapshots>
       <enabled>false</enabled>
      </snapshots>
     </repository>
    </repositories>
    
    <build>
     <plugins>
      <plugin>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
     </plugins>
    </build>
    
#### 3.1.2 配置文件：application.properties

    server.port=8761
    
    eureka.client.register-with-eureka=false
    eureka.client.fetch-registry=false
    
    logging.level.com.netflix.eureka=OFF
    logging.level.com.netflix.discovery=OFF

#### 3.1.3 启动类

    @EnableEurekaServer
    @SpringBootApplication
    public class EurekaServiceApplication {
        public static void main(String[] args) {
            SpringApplication.run(EurekaServiceApplication.class, args);
        }
    }

### 3.2 Spring Boot Admin Server 

#### 3.2.1 添加依赖

    <parent>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-starter-parent</artifactId>
     <version>2.0.3.RELEASE</version>
     <relativePath/> <!-- lookup parent from repository -->
    </parent>
    <dependencies>
     <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
     </dependency>
     <!-- @Start Spring boot Admin -->
     <dependency>
      <groupId>de.codecentric</groupId>
      <artifactId>spring-boot-admin-starter-server</artifactId>
      <version>2.0.2</version>
     </dependency>
     <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
     </dependency>
    </dependencies>
    <dependencyManagement>
     <dependencies>
      <dependency>
       <groupId>org.springframework.cloud</groupId>
       <artifactId>spring-cloud-dependencies</artifactId>
       <version>Finchley.RELEASE</version>
       <type>pom</type>
       <scope>import</scope>
      </dependency>
     </dependencies>
    </dependencyManagement>
    <repositories>
     <repository>
      <id>spring-milestones</id>
      <name>Spring Milestones</name>
      <url>https://repo.spring.io/libs-milestone</url>
      <snapshots>
       <enabled>false</enabled>
      </snapshots>
     </repository>
    </repositories>

#### 3.2.2 配置文件 application.yml

    server:
      port: 8080
    spring:
      application:
        name: spring-boot-admin-server
    #配置Eureka客户端
    eureka:
      instance:
        leaseRenewalIntervalInSeconds: 10
        health-check-url-path: /actuator/health
      client:
        registryFetchIntervalSeconds: 5
        serviceUrl:
          defaultZone: ${EUREKA_SERVICE_URL:http://localhost:8761}/eureka/

#### 3.2.3 启动类

    @SpringBootApplication
    @EnableAdminServer
    @EnableDiscoveryClient
    public class SpringBootAdminServerApplication {
        public static void main(String[] args) {
            SpringApplication.run(SpringBootAdminServerApplication.class, args);
        }
    }

### 3.3 Spring Boot Admin Client

#### 3.3.1 添加依赖，pom.xml

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.0.3.RELEASE</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>

    <dependencies>
        <!-- @Start Spring Boot Admin -->
        <dependency>
            <groupId>de.codecentric</groupId>
            <artifactId>spring-boot-admin-starter-client</artifactId>
            <version>2.0.2</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!-- @End Spring Boot Admin -->

        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
        </dependency>

    </dependencies>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>Finchley.RELEASE</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <repositories>
        <repository>
            <id>spring-milestones</id>
            <name>Spring Milestones</name>
            <url>https://repo.spring.io/libs-milestone</url>
            <snapshots>
                <enabled>false</enabled>
            </snapshots>
        </repository>
    </repositories>

#### 3.3.2 修改配置application.xml

    server.port: 9090
    spring.application.name: spring-boot-admin-client
    #配置Eureka客户端
    eureka:
      instance:
        leaseRenewalIntervalInSeconds: 10
        health-check-url-path: /actuator/health
      client:
        registryFetchIntervalSeconds: 5
        serviceUrl:
          defaultZone: ${EUREKA_SERVICE_URL:http://localhost:8761}/eureka/
    #通过http暴露所有的endpoints(spring boot 2 大部门都没有暴露)
    management:
      endpoints:
        web:
          exposure:
            include: "*"
            endpoint:
              health:
                show-details: ALWAYS


#### 3.3.3 启动类

    @SpringBootApplication
    @EnableDiscoveryClient
    public class SpringBootAdminClientApplication {
    
        public static void main(String[] args) {
            SpringApplication.run(SpringBootAdminClientApplication.class, args);
        }
    
        @Configuration
        public class SecurityPermitAllConfig extends WebSecurityConfigurerAdapter {
            @Override
            protected void configure(HttpSecurity http) throws Exception {
                http.authorizeRequests().anyRequest().permitAll()
                        .and().csrf().disable();
            }
        }
    }
    
### 3.4 效果图
![](https://user-gold-cdn.xitu.io/2018/8/24/165678d62a60c188?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

**[GitHub地址](https://github.com/liwenzlw/example-springbootadmin.git)**
