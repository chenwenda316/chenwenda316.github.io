---
date: 2026-12-15
category:
  - JavaEE
order: 4
---

# Spring IoC：XML 配置与 Bean 作用域

## 1. 学习目标

- 理解 IoC（控制反转）和 DI（依赖注入）；
- 掌握 `ApplicationContext` 与 `ClassPathXmlApplicationContext`；
- 会用 XML 定义 Bean、注入属性、注入构造参数、注入其他 Bean；
- 理解 `singleton` 与 `prototype` 作用域；
- 会验证单例：多次 `getBean()` 得到同一个对象。

## 2. IoC 与 DI

### 2.1 传统写法的问题

```java
UserDao dao = new UserDaoImpl();
UserService service = new UserServiceImpl();
service.setUserDao(dao);
UserController controller = new UserController();
controller.setUserService(service);
```

对象由调用方 `new` 出来，依赖关系写死在代码里。一旦实现类变化，所有调用处都要改。

### 2.2 控制反转

把“创建对象、组装依赖”的控制权交给 Spring 容器：

```
程序  →  向容器要对象  →  容器创建并注入依赖  →  返回完整对象
```

- **IoC**：对象创建权反转给容器；
- **DI**：容器把依赖对象“注入”到目标对象中。

这样类之间只依赖接口，具体实现由配置决定，降低耦合。

## 3. Spring 容器

| 接口 | 说明 |
| --- | --- |
| `BeanFactory` | 最基础的容器，懒加载 |
| `ApplicationContext` | 继承 BeanFactory，增加事件、国际化、资源加载等 |

常用实现：

```java
ApplicationContext context =
        new ClassPathXmlApplicationContext("applicationContext.xml");
```

`ClassPathXmlApplicationContext` 会从 classpath 根目录读取 XML。

## 4. XML 定义 Bean

### 4.1 最小配置

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="user" class="cn.edu.User"/>
</beans>
```

| 属性 | 说明 |
| --- | --- |
| `id` | Bean 的唯一标识，`getBean("user")` 使用 |
| `name` | Bean 的别名，可用逗号或空格分隔多个 |
| `class` | 全限定类名（默认包直接写类名） |
| `scope` | 作用域：`singleton`（默认）/ `prototype` |

### 4.2 属性注入（setter）

```xml
<bean id="user" class="cn.edu.User">
    <property name="id" value="1001"/>
    <property name="name" value="测试用户"/>
</bean>
```

`<property>` 会调用目标类的 `setId()`、`setName()`。`name` 对应属性名（去掉 set 后首字母小写）。

### 4.3 构造器注入

```xml
<bean id="user3" class="cn.edu.User">
    <constructor-arg index="0" value="100"/>
    <constructor-arg index="1" type="java.lang.String" value="构造注入用户"/>
</bean>
```

对应构造方法：

```java
public User(Long id, String name) {
    this.id = id;
    this.name = name;
}
```

### 4.4 引用其他 Bean

```xml
<bean id="userDao" class="UserDaoImpl"/>

<bean id="userService" class="UserServiceImpl">
    <property name="userDao" ref="userDao"/>
</bean>

<bean id="userController" class="UserController">
    <property name="userService" ref="userService"/>
</bean>
```

`value` 注入基本类型/字符串，`ref` 注入容器中的另一个 Bean。

## 5. 完整示例一：User / Person / Student

### 5.1 类

```java
package cn.edu;

import java.io.Serializable;

public class Person implements Serializable {
    private static final long serialVersionUID = 1L;
    private String name;
    private String age;

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getAge() { return age; }
    public void setAge(String age) { this.age = age; }
}
```

```java
package cn.edu;

public class User extends Person {
    private Long id;
    private String name;

    public User() {}

    public User(Long id, String name) {
        this.id = id;
        this.name = name;
    }

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}
```

```java
package cn.edu;

