---
date: 2026-12-15
category:
  - JavaEE
order: 10
---

# Spring Security 权限管理

## 1. 学习目标

- 理解认证（Authentication）与授权（Authorization）的区别；
- 理解 Spring Security 的过滤器链与 `SecurityFilterChain`；
- 掌握表单登录、注销、URL 权限规则；
- 掌握 `UserDetailsService` 从数据库加载用户；
- 掌握 RBAC 表设计与 `@PreAuthorize` 方法级权限；
- 能实现“管理员可增删改，普通用户只读”的权限模型。

## 2. 认证与授权

| 概念 | 英文 | 回答的问题 |
| --- | --- | --- |
| 认证 | Authentication | 你是谁？用户名密码是否正确？ |
| 授权 | Authorization | 你能做什么？有没有访问某个 URL/方法的权限？ |

Spring Security 用一条**过滤器链**拦截所有请求：

```
请求 → SecurityFilterChain
        ├─ 认证过滤器（登录、Session、RememberMe）
        ├─ 授权过滤器（URL 权限规则）
        └─ 异常处理（401/403）
     → DispatcherServlet → Controller
```

## 3. RBAC 模型

RBAC（Role-Based Access Control，基于角色的访问控制）：

```
用户 User  ──< 用户角色 user_role >──  角色 Role
                                        │
                                        └──< 角色权限 role_permission >── 权限 Permission
```

表结构：

```sql
CREATE TABLE user (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(100) NOT NULL,
    enabled BOOLEAN NOT NULL DEFAULT 1
);

CREATE TABLE role (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE user_role (
    user_id INTEGER NOT NULL,
    role_id INTEGER NOT NULL,
    PRIMARY KEY (user_id, role_id)
);

CREATE TABLE permission (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name VARCHAR(50) NOT NULL UNIQUE,
    url VARCHAR(100) NOT NULL
);

CREATE TABLE role_permission (
    role_id INTEGER NOT NULL,
    permission_id INTEGER NOT NULL,
    PRIMARY KEY (role_id, permission_id)
);
```

初始化数据：

```sql
INSERT INTO user (username, password, enabled) VALUES ('admin', '{noop}123456', 1);
INSERT INTO user (username, password, enabled) VALUES ('user',  '{noop}123456', 1);

INSERT INTO role (name) VALUES ('ROLE_ADMIN');
INSERT INTO role (name) VALUES ('ROLE_USER');

INSERT INTO permission (name, url) VALUES ('查询用户', '/api/users');
INSERT INTO permission (name, url) VALUES ('新增用户', '/api/users/add');
INSERT INTO permission (name, url) VALUES ('编辑用户', '/api/users/edit');
INSERT INTO permission (name, url) VALUES ('删除用户', '/api/users/delete');
```

`{noop}` 是 Spring Security 的密码编码前缀，表示明文，仅用于实验。
实际项目必须使用 BCrypt。

## 4. 依赖（Spring Boot 3.5）

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-thymeleaf</artifactId>
    </dependency>

    <dependency>
        <groupId>org.mybatis.spring.boot</groupId>
        <artifactId>mybatis-spring-boot-starter</artifactId>
        <version>3.0.5</version>
    </dependency>

    <dependency>
        <groupId>org.xerial</groupId>
        <artifactId>sqlite-jdbc</artifactId>
        <version>3.45.2.0</version>
        <scope>runtime</scope>
    </dependency>

    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

## 5. application.yaml

```yaml
spring:
  datasource:
    url: jdbc:sqlite:security-demo.db
    driver-class-name: org.sqlite.JDBC
    username:
    password:

  sql:
    init:
      schema-locations: classpath:init.sql
      data-locations: classpath:data.sql
      encoding: UTF-8
      mode: always

  thymeleaf:
    cache: false

mybatis:
  type-aliases-package: com.example.securitydemo.entity
  configuration:
    map-underscore-to-camel-case: true

server:
  port: 8080
```

`spring.sql.init` 会在启动时执行建表和初始化数据；脚本使用
`CREATE TABLE IF NOT EXISTS` 和 `INSERT OR IGNORE`，可以重复执行。

## 6. 实体类

```java
package com.example.securitydemo.entity;

import lombok.Data;
import java.util.List;

@Data
public class User {
    private Integer id;
    private String username;
    private String password;
    private Boolean enabled;
    private List<Role> roles;
}
```

```java
package com.example.securitydemo.entity;

import lombok.Data;
import java.util.List;

@Data
public class Role {
    private Integer id;
    private String name;
    private List<Permission> permissions;
}
```

```java
package com.example.securitydemo.entity;

import lombok.Data;

@Data
public class Permission {
    private Integer id;
    private String name;
    private String url;
}
```

## 7. Mapper：嵌套查询

