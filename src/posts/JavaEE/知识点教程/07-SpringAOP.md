---
date: 2026-12-15
category:
  - JavaEE
order: 7
---

# Spring AOP

## 1. 学习目标

- 理解 AOP 的核心概念：切面、连接点、切入点、通知、目标对象、代理、织入；
- 掌握五种通知：`@Before`、`@After`、`@AfterReturning`、`@AfterThrowing`、`@Around`；
- 会写 AspectJ 切入点表达式；
- 掌握基于注解和基于 XML 的两种 AOP 配置；
- 理解 JDK 动态代理与 CGLIB 的区别。

## 2. 为什么需要 AOP

日志、权限校验、事务、性能统计等代码会散落在很多业务方法中：

```java
public int add(int a, int b) {
    System.out.println("方法开始，参数：" + a + "," + b);  // 横切逻辑
    int r = a + b;
    System.out.println("方法结束，结果：" + r);           // 横切逻辑
    return r;
}
```

每个方法都重复这些代码，业务逻辑被淹没。AOP 把这类**横切关注点**抽出来，
在方法执行前后自动“织入”，业务代码只保留核心逻辑。

## 3. 核心概念

| 概念 | 英文 | 说明 |
| --- | --- | --- |
| 切面 | Aspect | 横切关注点的模块化，例如日志切面 |
| 连接点 | Join Point | 程序执行过程中可以插入切面的点（Spring 中主要是方法调用） |
| 切入点 | Pointcut | 匹配连接点的表达式，决定“在哪些方法上织入” |
| 通知 | Advice | 在连接点执行的动作（前置、后置、环绕等） |
| 目标对象 | Target | 被代理的原始对象 |
| 代理 | Proxy | Spring 生成的代理对象，负责调用通知和目标方法 |
| 织入 | Weaving | 把切面应用到目标对象的过程 |

## 4. 五种通知

| 注解 | 执行时机 |
| --- | --- |
| `@Before` | 目标方法执行前 |
| `@After` | 目标方法执行后（无论是否异常） |
| `@AfterReturning` | 目标方法正常返回后 |
| `@AfterThrowing` | 目标方法抛出异常后 |
| `@Around` | 包围目标方法，可控制是否执行、修改参数/返回值 |

执行顺序（正常情况下）：

```
@Around 前半段
  @Before
    目标方法
  @AfterReturning
  @After
@Around 后半段
```

## 5. 切入点表达式

最常见的是 `execution`：

```
execution(修饰符? 返回类型 声明类型? 方法名(参数) 异常?)
```

示例：

| 表达式 | 含义 |
| --- | --- |
| `execution(* com.edu.aop.ArithmeticCalculator.*(..))` | 接口下所有方法 |
| `execution(public int com.edu.aop.ArithmeticCalculator.add(int,int))` | 只匹配 add |
| `execution(* com.edu.service.*.*(..))` | service 包下所有类的所有方法 |
| `execution(* com.edu..*.*(..))` | com.edu 及其子包 |
| `within(com.edu.service.*)` | service 包内所有类 |
| `@annotation(com.edu.Log)` | 标注了 @Log 的方法 |

通配符：

- `*`：任意字符（返回类型、方法名、包的一部分）；
- `..`：任意层级的包，或任意个参数。

## 6. 注解方式完整示例

### 6.1 目标接口与实现

```java
package com.edu.aop.annotation;

public interface ArithmeticCalculator {
    int add(int i, int j);
    int sub(int i, int j);
    int mul(int i, int j);
    int div(int i, int j);
}
```

```java
package com.edu.aop.annotation;

import org.springframework.stereotype.Component;

@Component("xyz")     // Bean 名称指定为 xyz
public class ArithmeticCalculatorImpl implements ArithmeticCalculator {

    public int add(int i, int j) { return i + j; }
    public int sub(int i, int j) { return i - j; }
    public int mul(int i, int j) { return i * j; }
    public int div(int i, int j) { return i / j; }
}
```

### 6.2 校验切面

```java
package com.edu.aop.annotation;

import java.util.Arrays;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;

@Order(1)       // 优先级最高
@Aspect         // 声明切面
@Component      // 注册为 Bean
public class ValidationAspectAnnotation {

    @Before("execution(* com.edu.aop.annotation.ArithmeticCalculator.*(..))")
    public void validateArgs(JoinPoint joinPoint) {
        String methodName = joinPoint.getSignature().getName();
        Object[] args = joinPoint.getArgs();
        System.out.println("-->validate:" + Arrays.asList(args));
        for (int i = 0; i < args.length; i++) {
            if (((Integer) args[i]) < 0) {
                System.out.println(methodName + "()的第" + i + "个参数为负数：" + args[i]);
            }
        }
    }
}
```