public class Student extends Person {
    private Long studentId;
    private String major;
    private String grade;

    public Student() {
        System.out.println("Student类的无参构造函数被调用");
    }

    public Long getStudentId() { return studentId; }
    public void setStudentId(Long studentId) { this.studentId = studentId; }
    public String getMajor() { return major; }
    public void setMajor(String major) { this.major = major; }
    public String getGrade() { return grade; }
    public void setGrade(String grade) { this.grade = grade; }
}
```

### 5.2 applicationContext.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="user" name="u,u1" class="cn.edu.User" scope="singleton">
        <property name="id" value="1001"/>
        <property name="name" value="测试用户"/>
    </bean>

    <bean id="user2" name="u2" class="cn.edu.User" scope="singleton">
        <property name="age" value="102"/>
        <property name="id" value="2"/>
        <property name="name" value="测试用户2"/>
    </bean>

    <bean id="user3" class="cn.edu.User" scope="singleton">
        <constructor-arg index="0" value="100"/>
        <constructor-arg index="1" type="java.lang.String" value="构造注入用户演示"/>
    </bean>

    <bean id="person" name="p1" class="cn.edu.Person" scope="singleton">
        <property name="Age" value="1002"/>
        <property name="name" value="测试用户3"/>
    </bean>

    <!-- 学生 Bean：不注入任何属性，用于验证单例 -->
    <bean id="student" class="cn.edu.Student" scope="singleton"/>
</beans>
```

### 5.3 主程序

```java
import cn.edu.Student;
import org.springframework.context.support.AbstractApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;
import org.springframework.core.SpringVersion;

public class DemoSpringApp {
    public static void main(String[] args) {
        AbstractApplicationContext context =
                new ClassPathXmlApplicationContext("/applicationContext.xml");

        System.out.println("Spring Version: " + SpringVersion.getVersion());

        // 验证单例
        Student s1 = (Student) context.getBean("student");
        Student s2 = (Student) context.getBean("student");
        Student s3 = (Student) context.getBean("student");

        System.out.println("第一次 hashCode: " + s1.hashCode());
        System.out.println("第二次 hashCode: " + s2.hashCode());
        System.out.println("第三次 hashCode: " + s3.hashCode());

        System.out.println("s1 == s2: " + (s1 == s2));
        System.out.println("s2 == s3: " + (s2 == s3));
        System.out.println("s1 == s3: " + (s1 == s3));

        // 修改一个引用，观察其他引用
        s1.setStudentId(1001L);
        s1.setName("测试学生");
        s1.setMajor("计算机科学");

        System.out.println("s2 的学号: " + s2.getStudentId());
        System.out.println("s2 的姓名: " + s2.getName());
        System.out.println("s2 的专业: " + s2.getMajor());

        context.registerShutdownHook();
        context.close();
    }
}
```

### 5.4 运行结果

```
Student类的无参构造函数被调用
Spring Version: 5.3.8
第一次 hashCode: 2083117811
第二次 hashCode: 2083117811
第三次 hashCode: 2083117811
s1 == s2: true
s2 == s3: true
s1 == s3: true
s2 的学号: 1001
s2 的姓名: 测试学生
s2 的专业: 计算机科学
```

结论：

1. 构造函数只执行一次；
2. 三次 hashCode 相同，`==` 为 true；
3. 修改 `s1` 后 `s2` 看到相同值，说明是同一个对象。

## 6. Bean 作用域

| 作用域 | 说明 |
| --- | --- |
| `singleton` | 默认。容器中只创建一个实例，所有 `getBean()` 返回同一个对象 |
| `prototype` | 每次 `getBean()` 都创建新实例 |
| `request` | Web 应用：每个 HTTP 请求一个实例 |
| `session` | Web 应用：每个会话一个实例 |
| `application` | Web 应用：整个 ServletContext 一个实例 |

把上面的 Bean 改成 `scope="prototype"`：