```java
package com.example.securitydemo.mapper;

import com.example.securitydemo.entity.Permission;
import com.example.securitydemo.entity.Role;
import com.example.securitydemo.entity.User;
import org.apache.ibatis.annotations.*;

import java.util.List;

@Mapper
public interface UserMapper {

    @Select("SELECT id, username, password, enabled FROM user WHERE username = #{username}")
    @Results({
        @Result(property = "id", column = "id", id = true),
        @Result(property = "username", column = "username"),
        @Result(property = "password", column = "password"),
        @Result(property = "enabled", column = "enabled"),
        @Result(property = "roles", column = "id", javaType = List.class,
                many = @Many(select = "findRolesByUserId"))
    })
    User findByUsername(@Param("username") String username);

    @Select("SELECT r.id, r.name FROM role r " +
            "INNER JOIN user_role ur ON r.id = ur.role_id " +
            "WHERE ur.user_id = #{userId}")
    @Results({
        @Result(property = "id", column = "id", id = true),
        @Result(property = "name", column = "name"),
        @Result(property = "permissions", column = "id", javaType = List.class,
                many = @Many(select = "findPermissionsByRoleId"))
    })
    List<Role> findRolesByUserId(@Param("userId") Integer userId);

    @Select("SELECT p.id, p.name, p.url FROM permission p " +
            "INNER JOIN role_permission rp ON p.id = rp.permission_id " +
            "WHERE rp.role_id = #{roleId}")
    List<Permission> findPermissionsByRoleId(@Param("roleId") Integer roleId);
}
```

`@Many` 表示一对多嵌套查询：先查用户，再用用户 id 查角色，再用角色 id 查权限。

## 8. UserDetailsService

```java
package com.example.securitydemo.service;

import com.example.securitydemo.entity.User;
import com.example.securitydemo.mapper.UserMapper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.*;
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.List;

@Service
public class UserDetailsServiceImpl implements UserDetailsService {

    @Autowired
    private UserMapper userMapper;

    @Override
    public UserDetails loadUserByUsername(String username)
            throws UsernameNotFoundException {
        User user = userMapper.findByUsername(username);
        if (user == null) {
            throw new UsernameNotFoundException("用户不存在：" + username);
        }

        List<SimpleGrantedAuthority> authorities = new ArrayList<>();
        if (user.getRoles() != null) {
            user.getRoles().forEach(role -> {
                // 角色名必须带 ROLE_ 前缀
                authorities.add(new SimpleGrantedAuthority(role.getName()));
                if (role.getPermissions() != null) {
                    role.getPermissions().forEach(p ->
                        authorities.add(new SimpleGrantedAuthority(p.getName())));
                }
            });
        }

        return new org.springframework.security.core.userdetails.User(
                user.getUsername(),
                user.getPassword(),
                user.getEnabled(),
                true, true, true,
                authorities);
    }
}
```

## 9. SecurityConfig

```java
package com.example.securitydemo.config;

import com.example.securitydemo.service.UserDetailsServiceImpl;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.dao.DaoAuthenticationProvider;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.crypto.factory.PasswordEncoderFactories;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity(prePostEnabled = true)
public class SecurityConfig {

    @Autowired
    private UserDetailsServiceImpl userDetailsService;

    @Bean
    public PasswordEncoder passwordEncoder() {
        return PasswordEncoderFactories.createDelegatingPasswordEncoder();
    }

    @Bean
    public DaoAuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider provider =
                new DaoAuthenticationProvider(userDetailsService);
        provider.setPasswordEncoder(passwordEncoder());
        return provider;
    }

    @Bean
    public AuthenticationManager authenticationManager(
            AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(AbstractHttpConfigurer::disable)   // 实验环境关闭 CSRF
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/home", "/login", "/css/**", "/js/**").permitAll()
                .requestMatchers("/api/users/add", "/api/users/edit",
                                 "/api/users/delete").hasRole("ADMIN")
                .requestMatchers("/api/users").hasAnyRole("ADMIN", "USER")
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")
                .defaultSuccessUrl("/home", true)
                .permitAll()
            )
            .logout(logout -> logout
                .logoutUrl("/logout")
                .logoutSuccessUrl("/login?logout")
                .permitAll()
            );

        return http.build();
    }
}
```

关键点：

| 配置 | 作用 |
| --- | --- |
| `csrf(disable)` | 关闭 CSRF，便于用 curl/表单直接测试；生产环境应开启 |
| `hasRole("ADMIN")` | 要求权限 `ROLE_ADMIN` |
| `hasAnyRole("ADMIN","USER")` | 两种角色都可以 |
| `permitAll()` | 放行 |
| `anyRequest().authenticated()` | 其余请求需要登录 |
| `loginPage("/login")` | 自定义登录页 |
| `defaultSuccessUrl("/home", true)` | 登录成功统一跳转到首页 |

> `hasRole("ADMIN")` 会自动补 `ROLE_` 前缀；如果数据库里存的是 `ADMIN`，
> 代码里要用 `hasAuthority("ADMIN")`，两者不要混用。

## 10. 控制器

