# Java EE 课程设计 —— 简易税务管理系统

本仓库分两部分，内容互不依赖：

| 目录 | 内容 | 技术栈 |
| --- | --- | --- |
| `tax-system/` | 期末大作业：简易税务管理系统 | Spring Boot 2.7.18 + MyBatis + Thymeleaf + MySQL 8 |
| `javaee-labs/` | 《Java EE 企业级开发实验》八次实验：报告、源码、截图 | JavaEE8（Servlet/JSP/JSTL）+ Tomcat 9 + JDBC + MySQL 8 |

两部分独立部署：税务系统用 Spring Boot 内嵌容器，默认 8080；实验项目打成 WAR 部署到独立 Tomcat 9，端口 8081，互不占用。

## 目录结构

```
.
├── 需求文档.md                 # 课程设计需求文档
├── 架构与数据库文档.md         # 系统架构与数据库设计文档
├── AI_LOG.md                   # AI 使用记录
├── ai-log/                     # 课程设计早期 AI 对话截图（2026-10-27 布局修复、2026-11-03 部署配置）
├── tax-system/                 # 期末大作业
│   ├── src/main/java/com/example/tax/
│   ├── src/main/resources/
│   ├── sql/init.sql
│   ├── Dockerfile
│   └── docker-compose.yml
└── javaee-labs/                # Java EE 八次实验
    ├── reports/                # 八份实验报告（docx）
    ├── screenshots/            # 报告引用的实拍截图
    └── lab-reservation/        # 实验室设备预约系统源码
```

## 快速入口

- 需求文档：[需求文档.md](需求文档.md)
- 架构与数据库文档：[架构与数据库文档.md](架构与数据库文档.md)
- AI 使用记录：[AI_LOG.md](AI_LOG.md)
- 早期 AI 对话截图：[ai-log/2026-10-27_ui-layout.png](ai-log/2026-10-27_ui-layout.png)、[ai-log/2026-11-03_docker-deploy.png](ai-log/2026-11-03_docker-deploy.png)
- 税务系统说明：[tax-system/README.md](tax-system/README.md)
- 实验报告与源码说明：[javaee-labs/README.md](javaee-labs/README.md)

## 课程基线（仅实验部分）

JavaEE8（`javax.servlet.*`）/ Tomcat 9.0.122 / JDK 8 / MySQL 8.0 / Maven 3.9；实验代码不使用 `jakarta.*`，不使用 Tomcat 10 及以上版本。
