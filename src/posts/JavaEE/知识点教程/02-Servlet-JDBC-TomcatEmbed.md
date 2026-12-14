---
date: 2026-12-15
category:
  - JavaEE
order: 2
---

# Servlet + JDBC + TomcatEmbed Web 开发

## 1. 学习目标

- 理解 B/S 应用的请求/响应流程；
- 掌握 Servlet 的生命周期与 `doGet` / `doPost`；
- 会用 JDBC 连接 SQLite 并完成 CRUD；
- 会用内嵌 Tomcat（TomcatEmbed）启动 Web 应用；
- 理解 DAO 分层和 HTML 模板渲染；
- 通过“不用框架”的实现，体会框架解决了什么问题。

## 2. 传统 Web 应用的组成

一个最小的 Java Web 应用包含：

```
浏览器  →  HTTP 请求  →  Servlet 容器（Tomcat）
                              ↓
                         Servlet（控制层）
                              ↓
                         DAO（数据访问层）
                              ↓
                         JDBC → 数据库
                              ↓
                         HTML 页面  →  浏览器
```

- **Servlet**：接收 HTTP 请求、调用业务代码、输出 HTML；
- **DAO**：把 SQL 封装成方法，隔离数据库细节；
- **JDBC**：Java 访问数据库的标准 API；
- **Tomcat**：Servlet 容器，负责解析 HTTP、管理 Servlet 生命周期。

## 3. Servlet 基础

### 3.1 生命周期

1. 容器创建 Servlet 实例（默认只创建一次）；
2. 调用 `init()` 初始化；
3. 每次请求调用 `service()`，再分派到 `doGet()` / `doPost()`；
4. 容器关闭时调用 `destroy()`。

### 3.2 常用对象

| 对象 | 作用 |
| --- | --- |
| `HttpServletRequest` | 获取参数、请求头、会话 |
| `HttpServletResponse` | 设置状态码、Content-Type、输出响应 |
| `PrintWriter` | 向浏览器写 HTML |
| `ServletContext` | 应用级共享数据 |

### 3.3 一个最简单的 Servlet

```java
import javax.servlet.ServletException;
import javax.servlet.http.*;
import java.io.IOException;
import java.io.PrintWriter;

public class HelloServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        resp.setContentType("text/html;charset=UTF-8");
        PrintWriter out = resp.getWriter();
        out.println("<h1>Hello Servlet</h1>");
    }
}
```

## 4. TomcatEmbed：不用安装 Tomcat

传统项目把 war 包丢进 Tomcat 的 `webapps`；TomcatEmbed 把 Tomcat 当成普通 Java 库，
在 `main` 方法里启动：

```java
Tomcat tomcat = new Tomcat();
tomcat.setPort(8080);

Context ctx = tomcat.addContext("", new File(".").getAbsolutePath());

Tomcat.addServlet(ctx, "bookServlet", new BookServlet());
ctx.addServletMappingDecoded("/*", "bookServlet");

tomcat.start();
tomcat.getServer().await();
```

关键点：

- `addContext`：创建 Web 应用上下文，`""` 表示根路径；
- `addServlet`：注册 Servlet 实例；
- `addServletMappingDecoded`：把 URL 路径映射到 Servlet；
- `await()`：阻塞主线程，保持服务器运行。

## 5. JDBC 连接 SQLite

### 5.1 驱动与 URL

```java
String url = "jdbc:sqlite:library.db";
Connection conn = DriverManager.getConnection(url);
```

SQLite 不需要用户名和密码。数据库文件 `library.db` 不存在时会自动创建。

### 5.2 JDBC 执行 SQL 的固定步骤

```java
String sql = "INSERT INTO book(title, author, total, available) VALUES(?,?,?,?)";
try (Connection conn = DriverManager.getConnection(url);
     PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setString(1, book.getTitle());
    ps.setString(2, book.getAuthor());
    ps.setInt(3, book.getTotal());
    ps.setInt(4, book.getAvailable());
    ps.executeUpdate();
}
```

使用 `PreparedStatement` 的 `?` 占位符可以防止 SQL 注入，也避免拼接字符串的引号问题。

