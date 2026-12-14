---
icon: logos:java
title: 知识点教程
article: false
---

# JavaEE 知识点教程

本目录把本学期实验涉及的知识点拆成 10 份独立教程。每份教程只包含文字、表格和代码，
不包含图片，便于检索、复习和打印。

## 教程列表

| 序号 | 教程 | 对应实验 / 知识点 |
| --- | --- | --- |
| 01 | [Spring Boot 快速入门](01-SpringBoot快速入门.md) | SpringHelloWorld、REST 接口、application.yaml |
| 02 | [Servlet + JDBC + TomcatEmbed Web 开发](02-Servlet-JDBC-TomcatEmbed.md) | Web应用开发、无框架图书管理 |
| 03 | [反射、注解与 Javassist](03-反射注解与Javassist.md) | Lesson03 框架实现技术 |
| 04 | [Spring IoC：XML 配置与 Bean 作用域](04-SpringIoC-XML配置与Bean作用域.md) | 第4次实验 Spring基础、Lesson04 XML 装配 |
| 05 | [Spring IoC：注解配置](05-SpringIoC-注解配置.md) | Spring IOC 注解配置实验 |
| 06 | [Spring IoC：JavaConfig](06-SpringIoC-JavaConfig.md) | Spring IOC Java配置实验 |
| 07 | [Spring AOP](07-SpringAOP.md) | Spring AOP实验（注解 + XML） |
| 08 | [Spring MVC](08-SpringMVC.md) | Lesson08 MVC 基础、Lesson09 Spring MVC 图书管理 |
| 09 | [MyBatis](09-MyBatis.md) | Lesson10 MyBatis 实验 |
| 10 | [Spring Security 权限管理](10-SpringSecurity权限管理.md) | Spring Security 权限管理实验 |

## 学习路线

1. **先理解传统 Web 开发**：教程 02 用 Servlet + JDBC 手写一个 Web 应用，理解请求处理、
   DAO、模板渲染的原始做法。
2. **再理解框架原理**：教程 03 用反射、注解、Javassist 实现一个“迷你框架”，理解
   Spring 为什么能自动装配、自动执行。
3. **进入 Spring 核心**：教程 04—06 分别用 XML、注解、JavaConfig 三种方式使用 IoC；
   教程 07 学习 AOP。
4. **进入 Web 与持久层**：教程 08 学习 Spring MVC，教程 09 学习 MyBatis。
5. **最后做安全控制**：教程 10 用 Spring Security + RBAC 完成认证授权。

## 约定

- 示例代码中的类名、包名与实验项目保持一致，可以直接对照源码阅读。
- 命令默认在 Windows PowerShell 中执行。
- `JDK 8` 用于 Spring 5.x 的传统实验；`JDK 21` 用于 Spring Boot 3.x。
- 代码块中的 `...` 表示省略的无关代码，完整代码请查看对应实验项目。
