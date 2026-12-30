# 课程设计 AI 使用记录（AI LOG）

| 项目 | 内容 |
| --- | --- |
| 课程设计 | Java EE 课程设计（期末大作业）——简易税务管理系统 |
| 姓名 / 学号 / 班级 | 柏丁龙 / 24110741097 / 24 软工 2 班 |
| 对应代码目录 | [`tax-system/`](tax-system/) |
| 仓库 | <https://github.com/yunling-starter/javaee-cd-2026-24110741097-baidinglong> |

## 范围说明

1. 本日志**仅记录本次课程设计（`tax-system/`）**的 AI 使用情况。
2. 同仓库中的 `javaee-labs/` 是《Java EE 企业级开发实验》八次实验的报告、源码与截图，**不属于本次课程设计作业**，只是放在同一个仓库中保存；其 AI 使用记录见 `javaee-labs/reports/JavaEE8实验四报告_AI辅助与选题MVP_柏丁龙.docx` 与实验八报告，不在本日志范围内。
3. 本日志只写有依据的事实，每条注明来源；没有留存证据的提示词、对话轮次、模型版本不做补写。

## 记录明细

| 编号 | 日期 | 阶段 | 给 AI 的要求（输入） | AI 产出 | 核对与验证 | 是否采纳 | 来源 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AI-CD-00A | 2026-10-27 | 早期界面布局修复（首次提交之前，无对应提交哈希） | 用户反馈页面布局杂乱：「能不能把页面改善一下，上面业务办理这里太杂乱了」，并附页面截图与 `tax-system.zip`（豆包对话截图：`ai-log/2026-10-27_ui-layout.png`，对话时间 10月27日 15:42） | AI 定位问题：样式写在 `<head>` 中，但 Thymeleaf fragment 只输出 `div` 部分，样式没有带过去；返回修复后的 `tax-system.zip`（对话中文件卡片显示创建时间 10-27 15:33），修复效果为左侧深色渐变菜单 200px 固定、分组为「业务办理 / 系统管理」、顶部白色工具栏 52px 固定、内容区自动避让侧栏 | 对照仓库 `layout.html`：`<style>` 位于 `<div th:fragment="shell">` 内，`.sidebar` 宽 200px 固定、`.topbar` 高 52px 固定、`.content` 为 `margin-left:200px; margin-top:52px`，与截图描述一致；该文件在首个提交 `dd1b8f6`（2026-11-03）中已呈现此结构；本地 `tax-startup6.log`（10-27 15:41）与 `tax-system.zip`（10-27 15:42）时间吻合 | 已采纳；交互发生在首次 git 提交之前，无对应提交哈希，修改结果体现在 `dd1b8f6` 的 `layout.html` | `ai-log/2026-10-27_ui-layout.png`（豆包对话截图，2026-10-27 15:42） |
| AI-CD-00B | 2026-11-03 | 部署说明与 Docker 化（对应提交 `8cbc1d8`、`ae47728`） | 用户询问：「还有这些要求正常配置说明，怎么正常部署，怎么拉docker。」随后追问：「能不能直接打包在项目里面」（豆包对话截图：`ai-log/2026-11-03_docker-deploy.png`，对话时间 11月3日 17:31） | AI 回复以「已推送，以下是你要的说明文字：」开头，随后给出环境要求（JDK 1.8+、MySQL 8.0、Maven 3.6+、可选 Docker / Docker Compose）、`application.yml` 数据源配置说明、本地部署 5 步（执行 `sql/init.sql`、修改数据库密码、`mvn clean package`、`java -jar target/tax-system-1.0.0.jar`、访问 `http://localhost:8080`）、Docker 部署步骤（`mvn clean package`、`docker-compose up -d`、访问 `http://localhost:8080`）及默认账号（`admin/123456` 管理员、`zhangsan/123456` 操作员） | 截图时间 11月3日 17:31 与提交 `8cbc1d8`（2026-11-03 17:31:29「添加Docker部署配置」，新增 `Dockerfile`、`docker-compose.yml`）一致；用户追问「能不能直接打包在项目里面」后约 2 分钟产生提交 `ae47728`（2026-11-03 17:33:28「打包jar,支持docker一键部署」，新增 `target/tax-system-1.0.0.jar`）；对照仓库 `Dockerfile`、`docker-compose.yml`、`tax-system/README.md`、`sql/init.sql`（默认账号 admin / zhangsan）内容一致。注：截图止于用户追问，未包含其后的 AI 回复内容 | 已采纳（对应 `8cbc1d8`、`ae47728`） | `ai-log/2026-11-03_docker-deploy.png`（豆包对话截图，2026-11-03 17:31） |
| AI-CD-01 | 2026-12-28 | 课程设计仓库合规核对 | 对照任课教师截图要求，检查 GitHub 仓库是否满足：仓库名规范、README、数据库脚本、AI LOG、需求文档、架构与数据库文档、代码已推送 | 逐项核对结果：仓库名、README、数据库脚本、代码推送 4 项满足；AI LOG、需求文档、架构与数据库文档 3 项缺失 | 核对均基于 GitHub 仓库实际文件与 31 次提交记录，本地与远端内容逐一比对 | 作为后续补齐依据 | 2026-12-28 仓库核对过程与提交记录 |
| AI-CD-02 | 2026-12-28 | 课程设计文档补齐 | 按教师要求补齐缺失的 AI LOG、需求文档、架构与数据库文档，要求内容真实、可复核，不改动业务代码 | `需求文档.md`、`架构与数据库文档.md`、`AI_LOG.md`，并在 `README.md`、`tax-system/README.md` 增加文档入口 | 文档中功能、路由、会话属性、表结构、约束均逐项对照 `tax-system/` 源码、12 个 Thymeleaf 模板、`sql/init.sql`、`pom.xml`、`application.yml` 整理；对脚本与代码不一致之处（如 `tax_type` 表缺少建表语句）如实列为已知问题 | 已提交；其中 `tax_type` 建表问题在 AI-CD-03 中修复 | 2026-12-28 文档补齐过程与提交记录 |
| AI-CD-03 | 2026-12-29 | 按教师评语完善文档、数据库脚本并留存提示词 | 用户要求：「根据这个评语来进行修改完善」（评语详见下方「关键提示词与生成结果留存」） | ① `需求文档.md` 第 2 章补全角色权限矩阵、侧边栏菜单控制逻辑与三层权限校验现状，同步税种认定表说明；② `架构与数据库文档.md` 1.1.1 补全 6 个 Controller 职责划分表，同步 `tax_type` 表结构、E-R 与已知问题；③ `tax-system/sql/init.sql` 新增 `tax_type` 建表语句；④ `javaee-labs/lab-reservation/README.md` 补全目录结构并新增 8 项功能与代码对照表；⑤ 本文件追加 AI-CD-03 及提示词留存 | ① 对照 `layout.html` 菜单项与 `th:if` 条件、6 个 Controller 的实际路由与方法；② `tax_type` 字段逐项对照 `TaxType` 实体、`TaxTypeMapper.xml`、`tax_type_form.html`（含 `step="0.0001"`）；③ 对照 `HealthServlet`、`LoginFilter`、`web.xml` 等核实 8 项实验功能；未编造任何缺失的 AI 截图或对话 | 已采纳并提交 | 2026-12-29 本轮对话与提交记录 |
| AI-CD-04 | 2026-12-30 | 按第二次评语完善侧边栏控制逻辑、GlobalModelAdvice、`tax_type` 修复标注与健康检查说明 | 用户要求：「这个是老师的第二次评语，按照要求帮我完成修改，不能虚假编造，不能自我感觉良好，一定要符合我的作业，同时也要严格按照照片里面的要求来完成」（评语原文要点见下方留存） | ① `需求文档.md` 2.1 末尾补充侧边栏菜单显隐条件说明，新增 2.2.1 节（`layout.html` 侧边栏源码、`th:if` 表达式解析、ADMIN/USER 渲染结果对照、复用范围）；② `需求文档.md` 第 6 节拆分为 6.1 已修复问题（`tax_type` 建表，修复提交 `e187447`）与 6.2 当前限制；③ `架构与数据库文档.md` 新增 1.1.2 节，说明 `GlobalModelAdvice` 源码、`@ControllerAdvice` + `@ModelAttribute` 实现原理、`taxpayers` 使用场景与限制；④ `javaee-labs/lab-reservation/README.md` 功能第 7 项与第七节对照表补全 `HealthServlet` 路径与类名，并注明仓库实际类名；⑤ 本文件追加 AI-CD-04、本轮提示词留存与 2026-11-03 早期提交节点核查 | 对照 `layout.html` 第 32–44 行侧边栏源码与 `th:if` 表达式、`GlobalModelAdvice.java`（23 行）原文、`TaxpayerMapper.xml#list`（`ORDER BY id DESC`）、`DeclareController#addPage`、`declare_form.html`、`HealthServlet.java`、`DBUtil#ping`、`LoginFilter`、`web.xml` 逐项核实；对 2026-11-03 早期记录核查仓库全历史与本地工程目录，当时未找到 AI 交互截图或对话导出，未编造；两张早期截图后于 AI-CD-05 由用户提供并归档 | 已采纳并提交 | 2026-12-30 本轮对话与提交记录 |
| AI-CD-05 | 2026-12-30 | 补充早期 AI 交互截图与记录 | 用户发送两张豆包早期对话截图并询问「这个可不可以」（用于补充 AI_LOG 中早期关键节点的 AI 交互记录，截图见下方留存） | ① 将两张截图原样归档至 `ai-log/2026-10-27_ui-layout.png`、`ai-log/2026-11-03_docker-deploy.png`；② 本表新增 AI-CD-00A、AI-CD-00B 两条早期记录；③ 更新「2026-11-03 早期提交节点核查」与「未留存的记录」；④ 根目录 `README.md` 目录树补充 `ai-log/` | 截图时间、内容与本地 `tax-system.zip`、`tax-startup6.log`、提交 `8cbc1d8`/`ae47728` 及 `layout.html`、`Dockerfile`、`docker-compose.yml`、`tax-system/README.md`、`sql/init.sql` 逐项核对一致；截图未覆盖的内容（`dd1b8f6` 初始开发对话、`ae47728` 追问后的 AI 回复）未作补写 | 已采纳并提交 | 2026-12-30 本轮对话与截图 |