## 6. 示例：图书管理 Web 应用

下面以实验中的图书管理为例，保留最核心的四个部分：模型、DAO、Servlet、启动类。
完整项目还包含学生、教师、借阅记录等模块。

### 6.1 模型类 Book

```java
public class Book {
    private int id;
    private String title;
    private String author;
    private String publisher;
    private int total;      // 总册数
    private int available;  // 可借册数

    public Book() {}

    public Book(int id, String title, String author, String publisher,
                int total, int available) {
        this.id = id;
        this.title = title;
        this.author = author;
        this.publisher = publisher;
        this.total = total;
        this.available = available;
    }

    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public String getAuthor() { return author; }
    public void setAuthor(String author) { this.author = author; }
    public String getPublisher() { return publisher; }
    public void setPublisher(String publisher) { this.publisher = publisher; }
    public int getTotal() { return total; }
    public void setTotal(int total) { this.total = total; }
    public int getAvailable() { return available; }
    public void setAvailable(int available) { this.available = available; }
}
```

### 6.2 DAO：BookDAO

```java
import java.sql.*;
import java.util.ArrayList;
import java.util.List;

public class BookDAO {
    private final String url;

    public BookDAO(String url) {
        this.url = url;
    }

    public void createTable() {
        String sql = "CREATE TABLE IF NOT EXISTS book (" +
                "id INTEGER PRIMARY KEY AUTOINCREMENT," +
                "title TEXT NOT NULL," +
                "author TEXT," +
                "publisher TEXT," +
                "total INTEGER NOT NULL DEFAULT 0," +
                "available INTEGER NOT NULL DEFAULT 0)";
        try (Connection conn = DriverManager.getConnection(url);
             Statement st = conn.createStatement()) {
            st.executeUpdate(sql);
        } catch (SQLException e) {
            throw new RuntimeException(e);
        }
    }

    public List<Book> findAll() {
        List<Book> list = new ArrayList<>();
        String sql = "SELECT id,title,author,publisher,total,available FROM book ORDER BY id";
        try (Connection conn = DriverManager.getConnection(url);
             Statement st = conn.createStatement();
             ResultSet rs = st.executeQuery(sql)) {
            while (rs.next()) {
                list.add(mapRow(rs));
            }
        } catch (SQLException e) {
            throw new RuntimeException(e);
        }
        return list;
    }

    public Book findById(int id) {
        String sql = "SELECT id,title,author,publisher,total,available FROM book WHERE id=?";
        try (Connection conn = DriverManager.getConnection(url);
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? mapRow(rs) : null;
            }
        } catch (SQLException e) {
            throw new RuntimeException(e);
        }
    }

    public void insert(Book b) {
        String sql = "INSERT INTO book(title,author,publisher,total,available) VALUES(?,?,?,?,?)";
        try (Connection conn = DriverManager.getConnection(url);
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, b.getTitle());
            ps.setString(2, b.getAuthor());
            ps.setString(3, b.getPublisher());
            ps.setInt(4, b.getTotal());
            ps.setInt(5, b.getAvailable());
            ps.executeUpdate();
        } catch (SQLException e) {
            throw new RuntimeException(e);
        }
    }

    public void update(Book b) {
        String sql = "UPDATE book SET title=?,author=?,publisher=?,total=?,available=? WHERE id=?";
        try (Connection conn = DriverManager.getConnection(url);
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, b.getTitle());
            ps.setString(2, b.getAuthor());
            ps.setString(3, b.getPublisher());
            ps.setInt(4, b.getTotal());
            ps.setInt(5, b.getAvailable());
            ps.setInt(6, b.getId());
            ps.executeUpdate();
        } catch (SQLException e) {
            throw new RuntimeException(e);
        }
    }

    public void delete(int id) {
        try (Connection conn = DriverManager.getConnection(url);
             PreparedStatement ps = conn.prepareStatement("DELETE FROM book WHERE id=?")) {
            ps.setInt(1, id);
            ps.executeUpdate();
        } catch (SQLException e) {
            throw new RuntimeException(e);
        }
    }

    /** 借书：可借册数减一，返回是否成功 */
    public boolean decreaseAvailable(int id) {
        String sql = "UPDATE book SET available=available-1 WHERE id=? AND available>0";
        try (Connection conn = DriverManager.getConnection(url);
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, id);
            return ps.executeUpdate() > 0;
        } catch (SQLException e) {
            throw new RuntimeException(e);
        }
    }

    /** 还书：可借册数加一 */
    public void increaseAvailable(int id) {
        try (Connection conn = DriverManager.getConnection(url);
             PreparedStatement ps = conn.prepareStatement(
                     "UPDATE book SET available=available+1 WHERE id=? AND available<total")) {
            ps.setInt(1, id);
            ps.executeUpdate();
        } catch (SQLException e) {
            throw new RuntimeException(e);
        }
    }

    private Book mapRow(ResultSet rs) throws SQLException {
        return new Book(
                rs.getInt("id"),
                rs.getString("title"),
                rs.getString("author"),
                rs.getString("publisher"),
                rs.getInt("total"),
                rs.getInt("available"));
    }
}
```

