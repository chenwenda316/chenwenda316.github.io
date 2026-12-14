---
date: 2026-12-15
category:
  - JavaEE
order: 1
---

# Spring Boot 快速入门

## 1. 学习目标

- 理解 Spring Boot 与传统 Spring 项目的区别；
- 会用 Spring Initializr 生成项目；
- 掌握 `@SpringBootApplication`、`@RestController`、`@GetMapping`、`@RequestParam`；
- 会修改 `application.yaml` 配置端口；
- 能用浏览器或 `curl` 测试 REST 接口。

## 2. Spring Boot 是什么

Spring Boot 是 Spring 的“脚手架”，核心特点是：

1. **自动配置**：根据 classpath 中的依赖自动配置 Spring 组件；
2. **起步依赖（starter）**：一个依赖带进一整套相关 jar；
3. **内嵌服务器**：内置 Tomcat/Jetty/Undertow，打成 jar 即可运行；
4. **约定优于配置**：默认配置合理，只需要写少量配置。

传统 Spring MVC 项目需要自己下载 Tomcat、配置 `web.xml`、`dispatcher-servlet.xml`；
Spring Boot 只需要一个 `main` 方法和一个 Controller。

## 3. 创建项目

使用 <https://start.spring.io/> 生成：

| 选项 | 值 |
| --- | --- |
| Project | Maven |
| Language | Java |
| Spring Boot | 3.5.x |
| Group | com.example |
| Artifact | helloworld |
| Name | helloworld |
| Package name | com.example.helloworld |
| Packaging | Jar |
| Java | 17 或 21 |
| Dependencies | Spring Web |

生成后得到 `helloworld.zip`，解压后用 IntelliJ IDEA 打开 `pom.xml` 即可。

## 4. 项目结构

```
helloworld/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/example/helloworld/
    │   │   └── HelloworldApplication.java
    │   └── resources/
    │       └── application.yaml
    └── test/
        └── java/com/example/helloworld/
            └── HelloworldApplicationTests.java
```

`pom.xml` 中最关键的依赖是：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

它包含了 Spring MVC、Jackson、内嵌 Tomcat 等 Web 开发所需的依赖。

## 5. 启动类

```java
package com.example.helloworld;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class HelloworldApplication {

    public static void main(String[] args) {
        SpringApplication.run(HelloworldApplication.class, args);
    }
}
```

`@SpringBootApplication` 是一个组合注解，等价于：

- `@SpringBootConfiguration`：声明配置类；
- `@EnableAutoConfiguration`：开启自动配置；
- `@ComponentScan`：扫描当前包及其子包。

因此 Controller 必须放在启动类所在包或子包下，否则扫描不到。

## 6. 第一个 REST 接口

在 `com.example.helloworld` 包下新建 `HelloController.java`：

```java
package com.example.helloworld;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    // GET http://localhost:8081/hello
    @GetMapping("/hello")
    public String sayHello() {
        return "Hello World! Welcome to Spring Boot 3.5!";
    }

    // GET http://localhost:8081/greet?name=Student
    @GetMapping("/greet")
    public String greet(
            @RequestParam(value = "name", defaultValue = "World") String name) {
        return String.format("Hello, %s!", name);
    }
}
```

关键注解：

| 注解 | 作用 |
| --- | --- |
| `@RestController` | 声明 REST 控制器，方法返回值直接作为响应体（JSON 或文本） |
| `@GetMapping` | 映射 HTTP GET 请求 |
| `@RequestParam` | 获取 URL 查询参数，可设置默认值 |

## 7. 修改端口

`src/main/resources/application.yaml`：

```yaml
server:
  port: 8081
```

Spring Boot 默认端口是 8080，这里改为 8081，避免和其他项目冲突。

## 8. 运行与测试

运行 `HelloworldApplication` 的 `main` 方法，控制台出现：

```
Tomcat started on port(s): 8081 (http) with context path ''
Started HelloworldApplication in 1.234 seconds
```

浏览器访问：

```
http://localhost:8081/hello
Hello World! Welcome to Spring Boot 3.5!

http://localhost:8081/greet?name=Student
Hello, Student!

http://localhost:8081/greet
Hello, World!
```

也可以用 `curl`：

```powershell
curl.exe http://localhost:8081/hello
curl.exe "http://localhost:8081/greet?name=Student"
```

## 9. 常见问题

### 9.1 端口被占用

```
Web server failed to start. Port 8081 was already in use.
```

修改 `server.port` 为其他端口，或找到占用进程：

```powershell
netstat -ano | findstr "8081"
taskkill /pid <进程号> /f
```

### 9.2 class file has wrong version

说明编译用的 JDK 版本太低。Spring Boot 3.x 要求 JDK 17 及以上，
在 IDEA 的 `Project Structure` 中把 SDK 和 Language Level 调成 17/21。

### 9.3 访问 404

- Controller 是否在启动类的同包或子包下；
- 是否加了 `@RestController`；
- 请求路径是否和 `@GetMapping` 一致；
- 修改依赖后是否执行了 Maven Reload。

## 10. 小结

Spring Boot 用“起步依赖 + 自动配置 + 内嵌服务器”把 Web 项目的搭建成本降到最低。
一个 `@RestController` 加一个 `@GetMapping` 就能暴露 HTTP 接口，
`application.yaml` 负责集中管理配置。后续的 Spring MVC、MyBatis、Spring Security
实验都可以在这个骨架上继续添加 starter 来完成。

## 11. 练习

1. 增加 `/add?a=3&b=5` 接口，返回两数之和；
2. 增加 `/user` 接口，返回一个 `User` 对象（id、name），观察浏览器收到的 JSON；
3. 把端口改成 9090，并用 `curl` 验证。
