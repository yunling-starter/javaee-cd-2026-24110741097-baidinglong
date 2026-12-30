# 实验室设备预约系统（lab-reservation）

JavaEE8 课程实验项目：基于 Servlet + JSP + JDBC 的实验室设备预约管理系统，部署在
Tomcat 9 上，使用 MySQL 8 持久化数据。

## 一、技术栈

| 层次 | 技术 |
| --- | --- |
| Web 容器 | Apache Tomcat 9.0.122 |
| 运行环境 | JDK 8（Temurin 1.8.0_504） |
| Web 规范 | JavaEE 8（`javax.servlet.*`、`javax.servlet.jsp.*`） |
| 视图 | JSP + JSTL 1.2 + EL |
| 数据访问 | JDBC（PreparedStatement）+ MySQL Connector/J 8.0.33 |
| 数据库 | MySQL 8.0.46（`lab_reservation`） |
| 构建 | Maven 3.9.16，打包为 war |

> 本项目坚持 JavaEE8 基线：依赖 `javax.servlet-api 4.0.1`（provided），
> 不使用 `jakarta.*`，不部署到 Tomcat 10+。

## 二、功能

1. 登录与注销：账号密码校验，登录后写入 `HttpSession`，注销时 `invalidate()`。
2. 登录拦截：`LoginFilter` 统一 UTF-8 编码并拦截未登录访问。
3. 设备列表：展示设备编号、名称、存放位置与状态（空闲 / 已预约）。
4. 新增预约：校验设备存在且空闲、预约时间晚于当前时间，预约与设备状态在同一事务内提交。
5. 预约记录：按预约时间倒序展示；仅未开始的预约可取消。
6. 取消预约：事务内删除记录并把设备状态恢复为“空闲”，失败回滚。
7. 健康检查（`GET /health`）：由 `com.example.servlet.HealthServlet`（`src/main/java/com/example/servlet/HealthServlet.java`，`@WebServlet("/health")`）实现，调用 `com.example.util.DBUtil#ping`（执行 `SELECT 1`）检测数据库连通性，返回服务与数据库状态 JSON，供部署验证使用。
8. 统一错误页：404 / 500 跳转到 `error.jsp`。

## 三、目录结构

```
lab-reservation/
├─ pom.xml
├─ DEPLOY.md
├─ docs/partner-check.md
├─ sql/init.sql                               建库、建表与演示数据
├─ src/main/java/com/example/
│  ├─ dao/
│  │  ├─ EquipmentDao.java
│  │  └─ ReservationDao.java                  PreparedStatement + try-with-resources
│  ├─ service/
│  │  └─ ReservationService.java              业务校验 + 事务边界
│  ├─ servlet/
│  │  ├─ LoginServlet.java                    @WebServlet("/login")
│  │  ├─ LogoutServlet.java                   @WebServlet("/logout")
│  │  ├─ EquipmentServlet.java                @WebServlet("/equipment")
│  │  ├─ ReservationServlet.java              @WebServlet("/reservation")
│  │  ├─ ReservationAddServlet.java           @WebServlet("/reservation/add")
│  │  ├─ CancelReservationServlet.java        @WebServlet("/reservation/cancel")
│  │  ├─ HealthServlet.java                   @WebServlet("/health")
│  │  └─ HelloServlet.java                    @WebServlet("/hello")
│  ├─ filter/
│  │  └─ LoginFilter.java                     编码 + 登录校验
│  ├─ model/
│  │  ├─ Equipment.java
│  │  └─ Reservation.java
│  └─ util/
│     └─ DBUtil.java                          读取 db.properties，支持环境变量覆盖；ping() 供健康检查
├─ src/main/resources/
│  └─ db.properties
└─ src/main/webapp/
   ├─ login.jsp
   ├─ equipment.jsp
   ├─ reservation.jsp
   ├─ add.jsp
   ├─ error.jsp
   ├─ static/style.css
   └─ WEB-INF/web.xml
```

## 四、快速启动

```bash
# 1. 初始化数据库（会重建 lab_reservation 库）
mysql -uroot -p < sql/init.sql

# 2. 打包（JDK8）
mvn clean package

# 3. 部署到 Tomcat9
cp target/lab-reservation.war "$CATALINA_HOME/webapps/"

# 4. 启动 Tomcat 后访问
#    http://localhost:8081/lab-reservation/
```

默认账号：`admin / 123456`。详细步骤、配置项与故障排查见 [DEPLOY.md](DEPLOY.md)。

## 五、验证

```bash
curl http://localhost:8081/lab-reservation/health
# {"status":"ok","service":"lab-reservation","db":"up","time":"..."}
```