### 6.3 Servlet：路由与页面输出

```java
import javax.servlet.ServletException;
import javax.servlet.http.*;
import java.io.IOException;
import java.io.PrintWriter;
import java.util.List;

public class BookServlet extends HttpServlet {
    private final BookDAO bookDAO;

    public BookServlet(BookDAO bookDAO) {
        this.bookDAO = bookDAO;
    }

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        req.setCharacterEncoding("UTF-8");
        resp.setContentType("text/html;charset=UTF-8");

        String path = req.getPathInfo();
        if (path == null || "/".equals(path)) {
            list(req, resp);
        } else if ("/add".equals(path)) {
            showForm(req, resp, null);
        } else if ("/edit".equals(path)) {
            int id = Integer.parseInt(req.getParameter("id"));
            showForm(req, resp, bookDAO.findById(id));
        } else if ("/delete".equals(path)) {
            int id = Integer.parseInt(req.getParameter("id"));
            bookDAO.delete(id);
            resp.sendRedirect(req.getContextPath() + "/");
        } else {
            resp.sendError(HttpServletResponse.SC_NOT_FOUND);
        }
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        req.setCharacterEncoding("UTF-8");

        String action = req.getParameter("action");
        if ("save".equals(action)) {
            int id = parseInt(req.getParameter("id"), 0);
            Book b = new Book(
                    id,
                    req.getParameter("title"),
                    req.getParameter("author"),
                    req.getParameter("publisher"),
                    parseInt(req.getParameter("total"), 0),
                    parseInt(req.getParameter("available"), 0));
            if (id > 0) {
                bookDAO.update(b);
            } else {
                bookDAO.insert(b);
            }
            resp.sendRedirect(req.getContextPath() + "/");
        } else if ("borrow".equals(action)) {
            int id = parseInt(req.getParameter("id"), 0);
            bookDAO.decreaseAvailable(id);
            resp.sendRedirect(req.getContextPath() + "/");
        } else {
            resp.sendError(HttpServletResponse.SC_BAD_REQUEST);
        }
    }

    private void list(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        List<Book> books = bookDAO.findAll();
        StringBuilder rows = new StringBuilder();
        for (Book b : books) {
            rows.append("<tr>")
                .append("<td>").append(b.getId()).append("</td>")
                .append("<td>").append(escape(b.getTitle())).append("</td>")
                .append("<td>").append(escape(b.getAuthor())).append("</td>")
                .append("<td>").append(b.getTotal()).append("</td>")
                .append("<td>").append(b.getAvailable()).append("</td>")
                .append("<td>")
                .append("<a href='").append(req.getContextPath())
                .append("/edit?id=").append(b.getId()).append("'>编辑</a> ")
                .append("<a href='").append(req.getContextPath())
                .append("/delete?id=").append(b.getId())
                .append("' onclick=\"return confirm('确定删除吗？')\">删除</a>")
                .append("</td></tr>");
        }
        String html = HtmlTemplateManager.render("templates/book/list.html",
                "rows", rows.toString());
        try (PrintWriter out = resp.getWriter()) {
            out.write(html);
        }
    }

    private void showForm(HttpServletRequest req, HttpServletResponse resp, Book book)
            throws IOException {
        String template = book == null
                ? "templates/book/add.html"
                : "templates/book/edit.html";
        String html = HtmlTemplateManager.render(template, "book",
                book == null ? new Book() : book);
        try (PrintWriter out = resp.getWriter()) {
            out.write(html);
        }
    }

    private int parseInt(String s, int def) {
        try { return Integer.parseInt(s); } catch (Exception e) { return def; }
    }

    private String escape(String s) {
        if (s == null) return "";
        return s.replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;");
    }
}
```

