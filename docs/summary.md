# 项目技术架构与知识点总结

本篇文档总结了关于本项目（Next.js + Supabase）技术架构、认证机制以及部署方案的核心知识点，旨在帮助开发者理解全栈开发模式并为后续复习提供参考。

---

## 一、 身份验证机制 (Authentication)

### 1. JWT (JSON Web Token)
- **定义**：一种自包含的令牌，由 Supabase 签发，包含用户信息和权限。
- **存储**：在本项目中，JWT 存储在浏览器的 **Cookies** 中，而非 `localStorage`。
- **作用**：它是前后端通信的信任凭证。每当请求发起，JWT 会自动传递，用于数据库的 **RLS（行级安全）** 校验。

### 2. Cookies vs localStorage
- **Cookies (本项目使用)**：
    - **自动发送**：浏览器在每个 HTTP 请求中会自动携带。
    - **支持 SSR**：Next.js 服务端在渲染 HTML 前就能读取用户信息，避免页面闪烁。
    - **安全性**：支持 `HttpOnly` 标志，防止 JavaScript 脚本偷取令牌。
- **localStorage**：
    - **纯前端**：服务端无法读取，导致 SEO 不友好且首屏加载状态不一致。

---

## 二、 后端操作 Cookies 的原理
- **Set-Cookie**：后端通过 HTTP 响应头通知浏览器存储数据。
- **读取**：后端通过 HTTP 请求头获取浏览器自动发送的数据。
- **Next.js 实现**：
    - `server.ts` 使用 `next/headers` 提供的 `cookies()` 方法。
    - `middleware.ts` 可以在请求中间环节刷新令牌并同步到响应。

---

## 三、 全栈架构 (Architecture)

### 1. 技术栈构成
- **核心：** Next.js 16 (React 19, TSX)
- **样式：** Tailwind CSS 4
- **后端云 (BaaS)：** Supabase (PostgreSQL, Auth, Storage)

### 2. 概念对标 (与 Spring MVC)
| Spring 概念 | Next.js 对应位置 |
| :--- | :--- |
| **Controller** | `src/app/api/.../route.ts` 或 **Server Actions** |
| **Service** | `src/services/` (推荐手动创建) 或逻辑封装 |
| **Entity/DAO** | `src/lib/types/` + **Supabase SDK** 直接操作 |
| **Interceptor** | `src/middleware.ts` (全局拦截器) |

---

## 四、 部署方案 (Deployment)

### 1. 公有云部署
- 默认使用 Vercel (Next.js) + Supabase Cloud。

### 2. 局域网/内网部署 (私有化)
- **Next.js**：设置 `output: 'standalone'`，打包为 Node.js 应用运行。
- **Supabase**：使用官方 **Docker** 镜像进行私有化部署。
    - 底层仍然是原生的 **PostgreSQL** 数据库。
    - **断网环境**：必须改为 **“账号+密码”** 登录，并关闭邮件激活功能。

---

## 五、 项目结构最佳实践
```text
src/
├── app/          # 路由、页面与 Server Actions (控制器层)
├── components/   # UI 组件 (视图层)
├── services/     # 核心业务代码 (逻辑层)
├── lib/          # 配置与基础设施 (Supabase, Utils)
└── types/        # TypeScript 接口定义 (模型层)
```

---

## 六、 流行趋势对比：Next.js vs Nuxt.js
- **Next.js (本项目)**：基于 React。全球首选，生态庞大，就业机会多。风格更趋向于“显式声明”，适合严谨的大型项目。
- **Nuxt.js**：基于 Vue 3。开发体验（DX）极佳，支持“自动导入”。在国内 Vue 生态中极其流行。

---

> [!TIP]
> **复习建议：**
> 1. 重点查看 `web/src/lib/supabase/server.ts` 理解服务端客户端的创建。
> 2. 阅读 `web/src/app/auth/callback/route.ts` 理解 OAuth 回调逻辑。
> 3. 理解为何在断网环境下 OAuth 失效，必须依赖数据库内部的 Auth 系统。
