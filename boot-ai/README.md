# 山海相连 · 东西部资源对接系统

本系统基于课堂提供的用户管理工程扩展，用于软件工程实训。资源提供方和需求方可以发布信息、查看匹配结果、发起对接申请，并在审批通过后记录项目进度。

## 项目结构

| 目录 | 内容 |
| --- | --- |
| [前端](../vue-ai/) | Vue 3、TypeScript、Element Plus 与 ECharts |
| [后端](./src/main/) | Spring Boot、MyBatis-Plus 与 JdbcTemplate |
| [数据库脚本](./sql/) | 用户、供需、合作、进度及通知的表结构和演示数据 |

## 本地运行

使用 JDK 17、Maven 3.9、Node.js 22.12 以上和 MySQL 8.0。在本机准备独立空数据库 shanhai（utf8mb4），依次导入 sql/accounts.sql 和 sql/business.sql。为应用创建本地数据库用户并授予该库的 SELECT、INSERT、UPDATE、DELETE 权限。

从仓库根目录在 PowerShell 中执行以下命令。将端口和用户改为自己的 MySQL 配置，密码只在终端输入。

```powershell
cd vue-ai
npm.cmd ci
npm.cmd run build
cd ../boot-ai
$env:DB_PORT='3306'
$env:DB_USER='shanhai'
$env:DB_PASSWORD=[Net.NetworkCredential]::new('',(Read-Host 'MySQL password' -AsSecureString)).Password
mvn.cmd clean package
java -jar target/boot.jar
```

浏览器打开 http://127.0.0.1:8096/ 。开发时可在 vue-ai 目录另行运行 npm run dev，通过 5186 端口访问。后端运行目录的 uploads 保存上传图片。

## 演示账号与操作流程

| 角色 | 用户名 |
| --- | --- |
| 管理员 | `admin` |
| 资源提供方 | `supply01` |
| 资源需求方 | `demand01` |

演示密码统一为 `Demo@2026`。初始化数据均为虚构示例，仅供本机使用，请勿直接部署到公网。

用两个独立浏览器会话分别登录需求方和供应方。需求方在供需匹配中选择“华东门店采购红富士苹果”，向“阿克苏冰糖心苹果”发起申请。双方可以在对接意向中记录沟通，由接收人审批。同意后项目自动进入项目跟踪，双方可以更新进度、确认完成并查看消息。机构名录按已有发布的账号汇总，点选条目可回看供需详情。

## 匹配规则

类别相同得 50 分，地区相同得 20 分。关键词得分为命中的需求关键词数除以需求关键词总数，再乘以 30 并四舍五入。关键词按去重后的数量计算。

例如，需求方填写两个关键词，供应信息命中其中一个，类别和地区均相同，则得分为 50 + 15 + 20 = 85 分。数量及交付条件由双方自行核实。