| AI-CD-06 | 2026-12-30 | 修复状态流转不回填已缴税额、同步文档；生成答辩 PPT 代码截图与代码专题页 | 用户反馈页面截图「已缴纳 0，然后后面是已交税，这个不对吧」，指出应纳税额不为 0、已缴税额为 0 却显示已缴纳；随后确认「按方案 A 改，改完把截图和代码专题页一起做完」 | ① `TaxDeclareMapper.xml` 的 `updateStatus` 改为 `SET status = #{status}, paid_tax = CASE WHEN #{status} = '已缴纳' THEN should_tax ELSE paid_tax END`；② 同步 `需求文档.md`（FR-5.4、业务规则第 4 条、6.1 已修复问题、6.2 第 10 条限制、验收用例、修订记录）与 `架构与数据库文档.md`（路由表、2.6 节 Mapper 说明、第 5 节说明与第 9 条已知问题、修订记录）；③ 以仓库真实源码生成带真实行号的代码截图并制作 4 页答辩代码专题页（`defense-ppt/`，不在本仓库） | ① 对照 `declare_list.html` 操作按钮（待申报→「申报」，已申报→「缴纳」）、`DeclareController.changeStatus`、`TaxDeclareMapper.xml#updateStatus`、`sql/init.sql` 初始数据确认根因：列表按钮只改 `status`，不动 `paid_tax`；② 修改后 `mvn -o -q -DskipTests compile` 编译通过（exit 0）；③ 文档逐处检索同步，无误留的旧 SQL 描述 | 已采纳并提交（`409b740`） | 2026-12-30 本轮对话与提交记录 |

