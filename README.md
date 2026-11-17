<div align="center">

# Adrian · 独立开发者作品集

**把想法做成能上线的产品——一个人，加上 AI，从原型到上线。**

网站、小程序、内部工具、AI Agent 定制

[![Live](https://img.shields.io/badge/live-adrianw.online-c9a227?style=flat-square)](https://adrianw.online)
![Next.js 15](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=next.js&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

[在线访问](https://adrianw.online) · [作品](https://adrianw.online/work) · [服务](https://adrianw.online/services) · [联系](https://adrianw.online/contact)

</div>

<p align="center">
  <img src="docs/assets/hero.png" alt="Adrian 作品集首页" width="100%">
</p>

<!-- 演示 GIF 预留位：录制 10–15 秒（首页滚动 → 作品列表 → 案例详情），
     用 ScreenToGif / Playwright 生成 docs/assets/demo.gif 后替换上方图片或插入到下方。 -->

## 这是什么

一个暖黑电影感 + 编辑式排版的个人作品集，用来展示真实项目、说明服务范围，并承接 vibe coding 服务。

- **6 个页面**：首页、作品索引、案例详情、实验室、服务、关于、联系
- **4 个真实案例**：PocketAgent、学生兼职平台、复利计算器站、Blender AI Bridge
- **内容与代码分离**：改 `lib/*.ts` 与 `messages/zh.json` 即可更新，页面、路由、sitemap 自动适配
- **无后端、无数据库**：全静态生成，联系入口走 `mailto`
- **只写可验证的事实**：不编造客户、评价与业绩数字

## 30 秒本地运行

```bash
npm install
npm run dev      # http://localhost:3000
```

生产构建：

```bash
npm run build
npm run start
```

要求 Node.js ≥ 18.18。

## 主要页面

| 页面 | 路径 | 内容 |
|---|---|---|
| 首页 | `/` | 定位、能力、精选作品、流程、FAQ、联系入口 |
| 作品 | `/work` | 4 个项目索引 + 案例详情 |
| 服务 | `/services` | 5 类交付物与服务范围 |
| 实验室 | `/lab` | 实验性项目与技术验证 |
| 关于 | `/about` | 背景、方法与合作方式 |
| 联系 | `/contact` | 邮箱与需求沟通 |

## 截图

<p align="center">
  <img src="docs/assets/work.png" alt="作品列表" width="49%">
  <img src="docs/assets/services.png" alt="服务说明" width="49%">
</p>

<p align="center">
  <img src="docs/assets/mobile.png" alt="移动端首页" width="28%">
</p>

## 技术栈

- Next.js 15（App Router）+ React 19 + TypeScript
- Tailwind CSS v4（设计令牌写在 `app/globals.css` 的 `@theme`）
- next-intl（第一阶段中文单语，路由无前缀）
- Framer Motion（进入/揭示动画）+ Lenis（平滑滚动）
- 无后端、无数据库

## 项目状态

| 项 | 状态 |
|---|---|
| 线上站点 | ✅ [adrianw.online](https://adrianw.online) |
| 页面与案例 | ✅ 6 个页面 + 4 个真实案例 |
| 移动端 | ✅ 响应式 + 移动端菜单 |
| 语言 | 中文单语（next-intl 已接入，英文版按需开启） |
| 演示 GIF | ⏳ 待录制（见上方占位注释） |
| 内容 | 持续更新案例与服务说明 |

## 内容维护

- 改名字 / 邮箱 / 域名：只改 `lib/data.ts` 的 `SITE`
- 改案例：只改 `lib/work.ts`
- 改服务：只改 `lib/services.ts`
- 改实验室：只改 `lib/lab.ts`
- 改界面文案：`messages/zh.json`

<details>
<summary>目录结构与部署</summary>

```
app/
  globals.css        # 设计令牌 + 基础样式 + 动效
  [locale]/
    layout.tsx       # 根布局、SEO、导航与页脚
    page.tsx         # 首页
    work/            # 作品索引与案例详情
    services/        # 服务
    lab/             # 实验室
    about/           # 关于
    contact/         # 联系
components/
  sections/          # 页面区块
  layout/            # 导航、页脚
  anim/              # 揭示、遮罩文字、滚动进度
  providers/         # Lenis、自定义光标
  seo/               # JSON-LD
lib/
  data.ts            # 品牌、能力、流程、FAQ、真实统计
  work.ts            # 4 个真实案例
  services.ts        # 5 类服务
  lab.ts             # 实验室项目
messages/zh.json     # 界面文案
public/cases/        # 真实项目截图
DESIGN.md            # 视觉 SSOT
```

部署：推送到 GitHub 后在 Vercel 导入，框架选 Next.js，无需环境变量。

</details>

## 联系

- 站点：[adrianw.online](https://adrianw.online)
- 需求沟通：见站点[联系页](https://adrianw.online/contact)
