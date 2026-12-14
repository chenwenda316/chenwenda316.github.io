---
date: 2026-12-15
category:
  - JavaEE
order: 5
---

# Spring IoC：注解配置

## 1. 学习目标

- 理解组件扫描（component scan）的作用；
- 掌握 `@Component`、`@Repository`、`@Service`、`@Controller`；
- 掌握 `@Autowired` 的字段注入、setter 注入、构造器注入；
- 会用 `<context:component-scan>` 扫描指定包；
- 能对比 XML 配置与注解配置的差异。

## 2. 从 XML 到注解

XML 方式每个 Bean 都要写一行 `<bean>`，依赖关系用 `<property ref>` 维护。类多了以后：

- XML 越来越长；
- 改类名/包名容易漏改；
- 依赖关系不直观。

注解方式把“我是 Bean”“我需要这个依赖”直接写在类上：

```java
@Repository
public class UserDao implements Dao { ... }

@Service
public class UserService {
    @Autowired
    private UserDao userDao;
}
```

Spring 启动时扫描指定包，发现注解就注册 Bean，发现 `@Autowired` 就注入依赖。

## 3. 常用构造型注解

| 注解 | 语义 | 典型位置 |
| --- | --- | --- |
| `@Component` | 通用组件 | 任意类 |
| `@Repository` | 数据访问层 | DAO 实现类 |
| `@Service` | 业务逻辑层 | Service 实现类 |
| `@Controller` | 控制层 | Spring MVC 控制器 |

这四个注解在功能上几乎一样，都是把类注册为 Bean；区别主要是语义，便于分层和 AOP 定位。
Bean 的默认名称是类名首字母小写，例如 `UserService` → `userService`。

## 4. 组件扫描

### 4.1 XML 方式

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/context
       http://www.springframework.org/schema/context/spring-context.xsd">

    <context:component-scan base-package="cn.edu"/>
</beans>
```

### 4.2 Java 配置方式

```java
@Configuration
@ComponentScan("cn.edu")
public class AppConfig { }
```

### 4.3 重要限制：默认包无法扫描

Spring 的组件扫描要求 `base-package` 是一个**具名包**。以下写法都失败：

```xml
<context:component-scan base-package=""/>   <!-- 报 At least one base package must be specified -->
<context:component-scan base-package="."/>  <!-- 不会扫描默认包中的类 -->
```

因此实验中的业务类放在 `cn.edu` 包下：

```
src/
└── cn/edu/
    ├── Dao.java
    ├── StudentDao.java
    ├── UserDao.java
    ├── UserService.java
    └── UserAction.java
Main.java            # 主程序可以留在默认包
```

## 5. @Autowired 的三种注入方式

### 5.1 字段注入

```java
@Service
public class UserService {
    @Autowired
    private UserDao userDao;
}
```

写法最简单，但字段是私有的，单元测试时不容易替换依赖。

### 5.2 Setter 注入

```java
@Component
public class UserAction {
    private UserService userService;

    @Autowired
    public void setUserService(UserService userService) {
        this.userService = userService;
    }
}
```

### 5.3 构造器注入（推荐）

```java
@Service
public class UserService {
    private final UserDao userDao;

    @Autowired
    public UserService(UserDao userDao) {
        this.userDao = userDao;
    }
}
```

Spring 4.3 之后，如果类只有一个构造器，`@Autowired` 可以省略。构造器注入便于保证依赖不为空，
也便于测试。

### 5.4 按类型匹配与歧义

`@Autowired` 默认按类型注入。如果同一类型有多个 Bean：

```java
@Repository
public class UserDao implements Dao { ... }

@Repository
public class StudentDao implements Dao { ... }
```

按 `Dao` 类型注入会报 `NoUniqueBeanDefinitionException`。解决方法：

```java
@Autowired
@Qualifier("userDao")
private Dao dao;
```

或者在某个实现类上加 `@Primary`。

## 6. 完整示例

### 6.1 接口与实现

```java
public interface Dao {
    void save();
}
```

```java
import org.springframework.stereotype.Repository;

@Repository
public class StudentDao implements Dao {
    @Override
    public void save() {
        System.out.println("我完成了student数据保存！");
    }
}
```

```java
import org.springframework.stereotype.Repository;