## 关键提示词与生成结果留存

### AI-CD-03（2026-12-29）

**用户提示词（原文）**：

> @Clipboard_Screenshot.png 这个是老师对昨天修改的评语，你现在根据这个评语来进行修改完善

**随提示词提交的教师评语要点（原文摘录）**：

- 文档完整性：
  - 「需求文档.md中第2章用户与角色部分未完整展示，结尾有截断（需求文档.md第2章末尾）。请补充完整角色权限说明，特别是侧边栏菜单控制逻辑。」
  - 「架构与数据库文档.md中第1章系统总体架构部分同样存在截断（架构与数据库文档.md第1.1节末尾）。需补全Controller层描述，建议按实际代码列出6个Controller的职责划分。」
- 代码与文档一致性：
  - 「tax-system/sql/init.sql中缺少tax_type表的建表语句（AI_LOG.md中AI-CD-02记录），但需求文档第1.2节声称已实现税种认定功能。需在init.sql中补充该表结构，或在文档中注明该功能暂未实现。」
  - 「javaee-labs/lab-reservation/README.md描述的8项功能需要与代码实际实现逐项核对。例如健康检查功能（GET /health）需确认在servlet包中是否存在对应实现类（当前文档未展示完整目录结构）。」
- 提交规范：「建议采用“模块: 动作描述”格式，例如“tax: 补充tax_type表初始化脚本”」；「补充关键节点的AI交互截图或日志」。
- 可执行动作：补全两个文档截断部分；对 `init.sql` 与税种认定功能不一致处二选一处理；下次使用 AI 辅助时保留完整提示词和生成结果，追加到 AI_LOG 的「记录明细」表格。

