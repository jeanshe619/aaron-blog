# 个人博客 — 完整设计规范

**日期：** 2026-06-08  
**状态：** 设计完成，待评审

---

## 1. 项目概述

### 1.1 目标定位

| 优先级 | 目标 | 说明 |
|--------|------|------|
| P0 | 个人品牌展示 | 给潜在雇主/客户展示能力和作品，偏向专业展示 |
| P1 | 个人表达 & 记录 | 偶尔写文章、记录思考 |
| P2 | 产品推广 & 获客 | 博客为壳，核心是漏斗，导向自己的产品 |

核心：个人展示窗口，让其他人看到你做的产品，也能推广你的产品。

### 1.2 视觉人格

**克制专业（Restrained Professional）** — 大量留白、深色文字、极简布局，像 Linear / Stripe 那种安静但很贵的质感。细节参考 YYsuni (yysuni.com) 的博客交互语言。

- 配色：黑白灰为主色调，点缀色为翡翠绿（#3a6b4a），仅在交互态出现
- 排版：系统字体栈，letter-spacing: -0.3-0px，行高 1.5-1.7
- 圆角：4-6px（按钮、输入框），8-10px（卡片）
- 动效：Framer Motion 微动效，100-200ms 过渡，入场淡入 + 缩放

---

## 2. 网站架构

### 2.1 页面地图

```
站内导航（五入口）

├── 🏠 /                  首页 — Hero + 精选产品 + 最新文章 + 精选推荐
├── 💼 /products          作品页 — 产品网格 + hover 翡翠绿展开详情
├── 📝 /blog              博客列表 — 时间线分组 + 四区标签导航 + 搜索
│   ├── /blog/tag/:tag    标签筛选页
│   └── /blog/:slug       文章详情页
├── 🔗 /recommends        推荐页 — 精选工具/网站/资源 + 分类筛选 + 即时搜索
└── 👤 /about             关于页 — 详细个人介绍 + 联系表单

独立入口：

🔒 /admin               管理后台（不在主导航中显示）
    ├── /admin/products  产品管理
    ├── /admin/blog      文章管理
    └── /admin/messages  留言管理
```

### 2.2 导航栏

Logo（Aaron Chen）左侧，五个导航项右侧。当前激活项深色加粗，其余灰色。页面切换时平滑过渡。

### 2.3 路由实现

| 前端路由 | 后端 API | 数据来源 |
|----------|----------|----------|
| `/` | `GET /api/products?featured=3` + `GET /api/blogs?limit=3` | CMS |
| `/products` | `GET /api/products` | CMS |
| `/blog` | `GET /api/blogs` | CMS |
| `/blog/tag/:tag` | `GET /api/blogs?tag=:tag` | CMS |
| `/blog/:slug` | `GET /api/blogs/:slug` | CMS |
| `/recommends` | `GET /api/recommends` | CMS |
| `/about` | 静态内容 + `POST /api/contact` | CMS + 表单 |

---

## 3. 页面详细设计

### 3.1 首页 `/`

**布局（从上到下）：**

1. **Hero 区**
   - 个人标题（H1）：如「构建有长期价值的产品与工具」
   - 副标题（20-40字个人简介）
   - 两个 CTA 按钮：主按钮「查看作品」（黑底白字）→ /products，次按钮「联系我」（白底黑字边框）→ /about#contact
   - 背景纯白，大量留白

2. **精选产品区**
   - 标题：「精选作品」
   - 3 列产品卡片网格（桌面），移动端 1 列
   - 每张卡片：图标 + 名称 + 一句话描述
   - 交互：hover 放大 1.03x + 背景变翡翠绿 + 浮层展示更多详情（含完整描述和外链）
   - 默认：第一张卡片翡翠绿底，其余淡绿底

3. **最新文章区**
   - 标题：「最新文章」
   - 3 条最近文章，时间线横排样式：日期 · 圆点 · 标题 · 标签
   - 底部链接：「查看全部文章 →」→ /blog

4. **精选推荐区**
   - 标题：「推荐工具」
   - 4 个推荐卡片（2x2 网格）
   - 底部链接：「查看全部推荐 →」→ /recommends

**异常状态：**
- 没有产品时：「暂无作品，敬请期待」
- 没有文章时：「还没有文章，开始写第一篇吧」
- 加载失败：骨架屏（灰色占位块）3 秒后显示「加载失败，请刷新重试」

