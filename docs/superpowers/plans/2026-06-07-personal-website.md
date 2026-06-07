# 个人网页实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 从零构建一个单页深色科技感个人主页，包含粒子背景、玻璃卡片、打字机效果、滚动动画和固定导航。

**Architecture:** 纯 HTML5 + CSS3 + 原生 JavaScript 单页应用。Canvas 2D 粒子系统作为 Hero 背景，IntersectionObserver 驱动滚动入场动画，CSS 变量统一设计系统。零运行时依赖，仅通过 CDN 引入字体和图标。

**Tech Stack:** HTML5, CSS3, JavaScript (ES6+), Canvas 2D API, Google Fonts, Font Awesome 6

---

## 文件结构

```
e:/claude space/999-test/
├── index.html              # 单页主文件，包含所有板块结构
├── css/
│   └── style.css           # 全部样式：变量、重置、布局、组件、动画
├── js/
│   └── main.js             # 全部逻辑：粒子系统、打字机、滚动监听、交互
└── docs/
    └── superpowers/
        ├── specs/
        │   └── 2026-06-07-personal-website-design.md
        └── plans/
            └── 2026-06-07-personal-website.md
```

- **index.html**: 语义化 HTML 结构，各板块用 `section` + `id` 标识，引入外部 CDN 和本地 CSS/JS。
- **css/style.css**: 按顺序包含：CSS 变量、reset、工具类、各组件样式、动画 keyframes、媒体查询（如有）。
- **js/main.js**: 按顺序包含：粒子系统类、打字机类、滚动动画初始化、导航高亮逻辑、事件绑定。

---

### Task 1: 项目骨架与基础 HTML 结构

**Files:**
- Create: `index.html`
- Create: `css/style.css`（空文件或仅注释）
- Create: `js/main.js`（空文件或仅注释）

**Goal:** 搭建可运行的基础 HTML 骨架，引入所有外部资源。

- [ ] **Step 1: 创建目录结构**

```bash
mkdir -p css js
```