### 6.3 日志切面

```java
package com.edu.aop.annotation;

import java.util.Arrays;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;

@Order(2)
@Aspect
@Component
public class LoggingAspectAnnotation {

    @Before("execution(public int com.edu.aop.annotation.ArithmeticCalculator.add(int,int))")
    public void beforeMethod(JoinPoint joinPoint) {
        String methodName = joinPoint.getSignature().getName();
        Object[] args = joinPoint.getArgs();
        System.out.println("The method " + methodName + " begins with " + Arrays.asList(args));
    }

    @After("execution(* com.edu.aop.annotation.ArithmeticCalculator.*(..))")
    public void afterMethod(JoinPoint joinPoint) {
        String methodName = joinPoint.getSignature().getName();
        System.out.println("The method " + methodName + " ends");
    }
}
```

`@Order(1)` 的切面先执行。数值越小优先级越高。

### 6.4 配置与主程序

`applicationContext.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/context
       http://www.springframework.org/schema/context/spring-context.xsd
       http://www.springframework.org/schema/aop
       http://www.springframework.org/schema/aop/spring-aop.xsd">

    <context:component-scan base-package="com.edu.aop.annotation"/>
    <aop:aspectj-autoproxy/>
</beans>
```

```java
package com.edu.aop.annotation;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class Main_Annotation {
    public static void main(String[] args) {
        ApplicationContext ctx =
                new ClassPathXmlApplicationContext("applicationContext.xml");

        ArithmeticCalculator calculator =
                (ArithmeticCalculator) ctx.getBean("xyz");

        System.out.println("========== add(10, 20) ==========");
        System.out.println("result:" + calculator.add(10, 20));

        System.out.println("\n========== div(-21, 3) ==========");
        System.out.println("result:" + calculator.div(-21, 3));
    }
}
```

运行结果：

```
========== add(10, 20) ==========
-->validate:[10, 20]
The method add begins with [10, 20]
The method add ends
result:30

========== div(-21, 3) ==========
-->validate:[-21, 3]
div()的第0个参数为负数：-21
The method div ends
result:-7
```

## 7. XML 方式完整示例

### 7.1 目标类

```java
package com.edu.aop.xml;

public interface ArithmeticCalculator {
    int add(int i, int j);
    int sub(int i, int j);
    int mul(int i, int j);
    int div(int i, int j);
}

public class ArithmeticCalculatorImpl implements ArithmeticCalculator {
    public int add(int i, int j) { return i + j; }
    public int sub(int i, int j) { return i - j; }
    public int mul(int i, int j) { return i * j; }
    public int div(int i, int j) { return i / j; }
}
```

### 7.2 切面类

```java
package com.edu.aop.xml;

import java.util.Arrays;
import org.aspectj.lang.JoinPoint;

public class LoggingAspect {

    public void beforeMethod(JoinPoint joinPoint) {
        System.out.println("The method " + joinPoint.getSignature().getName()
                + " begins with " + Arrays.asList(joinPoint.getArgs()));
    }

    public void afterMethod(JoinPoint joinPoint) {
        System.out.println("The method " + joinPoint.getSignature().getName() + " ends");
    }

    public void afterReturning(JoinPoint joinPoint, Object result) {
        System.out.println("The method " + joinPoint.getSignature().getName()
                + " ends with " + result);
    }

    public void afterThrowing(JoinPoint joinPoint, Exception e) {
        System.out.println("The method " + joinPoint.getSignature().getName()
                + " occurs exception: " + e);
    }
}
```

```java
package com.edu.aop.xml;

import java.util.Arrays;
import org.aspectj.lang.JoinPoint;

public class ValidationAspect {
    public void validateArgs(JoinPoint joinPoint) {
        System.out.println("-->validate:" + Arrays.asList(joinPoint.getArgs()));
        Object[] args = joinPoint.getArgs();
        for (int i = 0; i < args.length; i++) {
            if (((Integer) args[i]) < 0) {
                System.out.println(joinPoint.getSignature().getName()
                        + "()的第" + i + "个参数为负数：" + args[i]);
            }
        }
    }
}
```