### 3.2 作品页 `/products`

**布局：**

- 页面标题 + 简短描述
- 3 列产品卡片网格（桌面），2 列（平板），1 列（移动）
- 卡片默认状态：淡绿底（#e8f5e9），细边框
- hover 状态：卡片 scale(1.03)，背景变翡翠绿（#3a6b4a），文字白色，浮层展开详情
- 浮层内容：完整描述 + 技术栈标签 + 产品链接按钮 + 状态标签（已上线/开发中）
- 移出鼠标后浮层消失，卡片恢复淡绿

**空状态：**
- 「作品正在准备中，敬请期待」居中显示
- 管理员可在后台添加产品

### 3.3 博客列表页 `/blog`

参考 YYsuni 博客的交互语言，融合四区标签系统。

**布局：**

1. **页面标题 + 搜索 + 分组切换器**
   - 搜索框：输入即搜（客户端过滤），匹配标题和标签
   - 分组切换：年 / 月 / 标签 三个 pill 按钮，默认「年」

2. **顶部标签筛选条**
   - 横向 pill 按钮，默认「全部」高亮
   - 点击标签 → 跳转 /blog/tag/:tag

3. **三栏布局**
   - 左栏（170px）：热门标签列表，按文章数降序 + 计数
   - 中栏：时间线分组列表
   - 右栏（170px）：标签云

4. **时间线列表**
   - 按年/月分组，每组显示：年份标题 · 灰色圆点 · 文章计数
   - 每行文章：`MM-DD | ● | 标题 | #标签1 #标签2`
   - hover 行：圆点纵向拉长（5px→16px），标题右移 8px + 变色，背景微亮

5. **底部标签条**
   - 与顶部同步，滚动到底部时提供导航出口

**搜索行为：**
- 输入即搜，过滤文章标题和标签
- 搜索结果替换当前列表显示
- 空结果：「未找到匹配文章」

**标签同步规则：**
- 四个标签区域（顶部/底部/左栏/右栏）共享同一选中状态
- 由 URL `/blog/tag/:tag` 驱动
- 点击任意标签 → 跳转 /blog/tag/:tag，所有区域同步高亮

### 3.4 标签筛选页 `/blog/tag/:tag`

**布局：** 与 /blog 相同，差异：
- 页面标题：「#FastAPI」（含文章计数「6 篇文章」）
- 当前标签在所有四个区域反色高亮
- 博客列表仅显示该标签的文章
- 顶部 pill 栏中当前标签高亮为黑底白字

### 3.5 文章详情页 `/blog/:slug`

**布局：**

- 返回链接：「← 返回博客」
- 文章标题（H1）
- 元数据行：发布日期 + 标签列表（可点击跳转 /blog/tag/:tag）
- Markdown 渲染的正文（代码高亮、图片、链接）
- 底部标签列表 + 下一篇/上一篇导航

**异常状态：**
- 文章不存在 → 404 页面，含「返回博客」链接

### 3.6 推荐页 `/recommends`

**布局：**

1. **页面标题 + 搜索 + 分类**
   - 标题：「推荐」
   - 搜索框：⌘K 聚焦，输入即搜（客户端模糊匹配名称+描述）
   - 分类 pill：全部 / 开发工具 / 设计资源 / 效率工具 / 学习资源

2. **筛选状态条**
   - 显示当前筛选条件：「筛选『开发工具』· 搜索『ray』· N 个结果」
   - 「✕ 清除」按钮

3. **推荐卡片网格**
   - 桌面 2 列，移动 1 列
   - 卡片：图标 + 名称 + 描述 + 分类标签 + 外链
   - hover：微放大 + 边框变色（统一卡片语言）
   - 搜索不匹配的卡片：opacity: 0.25 淡化，保留占位

4. **底部分类条**（与顶部同步）

**驱动逻辑：**
- 搜索 + 分类联动：两个条件取交集
- URL 携带 hash：#开发工具 直接定位分类

**空结果：**
- 全部卡片淡化 + 居中提示「未找到匹配的工具，试试其他关键词」

### 3.7 关于页 `/about`

**布局：**

- 个人介绍区（头像 + 详细自我介绍，Markdown 渲染）
- 社交媒体链接（图标 + 链接）
- 联系表单区：