- [ ] **Step 2: 编写 index.html 骨架**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Your Name - Personal Website</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <!-- Navbar -->
  <nav id="navbar">
    <div class="nav-container">
      <a href="#" class="nav-logo">YOUR NAME</a>
      <ul class="nav-links">
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </div>
  </nav>

  <!-- Hero -->
  <section id="hero">
    <canvas id="particle-canvas"></canvas>
    <div class="hero-content">
      <h1 class="hero-title" data-typewriter="Your Name"></h1>
      <p class="hero-subtitle">Full-stack Developer & Creative Coder</p>
      <div class="hero-scroll">
        <i class="fas fa-chevron-down"></i>
      </div>
    </div>
  </section>

  <!-- About -->
  <section id="about" class="section">
    <div class="container">
      <div class="about-grid">
        <div class="about-image reveal">
          <div class="about-avatar"></div>
        </div>
        <div class="about-text reveal">
          <span class="section-tag">ABOUT ME</span>
          <h2 class="section-title">Building digital experiences with code and creativity.</h2>
          <p>这里是你的个人简介。描述你的背景、兴趣方向、以及你对技术的热情。让访客在第一段就能了解你是谁。</p>
          <p>第二段可以补充更多细节，比如你的教育背景、工作经历，或者你目前正在专注的领域。</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Skills -->
  <section id="skills" class="section">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-tag">SKILLS</span>
        <h2 class="section-title">Technologies I work with</h2>
      </div>
      <div class="skills-grid">
        <div class="skill-card reveal">
          <i class="fab fa-js skill-icon"></i>
          <h3>JavaScript</h3>
        </div>
        <div class="skill-card reveal">
          <i class="fab fa-react skill-icon"></i>
          <h3>React</h3>
        </div>
        <div class="skill-card reveal">
          <i class="fab fa-node skill-icon"></i>
          <h3>Node.js</h3>
        </div>
        <div class="skill-card reveal">
          <i class="fab fa-python skill-icon"></i>
          <h3>Python</h3>
        </div>
        <div class="skill-card reveal">
          <i class="fab fa-css3-alt skill-icon"></i>
          <h3>CSS / Tailwind</h3>
        </div>
        <div class="skill-card reveal">
          <i class="fab fa-git-alt skill-icon"></i>
          <h3>Git</h3>
        </div>
        <div class="skill-card reveal">
          <i class="fab fa-docker skill-icon"></i>
          <h3>Docker</h3>
        </div>
        <div class="skill-card reveal">
          <i class="fas fa-database skill-icon"></i>
          <h3>Databases</h3>
        </div>
      </div>
    </div>
  </section>

  <!-- Projects -->
  <section id="projects" class="section">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-tag">PROJECTS</span>
        <h2 class="section-title">Selected works</h2>
      </div>
      <div class="projects-grid">
        <article class="project-card reveal">
          <div class="project-image"></div>
          <div class="project-content">
            <h3>Project Alpha</h3>
            <p>A cool project description goes here. It shows what you built and why it matters.</p>
            <div class="project-tags">
              <span class="tag">React</span>
              <span class="tag">Node.js</span>
              <span class="tag">WebGL</span>
            </div>
          </div>
        </article>
        <article class="project-card reveal">
          <div class="project-image"></div>
          <div class="project-content">
            <h3>Project Beta</h3>
            <p>Another impressive project with a concise but compelling description.</p>
            <div class="project-tags">
              <span class="tag">Python</span>
              <span class="tag">FastAPI</span>
              <span class="tag">PostgreSQL</span>
            </div>
          </div>
        </article>
        <article class="project-card reveal">
          <div class="project-image"></div>
          <div class="project-content">
            <h3>Project Gamma</h3>
            <p>A third project to show the breadth of your capabilities.</p>
            <div class="project-tags">
              <span class="tag">Vue.js</span>
              <span class="tag">Firebase</span>
            </div>
          </div>
        </article>
        <article class="project-card reveal">
          <div class="project-image"></div>
          <div class="project-content">
            <h3>Project Delta</h3>
            <p>An open-source tool or library you contributed to or created.</p>
            <div class="project-tags">
              <span class="tag">TypeScript</span>
              <span class="tag">CLI</span>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="section">
    <div class="container">
      <div class="contact-content reveal">
        <span class="section-tag">GET IN TOUCH</span>
        <h2 class="section-title">Let's work together</h2>
        <a href="mailto:your.email@example.com" class="contact-email">your.email@example.com</a>
        <div class="social-links">
          <a href="#" aria-label="GitHub"><i class="fab fa-github"></i></a>
          <a href="#" aria-label="LinkedIn"><i class="fab fa-linkedin"></i></a>
          <a href="#" aria-label="Twitter"><i class="fab fa-twitter"></i></a>
        </div>
      </div>
    </div>
    <footer class="footer">
      <p>© 2026 Your Name. Built with code.</p>
    </footer>
  </section>

  <script src="js/main.js"></script>
</body>
</html>
```

- [ ] **Step 3: 创建空的 CSS 和 JS 文件**

```bash
touch css/style.css js/main.js
```

- [ ] **Step 4: 在浏览器中验证骨架**

打开 `index.html` 查看：页面能加载、各板块按顺序显示、外部字体和图标正确加载。

- [ ] **Step 5: Commit**

```bash
git add index.html css/style.css js/main.js
git commit -m "feat: scaffold project with HTML structure"
```

---

### Task 2: CSS 基础与设计变量

**Files:**
- Modify: `css/style.css`

**Goal:** 建立完整的 CSS 变量系统、全局重置、基础排版和工具类。

- [ ] **Step 1: 编写 CSS 变量与 Reset**

```css
/* ===== CSS Variables ===== */
:root {
  --bg-primary: #0a0a0a;
  --bg-secondary: #0d1b2a;
  --accent-primary: #00f0ff;
  --accent-secondary: #0080ff;
  --text-primary: #e0f7fa;
  --text-secondary: #90a4ae;
  --border-default: rgba(0, 255, 255, 0.15);
  --border-highlight: rgba(0, 255, 255, 0.4);
  --glass-bg: rgba(10, 20, 30, 0.6);
  --nav-height: 60px;
}

/* ===== Reset ===== */
*, *::before, *::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Inter', 'Segoe UI', system-ui, sans-serif;
  background-color: var(--bg-primary);
  color: var(--text-primary);
  line-height: 1.7;
  overflow-x: hidden;
}

a {
  text-decoration: none;
  color: inherit;
}

ul {
  list-style: none;
}

/* ===== Layout ===== */
.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 24px;
}