@Repository
public class UserDao implements Dao {
    @Override
    public void save() {
        System.out.println("我完成了user数据保存！");
    }
}
```

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class UserService {

    @Autowired
    private UserDao userDao;

    public UserDao getUserDao() {
        return userDao;
    }

    public void setUserDao(UserDao userDao) {
        this.userDao = userDao;
    }

    public void addNew() {
        System.out.println("调用了 UsreService方法addNew！");
        System.out.println("在addNew方法内，利用属性userDao对象调用自身的方法!");
        userDao.save();
    }
}
```

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Component
public class UserAction {

    private UserService userService;

    public UserService getUserService() {
        return userService;
    }

    @Autowired
    public void setUserService(UserService userService) {
        this.userService = userService;
    }

    public void execute() {
        System.out.println("调用了 UserAction类中的execute方法！");
        System.out.println("在execute方法内，利用属性UserService对象调用自身的方法！");
        userService.addNew();
    }
}
```

### 6.2 主程序

```java
import cn.edu.UserAction;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class Main {
    public static void main(String[] args) {
        ApplicationContext ctx =
                new ClassPathXmlApplicationContext("beans-spring-annotation.xml");

        UserAction userAction = (UserAction) ctx.getBean("userAction");
        userAction.execute();
    }
}
```

### 6.3 配置文件

`beans-spring-annotation.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/context
       http://www.springframework.org/schema/context/spring-context.xsd">

    <context:component-scan base-package="cn.edu"/>
</beans>
```

### 6.4 运行结果

```
调用了 UserAction类中的execute方法！
在execute方法内，利用属性UserService对象调用自身的方法！
调用了 UsreService方法addNew！
在addNew方法内，利用属性userDao对象调用自身的方法!
我完成了user数据保存！
```

调用链：`UserAction.execute()` → `UserService.addNew()` → `UserDao.save()`。

## 7. XML 与注解的对比

| 维度 | XML | 注解 |
| --- | --- | --- |
| Bean 定义 | `<bean>` 显式声明 | 类上加 `@Component` 等 |
| 依赖注入 | `<property ref>` / `<constructor-arg>` | `@Autowired` |
| 集中程度 | 集中在一个文件 | 分散在各 Java 类 |
| 修改配置 | 不用改 Java | 要改 Java 源码 |
| 可读性 | 依赖关系集中 | 依赖关系贴近代码 |
| 第三方类 | 可以配置 | 无法在源码上加注解 |

实际项目通常混合使用：自己写的类用注解，第三方类用 `@Bean` 或 XML 配置。

## 8. 编译与运行

```powershell
.\jc.bat
.\jrun.bat Main
```

> `@Autowired` 依赖 `spring-aop` 等 jar，`spring/` 目录中要包含完整依赖。

## 9. 常见问题

### 9.1 `NoSuchBeanDefinitionException: No bean named 'userAction'`

- 类上是否加了 `@Component`；
- `base-package` 是否包含该类所在的包；
- XML 是否被加载。

### 9.2 `NoUniqueBeanDefinitionException`

同一类型有多个 Bean。用 `@Qualifier` 指定名称，或给其中一个加 `@Primary`。

### 9.3 `@Autowired` 注入为 null

- 类不是 Spring Bean（没有构造型注解）；
- 自己 `new` 出来的对象，Spring 不会注入；
- 扫描包配置错误。

### 9.4 默认包扫描不到

把类放入具名包（如 `cn.edu`），并配置 `<context:component-scan base-package="cn.edu"/>`。

## 10. 小结

- `@Component` / `@Repository` / `@Service` / `@Controller` 把类注册为 Bean；
- `<context:component-scan>` 指定扫描包，只扫描具名包；
- `@Autowired` 按类型自动注入，可用 `@Qualifier` 解决歧义；
- 注解配置比 XML 更简洁，依赖关系更贴近代码；
- 构造器注入是更推荐的方式。

## 11. 练习

1. 把 `UserService` 改成构造器注入；
2. 增加一个 `TeacherDao implements Dao`，用 `@Qualifier` 注入 `userDao`；
3. 把 XML 组件扫描改成 Java 配置：`@Configuration + @ComponentScan`。
