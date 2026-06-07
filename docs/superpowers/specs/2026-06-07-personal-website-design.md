# 个人网页设计文档

**日期**: 2026-06-07  
**类型**: 综合性个人主页（简介 + 项目 + 联系方式）  
**技术栈**: 纯 HTML5 + CSS3 + 原生 JavaScript  
**风格**: 深色科技感，赛博青蓝色调  
**形态**: 单页长滚动

---

## 1. 项目背景与目标

构建一个单页个人主页，用于展示个人简介、技能特长、项目作品和联系方式。视觉风格为深色科技感，以赛博青蓝为主色调，搭配动态粒子背景和玻璃拟态（Glassmorphism）卡片，营造未来感与专业感并存的视觉体验。

**核心目标**:
- 第一眼留下强烈的科技感印象
- 清晰展示个人能力与作品
- 提供便捷的联系方式
- 纯前端实现，零依赖，轻量易部署

---

## 2. 页面结构

页面采用单页长滚动形式，顶部固定导航栏。共 6 个板块：

| 板块 | ID | 内容 | 高度 |
|------|-----|------|------|
| Navbar | `nav` | 左侧 Logo/名字，右侧锚点导航 | 固定 60px |
| Hero | `hero` | 全屏粒子背景 + 打字机标题 + 副标题 + 向下箭头 | 100vh |
| About | `about` | 个人简介，左图右文布局 | 自适应 |
| Skills | `skills` | 技能图标卡片网格 | 自适应 |
| Projects | `projects` | 项目网格卡片 | 自适应 |
| Contact | `contact` | 联系方式 + 社交图标 + 页脚 | 自适应 |

---

## 3. 视觉设计系统

### 3.1 色彩方案

| 角色 | 色值 | 用途 |
|------|------|------|
| 背景主色 | `#0a0a0a` | 页面底色，接近纯黑 |
| 背景次色 | `#0d1b2a` | 卡片底层、渐变终点 |
| 主强调色 | `#00f0ff` | 标题霓虹发光、链接、图标、进度条 |
| 次强调色 | `#0080ff` | 渐变辅助、hover 状态 |
| 文字主色 | `#e0f7fa` | 正文、标题 |
| 文字次色 | `#90a4ae` | 描述、标签、次要信息 |
| 边框默认 | `rgba(0, 255, 255, 0.15)` | 卡片边框默认状态 |
| 边框高亮 | `rgba(0, 255, 255, 0.4)` | 卡片 hover 边框 |

### 3.2 字体规范

- **标题字体**: `'Inter', 'Segoe UI', system-ui, sans-serif`，字重 700-800
- **正文字体**: `'Inter', 'Segoe UI', system-ui, sans-serif`，字重 400，行高 1.7
- **代码/标签字体**: `'JetBrains Mono', 'Fira Code', monospace`
- **字号层级**:
  - Hero 主标题: `clamp(2.5rem, 5vw, 4rem)`
  - 板块大标题: `clamp(1.8rem, 3vw, 2.5rem)`
  - 卡片标题: `1.25rem`
  - 正文: `1rem`
  - 标签/辅助文字: `0.875rem`

### 3.3 玻璃卡片规范

```css
background: rgba(10, 20, 30, 0.6);
backdrop-filter: blur(12px);
border: 1px solid rgba(0, 255, 255, 0.15);
border-radius: 16px;
padding: 32px;
box-shadow: 0 0 20px rgba(0, 255, 255, 0.05);
transition: box-shadow 0.3s ease, border-color 0.3s ease, transform 0.3s ease;
```

**Hover 状态**:
```css
box-shadow: 0 0 30px rgba(0, 240, 255, 0.2);
border-color: rgba(0, 255, 255, 0.4);
transform: translateY(-8px);
```

### 3.4 霓虹文字效果

```css
color: #00f0ff;
text-shadow:
  0 0 10px rgba(0, 240, 255, 0.5),
  0 0 20px rgba(0, 240, 255, 0.3);
```

---

## 4. 板块详细设计

### 4.1 Navbar（固定导航栏）

- **位置**: `position: fixed; top: 0; width: 100%; height: 60px; z-index: 1000`
- **背景变化**:
  - 初始: `background: transparent`
  - 滚动超过 100px 后: `background: rgba(10, 10, 10, 0.8); backdrop-filter: blur(10px)`
  - 过渡: `0.3s ease`