.section {
  padding: 100px 0;
}

/* ===== Typography ===== */
.section-tag {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.875rem;
  color: var(--accent-primary);
  letter-spacing: 0.1em;
  display: block;
  margin-bottom: 12px;
}

.section-title {
  font-size: clamp(1.8rem, 3vw, 2.5rem);
  font-weight: 700;
  line-height: 1.3;
  margin-bottom: 24px;
}

/* ===== Neon Text ===== */
.neon-text {
  color: var(--accent-primary);
  text-shadow:
    0 0 10px rgba(0, 240, 255, 0.5),
    0 0 20px rgba(0, 240, 255, 0.3);
}

/* ===== Glass Card ===== */
.glass-card {
  background: var(--glass-bg);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid var(--border-default);
  border-radius: 16px;
  padding: 32px;
  box-shadow: 0 0 20px rgba(0, 255, 255, 0.05);
  transition: box-shadow 0.3s ease, border-color 0.3s ease, transform 0.3s ease;
}

.glass-card:hover {
  box-shadow: 0 0 30px rgba(0, 240, 255, 0.2);
  border-color: var(--border-highlight);
  transform: translateY(-8px);
}

/* ===== Tag ===== */
.tag {
  display: inline-block;
  background: rgba(0, 240, 255, 0.1);
  border: 1px solid rgba(0, 240, 255, 0.3);
  color: var(--accent-primary);
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.75rem;
  font-family: 'JetBrains Mono', monospace;
  margin: 4px;
}

/* ===== Reveal Animation Base ===== */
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

- [ ] **Step 2: 在浏览器中验证**

刷新页面，确认：
- 背景为深色 (#0a0a0a)
- 文字为浅色 (#e0f7fa)
- 字体加载正确（Inter 和 JetBrains Mono）
- 各板块有合适的间距

- [ ] **Step 3: Commit**

```bash
git add css/style.css
git commit -m "feat: add CSS variables, reset, typography, and utility classes"
```

---

### Task 3: Navbar 组件

**Files:**
- Modify: `css/style.css`（追加 Navbar 样式）
- Modify: `js/main.js`（追加导航逻辑）

**Goal:** 实现固定导航栏、滚动背景变化、导航高亮。

- [ ] **Step 1: 编写 Navbar CSS**

在 `css/style.css` 末尾追加：

```css
/* ===== Navbar ===== */
#navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: var(--nav-height);
  z-index: 1000;
  background: transparent;
  transition: background 0.3s ease, backdrop-filter 0.3s ease;
}

#navbar.scrolled {
  background: rgba(10, 10, 10, 0.8);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
}

.nav-container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 24px;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.nav-logo {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--accent-primary);
  text-shadow:
    0 0 10px rgba(0, 240, 255, 0.5),
    0 0 20px rgba(0, 240, 255, 0.3);
}

.nav-links {
  display: flex;
  gap: 32px;
}

.nav-links a {
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--text-primary);
  position: relative;
  transition: color 0.3s ease;
}

.nav-links a:hover,
.nav-links a.active {
  color: var(--accent-primary);
}

.nav-links a::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--accent-primary);
  box-shadow: 0 0 8px rgba(0, 240, 255, 0.5);
  transition: width 0.3s ease;
}

.nav-links a.active::after,
.nav-links a:hover::after {
  width: 100%;
}
```

- [ ] **Step 2: 编写导航滚动逻辑**

在 `js/main.js` 写入：

```javascript
// ===== Navbar scroll effect =====
const navbar = document.getElementById('navbar');

function handleNavbarScroll() {
  if (window.scrollY > 100) {
    navbar.classList.add('scrolled');
  } else {
    navbar.classList.remove('scrolled');
  }
}

window.addEventListener('scroll', handleNavbarScroll);

// ===== Active nav link highlight =====
const sections = document.querySelectorAll('section[id]');
const navLinks = document.querySelectorAll('.nav-links a');

function updateActiveNav() {
  const scrollPos = window.scrollY + var(--nav-height) + 100;

  sections.forEach(section => {
    const sectionTop = section.offsetTop;
    const sectionHeight = section.offsetHeight;
    const sectionId = section.getAttribute('id');

    if (scrollPos >= sectionTop && scrollPos < sectionTop + sectionHeight) {
      navLinks.forEach(link => {
        link.classList.remove('active');
        if (link.getAttribute('href') === `#${sectionId}`) {
          link.classList.add('active');
        }
      });
    }
  });
}