| 字段 | 类型 | 必填 | 校验 |
|------|------|------|------|
| 姓名 | text | ✅ | 2-50 字符 |
| 邮箱 | email | ✅ | 正则校验邮箱格式 |
| 留言 | textarea | ✅ | 1-500 字符，不可空白 |

- 提交按钮 + 状态反馈（成功/失败）

**提交流程：**
1. 前端校验 → 字段高亮红色提示
2. POST /api/contact → 后端存入 SQLite + SMTP 发邮件
3. 成功 → 绿色提示「提交成功，我会尽快回复」+ 表单清空
4. 网络失败 → 红色提示「发送失败，请稍后重试」+ 保留已填内容

---

## 4. 交互设计规范

### 4.1 产品卡片 hover 交互

- 默认：淡绿底（#e8f5e9）+ 细边框
- hover：`transform: scale(1.03)` 200ms ease + 背景过渡到翡翠绿（#3a6b4a）+ 文字变白 + 浮层弹出
- 浮层：卡片下方展开，含完整描述、标签、产品链接
- 离开 hover：浮层消失，恢复淡绿底
- 当前 hover 卡片翡翠绿，其它卡片保持淡绿
- **首屏默认：** 第一个产品卡片初始即为翡翠绿，引导用户发现 hover 交互

### 4.2 博客时间线 hover

- 默认：标题黑色，左侧圆点 5px 灰色
- hover：标题右移 8px + 变色，圆点纵向拉长至 16px + 变色，行背景微亮
- 过渡：200ms ease

### 4.3 推荐卡片 hover

- hover：`transform: scale(1.02)` + 边框色加深 + 阴影微升
- 过渡：150ms ease

### 4.4 全局动效体系

- **页面入场：** Framer Motion `opacity: 0 → 1` + `scale: 0.96 → 1`，250ms
- **列表项入场：** 逐项 stagger，每项延迟 50ms
- **按钮 hover：** `whileHover: scale(1.05)`，100ms
- **路由切换：** 淡入淡出，200ms
- **错误抖动：** 表单校验失败时输入框抖动（translateX ±4px）

### 4.5 统一卡片语言

所有内容模块（产品卡片、博客行、推荐卡片、管理面板卡片）共享：
- 白色/近白色背景
- 微圆角（4-8px）
- 细边框（1px solid #eee / #e5e5e5）
- 紧凑留白（padding: 16-24px）
- hover 时边框加深 + 微缩放

---

## 5. 管理后台 `/admin`

### 5.1 认证

- 访问 /admin → 未登录跳转登录页
- 用户名 + 密码 → POST /api/auth/login → 签发 JWT（7 天有效期）
- JWT 存储在 httpOnly Cookie 中
- Token 过期 → 自动跳回登录页
- 环境变量（.env）存储管理员凭据

### 5.2 产品管理 `/admin/products`

- 产品列表（表格或卡片列表）
- 新增按钮 → 对话框：名称 / 描述 / 链接 / 图标选择 / 状态（已上线/开发中/内测中）
- 编辑：点击产品 → 弹出编辑对话框
- 删除：确认后删除
- 排序：拖拽排序（可选）

### 5.3 文章管理 `/admin/blog`

- 文章列表（按时间倒序）
- 新建按钮 → 编辑页：
  - 标题输入
  - Markdown 编辑器（左侧编辑，右侧实时预览）
  - 标签输入（支持多个标签）
  - 发布/存草稿状态切换
- 编辑：点击文章进入编辑页
- 删除：确认删除

### 5.4 留言管理 `/admin/messages`

- 留言列表（按时间倒序）
- 每条显示：姓名 / 邮箱 / 留言内容 / 时间 / 状态
- 操作：标记已读 / 删除
- 新留言到达时：后端自动发邮件通知管理员

### 5.5 推荐管理 `/admin/recommends`

- 推荐列表
- 新增/编辑：名称 / 描述 / 链接 / 分类 / 图标
- 删除：确认删除

---

## 6. 数据模型

### 6.1 SQLite 表结构