- **左侧**: 名字或标识，使用霓虹文字效果
- **右侧**: 锚点链接 — About / Skills / Projects / Contact
  - 默认状态: 文字主色，无下划线
  - Hover: 主强调色
  - 当前激活: 底部 2px 青色下划线
- **交互**: 点击平滑滚动到对应板块 (`scroll-behavior: smooth`)

### 4.2 Hero（首屏）

- **背景**: 全屏 Canvas 粒子动画系统
  - 粒子数量: 80-120（根据 `window.innerWidth` 动态计算，每 10px 约 1 个粒子）
  - 粒子颜色: `rgba(0, 240, 255, 0.6)`
  - 粒子大小: 1.5-2.5px 随机
  - 粒子速度: 0.3-0.8 px/frame，方向随机
  - 连线规则: 两粒子距离 < 150px 时绘制 1px 半透明线，透明度随距离衰减
  - 鼠标交互: 鼠标周围 200px 半径内的粒子被轻微推开（排斥力）
  - 边界处理: 粒子移出屏幕时从对侧重新进入
  - 性能: 使用 `requestAnimationFrame`，使用单个 Path 批量绘制连线以减少 draw call
- **内容层**（居中，`position: absolute` 覆盖在 Canvas 之上）:
  - **主标题**: 打字机效果显示名字
    - 触发: 页面加载后延迟 300ms
    - 速度: 每字符 80ms
    - 光标: 青色竖线，闪烁周期 530ms
  - **副标题**: 定位语，例如 "Full-stack Developer & Creative Coder"
    - 动画: `opacity 0 → 1`，延迟 1.5s，持续 0.8s
  - **向下箭头**: 底部居中，持续上下浮动
    - 动画: `translateY(0) → translateY(10px) → translateY(0)`，2s infinite ease-in-out
- **高度**: `100vh`

### 4.3 About（个人简介）

- **布局**: 两栏网格，`grid-template-columns: 2fr 3fr`，gap 48px
- **左侧（图形区）**:
  - 一个六边形或圆形头像/图形占位区
  - 边框: 2px solid 主强调色
  - 可选: 添加微弱发光动画
- **右侧（文字区）**:
  - 小标题: "ABOUT ME"（等宽字体，主强调色，0.875rem，字间距加宽）
  - 大标题: 2-3 句话核心自我介绍（大字号）
  - 正文: 详细背景、兴趣方向（1-2 段，文字次色）
- **入场动画**:
  - 左侧图形: `translateX(-40px), opacity(0) → translateX(0), opacity(1)`，0.6s ease-out
  - 右侧文字: `translateX(40px), opacity(0) → translateX(0), opacity(1)`，0.6s ease-out，延迟 100ms

### 4.4 Skills（技能展示）

- **布局**: 标题 + 3 列图标卡片网格（`grid-template-columns: repeat(3, 1fr)`，gap 24px）
- **卡片内容**:
  - 图标: Font Awesome 图标，48px，主强调色
  - 技能名称: 卡片标题样式
  - 可选: 简短描述一行
- **卡片样式**: 玻璃卡片规范
- **Hover**: 上移 8px + 发光增强
- **入场动画**: 卡片依次从下方淡入，间隔 100ms stagger
- **技能示例**（可替换）: JavaScript, TypeScript, React, Node.js, Python, CSS/Tailwind, Git, Docker

### 4.5 Projects（项目作品集）

- **布局**: 标题 + 2 列网格（`grid-template-columns: repeat(2, 1fr)`，gap 32px）
- **卡片内容**:
  - 缩略图区: 宽高比 16:9，深色占位背景，可选项目截图
    - 边框: 1px solid 边框默认色
    - Hover: 图片轻微放大 `scale(1.05)`
  - 项目名称: 卡片标题，主强调色
  - 描述: 1-2 句话，文字次色
  - 技术标签: 小圆角标签，青色边框 + 半透明背景
- **卡片样式**: 玻璃卡片规范
- **Hover**: 卡片整体上移 8px + 发光边框
- **入场动画**: 卡片依次从下方淡入，间隔 150ms stagger
- **项目数量**: 4-6 个（可替换为实际项目）