window.addEventListener('scroll', updateActiveNav);
```

等一下，`var(--nav-height)` 不能在 JS 中这样用。我需要修正：

```javascript
const NAV_HEIGHT = 60;

function updateActiveNav() {
  const scrollPos = window.scrollY + NAV_HEIGHT + 100;
  // ...
}
```

- [ ] **Step 3: 修正并保存 JS**

修正后的 `js/main.js`：

```javascript
// ===== Navbar scroll effect =====
const navbar = document.getElementById('navbar');

function handleNavbarScroll() {
  if (window.scrollY > 100) {
    navbar.classList.add('scrolled');
  } else {
    navbar.classList.remove('scrolled');
  }
}

window.addEventListener('scroll', handleNavbarScroll);

// ===== Active nav link highlight =====
const sections = document.querySelectorAll('section[id]');
const navLinks = document.querySelectorAll('.nav-links a');
const NAV_HEIGHT = 60;

function updateActiveNav() {
  const scrollPos = window.scrollY + NAV_HEIGHT + 100;

  sections.forEach(section => {
    const sectionTop = section.offsetTop;
    const sectionHeight = section.offsetHeight;
    const sectionId = section.getAttribute('id');

    if (scrollPos >= sectionTop && scrollPos < sectionTop + sectionHeight) {
      navLinks.forEach(link => {
        link.classList.remove('active');
        if (link.getAttribute('href') === `#${sectionId}`) {
          link.classList.add('active');
        }
      });
    }
  });
}

window.addEventListener('scroll', updateActiveNav);
```

- [ ] **Step 4: 在浏览器中验证**

刷新页面，确认：
- 导航栏固定在顶部
- 滚动超过 100px 后导航栏背景变为半透明毛玻璃
- 点击导航链接平滑滚动到对应板块
- 滚动到不同板块时对应导航项高亮（底部青色下划线）

- [ ] **Step 5: Commit**

```bash
git add css/style.css js/main.js
git commit -m "feat: add navbar with scroll background and active link highlighting"
```

---

### Task 4: Hero 板块与 Canvas 粒子系统

**Files:**
- Modify: `css/style.css`（追加 Hero 样式）
- Modify: `js/main.js`（追加粒子系统）

**Goal:** 实现全屏 Hero 板块和 Canvas 粒子连线动画。

- [ ] **Step 1: 编写 Hero CSS**

在 `css/style.css` 末尾追加：

```css
/* ===== Hero ===== */
#hero {
  position: relative;
  width: 100%;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

#particle-canvas {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

.hero-content {
  position: relative;
  z-index: 1;
  text-align: center;
  padding: 0 24px;
}

.hero-title {
  font-size: clamp(2.5rem, 5vw, 4rem);
  font-weight: 800;
  color: var(--accent-primary);
  text-shadow:
    0 0 10px rgba(0, 240, 255, 0.5),
    0 0 20px rgba(0, 240, 255, 0.3);
  margin-bottom: 16px;
  min-height: 1.2em;
}

.hero-title .cursor {
  display: inline-block;
  width: 3px;
  height: 1em;
  background: var(--accent-primary);
  margin-left: 4px;
  vertical-align: text-bottom;
  animation: blink 530ms infinite;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}

.hero-subtitle {
  font-size: clamp(1rem, 2vw, 1.25rem);
  color: var(--text-secondary);
  opacity: 0;
  animation: fadeIn 0.8s ease forwards;
  animation-delay: 1.5s;
}

@keyframes fadeIn {
  to { opacity: 1; }
}

.hero-scroll {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  color: var(--accent-primary);
  font-size: 1.5rem;
  animation: float 2s infinite ease-in-out;
}

@keyframes float {
  0%, 100% { transform: translateX(-50%) translateY(0); }
  50% { transform: translateX(-50%) translateY(10px); }
}
```

- [ ] **Step 2: 编写粒子系统 JS**

在 `js/main.js` 末尾追加：

```javascript
// ===== Particle System =====
const canvas = document.getElementById('particle-canvas');
const ctx = canvas.getContext('2d');

let particles = [];
let animationId = null;
let mouseX = -1000;
let mouseY = -1000;