```sql
-- 管理员
CREATE TABLE admin (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    created_at TEXT DEFAULT (datetime('now'))
);

-- 产品
CREATE TABLE products (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    description TEXT NOT NULL,
    full_description TEXT,
    url TEXT,
    icon TEXT,  -- emoji 字符或图片 URL
    status TEXT DEFAULT 'dev',  -- live, beta, dev
    sort_order INTEGER DEFAULT 0,
    created_at TEXT DEFAULT (datetime('now')),
    updated_at TEXT DEFAULT (datetime('now'))
);

-- 博客文章
CREATE TABLE blogs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    content TEXT NOT NULL,
    tags TEXT,  -- JSON array: ["FastAPI", "React"]
    status TEXT DEFAULT 'draft',  -- draft, published
    created_at TEXT DEFAULT (datetime('now')),
    updated_at TEXT DEFAULT (datetime('now'))
);

-- 推荐
CREATE TABLE recommends (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    description TEXT NOT NULL,
    url TEXT NOT NULL,
    category TEXT NOT NULL,
    icon TEXT,  -- emoji 字符或图片 URL
    sort_order INTEGER DEFAULT 0,
    created_at TEXT DEFAULT (datetime('now'))
);

-- 联系留言
CREATE TABLE messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT NOT NULL,
    content TEXT NOT NULL,
    is_read INTEGER DEFAULT 0,
    created_at TEXT DEFAULT (datetime('now'))
);
```

---

## 7. 后端 API 设计

### 7.1 公开 API

| Method | Path | 说明 |
|--------|------|------|
| GET | /api/products | 产品列表（?featured=n 可取前 n 个） |
| GET | /api/blogs | 博客列表（?tag=X&search=X&status=published） |
| GET | /api/blogs/:slug | 博客详情 |
| GET | /api/blogs/tags | 所有标签列表（含文章计数） |
| GET | /api/recommends | 推荐列表（?category=X&search=X） |
| POST | /api/contact | 提交联系表单 |

### 7.2 认证 API

| Method | Path | 说明 |
|--------|------|------|
| POST | /api/auth/login | 登录，返回 JWT Cookie |
| POST | /api/auth/logout | 登出，清除 Cookie |
| GET | /api/auth/me | 验证当前登录状态 |

### 7.3 管理 API（需 JWT）

| Method | Path | 说明 |
|--------|------|------|
| GET/POST | /api/admin/products | 产品列表 / 新增 |
| PUT/DELETE | /api/admin/products/:id | 更新 / 删除产品 |
| GET/POST | /api/admin/blogs | 文章列表 / 新建 |
| PUT/DELETE | /api/admin/blogs/:id | 更新 / 删除文章 |
| GET | /api/admin/messages | 留言列表 |
| PUT/DELETE | /api/admin/messages/:id | 标记已读 / 删除留言 |
| GET/POST | /api/admin/recommends | 推荐列表 / 新增 |
| PUT/DELETE | /api/admin/recommends/:id | 更新 / 删除推荐 |

### 7.4 邮件发送

- 使用 Python `smtplib` + SMTP 配置（环境变量）
- 新留言触发：发送邮件到管理员邮箱
- 邮件内容：姓名、邮箱、留言内容、时间

---

## 8. 前端组件树

```
App
├── Layout
│   ├── Navbar（Logo + 导航链接）
│   └── Footer（版权 + 社交链接）
│
├── HomePage
│   ├── HeroSection
│   ├── FeaturedProducts（3 列 ProductCard 网格）
│   ├── LatestPosts（BlogTimeline 紧凑版）
│   └── FeaturedRecommends（2x2 RecommendCard 网格）
│
├── ProductsPage
│   └── ProductGrid → ProductCard[]（hover 翡翠绿 + 浮层）
│
├── BlogListPage
│   ├── BlogSearch（输入即搜）
│   ├── GroupToggle（年/月/标签切换）
│   ├── TopTagBar（pill 筛选）
│   ├── BlogLayout（三栏）
│   │   ├── LeftTagPanel（热门标签列表）
│   │   ├── BlogTimeline（分组时间线）
│   │   └── RightTagCloud（标签云）
│   ├── Pagination
│   └── BottomTagBar（pill 筛选）
│
├── BlogDetailPage
│   ├── ArticleHeader
│   ├── MarkdownRenderer
│   └── ArticleFooter（标签 + 导航）
│
├── TagPage
│   └── 继承 BlogListPage，URL 驱动过滤
│
├── RecommendsPage
│   ├── RecommendSearch（即时搜索）
│   ├── CategoryFilter（分类 pill）
│   ├── FilterStatusBar（筛选状态 + 清除）
│   ├── RecommendGrid → RecommendCard[]
│   └── BottomCategoryBar
│
├── AboutPage
│   ├── ProfileSection
│   ├── SocialLinks
│   └── ContactForm
│
└── AdminLayout
    ├── AdminLogin
    ├── AdminDashboard
    │   ├── AdminSidebar
    │   ├── ProductManager
    │   ├── BlogEditor（Markdown 编辑器 + 预览）
    │   ├── MessageManager
    │   └── RecommendManager
```