### 4.6 Contact（联系方式 + 页脚）

- **布局**: 居中单栏，文字居中
- **内容**:
  - 小标题: "GET IN TOUCH"（等宽字体，主强调色）
  - 邮箱: 大号文字，点击可复制或打开邮件客户端
  - 社交图标行: GitHub, LinkedIn, Twitter/X（或其他）
    - 图标大小: 28px
    - 默认: 文字次色
    - Hover: 主强调色 + `scale(1.1)` + 发光
- **页脚**:
  - 文字: "© 2026 Your Name. Built with code."
  - 颜色: 文字次色，0.75rem
  - 顶部 1px 分隔线: `rgba(255, 255, 255, 0.1)`
- **入场动画**: 整体淡入上移

---

## 5. 交互与动效规范

### 5.1 滚动触发动画

统一使用 **Intersection Observer API**:
```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target); // 只触发一次
    }
  });
}, { threshold: 0.15 });
```

所有需要入场动画的元素初始状态:
```css
.reveal {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}
```

### 5.2 导航高亮

使用 Intersection Observer 监听各板块:
- 当某板块进入视口中心区域时，对应导航链接添加 `active` 类
- `active` 样式: 底部 2px 青色下划线

### 5.3 平滑滚动

导航点击使用 `element.scrollIntoView({ behavior: 'smooth' })`。

### 5.4 性能注意事项

- Canvas 粒子系统使用单个 `requestAnimationFrame` 循环
- 连线绘制使用批量 `path` 操作，避免每根线单独 `stroke()`
- 粒子数量上限 120，避免低端设备卡顿
- 页面不可见时（`document.hidden`）暂停粒子动画循环
- 所有 CSS 动画优先使用 `transform` 和 `opacity`（GPU 加速）

---

## 6. 技术实现

### 6.1 依赖

**零运行时依赖**。外部资源仅通过 CDN 引入：
- Google Fonts: Inter, JetBrains Mono
- Font Awesome 6: 图标

### 6.2 文件结构

```
project/
├── index.html          # 单页主文件
├── css/
│   └── style.css       # 全部样式
├── js/
│   └── main.js         # 全部逻辑
└── assets/
    └── (可选: 项目截图、头像)
```

### 6.3 浏览器兼容性

- 现代浏览器（Chrome, Firefox, Safari, Edge 最新 2 个版本）
- `backdrop-filter` 在不支持的浏览器中优雅降级为纯色半透明背景
- Intersection Observer 在不支持的浏览器中回退为立即显示内容

---

## 7. 部署方案

纯静态文件，可直接部署至：
- **GitHub Pages**（免费，推荐）
- **Vercel**（拖拽上传或 Git 推送）
- **Netlify**（拖拽上传或 Git 推送）
- 任何支持静态文件托管的服务器

---

## 8. 待填充内容清单

实现前需要用户提供或替换的内容：

- [ ] 名字/Logo 文字
- [ ] Hero 副标题定位语
- [ ] About 板块头像或图形
- [ ] About 板块自我介绍文字
- [ ] Skills 技能列表（名称 + 对应图标）
- [ ] Projects 项目信息（名称、描述、技术标签、缩略图/链接）
- [ ] Contact 邮箱地址
- [ ] Contact 社交链接（GitHub, LinkedIn, Twitter 等）
- [ ] 页脚版权名字

---

## 9. 设计决策记录

| 决策 | 选项 | 选择 | 理由 |
|------|------|------|------|
| 技术栈 | React / Vue / 纯 HTML | 纯 HTML | 用户明确要求，轻量易部署 |
| 页面形态 | 单页 / 多页 | 单页 | 用户选择，适合沉浸式体验 |
| 主色调 | 青蓝 / 紫粉 / 橙红 | 青蓝 | 用户选择，赛博感最强 |
| Skills 展示 | 进度条 / 图标卡片 | 图标卡片 | 用户选择，视觉更统一 |
| 移动端适配 | 是 / 否 | 否 | 用户明确不需要 |
| 粒子交互 | 鼠标吸引 / 排斥 / 无 | 排斥 | 增加趣味性且不干扰阅读 |
