---
date: 2026-12-15
category:
  - JavaEE
order: 3
---

# 反射、注解与 Javassist

## 1. 学习目标

- 理解 Java 反射：在运行期获取类、属性、方法、构造器并调用；
- 会自定义注解，并用反射读取注解；
- 会用 Javassist 在运行期修改字节码、动态添加方法；
- 理解 Spring、MyBatis 等框架“注解 + 反射”的底层原理。

## 2. 为什么需要反射

正常情况下，代码在编译期就确定了要调用哪个类、哪个方法：

```java
User user = new User();
user.setName("张三");
```

但在框架中，类名、方法名往往来自配置或注解，编译期并不知道，例如：

- Spring 读取 `@Component` 后，根据类名创建对象；
- MyBatis 根据 Mapper 接口和 XML 生成代理对象；
- JUnit 扫描 `@Test` 方法并自动调用。

反射（Reflection）让程序在**运行期**检查并操作类，是这些能力的基础。

## 3. 反射核心 API

### 3.1 获取 Class 对象的三种方式

```java
Class<?> c1 = User.class;                 // 类字面量
Class<?> c2 = new User().getClass();      // 对象.getClass()
Class<?> c3 = Class.forName("User");      // 全限定类名（默认包）
```

### 3.2 获取属性、方法、构造器

```java
Field[] fields = c3.getDeclaredFields();       // 本类声明的属性
Method[] methods = c3.getDeclaredMethods();    // 本类声明的方法
Constructor<?>[] ctors = c3.getConstructors(); // public 构造器
```

`getDeclaredXxx()` 只获取本类声明的成员；`getXxx()` 还会包含父类的 public 成员。

### 3.3 创建对象并调用方法

```java
Class<?> clazz = Class.forName("Test");
Object instance = clazz.getConstructor().newInstance();

Method m = clazz.getDeclaredMethod("print");
m.invoke(instance);
```

如果方法有参数：

```java
Method set = clazz.getDeclaredMethod("setName", String.class);
set.invoke(instance, "张三");
```

私有成员默认不能访问，需要 `setAccessible(true)`（JDK 9+ 模块化后可能受限）。

## 4. 自定义注解

### 4.1 定义注解

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)          // 只能标注在方法上
@Retention(RetentionPolicy.RUNTIME)  // 运行期保留，反射可读
public @interface RunTest {
    String value() default "";
}
```

关键元注解：

| 元注解 | 作用 |
| --- | --- |
| `@Target` | 注解可以标注的位置（METHOD、TYPE、FIELD 等） |
| `@Retention` | 注解保留到哪个阶段；`RUNTIME` 才能被反射读取 |
| `@Documented` | 生成 javadoc 时包含注解 |
| `@Inherited` | 子类是否继承父类注解 |

### 4.2 使用注解

```java
public class Test {
    public int id;
    public String name;

    @RunTest("Test Run")
    public void print() {
        System.out.println("2024214107陈文达");
    }

    @RunTest("测试注解的变量")
    public void show() {
        System.out.println("Show test world");
    }

    @RunTest
    public void show2() {
        System.out.println("show TTTTT");
    }

    public void noAnnotation() {
        System.out.println("没有注解，不会被调用");
    }
}
```

### 4.3 反射读取注解

```java
for (Method md : clazz.getDeclaredMethods()) {
    RunTest ann = md.getDeclaredAnnotation(RunTest.class);
    if (ann != null) {
        System.out.println("注解值：" + ann.value());
        md.invoke(clazz.getConstructor().newInstance());
    }
}
```

## 5. 用 WatchService 做一个“迷你框架”

思路：监听 `classes` 目录，一旦有 `.class` 文件被复制进来，就加载类、读取属性/方法、
自动执行带 `@RunTest` 的方法。

### 5.1 ClassMonitor 完整代码

```java
import java.io.File;
import java.io.FileInputStream;
import java.lang.reflect.Field;
import java.lang.reflect.Method;
import java.nio.file.FileSystems;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardWatchEventKinds;
import java.nio.file.WatchEvent;
import java.nio.file.WatchKey;
import java.nio.file.WatchService;
import java.util.List;

public class ClassMonitor {

    public static void main(String[] args) throws Exception {
        String path = "./classes";
        WatchService watchService = FileSystems.getDefault().newWatchService();
        Path p = Paths.get(path);
        p.register(watchService,
                StandardWatchEventKinds.ENTRY_MODIFY,
                StandardWatchEventKinds.ENTRY_DELETE,
                StandardWatchEventKinds.ENTRY_CREATE);

        System.out.println("正在监听目录：" + p.toAbsolutePath().normalize());
        System.out.println("请把 Test.class 复制到 classes 目录...");

        Thread thread = new Thread(() -> {
            try {
                while (true) {
                    WatchKey watchKey = watchService.take();
                    List<WatchEvent<?>> events = watchKey.pollEvents();
                    for (WatchEvent<?> event : events) {
                        System.out.println("[" + path + "/" + event.context()
                                + "]文件发生了[" + event.kind() + "]事件");

                        if (event.kind().equals(StandardWatchEventKinds.ENTRY_CREATE)
                                || event.kind().equals(StandardWatchEventKinds.ENTRY_MODIFY)) {
                            String s = event.context().toString();
                            if (s.contains(".class")) {
                                loadAndRun(s);
                            }
                        }
                    }
                    watchKey.reset();
                }
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        });
        thread.setDaemon(false);
        thread.start();

        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            try { watchService.close(); } catch (Exception ignored) {}
        }));
    }

    private static void loadAndRun(String fileName) {
        try {
            Thread.sleep(1000); // 等待文件复制完成
            Class<?> clazz = Class.forName(fileName.replace(".class", ""));

            System.out.println("类的名字是：" + clazz.getName());

            System.out.println("类的属性是：");
            for (Field fd : clazz.getDeclaredFields()) {
                System.out.println(fd);
            }

            System.out.println("类的方法是：");
            for (Method md : clazz.getDeclaredMethods()) {
                System.out.println(md);
                RunTest ann = md.getDeclaredAnnotation(RunTest.class);
                if (ann != null) {
                    System.out.println("  @RunTest value = \"" + ann.value() + "\"，自动执行：");
                    md.invoke(clazz.getConstructor().newInstance());
                }
            }
        } catch (Exception e) {
            System.out.println(e);
        }
    }
}
```

### 5.2 运行

```powershell
javac -encoding UTF-8 RunTest.java ClassMonitor.java Test.java
java ClassMonitor
```

另开一个 PowerShell 窗口，在项目目录执行：

```powershell
copy Test.class classes
```

监听窗口会输出：

```
[./classes/Test.class]文件发生了[ENTRY_CREATE]事件
类的名字是：Test
类的属性是：
public int Test.id
public java.lang.String Test.name
类的方法是：
public void Test.print()
  @RunTest value = "Test Run"，自动执行：