### 6.4 HTML 模板

`templates/book/list.html`：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>图书管理</title>
</head>
<body>
<h1>图书信息管理</h1>
<a href="/add">添加新图书</a>
<table border="1" cellpadding="8">
    <thead>
    <tr>
        <th>ID</th><th>书名</th><th>作者</th>
        <th>总册数</th><th>可借册数</th><th>操作</th>
    </tr>
    </thead>
    <tbody>
    {{rows}}
    </tbody>
</table>
</body>
</html>
```

`HtmlTemplateManager` 负责读取文件并把 `{{rows}}` 等占位符替换成实际内容：

```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Paths;

public class HtmlTemplateManager {
    public static String render(String path, String key, Object value) throws IOException {
        String html = new String(Files.readAllBytes(Paths.get(path)), StandardCharsets.UTF_8);
        return html.replace("{{" + key + "}}", String.valueOf(value));
    }
}
```

### 6.5 启动类 BookManagementSystem

```java
import org.apache.catalina.Context;
import org.apache.catalina.startup.Tomcat;
import java.io.File;

public class BookManagementSystem {
    public static void main(String[] args) throws Exception {
        int port = 8080;
        Tomcat tomcat = new Tomcat();
        tomcat.setPort(port);

        Context ctx = tomcat.addContext("", new File(".").getAbsolutePath());

        BookDAO bookDAO = new BookDAO("jdbc:sqlite:library.db");
        bookDAO.createTable();

        Tomcat.addServlet(ctx, "bookServlet", new BookServlet(bookDAO));
        ctx.addServletMappingDecoded("/*", "bookServlet");

        tomcat.start();
        System.out.println("服务器已启动：http://localhost:" + port);
        tomcat.getServer().await();
    }
}
```

## 7. 编译与运行

`jc.bat`：

```bat
set "SERVER=.\lib\TomcatServer"
set "SPRING=.\lib\Spring"
set "DB=.\lib\jdbc"
javac -cp ".;%SERVER%\*;%SPRING%\*;%DB%\*" -encoding "UTF-8" %1
```

`jrun.bat`：

```bat
set "SERVER=.\lib\TomcatServer"
set "SPRING=.\lib\Spring"
set "DB=.\lib\jdbc"
java -cp ".;%SERVER%\*;%SPRING%\*;%DB%\*" %1
```

执行：

```powershell
.\jc.bat BookManagementSystem.java
.\jrun.bat BookManagementSystem
```

访问 <http://localhost:8080>。

## 8. 常见问题

| 问题 | 原因 / 解决 |
| --- | --- |
| `ClassNotFoundException: org.sqlite.JDBC` | SQLite 驱动 jar 没在 classpath |
| 8080 端口被占用 | 改端口，或 `netstat -ano \| findstr 8080` 后 `taskkill` |
| 中文乱码 | 请求设置 UTF-8，响应 `setContentType("text/html;charset=UTF-8")` |
| 修改 Java 后页面没变 | 重新编译并重启 Tomcat |
| `getPathInfo()` 为 null | 访问的是根路径，代码中按 `/` 处理 |

## 9. 这套写法的痛点

1. 每个模块都要写 Servlet、手动解析参数、手动拼 HTML；
2. URL 映射、编码、异常处理重复；
3. 对象创建和依赖关系靠 `new`，耦合度高；
4. 数据库操作样板代码多。

这些问题正是 Spring MVC、Spring IoC、MyBatis 等框架要解决的。带着这些痛点继续学习后面的教程，
会更容易理解框架的价值。