---

## 9. 错误处理

### 9.1 前端错误处理

| 场景 | 处理方式 |
|------|----------|
| 页面加载失败 | 骨架屏 3s → 「加载失败，请刷新重试」+ 重试按钮 |
| API 请求失败 | Toast 提示具体错误，不阻断页面 |
| 表单校验失败 | 字段红色边框 + 错误文字提示 + 抖动动效 |
| 网络断开 | 「网络连接异常，请检查网络」持久提示条 |
| 404 页面 | 简洁 404 页 +「返回首页」链接 |
| 搜索无结果 | 卡片淡化 + 居中提示 + 建议修改关键词 |
| 空内容（产品/文章） | 占位提示文本 + 引导管理员添加内容 |

### 9.2 后端错误处理

| 场景 | HTTP 状态码 | 响应 |
|------|-------------|------|
| 未认证访问管理 API | 401 | `{"error": "未登录"}` |
| Token 过期 | 401 | `{"error": "登录已过期，请重新登录"}` |
| 资源不存在 | 404 | `{"error": "资源不存在"}` |
| 表单验证失败 | 422 | `{"error": "字段错误", "details": [...]}` |
| 邮件发送失败 | 200（留言仍保存） | `{"message": "留言已保存", "warning": "邮件通知发送失败"}` |
| 服务端异常 | 500 | `{"error": "服务器内部错误"}` |


> **实施建议：** 本项目规模较大（前端 5 页面 + 管理后台、后端 ~20 个 API 端点、数据库 5 张表），建议分解为两个子计划实施：**Phase 1** 核心展示（首页 + 作品 + 博客读写 + 管理后台 + 部署）→ **Phase 2** 扩展功能（推荐页 + 标签系统 + 邮件通知 + SEO 优化）。


---

## 10. 技术栈

| 层 | 选择 | 原因 |
|----|------|------|
| 前端框架 | React 18+ | 组件化开发，生态丰富 |
| 前端路由 | React Router v6 | SPA 路由 |
| 动效 | Framer Motion | 微动效，API 简洁 |
| 样式 | CSS Modules / Tailwind CSS | 组件级隔离或原子化 |
| Markdown | react-markdown + rehype | 文章渲染 |
| 代码高亮 | rehype-highlight | 文章内代码块 |
| 后端框架 | FastAPI | 异步，自动 API 文档 |
| 数据库 | SQLite (aiosqlite) | 零配置，单文件 |
| ORM | SQLAlchemy 2.0 (async) | 异步 + 迁移支持 |
| 认证 | python-jose (JWT) | 轻量，无状态 |
| 邮件 | smtplib (标准库) | 无额外依赖 |
| 部署 | 阿里云轻量应用服务器 | 性价比高，2核2G |
| 反向代理 | Nginx | 静态文件 + API 代理 |
| 进程管理 | systemd / supervisor | 保持服务运行 |

---

## 11. 部署架构

```
浏览器 → Nginx (:80/443)
           ├── / → React 静态文件
           └── /api/* → FastAPI (:8000)
                         └── SQLite (文件)
```

- 前端 build 产物（`dist/`）由 Nginx 直接服务
- API 请求 proxy_pass 到 FastAPI
- FastAPI 通过 systemd 管理，崩溃自动重启
- SQLite 文件定期备份（cron rsync 到另一目录即可）

---

## 12. 非功能需求

- **性能：** 首屏加载 < 2s，API 响应 < 200ms
- **SEO：** React 页面使用 `<title>` + `<meta>` 动态设置，博客文章支持 Open Graph 标签
- **安全：** JWT httpOnly Cookie + CORS 白名单 + 输入转义（防 XSS）+ 参数化查询（防 SQL 注入）
- **可维护：** 所有内容通过 CMS 管理，不需要改代码