2024214107陈文达
public void Test.show()
  @RunTest value = "测试注解的变量"，自动执行：
Show test world
public void Test.show2()
  @RunTest value = ""，自动执行：
show TTTTT
public void Test.noAnnotation()
```

`noAnnotation()` 没有注解，所以只打印方法签名，不会被执行。

## 6. Javassist：运行期修改字节码

### 6.1 什么是 Javassist

Javassist 是一个字节码操作库，可以在运行期：

- 读取已编译的 `.class`；
- 新增/修改方法、字段；
- 生成新类并加载到 JVM。

与反射的区别：反射只能“看”和“调用”已有的成员；Javassist 可以“改”类的结构。

### 6.2 动态添加方法

被修改的类：

```java
public class User {
    private int id;
    private String name;

    public User() {}

    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}
```

修改程序：

```java
import javassist.ClassPool;
import javassist.CtClass;
import javassist.CtMethod;
import javassist.CtNewMethod;

import java.lang.reflect.Method;

public class DemoModifyByteCode {
    public static void main(String[] args) throws Exception {
        ClassPool pool = ClassPool.getDefault();
        CtClass ct = pool.get("User");

        // 动态添加 sayHi()
        CtMethod sayHi = CtNewMethod.make(
                "public void sayHi() {" +
                "  System.out.println(\"Hi! 2024214107陈文达\");" +
                "}", ct);
        ct.addMethod(sayHi);

        // 加载修改后的类
        ct.toClass();

        // 反射调用运行期才存在的方法
        User user = new User();
        Method m = User.class.getDeclaredMethod("sayHi");
        m.invoke(user);
    }
}
```

### 6.3 编译运行

```powershell
javac -encoding UTF-8 User.java
javac -cp ".;javassist.jar" -encoding UTF-8 DemoModifyByteCode.java
java  -cp ".;javassist.jar" DemoModifyByteCode
```

输出：

```
Hi! 2024214107陈文达
```

### 6.4 常用 API

| API | 作用 |
| --- | --- |
| `ClassPool.getDefault()` | 获取类池 |
| `pool.get("User")` | 按类名获取 `CtClass` |
| `CtNewMethod.make(src, ct)` | 用源码字符串创建方法 |
| `ct.addMethod(m)` | 添加方法 |
| `ct.toClass()` | 生成并加载类 |
| `ct.writeFile()` | 把修改后的 class 写到磁盘 |

## 7. 与 Spring 的关系

| 框架能力 | 底层技术 |
| --- | --- |
| `@Component` 扫描并创建 Bean | 反射 + 注解 |
| `@Autowired` 自动注入 | 反射读取字段/构造器 |
| `@Transactional` 事务增强 | AOP + 动态代理（JDK/CGLIB） |
| MyBatis Mapper 接口 | 动态代理 + 反射 |
| JUnit `@Test` | 反射 + 注解 |

理解了“注解只是元数据，反射负责读取并执行”，就理解了大多数框架的“魔法”。

## 8. 常见问题

### 8.1 `ClassNotFoundException`

`Class.forName("Test")` 需要 `Test.class` 在 classpath 中。默认包类在当前目录，
运行时 classpath 要包含 `.`。

### 8.2 Javassist 在 JDK 17+ 报 `InaccessibleObjectException`

旧版 Javassist 通过反射访问 `ClassLoader.defineClass`，JDK 9+ 模块化后默认禁止。
解决办法：

- 使用 JDK 8 运行本实验；或
- 升级 Javassist 到较新版本；或
- 启动参数加 `--add-opens java.base/java.lang=ALL-UNNAMED`。

### 8.3 `ct.toClass()` 报类已加载

如果 `User` 类已经被 JVM 加载，Javassist 不能再次定义同名类。确保在 `toClass()`
之前没有主动使用 `User`，或使用独立的 ClassLoader。

## 9. 小结

- 反射让程序在运行期“看见”类的结构，并能创建对象、调用方法；
- 注解本身不做事，真正做事的是读取注解的代码；
- Javassist 能修改字节码，是 AOP、ORM 等框架的底层工具；
- “注解 + 反射 + 动态代理/字节码”是现代 Java 框架的通用套路。

## 10. 练习

1. 给 `Test` 增加一个带两个参数的 `@RunTest` 方法，修改框架让它传入参数并执行；
2. 用 Javassist 给 `User` 动态添加一个 `getInfo()` 方法，返回 `id + name`；
3. 把 `ClassMonitor` 改成监听多个目录。