**AI 侧关键设计决策与生成结果**：

1. 不一致问题选择 **方案 1（补充表结构）**：`tax-system/sql/init.sql` 新增 `tax_type` 表，字段与 `TaxType` 实体（`Integer id`、`String typeName`、`String cycle`、`Integer deadlineDay`、`BigDecimal taxRate`、`String remark`）、`TaxTypeMapper.xml` 的列名及 `tax_type_form.html` 表单类型对应：`id INT AUTO_INCREMENT`、`type_name VARCHAR(50) NOT NULL`、`cycle VARCHAR(20)`、`deadline_day INT`、`tax_rate DECIMAL(8,4)`、`remark VARCHAR(500)`；不预置演示税率数据，表初始为空，由税种认定页面维护。
2. `需求文档.md` 第 2 章改为 2.1 角色定义、2.2 侧边栏菜单与角色控制逻辑（逐项列出 8 个菜单链接、可见范围与 `th:if` 条件）、2.3 权限校验三层现状、2.4 会话中的用户相关数据；第 6 节移除已修复的 `tax_type` 条目并注明修复日期。
3. `架构与数据库文档.md` 1.1.1 新增 6 个 Controller 职责划分表（路由前缀、核心职责、依赖 Mapper、主要模板）；同步 `tax_type` 表结构、E-R 图、索引约束、初始化数据、Mapper 说明与已知问题清单。
4. `javaee-labs/lab-reservation/README.md` 补全目录树，并新增「七、功能与代码对照」表，8 项功能逐项对应到实现类/配置；确认 `HealthServlet` 位于 `com.example.servlet` 包并映射 `GET /health`。
5. 本轮改动拆分为多个「模块: 动作描述」格式的提交（`tax: 补充 tax_type 表初始化脚本`、`docs: 补全需求文档角色权限说明并更新税种认定描述`、`docs: 补全架构文档 Controller 职责并同步 tax_type 表结构`、`docs: 补充 lab-reservation 功能与代码对照表`、`docs: 留存本轮 AI 提示词与生成结果至 AI_LOG`）。

### AI-CD-04（2026-12-30）

**用户提示词（原文）**：

> @Clipboard_Screenshot.png 这个是老师的第二次评语，按照要求帮我完成修改，不能虚假编造，不能自我感觉良好，一定要符合我的作业，同时也要严格按照照片里面的要求来完成

**随提示词提交的教师第二次评语要点（原文摘录）**：

- 文档完整性：
  - 「需求文档.md第2章用户与角色部分已补充角色权限说明（需求文档.md第2.1节），但侧边栏菜单控制逻辑仍未具体说明（需求文档.md第2.1节末尾）。需补充说明不同角色登录后侧边栏菜单项的显隐控制逻辑，例如如何通过Thymeleaf的th:if实现。」
  - 「架构与数据库文档.md第1章系统总体架构部分已补充Controller层描述（架构与数据库文档.md第1.1节），但缺少对GlobalModelAdvice具体作用的说明。需补充说明GlobalModelAdvice如何为所有已登录页面统一注入taxpayers下拉数据，包括其实现原理和使用场景。」
- 代码与文档一致性：
  - 「tax-system/sql/init.sql中已补充tax_type表的建表语句（AI_LOG.md中AI-CD-03记录），但需求文档第6节已知问题中未同步更新此变更。需在需求文档.md第6节中移除关于tax_type表缺失的说明，或明确标注该问题已修复。」
  - 「javaee-labs/lab-reservation/README.md描述的8项功能中，健康检查功能（GET /health）的实现类仍未在文档中展示（javaee-labs/lab-reservation/src/main/java/com/example/servlet/HealthCheckServlet.java）。需在README中补充该Servlet的类名和简要说明，或确认该功能是否已移除。」