```xml
<bean id="student" class="cn.edu.Student" scope="prototype"/>
```

再次运行，会看到构造函数执行三次，三次 hashCode 不同，`==` 为 false。

## 7. 完整示例二：分层架构的 XML 装配

### 7.1 接口与实现

```java
public interface UserDao {
    void save(User user);
    User findById(int id);
}

public class UserDaoImpl implements UserDao {
    public void save(User user) {
        System.out.println("Saving user: " + user);
    }

    public User findById(int id) {
        return new User(id, "John Doe", "john.doe@example.com");
    }
}
```

```java
public interface UserService {
    void registerUser(User user);
    User getUserById(int id);
}

public class UserServiceImpl implements UserService {
    private UserDao userDao;

    public void setUserDao(UserDao userDao) {
        this.userDao = userDao;
    }

    public void registerUser(User user) {
        userDao.save(user);
    }

    public User getUserById(int id) {
        return userDao.findById(id);
    }
}
```

```java
public class UserController {
    private UserService userService;

    public void setUserService(UserService userService) {
        this.userService = userService;
    }

    public void handleUserRegistration(User user) {
        userService.registerUser(user);
    }

    public User handleGetUser(int id) {
        return userService.getUserById(id);
    }
}
```

### 7.2 装配

```xml
<bean id="userDao" class="UserDaoImpl"/>

<bean id="userService" class="UserServiceImpl">
    <property name="userDao" ref="userDao"/>
</bean>

<bean id="userController" class="UserController">
    <property name="userService" ref="userService"/>
</bean>
```

### 7.3 主程序

```java
ApplicationContext context =
        new ClassPathXmlApplicationContext("applicationContext.xml");
UserController controller = (UserController) context.getBean("userController");

controller.handleUserRegistration(new User(1, "Alice", "alice@example.com"));
System.out.println("Retrieved user: " + controller.handleGetUser(1));
```

输出：

```
Saving user: User{id=1, name='Alice', email='alice@example.com'}
Retrieved user: User{id=1, name='John Doe', email='john.doe@example.com'}
```

## 8. 编译与运行

```powershell
.\jc.bat "*.java cn\edu\*.java"
.\jrun.bat DemoSpringApp
```

`jc.bat` / `jrun.bat` 的 classpath 需要包含 `spring/*.jar`。

## 9. 常见问题

### 9.1 `FileNotFoundException: applicationContext.xml`

- XML 是否在 classpath 根目录；
- 使用 `ClassPathXmlApplicationContext("/applicationContext.xml")` 时，
  开头的 `/` 表示 classpath 根。

### 9.2 `NoSuchBeanDefinitionException`

- `getBean("id")` 的 id 是否与 XML 中一致；
- XML 是否被正确加载；
- 包名、类名是否拼写正确。

### 9.3 `NotWritablePropertyException`

`<property name="xxx">` 找不到对应的 setter。检查属性名大小写和 setter 是否存在。

### 9.4 构造器注入参数不匹配

`index` 从 0 开始；有多个同类型参数时，用 `type` 明确类型。

## 10. 小结

- Spring 容器负责创建对象和注入依赖，调用方只面向接口；
- XML 中 `<bean>` 定义对象，`<property>` 做 setter 注入，`<constructor-arg>` 做构造注入，
  `ref` 引用其他 Bean；
- 默认作用域是 `singleton`，多次 `getBean()` 返回同一个对象；改成 `prototype`
  则每次创建新对象；
- 分层架构中，Controller → Service → DAO 的依赖链都可以交给 XML 装配。

## 11. 练习

1. 把 `student` 改为 `prototype`，观察构造函数调用次数和 hashCode；
2. 给 `UserServiceImpl` 增加一个 `List<String> roles` 属性，在 XML 中用 `<list>` 注入；
3. 把 `UserDaoImpl` 换成另一个实现类，只改 XML，不改 Java 代码。
