# Copilot / AI Agent Instructions for xzs-admin (中 / EN)

Purpose: give immediate, actionable context so an AI coding agent can be productive in this Vue admin repo.

项目类型 / Project type
- Vue 2.7 单页管理后台，使用 `element-ui`、`vue-router`、`vuex`（模块自动注册）、`axios` 做 HTTP 请求。

Key scripts / 关键脚本 (在仓库根目录运行)
- `npm run serve` — 启动开发服务器（使用 `--mode dev`）；开发服务器将 `/api` 代理到 `http://localhost:8000`（见 `vue.config.js`）。
- `npm run build[:dev|:test|:pre|:prod]` — 按 mode 打包，输出目录为 `admin`（由 `vue.config.js` 的 `outputDir` 控制）。
- `npm run lint` — 运行 ESLint。Husky + lint-staged 在 pre-commit 时会对 `src/` 下的 `.js`/`.vue` 文件自动修复并暂存。

Build & env notes / 构建与环境说明
- API 根地址由 `process.env.VUE_APP_URL` 控制（参见 `src/utils/request.js`）。本地开发若不设置该环境变量，`vue.config.js` 的 dev server proxy 会把 `/api` 转发到 `http://localhost:8000`。
- 仓库包含 `.env`, `.env.dev`, `.env.test`, `.env.pre`, `.env.prod`；不同 `npm run build`/`serve` 时会加载对应的环境文件。
- 输出：`vue.config.js` 设置 `outputDir: 'admin'`，静态资源目录 `assetsDir: 'static'`。

Where to look / 常用位置与约定
- 路由: `src/router.js` — 路由使用懒加载 `() => import('...')`，并依赖 `meta` 字段（`title`, `noCache`, `activeMenu`, `hidden`）控制页面标题、菜单高亮和缓存行为。`src/main.js` 会在导航时把 `meta.title` 赋给 `document.title`。
- Vuex: `src/store/index.js` 使用 `require.context('./modules', true, /\.js$/)` 自动注册 `src/store/modules` 下的模块。新增模块只需添加文件并导出 `default` 对象。
- API: `src/api/*.js` 导出针对后端接口的包装函数（例如 `src/api/login.js`），这些函数调用 `src/utils/request.js` 中的 `post` / `postWithLoadTip` 等。
- HTTP 层: `src/utils/request.js` 统一封装 axios。注意它在 UI 层有副作用（loading、`vue.prototype.$message`、在 401/502 时跳转 `/login`）。

Conventions / 重要约定（修改前请检查相关代码）
- 路由 `meta.title` 驱动页面 title；`meta.activeMenu` 用于隐藏编辑页面时仍高亮父菜单。
- 全站使用懒加载路由组件（`() => import(...)`），视图文件放 `src/views/...`。
- API 调用返回值对调用方是 `res.data`（`request` 会根据后端返回的 `code` 做分支处理并最终返回 `res.data` 或 reject）。调用代码通常期望 `{ code: number, data: ... }`。
- 每次导航 `src/main.js` 会执行 `store.commit('router/initRoutes')`，修改该 mutation 会影响侧边栏/路由相关 UI。
- `src/icons` 使用 `svg-sprite-loader`（在 `vue.config.js` 的 `chainWebpack` 中配置），SVG 名称应保持唯一。

Examples / 示例片段
- 调用登录 API:
```js
import login from '@/api/login'
login.login({ username, password }).then(res => {
  // res 为后端返回的对象，形如 { code, data }
})
```

- 新增路由示例 (在 `src/router.js` 中遵循现有结构):
```js
{
  path: '/example',
  component: Layout,
  children: [
    { path: 'list', component: () => import('@/views/example/list'), meta: { title: '示例' } }
  ]
}
```

- 新增 Vuex 模块示例 (放 `src/store/modules/myModule.js` 即可自动注册):
```js
export default {
  namespaced: true,
  state: {},
  mutations: {},
  actions: {}
}
```

Linting & commit hooks / 提交钩子
- Husky 在 `pre-commit` 中运行 `lint-staged`，它会对 `src/**/*.{js,vue}` 执行 `eslint --fix` 并 `git add`。

CI / Docker 示例（可直接复用）
- GitHub Actions（简单构建并产物上传示例）:
```yaml
name: Build Admin
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Use Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '16'
      - name: Install
        run: npm ci
      - name: Build (set VUE_APP_URL)
        env:
          VUE_APP_URL: 'https://api.example.com'
        run: npm run build:prod
      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: admin-dist
          path: admin
```

- Dockerfile (将打包后的 `admin` 目录用 nginx 托管)：
```dockerfile
FROM nginx:stable-alpine
COPY admin /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
```

PowerShell / 本地运行示例（Windows PowerShell）
- 启动开发服务器（开发代理将 `/api` 转发到 `http://localhost:8000`）:
```powershell
npm run serve
```
- 在单次命令中设置 `VUE_APP_URL` 并构建（适用于 CI 或临时覆盖）:
```powershell
$env:VUE_APP_URL = 'http://localhost:8000'; npm run build:dev
```

Common pitfalls / 常见陷阱
- 不要随意更改 `src/utils/request.js` 的错误分支和返回值格式；调用方依赖 `res.data` 的 `code` 字段流控制。
- dev 环境依赖 `vue.config.js` 的 proxy；在 CI/生产必须显式设置 `VUE_APP_URL`。
- 路由 `meta` 字段被多个组件（Sidebar、Breadcrumb、TagsView）消费，修改需同时检查这些组件。

Where to find things quickly / 快速定位
- 入口：`src/main.js`
- 路由：`src/router.js`
- Vuex 模块：`src/store/modules/*`（自动注册）
- API wrappers：`src/api/*.js`
- Axios 层：`src/utils/request.js`
- 构建配置：`vue.config.js` 与 `.env*` 文件

If anything here looks incomplete or you want examples expanded (tests, specific API shapes, or CI instructions), tell me which area to expand and I will iterate.