- 提交规范：提交信息规范比例 0.72，仍存在部分简略提交，建议继续采用「模块: 动作描述」格式；AI 使用记录缺少 2026-11-03 早期提交的对话记录，建议补充早期关键节点的 AI 交互截图或日志。
- 可执行动作：① 补充需求文档侧边栏菜单控制逻辑，提交信息注明 `docs: 补充需求文档菜单控制逻辑`；② 补充架构文档 GlobalModelAdvice 实现原理与使用场景，提交信息注明 `docs: 完善GlobalModelAdvice说明`；③ 健康检查文档二选一：方案 1 在 `lab-reservation/README.md` 补充健康检查 Servlet 类名和说明，方案 2 若功能已移除则删除功能列表第 7 项；④ 在 AI_LOG 中追加早期关键节点的 AI 交互记录，注明具体日期和提交哈希。

**AI 侧关键设计决策与生成结果**：

1. `需求文档.md`：在 2.1 末尾补充侧边栏菜单显隐条件说明；新增 2.2.1 节，摘录 `layout.html` 第 32–44 行侧边栏源码，说明 `th:if="${session.loginUser != null and session.loginUser.role == 'ADMIN'}"` 由 Thymeleaf 服务端求值（条件为 false 时 `<a>` 标签不输出到 HTML），给出 ADMIN 8 项 / USER 7 项的渲染结果对照，并注明 `th:if` 不拦截直接访问 `/user/list` 的现状。
2. `需求文档.md` 第 6 节重构为「6.1 已修复问题（不在下方限制清单内）」表格 +「6.2 当前仍存在的限制」：`tax_type` 表缺少建表脚本标注为已修复（修复日期 2026-12-29，修复提交 `e187447`，`sql/init.sql` 已含 `CREATE TABLE tax_type`），不再列为已知问题。
3. `架构与数据库文档.md` 新增 1.1.2 节：按 `GlobalModelAdvice.java`（23 行）源码说明 `@ControllerAdvice` 全局生效、`@ModelAttribute` 方法在任一 Controller 处理器方法前执行并合并模型属性、`session.getAttribute("loginUser") == null` 直接返回不查询、已登录时调用 `taxpayerMapper.list(null)`（`SELECT * FROM taxpayer ORDER BY id DESC`）注入 `taxpayers`；使用场景为顶栏纳税人下拉（`layout.html`）与申报录入页纳税人下拉（`declare_form.html`）；如实注明 `DeclareController#addPage` 也显式再查一次同名 `taxpayers` 属性（内容一致，后写覆盖前值）、覆盖页面范围、每请求全表查询与不参与权限校验等限制。
4. `javaee-labs/lab-reservation/README.md`：采用方案 1（功能确实存在，未采用方案 2）。功能第 7 项与第七节对照表写入实现类全路径 `src/main/java/com/example/servlet/HealthServlet.java` 与全限定名 `com.example.servlet.HealthServlet`，说明返回 200/503 的 JSON 字段；同时如实注明仓库实际类名为 `HealthServlet.java`，不存在 `HealthCheckServlet.java`（评语中的类名与仓库实际文件不一致）。
5. 2026-11-03 早期 AI 记录：核查仓库全历史文件与本地工程目录后未找到 AI 交互截图或对话导出（详见下方「2026-11-03 早期提交节点核查」），未编造；改为登记 3 个早期提交节点的哈希、日期、提交信息与变更统计。（后续：用户于同日提供 2026-10-27 与 2026-11-03 两张豆包早期对话截图，见 AI-CD-05，已归档至 `ai-log/` 并更新早期节点核查。）
6. 本轮提交全部采用「模块: 动作描述」格式（`docs: 补充需求文档菜单控制逻辑`、`docs: 完善GlobalModelAdvice说明`、`docs: 更新需求文档已知问题中tax_type修复状态`、`lab: 补充HealthServlet文档说明`、`docs: 补充AI_LOG第二次评语记录与早期提交节点核查`）。

### AI-CD-05（2026-12-30）

**用户提示词（原文）**：

> @image#1:Clipboard_Screenshot.png @image#2:Clipboard_Screenshot-1.png 这个可不可以

**两张截图的内容要点（豆包对话，原始截图归档于 `ai-log/`）**：