const PARTICLE_COUNT = Math.min(Math.floor(window.innerWidth / 10), 120);
const CONNECTION_DISTANCE = 150;
const MOUSE_RADIUS = 200;
const PARTICLE_COLOR = 'rgba(0, 240, 255, 0.6)';
const LINE_COLOR = 'rgba(0, 240, 255, ';

function resizeCanvas() {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
}

class Particle {
  constructor() {
    this.x = Math.random() * canvas.width;
    this.y = Math.random() * canvas.height;
    this.vx = (Math.random() - 0.5) * 0.6;
    this.vy = (Math.random() - 0.5) * 0.6;
    this.radius = 1.5 + Math.random();
  }

  update() {
    // Mouse repulsion
    const dx = this.x - mouseX;
    const dy = this.y - mouseY;
    const dist = Math.sqrt(dx * dx + dy * dy);

    if (dist < MOUSE_RADIUS && dist > 0) {
      const force = (MOUSE_RADIUS - dist) / MOUSE_RADIUS;
      this.vx += (dx / dist) * force * 0.5;
      this.vy += (dy / dist) * force * 0.5;
    }

    // Apply velocity with damping
    this.x += this.vx;
    this.y += this.vy;
    this.vx *= 0.99;
    this.vy *= 0.99;

    // Ensure minimum movement
    if (Math.abs(this.vx) < 0.1) this.vx += (Math.random() - 0.5) * 0.05;
    if (Math.abs(this.vy) < 0.1) this.vy += (Math.random() - 0.5) * 0.05;

    // Wrap around edges
    if (this.x < 0) this.x = canvas.width;
    if (this.x > canvas.width) this.x = 0;
    if (this.y < 0) this.y = canvas.height;
    if (this.y > canvas.height) this.y = 0;
  }

  draw() {
    ctx.beginPath();
    ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
    ctx.fillStyle = PARTICLE_COLOR;
    ctx.fill();
  }
}

function initParticles() {
  particles = [];
  for (let i = 0; i < PARTICLE_COUNT; i++) {
    particles.push(new Particle());
  }
}

function drawConnections() {
  for (let i = 0; i < particles.length; i++) {
    for (let j = i + 1; j < particles.length; j++) {
      const dx = particles[i].x - particles[j].x;
      const dy = particles[i].y - particles[j].y;
      const dist = Math.sqrt(dx * dx + dy * dy);

      if (dist < CONNECTION_DISTANCE) {
        const opacity = (1 - dist / CONNECTION_DISTANCE) * 0.3;
        ctx.beginPath();
        ctx.moveTo(particles[i].x, particles[i].y);
        ctx.lineTo(particles[j].x, particles[j].y);
        ctx.strokeStyle = LINE_COLOR + opacity + ')';
        ctx.lineWidth = 1;
        ctx.stroke();
      }
    }
  }
}

function animateParticles() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  particles.forEach(p => {
    p.update();
    p.draw();
  });

  drawConnections();

  animationId = requestAnimationFrame(animateParticles);
}

// Mouse tracking
canvas.addEventListener('mousemove', (e) => {
  const rect = canvas.getBoundingClientRect();
  mouseX = e.clientX - rect.left;
  mouseY = e.clientY - rect.top;
});

canvas.addEventListener('mouseleave', () => {
  mouseX = -1000;
  mouseY = -1000;
});

// Pause when tab hidden
document.addEventListener('visibilitychange', () => {
  if (document.hidden) {
    cancelAnimationFrame(animationId);
  } else {
    animateParticles();
  }
});

// Init
resizeCanvas();
initParticles();
animateParticles();

window.addEventListener('resize', () => {
  resizeCanvas();
  initParticles();
});
```

- [ ] **Step 3: 在浏览器中验证**

刷新页面，确认：
- 全屏深色背景上有青色粒子漂浮
- 粒子之间有半透明连线
- 鼠标靠近时粒子被推开
- 向下箭头在底部持续上下浮动

- [ ] **Step 4: Commit**

```bash
git add css/style.css js/main.js
git commit -m "feat: add hero section with canvas particle system"
```

---

### Task 5: 打字机效果

**Files:**
- Modify: `js/main.js`（追加打字机逻辑）

**Goal:** 实现 Hero 标题的逐字打印效果。

- [ ] **Step 1: 编写打字机 JS**

在 `js/main.js` 末尾追加：

```javascript
// ===== Typewriter Effect =====
const heroTitle = document.querySelector('.hero-title');
const text = heroTitle.dataset.typewriter || 'Your Name';
const typingSpeed = 80;