```java
@Controller
public class HomeController {

    @GetMapping({"/", "/home"})
    public String home(Authentication authentication, Model model) {
        model.addAttribute("username",
                authentication != null ? authentication.getName() : "匿名用户");
        return "home";
    }

    @GetMapping("/login")
    public String login() {
        return "login";
    }
}
```

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping
    public String getUsers(Authentication auth) {
        return "查询用户成功！当前用户：" + auth.getName()
                + "，权限：" + auth.getAuthorities();
    }

    @GetMapping("/add")
    @PreAuthorize("hasRole('ADMIN')")
    public String addUser(Authentication auth) {
        return "新增用户成功！操作人：" + auth.getName();
    }

    @GetMapping("/edit")
    @PreAuthorize("hasRole('ADMIN')")
    public String editUser(Authentication auth) {
        return "编辑用户成功！操作人：" + auth.getName();
    }

    @GetMapping("/delete")
    @PreAuthorize("hasRole('ADMIN')")
    public String deleteUser(Authentication auth) {
        return "删除用户成功！操作人：" + auth.getName();
    }
}
```

这里做了**双层控制**：

1. URL 规则：`SecurityFilterChain` 中的 `requestMatchers(...).hasRole("ADMIN")`；
2. 方法级：`@PreAuthorize("hasRole('ADMIN')")`。

任意一层不通过都会返回 403。

## 11. 登录页与首页

`login.html` 关键部分：

```html
<form th:action="@{/login}" method="post">
    <input type="text" name="username" placeholder="用户名">
    <input type="password" name="password" placeholder="密码">
    <button type="submit">登录</button>
</form>

<div th:if="${param.error}">用户名或密码错误</div>
<div th:if="${param.logout}">您已安全注销</div>
```

Spring Security 默认接收的参数名就是 `username` 和 `password`。

`home.html` 关键部分：

```html
<p>当前登录用户：<b th:text="${username}">匿名用户</b></p>
<a th:href="@{/api/users}">查询用户</a>
<a th:href="@{/api/users/add}">新增用户（仅 ADMIN）</a>
<a th:href="@{/logout}">注销登录</a>
```

## 12. 运行与测试

```powershell
mvn clean package
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

访问 <http://localhost:8080/>。

| 账号 | 密码 | 角色 | 权限 |
| --- | --- | --- | --- |
| admin | 123456 | ROLE_ADMIN | 查询、新增、编辑、删除 |
| user | 123456 | ROLE_USER | 只能查询 |

测试步骤：

1. 未登录访问 `/api/users`，会跳转到 `/login`；
2. 用 admin 登录，访问 `/api/users`、`/api/users/add` 均成功；
3. 注销后用 user 登录，访问 `/api/users` 成功；
4. user 访问 `/api/users/add`，返回 403。

## 13. 常见问题

### 13.1 登录后仍然 403

- 数据库中的角色名是否以 `ROLE_` 开头；
- 是否用了 `hasRole("ADMIN")` 但数据库存的是 `ADMIN`；
- `UserDetailsService` 是否真的把角色加入了 `authorities`。

### 13.2 密码总是错误

- 数据库密码是否有 `{noop}` 前缀；
- `PasswordEncoder` 是否与密码存储格式匹配；
- 生产环境应使用 `BCryptPasswordEncoder`，数据库中存 `$2a$...` 哈希。

### 13.3 登录页 404

- `HomeController` 是否有 `/login` 映射；
- 模板是否在 `src/main/resources/templates/login.html`；
- 是否引入了 `spring-boot-starter-thymeleaf`。

### 13.4 静态资源也被拦截

在 `authorizeHttpRequests` 中放行：

```java
.requestMatchers("/css/**", "/js/**", "/images/**").permitAll()
```

### 13.5 CSRF 导致 POST 403

实验环境可以关闭 CSRF；生产环境应保留，并在表单中加入：

```html
<input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}">
```

## 14. 安全实践

1. **密码必须哈希存储**：BCrypt/Argon2，绝不存明文；
2. **生产环境开启 CSRF**；
3. **最小权限原则**：只授予完成工作所需的权限；
4. **URL 规则与方法级注解双保险**；
5. **不要在前端隐藏按钮代替后端鉴权**，后端必须校验；
6. **登录失败信息不要泄露“用户名是否存在”**；
7. **使用 HTTPS**，避免密码在传输中泄露。

## 15. 小结

- Spring Security 通过过滤器链完成认证和授权；
- `UserDetailsService` 负责从数据库加载用户、角色、权限；
- `SecurityFilterChain` 配置 URL 规则、表单登录、注销；
- `@EnableMethodSecurity` + `@PreAuthorize` 实现方法级权限；
- RBAC 用“用户-角色-权限”多对多关系表达授权模型；
- 认证靠密码编码器，授权靠 `GrantedAuthority`。

## 16. 练习

1. 增加 `ROLE_MANAGER`，让它只能查询和编辑；
2. 把密码从 `{noop}` 改成 BCrypt，并重新初始化数据；
3. 增加一个注册接口，要求密码不少于 8 位；
4. 自定义 403 页面和登录失败提示；
5. 打开 CSRF，修改登录/注销表单使其携带 token。
