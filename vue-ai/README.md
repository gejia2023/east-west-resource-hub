# 山海相连 · 东西部资源对接系统前端

前端使用 Vue 3 和 TypeScript 开发，采用 Element Plus 构建表单和列表，使用 ECharts 展示供需趋势与分类分布。

## 本地启动

准备 Node.js 22.12 或更高版本及 npm。先按[后端运行说明](../boot-ai/README.md)初始化数据库并启动服务，再从仓库根目录执行以下命令。

```sh
cd vue-ai
npm ci
npm run dev
```

打开 [本地开发页面](http://127.0.0.1:5186/)。开发服务器将 `/api` 请求转发到 `http://127.0.0.1:8096`。如果后端使用其他端口，请同步修改 [vite.config.ts](./vite.config.ts) 中的代理地址并重启开发服务器。

## 页面与源文件

| 页面 | 路由 | 组件 |
| --- | --- | --- |
| 登录与三步注册 | `/`、`/register` | [login.vue](./src/views/login.vue) |
| 工作台与数据统计 | `/home`、`/home/stats` | [overview.vue](./src/views/overview.vue) |
| 资源、需求与供需匹配 | `/home/resource`、`/home/demand`、`/home/match` | [market.vue](./src/views/market.vue) |
| 对接意向与项目跟踪 | `/home/cooperation`、`/home/project` | [cooperation.vue](./src/views/cooperation.vue) |
| 机构名录 | `/home/org` | [org.vue](./src/views/org.vue) |
| 消息中心 | `/home/messages` | [messages.vue](./src/views/messages.vue) |
| 用户管理 | `/home/user` | [user.vue](./src/views/user.vue) |
| 个人中心 | `/home/profile` | [profile.vue](./src/views/profile.vue) |

[路由配置](./src/main.ts)负责页面导航和登录检查。用户管理仅向管理员开放。[请求模块](./src/api.ts)统一处理接口响应和会话过期。

## 双账号联调

使用普通窗口和无痕窗口分别登录需求方与供应方，避免两个标签页共享登录状态。演示账号见[后端说明](../boot-ai/README.md)。

1. 需求方在供需匹配中选择一条需求，查看候选资源的得分和匹配理由，提交合作申请。
2. 供应方打开对接意向，记录沟通内容并同意申请。
3. 双方进入项目跟踪，更新进度或确认完成。另一方可从消息中心打开对应合作单。

## 构建与预览

在本目录运行 `npm run build`，先执行 TypeScript 类型检查，再由 Vite 将静态文件输出到 `dist/`。打包完整应用时，先构建前端，再在后端目录运行 `mvn clean package`。

单独预览构建结果时，先停止开发服务器，再运行 `npm run preview`。两者都使用 5186 端口，端口被占用时不会自动切换。