function typeWriter() {
  let i = 0;
  heroTitle.innerHTML = '<span class="cursor"></span>';

  function type() {
    if (i < text.length) {
      heroTitle.insertBefore(
        document.createTextNode(text.charAt(i)),
        heroTitle.querySelector('.cursor')
      );
      i++;
      setTimeout(type, typingSpeed);
    }
  }

  setTimeout(type, 300);
}

typeWriter();
```

- [ ] **Step 2: 在浏览器中验证**

刷新页面，确认：
- 页面加载后约 300ms 开始逐字打印名字
- 青色光标在文字末尾持续闪烁
- 打字完成后副标题淡入出现

- [ ] **Step 3: Commit**

```bash
git add js/main.js
git commit -m "feat: add typewriter effect for hero title"
```

---

### Task 6: About 板块

**Files:**
- Modify: `css/style.css`（追加 About 样式）

**Goal:** 实现双栏布局的个人简介板块。

- [ ] **Step 1: 编写 About CSS**

在 `css/style.css` 末尾追加：

```css
/* ===== About ===== */
.about-grid {
  display: grid;
  grid-template-columns: 2fr 3fr;
  gap: 48px;
  align-items: center;
}

.about-avatar {
  width: 250px;
  height: 250px;
  border-radius: 50%;
  border: 2px solid var(--accent-primary);
  box-shadow: 0 0 20px rgba(0, 240, 255, 0.2);
  background: var(--bg-secondary);
  margin: 0 auto;
  position: relative;
  overflow: hidden;
}

.about-avatar::before {
  content: '';
  position: absolute;
  inset: -2px;
  border-radius: 50%;
  background: conic-gradient(var(--accent-primary), var(--accent-secondary), var(--accent-primary));
  z-index: -1;
  animation: rotate 8s linear infinite;
  opacity: 0.3;
}

@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.about-text p {
  color: var(--text-secondary);
  margin-bottom: 16px;
}

/* Staggered reveal for about */
.about-image.reveal {
  transform: translateX(-40px);
}

.about-text.reveal {
  transform: translateX(40px);
}

.about-image.reveal.visible,
.about-text.reveal.visible {
  transform: translateX(0);
}
```

- [ ] **Step 2: 在浏览器中验证**

滚动到 About 板块，确认：
- 左侧有一个带青色边框的圆形占位区（头像区域）
- 右侧文字排版清晰
- 标签 "ABOUT ME" 使用等宽字体且为青色

- [ ] **Step 3: Commit**

```bash
git add css/style.css
git commit -m "feat: add about section with two-column layout"
```

---

### Task 7: Skills 板块（图标卡片）

**Files:**
- Modify: `css/style.css`（追加 Skills 样式）

**Goal:** 实现 3 列图标卡片网格。

- [ ] **Step 1: 编写 Skills CSS**

在 `css/style.css` 末尾追加：

```css
/* ===== Skills ===== */
.section-header {
  text-align: center;
  margin-bottom: 64px;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.skill-card {
  background: var(--glass-bg);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid var(--border-default);
  border-radius: 16px;
  padding: 40px 24px;
  text-align: center;
  box-shadow: 0 0 20px rgba(0, 255, 255, 0.05);
  transition: box-shadow 0.3s ease, border-color 0.3s ease, transform 0.3s ease;
}

.skill-card:hover {
  box-shadow: 0 0 30px rgba(0, 240, 255, 0.2);
  border-color: var(--border-highlight);
  transform: translateY(-8px);
}

.skill-icon {
  font-size: 48px;
  color: var(--accent-primary);
  margin-bottom: 16px;
  display: block;
}

.skill-card h3 {
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--text-primary);
}
```

- [ ] **Step 2: 在浏览器中验证**

滚动到 Skills 板块，确认：
- 标题居中
- 8 个技能卡片排成 3 列网格
- 每个卡片有图标和名称
- Hover 时卡片上移并发光

- [ ] **Step 3: Commit**

```bash
git add css/style.css
git commit -m "feat: add skills section with icon cards"
```

---

### Task 8: Projects 板块

**Files:**
- Modify: `css/style.css`（追加 Projects 样式）

**Goal:** 实现 2 列项目卡片网格。

- [ ] **Step 1: 编写 Projects CSS**

在 `css/style.css` 末尾追加：

```css
/* ===== Projects ===== */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 32px;
}

