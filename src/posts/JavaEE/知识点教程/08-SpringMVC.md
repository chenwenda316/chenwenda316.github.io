---
date: 2026-12-15
category:
  - JavaEE
order: 8
---

# Spring MVC

## 1. 学习目标

- 理解 MVC 模式与 DispatcherServlet 的请求处理流程；
- 掌握 Spring MVC 的 XML 配置；
- 掌握 `@Controller`、`@RequestMapping`、`@GetMapping`、`@PostMapping`；
- 掌握 `@PathVariable`、`@ModelAttribute`、`Model`；
- 会用 JSP + JSTL 做视图；
- 完成一个图书管理的 CRUD 项目。

## 2. MVC 模式

| 层 | 职责 |
| --- | --- |
| Model | 封装数据与业务逻辑（Book、BookService） |
| View | 展示数据（JSP、HTML） |
| Controller | 接收请求、调用业务、选择视图（BookController） |

Spring MVC 在 Servlet 之上做了封装：用 DispatcherServlet 统一接收请求，
用注解把 URL 映射到方法，用视图解析器把逻辑视图名解析成 JSP。

## 3. 请求处理流程

```
浏览器
  ↓ HTTP 请求
DispatcherServlet（前端控制器）
  ↓ 查找 HandlerMapping
Controller 方法（@RequestMapping）
  ↓ 调用 Service / DAO
返回 ModelAndView（或逻辑视图名 + Model）
  ↓ ViewResolver 解析
JSP 渲染
  ↓ HTTP 响应
浏览器
```

核心组件：

| 组件 | 作用 |
| --- | --- |
| `DispatcherServlet` | 前端控制器，统一调度 |
| `HandlerMapping` | 根据 URL 找到 Controller 方法 |
| `HandlerAdapter` | 调用 Controller 方法 |
| `ViewResolver` | 把逻辑视图名解析为具体视图 |
| `HandlerInterceptor` | 拦截器，可在 Controller 前后执行 |

## 4. Maven 依赖

```xml
<properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <maven.compiler.source>8</maven.compiler.source>
    <maven.compiler.target>8</maven.compiler.target>
    <spring.version>5.3.21</spring.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webmvc</artifactId>
        <version>${spring.version}</version>
    </dependency>

    <dependency>
        <groupId>javax.servlet</groupId>
        <artifactId>javax.servlet-api</artifactId>
        <version>4.0.1</version>
        <scope>provided</scope>
    </dependency>

    <dependency>
        <groupId>jstl</groupId>
        <artifactId>jstl</artifactId>
        <version>1.2</version>
    </dependency>

    <dependency>
        <groupId>javax.servlet.jsp</groupId>
        <artifactId>jsp-api</artifactId>
        <version>2.2</version>
        <scope>provided</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.eclipse.jetty</groupId>
            <artifactId>jetty-maven-plugin</artifactId>
            <version>9.4.44.v20210927</version>
        </plugin>
    </plugins>
</build>
```

## 5. web.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee
         http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd"
         version="4.0">

    <display-name>Spring MVC Lab</display-name>

    <!-- 统一请求编码 -->
    <filter>
        <filter-name>characterEncodingFilter</filter-name>
        <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
        <init-param>
            <param-name>encoding</param-name>
            <param-value>UTF-8</param-value>
        </init-param>
        <init-param>
            <param-name>forceEncoding</param-name>
            <param-value>true</param-value>
        </init-param>
    </filter>
    <filter-mapping>
        <filter-name>characterEncodingFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>

    <!-- 前端控制器 -->
    <servlet>
        <servlet-name>dispatcher</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>dispatcher</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>

    <welcome-file-list>
        <welcome-file>index.jsp</welcome-file>
    </welcome-file-list>
</web-app>
```

`<load-on-startup>1</load-on-startup>` 让 DispatcherServlet 在容器启动时初始化，
而不是第一次请求时才初始化。

## 6. dispatcher-servlet.xml

默认情况下，DispatcherServlet 会加载 `WEB-INF/<servlet-name>-servlet.xml`，
即 `dispatcher-servlet.xml`。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:mvc="http://www.springframework.org/schema/mvc"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/context
       http://www.springframework.org/schema/context/spring-context.xsd
       http://www.springframework.org/schema/mvc
       http://www.springframework.org/schema/mvc/spring-mvc.xsd">

    <!-- 扫描 Controller -->
    <context:component-scan base-package="com.example.controller"/>

    <!-- 开启注解驱动：注册 RequestMappingHandlerMapping/Adapter -->
    <mvc:annotation-driven/>

    <!-- 静态资源交给默认 Servlet -->
    <mvc:default-servlet-handler/>

    <!-- 视图解析器：逻辑视图名 -> /WEB-INF/views/xxx.jsp -->
    <bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
        <property name="prefix" value="/WEB-INF/views/"/>
        <property name="suffix" value=".jsp"/>
    </bean>
</beans>
```