## 六、配对部署验证（双向）

| 方向 | 执行人 | 状态 | 证据 |
| --- | --- | --- | --- |
| 我部署搭档项目（studious-happiness） | 柏丁龙 | 已完成 | 见实验六报告：克隆、初始化 `dm_study`、打包 `dm-study.war`、启动 Vue 前端并走查题库/错题本/错题分析 |
| 搭档部署本项目 | 搭档 | 待回执 | 已提供本仓库、`DEPLOY.md` 与交接单 `docs/partner-check.md`；搭档回执（截图）到齐后在此登记 |

> 部署交接单：`docs/partner-check.md`，包含环境前提、四条命令、验证清单与需要回传的三张截图。
> 回执到齐后，将上表“待回执”改为“已完成”，并补充搭档环境的 JDK / Tomcat / MySQL 版本与 `/health` 返回。

## 七、功能与代码对照（2026-12-29 逐项核对）

对照本文件「二、功能」所列 8 项，逐项核对源码实现如下（8 项均有对应实现类或配置）：

| 序号 | 功能 | 实现位置（源码） | 核对结果 |
| --- | --- | --- | --- |
| 1 | 登录与注销 | `servlet/LoginServlet.java`（`@WebServlet("/login")`）、`servlet/LogoutServlet.java`（`@WebServlet("/logout")`） | 存在：`LoginServlet#doPost` 校验成功后 `session.setAttribute("loginUser", username)` 并重定向 `/equipment`，失败回显 `login.jsp`；`LogoutServlet#doGet` 执行 `session.invalidate()` 后重定向 `/login.jsp` |
| 2 | 登录拦截 | `filter/LoginFilter.java`（`@WebFilter`，`urlPatterns = {"/equipment", "/reservation", "/reservation/add", "/reservation/cancel"}`） | 存在：统一设置请求/响应 UTF-8；会话无 `loginUser` 时重定向 `/login.jsp`；登录页与 `/health` 不在拦截路径内 |
| 3 | 设备列表 | `servlet/EquipmentServlet.java`（`/equipment`）→ `service/ReservationService#listEquipments` → `dao/EquipmentDao` → `webapp/equipment.jsp` | 存在 |
| 4 | 新增预约 | `servlet/ReservationAddServlet.java`（`/reservation/add`，GET 表单 / POST 提交）→ `service/ReservationService#add` | 存在：校验设备存在且空闲、预约时间晚于当前时间、用途不超过 200 字符；`setAutoCommit(false)` 事务提交，异常 `rollback()` |
| 5 | 预约记录 | `servlet/ReservationServlet.java`（`/reservation`）→ `dao/ReservationDao#listAll`（`ORDER BY reserve_time DESC`）→ `webapp/reservation.jsp` | 存在：按预约时间倒序；向页面传 `now` 供模板判断是否可取消 |
| 6 | 取消预约 | `servlet/CancelReservationServlet.java`（`/reservation/cancel`，POST）→ `service/ReservationService#cancel` | 存在：仅允许取消未开始的预约；事务内删除记录并把设备状态恢复为空闲，异常回滚 |
| 7 | 健康检查 | `src/main/java/com/example/servlet/HealthServlet.java`（`com.example.servlet.HealthServlet`，`@WebServlet("/health")`，GET）→ `util/DBUtil#ping`（`SELECT 1`） | 存在：数据库正常返回 HTTP 200 与 `{"status":"ok","service":"lab-reservation","db":"up","time":"..."}`；数据库异常返回 HTTP 503 与 `{"status":"down","service":"lab-reservation","db":"down","time":"...","error":"..."}`；`LoginFilter` 的 `urlPatterns` 不含 `/health`，无需登录即可访问 |
| 8 | 统一错误页 | `webapp/WEB-INF/web.xml`（`error-page`：404、500、`java.lang.Throwable`）→ `webapp/error.jsp` | 存在：`error.jsp` 文件存在，`web.xml` 已配置三类错误映射 |

> 说明：所有 Servlet 均通过 `@WebServlet` 注解注册路由，`web.xml` 仅包含欢迎页、会话与错误页配置；本核对只读检查源码，未改动代码。
>
> 类名核对（2026-12-30）：`src/main/java/com/example/servlet/` 目录下的健康检查实现类名为 `HealthServlet.java`（`com.example.servlet.HealthServlet`），仓库中不存在 `HealthCheckServlet.java`；若复核记录中写作 `HealthCheckServlet`，以仓库实际文件 `HealthServlet.java` 为准。

