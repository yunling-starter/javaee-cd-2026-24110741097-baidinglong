# AI 使用记录（AI LOG）

| 项目 | 内容 |
| --- | --- |
| 课程 | Java EE 课程设计 |
| 姓名 / 学号 / 班级 | 柏丁龙 / 24110741097 / 24 软工 2 班 |
| 仓库 | <https://github.com/yunling-starter/javaee-cd-2024-24110741097-baidinglong> |

## 记录原则

1. 本日志只记录仓库内**可核验**的 AI 使用事实，每条注明来源文件或截图；没有证据的提示词、对话轮次、模型版本一律不补写。
2. 仓库内已留存的 AI 使用材料集中在 `javaee-labs/` 八次实验部分；`tax-system/`（期末大作业）在仓库中没有历史 AI 对话导出。
3. 实验四报告原文说明：「完整对话没有导出，只保留了工作界面截图（图 4-1）。下表按实际产出整理，每一项都能在仓库提交与截图中复核。」

## 使用的 AI 工具

- 工具：本机安装的 **DeepSeek Harness**（AI 编程助手）。
- 来源：`javaee-labs/reports/JavaEE8实验四报告_AI辅助与选题MVP_柏丁龙.docx`「二、AI 助手与使用方式」；对应截图为 `javaee-labs/screenshots/28_ai_dialog.png`（界面左上角为 `deepseek HARNESS`，会话标题为「完成8个 Java EE实验报告」）。
- 使用原则（摘自实验四报告）：只让 AI 做「有明确验收标准的小块」，例如生成一个 DAO 方法、解释一段异常、给出部署命令；AI 的输出必须经过人工阅读、编译与运行验证后才能进入仓库。

## 记录明细

| 编号 | 日期 | 阶段 / 场景 | 给 AI 的要求（输入） | AI 产出 | 核对与验证 | 是否采纳 | 来源 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AI-01 | 2026-12-02（报告日期） | 实验四：实验项目 `lab-reservation` 业务代码改造 | 「按 JavaEE8/javax + Tomcat9 基线，把设备预约系统改为 JSTL + 事务版，增加取消预约与 /health」 | DAO / Service / Servlet / JSP 补丁，`db.properties`、`init.sql` | 全仓库 `grep jakarta` 为 0；`pom` 仅新增 JSTL 1.2；JDK 8 编译、部署 8081 后逐页操作（对应源码见 `javaee-labs/lab-reservation/`，提交见 2026-12-02 的 `feat/refactor` 系列） | 核对通过后采纳 | 实验四报告「三、AI 使用记录」表 |
| AI-02 | 2026-12-02（报告日期） | 实验四：文档与部署脚本 | 「写 README 与 DEPLOY.md，给出 WAR 部署、验证与故障排查命令」 | 部署步骤、验证命令、常见问题 | 按文档在本机复跑：`/health` 返回 `db=up`，cloudflared 隧道可访问（对应 `javaee-labs/lab-reservation/README.md`、`DEPLOY.md`） | 核对通过后采纳 | 实验四报告「三、AI 使用记录」表 |
| AI-03 | 2026-12-02（报告日期） | 实验四：基线合规核对 | AI 生成的代码与依赖需按课程基线检查 | （对 AI 产出的检查项）servlet-api 范围为 provided、Tomcat 9.0.122、无 Spring Boot 3、新增依赖仅 jstl 1.2 与 mysql-connector-j 8.0.33 | `grep -r "jakarta\." src` 命中 0 处；`pom.xml` 核对；`catalina` 启动日志显示 `Apache Tomcat/9.0.122` | 全部通过后才允许入库 | 实验四报告「四、基线核对」表 |
| AI-04 | 2026-12-02（报告日期） | 实验八：AI 使用总结中提及的问题排查 | 环境/工具异常排查（报告中列举：`mojo platform_channel.cc` 崩溃、`npm.ps1` 被 `PSSecurityException` 拦住） | 给出排查方向 | 报告原文：「方向只是方向，最后还得翻日志、查文档才能确认」 | 作为排查线索参考 | 实验八报告「四、AI 使用总结」 |
| AI-05 | 未标注具体日期（截图显示会话时长 15 分钟） | 八次实验报告整理 | 完成 8 个 Java EE 实验报告（由截图会话标题可见） | 8 份实验报告（docx）及配套截图整理 | 截图显示助手执行了命令、读取截图、生成报告文档等操作 | 产出已提交至 `javaee-labs/reports/` | `javaee-labs/screenshots/28_ai_dialog.png`；`javaee-labs/reports/` |
| AI-06 | 2026-12-28 | 课程设计文档补齐（本次） | 按任课教师要求核对仓库并补齐缺失的 AI LOG、需求文档、架构与数据库文档 | `需求文档.md`、`架构与数据库文档.md`、`AI_LOG.md` 三份文档 | 文档内容仅依据仓库内源码、`sql/init.sql`、配置文件、实验报告与截图整理；不修改业务代码；文档中列出的已知限制（如 `tax_type` 表缺建表语句）均为源码核对结果 | 已起草，待本人复核后随提交推送 | 2026-12-28 的仓库核对记录与提交 |

## 未记录或无法核实的事项

- 实验四报告明确写明：完整对话没有导出，仅保留工作界面截图（`28_ai_dialog.png`）。
- 仓库中没有 `tax-system/`（期末大作业）的历史 AI 对话或提示词记录，本日志不虚构该部分内容。
- 实验报告中 AI 的具体模型名称、参数、对话轮数未在仓库材料中记载，本日志不做推测。

## 后续维护约定

1. 每次使用 AI 修改代码或文档后，在本表末尾追加一行，写清日期、要求、产出、验证方式与是否采纳。
2. AI 生成内容必须先经过本地编译/运行或逐项对照源码核实后，再提交到仓库。
3. 涉及课程技术基线的变更（如 JavaEE8 / `javax.*` / Tomcat 9 / MySQL 8），须先核对 `pom.xml` 与启动日志再采纳。