> 只写 `<context:component-scan>` 而不写 `<mvc:annotation-driven/>` 时，
> `@RequestMapping` 可能不会被注册，访问会 404。

## 7. 模型与 Service

### 7.1 Book

```java
package com.example.model;

public class Book {
    private Long id;
    private String title;
    private String author;
    private String isbn;

    public Book() {}

    public Book(Long id, String title, String author, String isbn) {
        this.id = id;
        this.title = title;
        this.author = author;
        this.isbn = isbn;
    }

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public String getAuthor() { return author; }
    public void setAuthor(String author) { this.author = author; }
    public String getIsbn() { return isbn; }
    public void setIsbn(String isbn) { this.isbn = isbn; }
}
```

### 7.2 BookService

为了专注 MVC，这里用内存 Map 模拟数据库：

```java
package com.example.service;

import com.example.model.Book;
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicLong;

public class BookService {
    private final ConcurrentHashMap<Long, Book> books = new ConcurrentHashMap<>();
    private final AtomicLong idGenerator = new AtomicLong(1);

    public BookService() {
        addBook(new Book(1L, "Spring实战", "Craig Walls", "978-7-115-42826-4"));
        addBook(new Book(2L, "Spring Boot实战", "Craig Walls", "978-7-115-45774-5"));
        idGenerator.set(3);
    }

    public List<Book> getAllBooks() {
        return new ArrayList<>(books.values());
    }

    public Book getBookById(Long id) {
        return books.get(id);
    }

    public void addBook(Book book) {
        if (book.getId() == null) {
            book.setId(idGenerator.getAndIncrement());
        }
        books.put(book.getId(), book);
    }

    public void updateBook(Book book) {
        books.put(book.getId(), book);
    }

    public void deleteBook(Long id) {
        books.remove(id);
    }
}
```

## 8. Controller

```java
package com.example.controller;

import com.example.model.Book;
import com.example.service.BookService;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;

@Controller
public class BookController {

    private final BookService bookService = new BookService();

    @RequestMapping("/")
    public String index() {
        return "redirect:/books";
    }

    @RequestMapping(value = "/books", method = RequestMethod.GET)
    public String listBooks(Model model) {
        model.addAttribute("books", bookService.getAllBooks());
        return "list";
    }

    @RequestMapping(value = "/books/add", method = RequestMethod.GET)
    public String showAddForm(Model model) {
        model.addAttribute("book", new Book());
        model.addAttribute("action", "add");
        return "form";
    }

    @RequestMapping(value = "/books/create", method = RequestMethod.POST)
    public String addBook(@ModelAttribute("book") Book book) {
        bookService.addBook(book);
        return "redirect:/books";
    }

    @RequestMapping(value = "/books/edit/{id}", method = RequestMethod.GET)
    public String showEditForm(@PathVariable("id") Long id, Model model) {
        Book book = bookService.getBookById(id);
        model.addAttribute("book", book);
        model.addAttribute("action", "edit");
        return "form";
    }

    @RequestMapping(value = "/books/update", method = RequestMethod.POST)
    public String updateBook(@ModelAttribute("book") Book book) {
        bookService.updateBook(book);
        return "redirect:/books";
    }

    @RequestMapping(value = "/books/delete/{id}", method = RequestMethod.GET)
    public String deleteBook(@PathVariable("id") Long id) {
        bookService.deleteBook(id);
        return "redirect:/books";
    }
}
```

要点：

| 注解/参数 | 作用 |
| --- | --- |
| `@Controller` | 声明控制器，返回值是视图名 |
| `@RequestMapping` | 映射 URL，可指定 method |
| `@GetMapping` / `@PostMapping` | 简写，分别对应 GET/POST |
| `@PathVariable` | 获取 URL 路径中的变量，如 `/books/edit/3` 的 3 |
| `@ModelAttribute` | 把表单参数绑定到对象 |
| `Model` | 向视图传数据 |
| `redirect:/books` | 重定向，避免刷新重复提交 |

## 9. JSP 视图

