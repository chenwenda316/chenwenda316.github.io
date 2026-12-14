---
date: 2026-12-15
category:
  - JavaEE
order: 6
---

# Spring IoC：JavaConfig

## 1. 学习目标

- 理解 JavaConfig 与 XML 配置的等价关系；
- 掌握 `@Configuration`、`@Bean`；
- 会用 `AnnotationConfigApplicationContext` 启动容器；
- 掌握方法参数注入、构造器注入、setter 注入；
- 能处理同类型多个 Bean 的歧义。

## 2. 什么是 JavaConfig

JavaConfig 用 Java 类代替 XML 描述 Bean：

```java
@Configuration
public class AppConfig {
    @Bean
    public Bar bar() {
        return new Bar("GZY");
    }
}
```

等价于：

```xml
<bean id="bar" class="Bar">
    <constructor-arg value="GZY"/>
</bean>
```

优点：

- 类型安全，编译期能发现错误；
- 可以用 IDE 重构、跳转；
- 可以用 Java 代码表达复杂逻辑；
- 不需要额外的 XML 解析。

## 3. 核心注解

| 注解 | 作用 |
| --- | --- |
| `@Configuration` | 标记配置类，等价于 XML 的 `<beans>` |
| `@Bean` | 标记方法，方法返回值注册为 Bean |
| `@Bean("name")` | 指定 Bean 名称，默认是方法名 |
| `@ComponentScan` | 扫描组件（可与 `@Configuration` 合用） |
| `@Import` | 引入其他配置类 |
| `@PropertySource` | 加载 properties 文件 |

## 4. 启动容器

```java
ApplicationContext ctx =
        new AnnotationConfigApplicationContext(AppConfig.class);
```

`AnnotationConfigApplicationContext` 读取配置类，注册其中所有 `@Bean`，然后可以 `getBean()`。

## 5. 完整示例

### 5.1 Bean 类

```java
public class Bar {
    private String name;
    private String id;

    public Bar(String name) {
        this.name = name;
    }

    public void showBar() {
        System.out.println("hello" + name + "   id:" + id);
    }

    public void setId(String id) {
        this.id = id;
    }
}
```

```java
public class Foo {
    private String title;
    private int value;

    public Foo() {
        this.title = "Default Title";
        this.value = 0;
    }

    public Foo(String title, int value) {
        this.title = title;
        this.value = value;
    }

    public void displayInfo() {
        System.out.println("Title: " + title + ", Value: " + value);
    }

    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public int getValue() { return value; }
    public void setValue(int value) { this.value = value; }
}
```

```java
public class Baz {
    private Bar bar;
    private String description;

    public Baz(Bar bar, String description) {
        this.bar = bar;
        this.description = description;
    }

    public void setBar(Bar bar) { this.bar = bar; }
    public void setDescription(String description) { this.description = description; }

    public void execute() {
        System.out.println("Executing Baz with description: " + description);
        bar.showBar();
    }
}
```

### 5.2 配置类

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AppConfig {

    @Bean("bar")
    public Bar getBar() {
        Bar bar = new Bar("GZY");
        bar.setId("001");
        return bar;
    }

    @Bean("foo")
    public Foo getFoo() {
        return new Foo("Sample Title", 100);
    }

    @Bean("baz")
    public Baz getBaz(Bar bar) {     // 方法参数自动注入 Bar
        return new Baz(bar, "This is a Baz instance with Bar dependency");
    }
}
```

`getBaz(Bar bar)` 的参数由 Spring 自动从容器中查找 `Bar` 类型的 Bean 并传入，
等价于 XML 的：

```xml
<bean id="baz" class="Baz">
    <constructor-arg ref="bar"/>
    <constructor-arg value="This is a Baz instance with Bar dependency"/>
