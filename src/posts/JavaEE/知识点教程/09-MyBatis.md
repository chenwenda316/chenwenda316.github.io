---
date: 2026-12-15
category:
  - JavaEE
order: 9
---

# MyBatis

## 1. 学习目标

- 理解 MyBatis 在持久层中的位置；
- 掌握 `SqlSessionFactory`、`SqlSession`、Mapper 的关系；
- 会配置 `mybatis-config.xml`；
- 会写 Mapper 接口与 Mapper XML；
- 掌握增删改查、参数绑定、结果映射；
- 了解动态 SQL 与事务控制。

## 2. MyBatis 是什么

MyBatis 是一个半自动 ORM 框架：

- 你写 SQL，MyBatis 负责执行、参数绑定、结果映射；
- 相比 JDBC，省去大量 `Connection`、`PreparedStatement`、`ResultSet` 样板代码；
- 相比 Hibernate 等全自动 ORM，SQL 可控，适合复杂查询。

核心对象：

| 对象 | 作用 |
| --- | --- |
| `SqlSessionFactory` | 全局唯一，负责创建 `SqlSession` |
| `SqlSession` | 一次数据库会话，执行 SQL、获取 Mapper |
| Mapper 接口 | 定义数据库操作方法 |
| Mapper XML | 把接口方法与 SQL 绑定 |

## 3. 依赖

```xml
<dependencies>
    <dependency>
        <groupId>org.mybatis</groupId>
        <artifactId>mybatis</artifactId>
        <version>3.5.13</version>
    </dependency>

    <dependency>
        <groupId>org.xerial</groupId>
        <artifactId>sqlite-jdbc</artifactId>
        <version>3.44.1.0</version>
    </dependency>

    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-api</artifactId>
        <version>1.7.36</version>
    </dependency>
    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-simple</artifactId>
        <version>1.7.36</version>
    </dependency>
</dependencies>
```

如果使用 Spring Boot，则加入：

```xml
<dependency>
    <groupId>org.mybatis.spring.boot</groupId>
    <artifactId>mybatis-spring-boot-starter</artifactId>
    <version>3.0.5</version>
</dependency>
```

## 4. mybatis-config.xml

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>

    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="org.sqlite.JDBC"/>
                <property name="url" value="jdbc:sqlite:test.db"/>
                <property name="username" value=""/>
                <property name="password" value=""/>
            </dataSource>
        </environment>
    </environments>

    <mappers>
        <mapper resource="com/example/mapper/UserMapper.xml"/>
    </mappers>
</configuration>
```

要点：

- `transactionManager`：`JDBC` 表示使用 JDBC 事务；
- `dataSource`：`POOLED` 使用连接池；
- SQLite 的 `username`、`password` 留空；
- `<mappers>` 注册 Mapper XML。

## 5. 实体类

```java
package com.example.entity;

public class User {
    private Integer id;
    private String name;
    private Integer age;

    public User() {}

    public User(String name, Integer age) {
        this.name = name;
        this.age = age;
    }