### 9.1 list.jsp

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<html>
<head>
    <title>图书列表</title>
    <link rel="stylesheet" href="${pageContext.request.contextPath}/css/style.css">
</head>
<body>
<h1>图书列表</h1>
<a href="${pageContext.request.contextPath}/books/add">添加图书</a>

<c:if test="${empty books}">
    <p>暂无图书。</p>
</c:if>

<c:if test="${not empty books}">
    <table border="1">
        <thead>
        <tr>
            <th>ID</th><th>书名</th><th>作者</th><th>ISBN</th><th>操作</th>
        </tr>
        </thead>
        <tbody>
        <c:forEach var="book" items="${books}">
            <tr>
                <td>${book.id}</td>
                <td>${book.title}</td>
                <td>${book.author}</td>
                <td>${book.isbn}</td>
                <td>
                    <a href="${pageContext.request.contextPath}/books/edit/${book.id}">编辑</a> |
                    <a href="${pageContext.request.contextPath}/books/delete/${book.id}"
                       onclick="return confirm('确定删除此图书吗？')">删除</a>
                </td>
            </tr>
        </c:forEach>
        </tbody>
    </table>
</c:if>
</body>
</html>
```

### 9.2 form.jsp

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<html>
<head>
    <title>
        <c:choose>
            <c:when test="${action == 'add'}">添加图书</c:when>
            <c:otherwise>编辑图书</c:otherwise>
        </c:choose>
    </title>
</head>
<body>
<h1>
    <c:choose>
        <c:when test="${action == 'add'}">添加新图书</c:when>
        <c:otherwise>编辑图书</c:otherwise>
    </c:choose>
</h1>

<form method="post"
      action="${pageContext.request.contextPath}/books/${action == 'add' ? 'create' : 'update'}">
    <c:if test="${action == 'edit'}">
        <input type="hidden" name="id" value="${book.id}">
    </c:if>

    <p>书名：<input type="text" name="title" value="${book.title}" required></p>
    <p>作者：<input type="text" name="author" value="${book.author}" required></p>
    <p>ISBN：<input type="text" name="isbn" value="${book.isbn}" required></p>

    <button type="submit">保存</button>
    <a href="${pageContext.request.contextPath}/books">取消</a>
</form>
</body>
</html>
```

## 10. 构建与运行

```powershell
mvn clean package
mvn jetty:run
```

访问 <http://localhost:8080/>，会自动跳转到 `/books`。

测试流程：

1. 打开图书列表；
2. 点击“添加图书”，填写表单，保存；
3. 点击某本书的“编辑”，修改后保存；
4. 点击“删除”，确认后列表减少一条。

## 11. 常见问题

### 11.1 访问 404

- 是否配置了 `<mvc:annotation-driven/>`；
- Controller 是否在 `<context:component-scan>` 的包下；
- `web.xml` 的 servlet 名称与 `dispatcher-servlet.xml` 是否对应；
- 视图文件是否在 `WEB-INF/views/` 下。

### 11.2 静态资源 404

DispatcherServlet 映射 `/` 会拦截所有请求，需要：

```xml
<mvc:default-servlet-handler/>
```

或者用 `<mvc:resources mapping="/css/**" location="/css/"/>`。

### 11.3 中文乱码

- `web.xml` 配置 `CharacterEncodingFilter`；
- JSP 页面 `contentType="text/html;charset=UTF-8"`；
- Maven 编译配置 `project.build.sourceEncoding=UTF-8`。

### 11.4 JSP 标签不生效

缺少 JSTL 依赖，或页面没有引入：

```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
```

### 11.5 表单提交后 405

表单 `method="post"`，Controller 也必须映射 POST；检查 `@RequestMapping` 的 `method` 属性。

## 12. 小结

- DispatcherServlet 是前端控制器，统一接收请求并分派；
- `<mvc:annotation-driven/>` 注册注解处理器，`ViewResolver` 解析 JSP；
- Controller 用注解映射 URL，用 `Model` 传数据，用 `redirect` 防止重复提交；
- JSP + JSTL 负责展示；
- CRUD 的核心是 GET 显示表单、POST 保存、重定向回列表。

## 13. 练习

1. 增加“按书名搜索”功能；
2. 把删除改成 POST，并在表单中加入 CSRF token（了解即可）；
3. 用 `@RestController` 增加一组返回 JSON 的 `/api/books` 接口；
4. 给表单加校验：书名不能为空、ISBN 格式检查。