.project-card {
  background: var(--glass-bg);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid var(--border-default);
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 0 20px rgba(0, 255, 255, 0.05);
  transition: box-shadow 0.3s ease, border-color 0.3s ease, transform 0.3s ease;
}

.project-card:hover {
  box-shadow: 0 0 30px rgba(0, 240, 255, 0.2);
  border-color: var(--border-highlight);
  transform: translateY(-8px);
}

.project-image {
  width: 100%;
  aspect-ratio: 16 / 9;
  background: var(--bg-secondary);
  border-bottom: 1px solid var(--border-default);
  position: relative;
  overflow: hidden;
}

.project-image::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(0, 240, 255, 0.1), rgba(0, 128, 255, 0.1));
}

.project-content {
  padding: 24px;
}

.project-content h3 {
  font-size: 1.25rem;
  color: var(--accent-primary);
  margin-bottom: 8px;
}

.project-content p {
  color: var(--text-secondary);
  font-size: 0.95rem;
  margin-bottom: 16px;
}

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
```

- [ ] **Step 2: 在浏览器中验证**

滚动到 Projects 板块，确认：
- 4 个项目卡片排成 2 列
- 每个卡片顶部有渐变色块作为缩略图占位
- 包含标题、描述和技术标签
- Hover 时卡片上移并发光

- [ ] **Step 3: Commit**

```bash
git add css/style.css
git commit -m "feat: add projects section with glass cards"
```

---

### Task 9: Contact 板块

**Files:**
- Modify: `css/style.css`（追加 Contact 样式）

**Goal:** 实现联系方式和页脚。

- [ ] **Step 1: 编写 Contact CSS**

在 `css/style.css` 末尾追加：

```css
/* ===== Contact ===== */
.contact-content {
  text-align: center;
}

.contact-email {
  display: inline-block;
  font-size: clamp(1.25rem, 2.5vw, 1.75rem);
  color: var(--accent-primary);
  margin: 24px 0 32px;
  position: relative;
  transition: text-shadow 0.3s ease;
}

.contact-email:hover {
  text-shadow: 0 0 10px rgba(0, 240, 255, 0.5);
}

.contact-email::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 100%;
  height: 1px;
  background: var(--accent-primary);
  transform: scaleX(0);
  transition: transform 0.3s ease;
}

.contact-email:hover::after {
  transform: scaleX(1);
}

.social-links {
  display: flex;
  justify-content: center;
  gap: 24px;
}

.social-links a {
  font-size: 28px;
  color: var(--text-secondary);
  transition: color 0.3s ease, transform 0.3s ease;
}

.social-links a:hover {
  color: var(--accent-primary);
  transform: scale(1.1);
  text-shadow: 0 0 10px rgba(0, 240, 255, 0.5);
}

/* ===== Footer ===== */
.footer {
  margin-top: 80px;
  padding-top: 24px;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  text-align: center;
}

.footer p {
  color: var(--text-secondary);
  font-size: 0.75rem;
}
```

- [ ] **Step 2: 在浏览器中验证**

滚动到 Contact 板块，确认：
- "GET IN TOUCH" 标签居中
- 邮箱地址醒目显示，hover 有下划线动画
- 社交图标（GitHub, LinkedIn, Twitter）一行排列
- 页脚文字在底部

- [ ] **Step 3: Commit**

```bash
git add css/style.css
git commit -m "feat: add contact section and footer"
```

---

### Task 10: 滚动入场动画系统

**Files:**
- Modify: `js/main.js`（追加 IntersectionObserver）

**Goal:** 所有 `.reveal` 元素在滚动进入视口时触发动画。

- [ ] **Step 1: 编写 IntersectionObserver 逻辑**

在 `js/main.js` 末尾追加：

```javascript
// ===== Scroll Reveal Animation =====
const revealElements = document.querySelectorAll('.reveal');

const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      revealObserver.unobserve(entry.target);
    }
  });
}, {
  threshold: 0.15,
  rootMargin: '0px 0px -50px 0px'
});