### 7.3 applicationContext-xml.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/aop
       http://www.springframework.org/schema/aop/spring-aop.xsd">

    <bean id="arithmeticCalculator"
          class="com.edu.aop.xml.ArithmeticCalculatorImpl"/>

    <bean id="loggingAspect" class="com.edu.aop.xml.LoggingAspect"/>
    <bean id="validationAspect" class="com.edu.aop.xml.ValidationAspect"/>

    <aop:config>
        <aop:pointcut id="pointcut"
            expression="execution(* com.edu.aop.xml.ArithmeticCalculator.*(..))"/>

        <aop:aspect ref="loggingAspect" order="2">
            <aop:before method="beforeMethod" pointcut-ref="pointcut"/>
            <aop:after method="afterMethod" pointcut-ref="pointcut"/>
            <aop:after-returning method="afterReturning"
                                pointcut-ref="pointcut" returning="result"/>
            <aop:after-throwing method="afterThrowing"
                                pointcut-ref="pointcut" throwing="e"/>
        </aop:aspect>

        <aop:aspect ref="validationAspect" order="1">
            <aop:before method="validateArgs" pointcut-ref="pointcut"/>
        </aop:aspect>
    </aop:config>
</beans>
```

### 7.4 主程序

```java
package com.edu.aop.xml;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class Main_XML {
    public static void main(String[] args) {
        ApplicationContext ctx =
                new ClassPathXmlApplicationContext("applicationContext-xml.xml");

        ArithmeticCalculator calculator =
                (ArithmeticCalculator) ctx.getBean("arithmeticCalculator");

        System.out.println("========== add(10, 20) ==========");
        System.out.println("result:" + calculator.add(10, 20));

        System.out.println("\n========== div(-21, 3) ==========");
        System.out.println("result:" + calculator.div(-21, 3));
    }
}
```

运行结果中会看到前置、后置、返回通知依次输出。

## 8. JDK 动态代理与 CGLIB

| 方式 | 条件 | 说明 |
| --- | --- | --- |
| JDK 动态代理 | 目标类实现了接口 | 代理接口，通过 `InvocationHandler` 调用目标方法 |
| CGLIB | 目标类没有接口 | 生成目标类的子类作为代理 |

Spring AOP 默认规则：有接口用 JDK 代理，没有接口用 CGLIB。
可以通过 `<aop:config proxy-target-class="true"/>` 强制使用 CGLIB。

注意：**同一个类内部的方法互相调用不会经过代理**，因此内部调用上的 AOP 不生效。
例如 `a()` 内部直接调用 `this.b()`，`b()` 上的通知不会执行。

## 9. 编译与运行

```powershell
.\jc.bat
.\jrun.bat com.edu.aop.annotation.Main_Annotation
.\jrun.bat com.edu.aop.xml.Main_XML
```

classpath 需要包含：

- `spring-aop-5.3.8.jar`
- `spring-context`、`spring-core`、`spring-beans`、`spring-expression`
- `aspectjweaver-1.9.24.jar`

## 10. 常见问题

### 10.1 通知没有执行

- 切面类是否加了 `@Aspect` 和 `@Component`；
- XML 是否开启 `<aop:aspectj-autoproxy/>` 或 `<aop:config>`；
- 切入点表达式是否匹配目标方法；
- 目标 Bean 是否真的从容器中获取（不是自己 `new` 的）。

### 10.2 `NoClassDefFoundError: org/aspectj/lang/JoinPoint`

缺少 `aspectjweaver` jar。

### 10.3 `@Order` 不生效

`@Order` 只对同一连接点上的多个切面排序；确保切面都被 Spring 管理。

### 10.4 代理类型转换异常

JDK 代理只能转换成接口类型：

```java
// 正确
ArithmeticCalculator c = (ArithmeticCalculator) ctx.getBean("xyz");
// 错误：JDK 代理不能转成实现类
ArithmeticCalculatorImpl c2 = (ArithmeticCalculatorImpl) ctx.getBean("xyz");
```

## 11. 小结

- AOP 把日志、校验、事务等横切逻辑从业务代码中抽离；
- 切入点是“哪些方法”，通知是“做什么”，切面是“两者的组合”；
- 注解方式用 `@Aspect` + 通知注解，XML 方式用 `<aop:config>`；
- `@Order` 控制多个切面的顺序；
- Spring AOP 基于动态代理，内部自调用不会触发通知。

## 12. 练习

1. 增加一个 `@Around` 通知，统计方法执行耗时；
2. 把 `LoggingAspectAnnotation` 改成 `@AfterReturning` 获取返回值；
3. 写一个 `@AfterThrowing` 通知，在 `div(1, 0)` 时捕获异常；
4. 用 `@annotation` 切入点只拦截标注了自定义注解的方法。