- `ai-log/2026-11-03_docker-deploy.png`（对话时间 11月3日 17:31）：用户问「还有这些要求正常配置说明，怎么正常部署，怎么拉docker。」；AI 回复「已推送，以下是你要的说明文字：」，给出环境要求（JDK 1.8+、MySQL 8.0、Maven 3.6+、Docker / Docker Compose 可选）、`application.yml` 数据库配置、本地部署 5 步、Docker 部署命令（`mvn clean package` → `docker-compose up -d` → `http://localhost:8080`）、默认账号 `admin/123456`（管理员）与 `zhangsan/123456`（操作员）；随后用户追问「能不能直接打包在项目里面」。
- `ai-log/2026-10-27_ui-layout.png`（对话时间 10月27日 15:42）：用户反馈「能不能把页面改善一下，上面业务办理这里太杂乱了」并附页面截图；AI 回复「修好了，刷新浏览器（Ctrl+F5 强制刷新）就能看到效果」，说明问题原因为样式写在 `<head>` 中、Thymeleaf fragment 只输出 `div` 部分导致样式没带过去，修复后效果为左侧深色渐变菜单（200px 固定）、分组「业务办理 / 系统管理」、顶部白色工具栏（52px 固定）、内容区自动避让侧栏；对话中的 `tax-system.zip` 卡片显示创建时间 10-27 15:33。

**AI 侧处理与生成结果**：

1. 两张截图按原始文件归档至 `ai-log/`，未裁剪、未修改（`md5` 与用户提交的截图一致）。
2. 「记录明细」表新增 AI-CD-00A（2026-10-27 页面布局修复）、AI-CD-00B（2026-11-03 部署说明与 Docker 化）两行，写明日期、AI 输入/产出、核对依据与关联提交。
3. 「2026-11-03 早期提交节点核查」更新为：`8cbc1d8`、`ae47728` 两个节点有截图对应；`dd1b8f6` 的初始实现对话未出现在截图中，仍标注未留存；10-27 布局修复对话发生在首次提交之前，无提交哈希，其结果体现在 `dd1b8f6` 的 `layout.html`。
4. 根目录 `README.md` 目录树补充 `ai-log/` 说明。

### AI-CD-06（2026-12-30）

**用户提示词（原文）**：

> @Clipboard_Screenshot.png 已缴纳0，然后后面是已交税，这个不对吧

> 按方案 A 改，改完把截图和代码专题页一起做完

**问题核查（依据仓库源码）**：

1. `declare_list.html` 操作列：待申报记录点「申报」调用 `/declare/changeStatus?id=..&status=已申报`，已申报记录点「缴纳」调用 `status=已缴纳`。
2. `DeclareController.changeStatus` 调用 `declareMapper.updateStatus(id, status)`；修改前 `TaxDeclareMapper.xml` 的 `updateStatus` 为 `UPDATE tax_declare SET status = #{status} WHERE id = #{id}`，不更新 `paid_tax`。
3. `sql/init.sql` 初始 3 条申报数据本身自洽（12500/12500 已缴纳、30000/0 待申报、2300/0 已申报）；截图中 3 条均已缴纳且已缴税额为 0，是点「申报」「缴纳」推进状态后未回填 `paid_tax` 所致。
4. 连带影响：首页看板 `SUM(paid_tax)`（已缴税额合计）与「已缴纳」条数对不上。

**AI 侧方案与生成结果**：

1. 给出三种处理方案：A 在 `updateStatus` 中状态置「已缴纳」时自动把 `paid_tax` 置为 `should_tax`（推荐，仅改一条 SQL）；B 缴纳时录入实缴金额；C 不改代码、仅演示前修正数据。用户选择方案 A。
2. 修改 `tax-system/src/main/resources/mapper/TaxDeclareMapper.xml` 的 `updateStatus`：

   ```sql
   UPDATE tax_declare
   SET status = #{status},
       paid_tax = CASE WHEN #{status} = '已缴纳' THEN should_tax ELSE paid_tax END
   WHERE id = #{id}
   ```

   提交为 `409b740 fix(tax): 缴纳状态流转时自动按应纳税额回填已缴税额`；修改后执行 `mvn -o -q -DskipTests compile` 编译通过。
3. 保留的未改动部分：`changeStatus` 未增加状态顺序校验；「缴纳」按应纳税额全额入账，不支持录入部分实缴金额；编辑表单中「状态」与「已缴税额」为独立字段。以上已如实写入两份文档的已知限制。

## 2026-11-03 早期提交节点核查（含 2026-10-27 早期对话）