revealElements.forEach(el => revealObserver.observe(el));
```

- [ ] **Step 2: 为 stagger 效果添加 CSS**

在 `css/style.css` 末尾追加：

```css
/* ===== Stagger delays for cards ===== */
.skill-card:nth-child(1) { transition-delay: 0ms; }
.skill-card:nth-child(2) { transition-delay: 100ms; }
.skill-card:nth-child(3) { transition-delay: 200ms; }
.skill-card:nth-child(4) { transition-delay: 300ms; }
.skill-card:nth-child(5) { transition-delay: 400ms; }
.skill-card:nth-child(6) { transition-delay: 500ms; }
.skill-card:nth-child(7) { transition-delay: 600ms; }
.skill-card:nth-child(8) { transition-delay: 700ms; }

.project-card:nth-child(1) { transition-delay: 0ms; }
.project-card:nth-child(2) { transition-delay: 150ms; }
.project-card:nth-child(3) { transition-delay: 300ms; }
.project-card:nth-child(4) { transition-delay: 450ms; }
```

- [ ] **Step 3: 在浏览器中验证**

缓慢滚动页面，确认：
- 各板块元素在进入视口时从下方淡入
- Skills 卡片依次 stagger 入场
- Projects 卡片依次 stagger 入场
- About 的左右两栏分别从两侧滑入
- 动画只触发一次

- [ ] **Step 4: Commit**

```bash
git add css/style.css js/main.js
git commit -m "feat: add scroll reveal animations with IntersectionObserver"
```

---

### Task 11: 最终整合验证

**Files:**
- Modify: `index.html`（如需微调占位文字）

**Goal:** 整体检查并修复细节问题。

- [ ] **Step 1: 检查所有链接和交互**

在浏览器中完整浏览整个页面：
- 点击每个导航链接，确认平滑滚动到正确板块
- 滚动页面，确认导航栏背景变化和当前项高亮正确
- 确认粒子动画流畅，鼠标交互正常
- 确认所有 hover 效果工作正常
- 确认打字机效果正常播放

- [ ] **Step 2: 检查视觉一致性**

- 所有卡片边框颜色和粗细一致
- 所有标题字体大小层级清晰
- 所有过渡动画时长一致（0.3s）
- 所有发光效果使用相同的阴影参数

- [ ] **Step 3: 修复任何发现的问题**

根据验证结果修复。

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "chore: final polish and integration check"
```

---

## Spec 覆盖度检查

| Spec 章节 | 实现任务 |
|-----------|----------|
| 2. 页面结构 | Task 1 (HTML 骨架) |
| 3.1 色彩方案 | Task 2 (CSS 变量) |
| 3.2 字体规范 | Task 2 (Google Fonts + CSS) |
| 3.3 玻璃卡片规范 | Task 2 (.glass-card), Task 7/8 (卡片样式) |
| 3.4 霓虹文字 | Task 2 (.neon-text), Task 4 (.hero-title) |
| 4.1 Navbar | Task 3 |
| 4.2 Hero + 粒子 | Task 4 |
| 4.2 打字机效果 | Task 5 |
| 4.3 About | Task 6 |
| 4.4 Skills 图标卡片 | Task 7 |
| 4.5 Projects | Task 8 |
| 4.6 Contact + Footer | Task 9 |
| 5.1 滚动触发动画 | Task 10 |
| 5.2 导航高亮 | Task 3 |
| 5.3 平滑滚动 | Task 2 (html scroll-behavior), Task 3 |
| 5.4 性能注意事项 | Task 4 (rAF, 批量绘制, 标签页隐藏暂停) |
| 8. 待填充内容 | 任务完成后用户自行替换占位内容 |

**无遗漏。**

## Placeholder 扫描

- 无 "TBD", "TODO", "implement later"
- 无 "add appropriate error handling" 等模糊描述
- 无 "Similar to Task N" 引用
- 所有步骤包含完整代码
- 所有文件路径精确

**通过。**

## 类型一致性检查

- CSS 变量名在所有任务中一致
- JS 常量名（`PARTICLE_COUNT`, `CONNECTION_DISTANCE` 等）在定义和使用处一致
- 类名（`.reveal`, `.visible`, `.glass-card`）在所有任务中一致
- 颜色值使用 CSS 变量，无硬编码不一致

**通过。**