    public Integer getId() { return id; }
    public void setId(Integer id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public Integer getAge() { return age; }
    public void setAge(Integer age) { this.age = age; }

    @Override
    public String toString() {
        return "User{id=" + id + ", name='" + name + "', age=" + age + "}";
    }
}
```

## 6. Mapper 接口

```java
package com.example.mapper;

import com.example.entity.User;
import java.util.List;

public interface UserMapper {
    void createTable();
    void insert(User user);
    List<User> findAll();
    User findById(Integer id);
    void update(User user);
    void delete(Integer id);
}
```

接口只需要声明方法，不需要实现类；MyBatis 会根据 XML 生成代理实现。

## 7. Mapper XML

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="com.example.mapper.UserMapper">

    <update id="createTable">
        CREATE TABLE IF NOT EXISTS user (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            age INTEGER
        )
    </update>

    <insert id="insert" parameterType="com.example.entity.User">
        INSERT INTO user (name, age) VALUES (#{name}, #{age})
    </insert>

    <select id="findAll" resultType="com.example.entity.User">
        SELECT id, name, age FROM user
    </select>

    <select id="findById" parameterType="java.lang.Integer"
            resultType="com.example.entity.User">
        SELECT id, name, age FROM user WHERE id = #{id}
    </select>

    <update id="update" parameterType="com.example.entity.User">
        UPDATE user SET name = #{name}, age = #{age} WHERE id = #{id}
    </update>

    <delete id="delete" parameterType="java.lang.Integer">
        DELETE FROM user WHERE id = #{id}
    </delete>
</mapper>
```

规则：

1. `namespace` 必须是 Mapper 接口的全限定名；
2. 标签的 `id` 必须与接口方法名一致；
3. `parameterType` 是参数类型（可省略）；
4. `resultType` 是返回结果类型（列名与属性名对应）。

## 8. 工具类 MyBatisUtil

```java
package com.example.util;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

import java.io.IOException;
import java.io.InputStream;

public class MyBatisUtil {
    private static final SqlSessionFactory factory;

    static {
        try {
            InputStream in = Resources.getResourceAsStream("mybatis-config.xml");
            factory = new SqlSessionFactoryBuilder().build(in);
        } catch (IOException e) {
            throw new RuntimeException("初始化 MyBatis 失败", e);
        }
    }

    public static SqlSession getSqlSession() {
        // true 表示自动提交事务
        return factory.openSession(true);
    }
}
```

`SqlSessionFactory` 只创建一次（static），`SqlSession` 每次操作创建一个，用完关闭。

## 9. 主程序

```java
package com.example;

import com.example.entity.User;
import com.example.mapper.UserMapper;
import com.example.util.MyBatisUtil;
import org.apache.ibatis.session.SqlSession;

import java.util.List;

public class Main {
    public static void main(String[] args) {
        try (SqlSession session = MyBatisUtil.getSqlSession()) {
            UserMapper mapper = session.getMapper(UserMapper.class);

            mapper.createTable();
            System.out.println("用户表创建成功");

            mapper.insert(new User("张三", 20));
            mapper.insert(new User("李四", 22));
            System.out.println("新增用户成功");

            List<User> users = mapper.findAll();
            System.out.println("所有用户：");
            users.forEach(System.out::println);

            User user = mapper.findById(1);
            System.out.println("ID=1的用户：" + user);

            user.setName("张三三");
            user.setAge(21);
            mapper.update(user);
            System.out.println("更新后ID=1的用户：" + mapper.findById(1));

            mapper.delete(2);
            System.out.println("删除ID=2后，剩余用户：");
            mapper.findAll().forEach(System.out::println);
        }
    }
}
```

输出：

```
用户表创建成功
新增用户成功
所有用户：
User{id=1, name='张三', age=20}
User{id=2, name='李四', age=22}
ID=1的用户：User{id=1, name='张三', age=20}
更新后ID=1的用户：User{id=1, name='张三三', age=21}
删除ID=2后，剩余用户：
User{id=1, name='张三三', age=21}
```

## 10. 参数与结果映射

### 10.1 `#{}` 与 `${}`

| 写法 | 说明 | 安全性 |
| --- | --- | --- |
| `#{name}` | 预编译参数，生成 `?` | 防 SQL 注入 |
| `${name}` | 字符串直接拼接 | 有注入风险，仅用于表名/列名等 |

优先使用 `#{}`。

### 10.2 多个参数

```java
User findByAgeAndName(@Param("age") Integer age, @Param("name") String name);
```

```xml
<select id="findByAgeAndName" resultType="com.example.entity.User">
    SELECT * FROM user WHERE age = #{age} AND name = #{name}
</select>
```

没有 `@Param` 时可以用 `param1`、`param2`（不推荐）。

### 10.3 结果映射

列名与属性名一致时，`resultType` 会自动映射。如果不一致（如 `user_name` → `userName`）：

```xml
<resultMap id="userMap" type="com.example.entity.User">
    <id property="id" column="id"/>
    <result property="name" column="user_name"/>
    <result property="age" column="age"/>
</resultMap>

<select id="findAll" resultMap="userMap">
    SELECT id, user_name, age FROM user
</select>
```

## 11. 动态 SQL

MyBatis 支持用标签拼接 SQL：

```xml
<select id="search" resultType="com.example.entity.User">
    SELECT * FROM user
    <where>
        <if test="name != null and name != ''">
            AND name LIKE CONCAT('%', #{name}, '%')
        </if>
        <if test="minAge != null">
            AND age &gt;= #{minAge}
        </if>
    </where>
</select>
```

常用标签：

| 标签 | 作用 |
| --- | --- |
| `<if>` | 条件成立才拼接 |
| `<where>` | 自动去掉开头多余的 AND/OR |
| `<set>` | 更新时自动去掉末尾多余的逗号 |
| `<foreach>` | 遍历集合，生成 IN (...) |
| `<choose>/<when>/<otherwise>` | 类似 switch |

## 12. 事务

`openSession(true)` 表示自动提交；`openSession(false)` 需要手动：

```java
try (SqlSession session = factory.openSession(false)) {
    try {
        UserMapper mapper = session.getMapper(UserMapper.class);
        mapper.insert(user);
        session.commit();
    } catch (Exception e) {
        session.rollback();
        throw e;
    }
}
```

在 Spring 中通常由 `@Transactional` 管理事务，不需要手动 commit/rollback。

## 13. 构建与运行

```powershell
mvn clean package
java -jar target/mybatis_demo-1.0-SNAPSHOT-jar-with-dependencies.jar
```

程序会在项目根目录生成 `test.db`。可以用 DBeaver 打开查看表数据。

## 14. 常见问题

### 14.1 `Invalid bound statement (not found)`

- XML 的 `namespace` 与接口全限定名是否一致；
- XML 的 `id` 与方法名是否一致；
- `mybatis-config.xml` 是否注册了该 XML；
- Maven 是否把 XML 复制到 `target/classes`（resources 目录）。

### 14.2 `ClassNotFoundException: org.sqlite.JDBC`

缺少 `sqlite-jdbc` 依赖，或打包时没有带上。

### 14.3 数据库文件位置不对

`jdbc:sqlite:test.db` 是相对于**工作目录**的路径。从项目根目录运行，
数据库就在项目根目录。

### 14.4 插入成功但查询不到

可能没有提交事务。使用 `openSession(true)` 或手动 `commit()`。

### 14.5 中文乱码

确保源文件 UTF-8、Maven 配置 `project.build.sourceEncoding=UTF-8`，
数据库连接本身对 SQLite 无需额外编码参数。

## 15. 小结

- MyBatis 由 `SqlSessionFactory` → `SqlSession` → Mapper 三层组成；
- Mapper 接口只声明方法，XML 负责 SQL，`namespace + id` 把两者绑定；
- `#{}` 是预编译参数，安全；`${}` 是字符串拼接，慎用；
- 结果映射可以用 `resultType` 自动映射，也可以用 `resultMap` 自定义；
- 动态 SQL 让一个 Mapper 方法应对多种查询条件；
- 事务可以手动控制，也可以交给 Spring 的 `@Transactional`。

## 16. 练习

1. 给 `User` 增加 `email` 字段，修改建表、插入、更新、查询；
2. 写一个 `findByNameLike` 方法，使用 `LIKE` 模糊查询；
3. 用 `<foreach>` 实现 `findByIds(List<Integer> ids)`；
4. 用 `resultMap` 映射一个列名与属性名不一致的表。
