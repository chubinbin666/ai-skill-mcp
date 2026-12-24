# Hive Data Agent MCP — 实战记录（脱敏版）

## 项目目标
在 Windows 本机运行 MCP Server，通过 Python 数据访问层连接一个经授权的 Hive/Kyuubi 服务，并让 ChatGPT 桌面客户端通过 STDIO 调用数据库工具。

## 本次验证过的链路
ChatGPT Desktop → MCP（STDIO）→ Python MCP Server → PyHive/Thrift → Kyuubi/Hive → 结构化查询结果。

## 工具清单
本次客户端识别到 4 个工具：
- hive_query：执行 SQL
- hive_describe：查看表结构
- hive_show_tables：查看数据表
- hive_export_excel：导出查询结果

说明：本次端到端实际验证的是 hive_query 的 SELECT 1 测试；其他工具被发现不等于其功能均已独立验收。

## 本次客户端配置要点
- 类型：STDIO
- command：使用安装了项目依赖的 Python 虚拟环境解释器
- args：MCP Server 入口脚本路径
- env：显式传入数据源配置路径，以及客户端运行时需要的用户主目录环境变量
- working directory：MCP 项目根目录

所有路径均应在目标电脑重新确认，不能照搬其他电脑的绝对路径。连接文件必须留在本机安全位置。

## 验收证据
执行 SQL：
`SELECT 1 AS test_result;`

返回：
- columns：[`test_result`]
- rows：[[1]]
- row_count：1
- truncated：false
- database：`default`
- sql_validated：true

这证明当时的 MCP 工具调用、配置读取、Hive 查询和结果返回链路成功。它不证明所有业务表均有权限，也不证明所有工具均通过验收。

## 当前资料边界
本记录只保存通用架构、配置方法和脱敏验收结果。当前对话没有提供可核验的完整本地 MCP 源代码文件，因此这里不伪造或重建原项目代码。后续应从本机项目中筛选可公开、已获授权的通用代码，再单独提交。

## 安全注意
本仓库为 Public。禁止提交公司主机名、端口、账号、密码、Token、连接 JSON、内部 SQL、业务数据、内部表结构或未经授权的公司代码。公开前先做秘密扫描和人工审查。