`tax-system` 在 2026-11-03 共有 3 个提交，均为仓库可核验事实（`git show --stat`）；2026-12-30 补充归档了两张豆包早期对话截图（见 AI-CD-00A、AI-CD-00B）。对应情况如下：

| 提交哈希 | 提交时间 | 提交信息 | 变更概要 | AI 交互留存情况 |
| --- | --- | --- | --- | --- |
| `dd1b8f6` | 2026-11-03 17:02:47 +0800 | 简易税务管理Web系统: 登录/纳税人管理/申报录入/查询/权限 | 38 files changed, 1849 insertions(+)：初始 Spring Boot 工程（`pom.xml`、`sql/init.sql`、全部 Java 源码、Mapper XML、Thymeleaf 模板） | 未找到该提交对应的初始开发对话截图；相关的早期交互为 2026-10-27 15:42 的页面布局修复对话（AI-CD-00A，`ai-log/2026-10-27_ui-layout.png`），发生在首次提交之前、无提交哈希，其修改结果（`layout.html` 样式内置于 `shell` 片段）体现在 `dd1b8f6` 中 |
| `8cbc1d8` | 2026-11-03 17:31:29 +0800 | 添加Docker部署配置 | 2 files changed, 22 insertions(+)：`Dockerfile`、`docker-compose.yml` | 有截图：`ai-log/2026-11-03_docker-deploy.png`（豆包对话 11月3日 17:31，AI 给出环境要求、配置说明、本地与 Docker 部署步骤，见 AI-CD-00B），截图时间与提交时间一致 |
| `ae47728` | 2026-11-03 17:33:28 +0800 | 打包jar,支持docker一键部署 | 2 files changed, 2 insertions(+), 1 deletion(-)：`.gitignore`、`target/tax-system-1.0.0.jar` | 同上截图中的用户追问「能不能直接打包在项目里面」；截图止于该提问，未包含其后的 AI 回复；追问后约 2 分钟产生本提交 |

核查范围与结论：

1. 已补充的早期证据（2026-12-30 由用户提供并归档）：`ai-log/2026-10-27_ui-layout.png`（2026-10-27 15:42，页面布局修复）与 `ai-log/2026-11-03_docker-deploy.png`（2026-11-03 17:31，部署说明与 Docker 配置）两张豆包对话截图，均为原始文件，未裁剪、未修改。
2. 此前的仓库核查：仓库全部历史文件（`git log --all --name-only` 去重检查，含已删除文件）中与 AI/对话/截图相关的仅有 `AI_LOG.md` 与 `javaee-labs/` 实验材料（`javaee-labs/screenshots/28_ai_dialog.png` 属于实验四，不属于本次课程设计）；本地工程目录 `C:\Users\ADMIN\Doubao\chats\2026-10-27\new-chat\` 仅有 2026-10-27 的 6 个 Spring Boot 启动日志 `tax-startup*.log` 与 `tax-system.zip`，无 AI 对话导出。两张截图来自用户的豆包聊天记录，2026-12-30 补充归档到 `ai-log/`，不在原仓库历史中。
3. 仍缺的部分（未补写、不编造）：`dd1b8f6` 初始工程（登录/纳税人/申报等业务代码）的 AI 开发对话未出现在截图中；`ae47728` 追问后的 AI 回复未在截图中显示。如后续找到对应截图或导出，继续按同样格式补充。

## 未留存的记录

- 2026-11-03 的 `dd1b8f6`、`8cbc1d8`、`ae47728` 为 `tax-system` 早期实现提交。其中 `8cbc1d8`、`ae47728` 已有早期 AI 交互截图对应（见 AI-CD-00B），2026-10-27 的布局修复对话已归档（见 AI-CD-00A）；`dd1b8f6` 的初始开发对话及 `ae47728` 追问后的 AI 回复未找到留存证据，本日志不虚构补写。
- 本次及后续 AI 辅助记录按要求保留原始提示词与生成结果（见「关键提示词与生成结果留存」）；无法核实的内容继续保持缺省，不做推测。

## 维护约定

1. 每次在本次课程设计中使用 AI 修改代码或文档后，在本表末尾追加一行，写清日期、要求、产出、验证方式与是否采纳。
2. AI 生成内容须经本地编译/运行或逐项对照源码核实后，再提交到仓库。
3. 涉及课程技术基线的变更，须先核对 `pom.xml`、启动日志与实际运行结果再采纳。