</bean>
```

### 5.3 主程序

```java
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class BarBeanDemo {
    public static void main(String[] args) {
        ApplicationContext ctx =
                new AnnotationConfigApplicationContext(AppConfig.class);

        Bar bar = (Bar) ctx.getBean("bar");
        bar.showBar();

        Foo foo = ctx.getBean("foo", Foo.class);
        foo.displayInfo();

        Baz baz = ctx.getBean("baz", Baz.class);
        baz.execute();
    }
}
```

### 5.4 运行结果

```
helloGZY   id:001
Title: Sample Title, Value: 100
Executing Baz with description: This is a Baz instance with Bar dependency
helloGZY   id:001
```

最后一行说明 `Baz` 内部使用的正是容器中的 `bar` Bean。

## 6. 依赖注入的几种写法

### 6.1 方法参数注入

```java
@Bean
public Baz baz(Bar bar) {
    return new Baz(bar, "description");
}
```

### 6.2 在 @Bean 方法中调用另一个 @Bean 方法

```java
@Bean
public Bar bar() {
    return new Bar("GZY");
}

@Bean
public Baz baz() {
    return new Baz(bar(), "description");  // Spring 会保证返回同一个 bar
}
```

由于配置类被 CGLIB 代理，`bar()` 调用会被拦截，返回容器中的单例，而不是每次 new。

### 6.3 构造器注入与 setter 注入

```java
@Bean
public UserService userService(UserDao userDao) {
    return new UserServiceImpl(userDao);   // 构造器注入
}
```

```java
@Bean
public UserService userService(UserDao userDao) {
    UserServiceImpl service = new UserServiceImpl();
    service.setUserDao(userDao);           // setter 注入
    return service;
}
```

## 7. 同类型多个 Bean 的歧义

如果在 `AppConfig` 中定义了两个 `Bar`：

```java
@Bean("bar")
public Bar bar() { ... }

@Bean("anotherBar")
public Bar anotherBar() { ... }
```

那么 `getBaz(Bar bar)` 会报：

```
NoUniqueBeanDefinitionException: expected single matching bean but found 2: bar,anotherBar
```

解决方法：

1. 只保留一个同类型 Bean；
2. 用 `@Qualifier`：

```java
@Bean("baz")
public Baz baz(@Qualifier("bar") Bar bar) { ... }
```

3. 给其中一个加 `@Primary`。

## 8. JavaConfig vs XML

| 维度 | XML | JavaConfig |
| --- | --- | --- |
| 配置形式 | XML 文件 | Java 类 |
| 类型安全 | 弱，字符串写错到运行期才发现 | 强，编译期检查 |
| 重构 | 手工查找替换 | IDE 自动重构 |
| 复杂逻辑 | 不方便 | 可以用 if/for 等 |
| 可读性 | 配置集中 | 配置也是代码 |
| 第三方类 | 直接写 `<bean>` | 用 `@Bean` 方法包装 |

## 9. 编译与运行

```powershell
.\jc.bat
.\jrun.bat BarBeanDemo
```

## 10. 常见问题

### 10.1 `NoSuchBeanDefinitionException`

- `@Bean` 方法是否在 `@Configuration` 类中；
- 启动时是否传入了正确的配置类；
- Bean 名称是否拼写一致。

### 10.2 `NoUniqueBeanDefinitionException`

同类型有多个 Bean，用 `@Qualifier` 或 `@Primary` 解决。

### 10.3 配置类没有被代理

如果 `@Configuration` 写成了 `@Component`，配置类不会被 CGLIB 代理，
`bar()` 每次调用都会创建新对象。需要完整功能的配置类要用 `@Configuration`。

## 11. 小结

- `@Configuration` 标记配置类，`@Bean` 注册 Bean；
- `AnnotationConfigApplicationContext` 用于启动 JavaConfig 容器；
- `@Bean` 方法参数、方法调用都可以完成依赖注入；
- JavaConfig 类型安全、易重构，是现代 Spring 项目的主流配置方式；
- 同类型多 Bean 时用 `@Qualifier` / `@Primary` 消除歧义。

## 12. 练习

1. 增加一个 `@Bean("anotherBar")`，用 `@Qualifier` 让 `baz` 注入指定的 Bar；
2. 把 `AppConfig` 改成 `@ComponentScan` + 注解方式，对比两种写法；
3. 用 `@Bean` 配置一个 `DataSource`（可以用假数据），体验第三方类的 JavaConfig 写法。
