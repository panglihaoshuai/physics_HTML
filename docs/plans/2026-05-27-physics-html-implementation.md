# Physics HTML Classroom Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 构建三个可独立运行的初中物理课堂演示 HTML 模块：凸透镜成像、电学综合、浮力计算。

**Architecture:** 采用多 HTML 模块 + 共享原生 JS/CSS 的结构。运行时优先零依赖，增强依赖本地化到 `vendor/`，每个模块独立打开并共享统一教学状态、公式、错题和 UI 组件。

**Tech Stack:** HTML, CSS, JavaScript, Canvas, SVG, localStorage; optional KaTeX, Three.js, GSAP; optional dev tools Node.js, Vite, Playwright.

---

## 执行原则

本计划面向 OpenCode / ohmyopencode / Claude Code agent。每个任务都应小步执行、可验证、可回滚。

如果由 Codex 主会话执行，Codex 负责核心实现和最终验收。如果由 Claude Code 子代理执行，子代理只执行指定 Task，不得擅自跨任务改动架构。

草稿输出目录：

```text
working/tmp/draft/generated/
```

正式实现目录：

```text
index.html
modules/
shared/
vendor/
tests/
docs/
```

## Task 1: 项目骨架

**Files:**

- Create: `index.html`
- Create: `modules/lens.html`
- Create: `modules/electricity.html`
- Create: `modules/buoyancy.html`
- Create: `shared/styles.css`
- Create: `shared/core.js`
- Create: `shared/ui.js`
- Create: `shared/formula.js`
- Create: `shared/storage.js`
- Modify: `README.md`

**Step 1: 建立最小 HTML 页面**

创建 `index.html`，包含三个模块入口链接：

```html
<a href="./modules/lens.html">凸透镜成像</a>
<a href="./modules/electricity.html">电学综合</a>
<a href="./modules/buoyancy.html">浮力计算</a>
```

**Step 2: 建立三个模块占位页**

每个模块页必须引用共享 CSS 和 JS：

```html
<link rel="stylesheet" href="../shared/styles.css">
<script src="../shared/core.js" defer></script>
<script src="../shared/ui.js" defer></script>
<script src="../shared/formula.js" defer></script>
<script src="../shared/storage.js" defer></script>
```

**Step 3: 加入统一页面结构**

每个模块页使用：

```html
<main class="lesson-shell" data-module="lens">
  <header class="lesson-header"></header>
  <section class="lesson-stage"></section>
  <aside class="lesson-controls"></aside>
  <section class="lesson-panel"></section>
  <section class="lesson-practice"></section>
</main>
```

**Step 4: 验证**

双击打开：

```text
index.html
modules/lens.html
modules/electricity.html
modules/buoyancy.html
```

Expected:

- 页面打开。
- 无网络也能显示。
- 控制台没有阻塞错误。

**Step 5: Commit**

```bash
git add index.html modules shared README.md
git commit -m "feat: scaffold physics classroom html modules"
```

## Task 2: 共享课程状态机

**Files:**

- Modify: `shared/core.js`
- Modify: `shared/ui.js`
- Modify: `modules/lens.html`
- Modify: `modules/electricity.html`
- Modify: `modules/buoyancy.html`

**Step 1: 实现阶段常量**

在 `shared/core.js` 中添加：

```js
const PHYSICS_LESSON_PHASES = [
  "hook",
  "explore",
  "pattern",
  "formula",
  "misconception",
  "exam-transfer",
  "mistake-book",
  "blackboard"
];
```

**Step 2: 实现模块注册**

提供：

```js
window.PhysicsClassroom = {
  phases: PHYSICS_LESSON_PHASES,
  registerModule(config) {},
  getModuleState(moduleId) {},
  setPhase(moduleId, phase) {}
};
```

**Step 3: 实现阶段导航 UI**

`shared/ui.js` 根据阶段生成按钮：

```text
导入
实验
规律
公式
误区
中考
错题
板书
```

**Step 4: 验证**

打开每个模块：

- 点击阶段按钮。
- 页面显示当前阶段。
- 重置后回到导入。

**Step 5: Commit**

```bash
git add shared/core.js shared/ui.js modules
git commit -m "feat: add shared lesson phase engine"
```

## Task 3: 共享公式和错题能力

**Files:**

- Modify: `shared/formula.js`
- Modify: `shared/storage.js`
- Modify: `shared/ui.js`

**Step 1: 实现公式渲染降级**

`shared/formula.js` 提供：

```js
function renderFormula({ target, latex, fallback, substitutions, result }) {
  const element = typeof target === "string" ? document.querySelector(target) : target;
  if (!element) return;

  element.innerHTML = "";
  const formula = document.createElement("div");
  formula.className = "formula-main";

  if (window.katex && latex) {
    window.katex.render(latex, formula, { throwOnError: false });
  } else {
    formula.textContent = fallback || latex || "";
  }

  element.appendChild(formula);
}
```

**Step 2: 实现错题存储**

`shared/storage.js` 提供：

```js
const MISTAKE_KEY = "physics-html-mistakes-v1";

function loadMistakes() {
  try {
    return JSON.parse(localStorage.getItem(MISTAKE_KEY) || "[]");
  } catch {
    return [];
  }
}

function saveMistake(record) {
  try {
    const mistakes = loadMistakes();
    mistakes.push(record);
    localStorage.setItem(MISTAKE_KEY, JSON.stringify(mistakes));
    return true;
  } catch {
    return false;
  }
}
```

**Step 3: 验证 storage 失败降级**

临时模拟 localStorage 抛错，页面不能崩溃，错题区显示“本次可查看，无法持久保存”。

**Step 4: Commit**

```bash
git add shared/formula.js shared/storage.js shared/ui.js
git commit -m "feat: add formula and mistake utilities"
```

## Task 4: 凸透镜成像模块

**Files:**

- Modify: `modules/lens.html`
- Modify: `shared/styles.css`
- Optional Create: `tests/lens-state.test.mjs`

**Step 1: 写纯计算函数**

实现：

```js
function computeLensState({ objectDistance, focalLength, objectHeight }) {
  if (objectDistance === focalLength) {
    return { zone: "at-focus", imageType: "none", conclusion: "u = f，出射光近似平行，像在无穷远处。" };
  }

  const imageDistance = 1 / (1 / focalLength - 1 / objectDistance);
  const magnification = Math.abs(imageDistance / objectDistance);

  return {
    imageDistance,
    magnification,
    imageHeight: objectHeight * magnification,
    imageType: imageDistance > 0 ? "real" : "virtual",
    orientation: imageDistance > 0 ? "inverted" : "upright"
  };
}
```

**Step 2: 建立控件**

必须包含：

- 物距 `u`
- 焦距 `f`
- 物体高度 `h`

**Step 3: 绘制光路**

使用 SVG 或 Canvas 绘制：

- 光轴
- 凸透镜
- 焦点
- 二倍焦点
- 物体
- 像
- 至少两条关键光线

**Step 4: 增加教学阶段内容**

补齐：

- 现象导入
- 规律表
- 公式代入
- 易错面板
- 训练题
- 错题区
- 板书总结

**Step 5: 验证**

手动检查：

- `u > 2f`
- `u = 2f`
- `f < u < 2f`
- `u = f`
- `u < f`

Expected:

- 像的正倒、大小、虚实和位置正确。

**Step 6: Commit**

```bash
git add modules/lens.html shared/styles.css tests
git commit -m "feat: implement lens classroom module"
```

## Task 5: 电学综合模块

**Files:**

- Modify: `modules/electricity.html`
- Modify: `shared/styles.css`
- Optional Create: `tests/electricity-state.test.mjs`

**Step 1: 实现电路计算函数**

至少支持：

- 串联
- 并联
- 简单混联
- 开路
- 支路断开

建议函数：

```js
function computeCircuitState({ circuitType, voltage, resistors, switches, fault }) {
  return {
    equivalentResistance,
    totalCurrent,
    branchCurrents,
    componentVoltages,
    powers,
    activePaths,
    warnings
  };
}
```

**Step 2: 建立控件**

必须包含：

- 电路类型
- 电源电压
- 电阻 R1、R2、R3
- 开关状态
- 故障状态

**Step 3: 绘制电路图**

使用 SVG 绘制：

- 电源
- 开关
- 灯泡或电阻
- 支路
- 电流方向
- 电表或示数面板

**Step 4: 实现电流动态**

用 CSS 动画或 SVG stroke-dashoffset 表示电流路径。开路时动画停止或被截断。

**Step 5: 增加训练题**

至少 3 道：

- 串并联判断
- 电表示数变化
- 故障判断

**Step 6: 验证**

手动检查：

- 串联电流相等。
- 并联电压相等。
- 支路断开不影响无关支路。
- 功率数值与当前变量一致。

**Step 7: Commit**

```bash
git add modules/electricity.html shared/styles.css tests
git commit -m "feat: implement electricity classroom module"
```

## Task 6: 浮力计算模块

**Files:**

- Modify: `modules/buoyancy.html`
- Modify: `shared/styles.css`
- Optional Create: `tests/buoyancy-state.test.mjs`

**Step 1: 实现浮力计算函数**

建议：

```js
function computeBuoyancyState({ liquidDensity, objectDensity, objectVolume, submergedRatio }) {
  const g = 9.8;
  const displacedVolume = objectVolume * submergedRatio;
  const buoyantForce = liquidDensity * g * displacedVolume;
  const weight = objectDensity * objectVolume * g;
  return {
    displacedVolume,
    buoyantForce,
    weight,
    netForce: buoyantForce - weight
  };
}
```

**Step 2: 建立控件**

必须包含：

- 液体密度
- 物体密度
- 物体体积
- 浸入比例或浸入深度

**Step 3: 绘制实验剖面**

显示：

- 容器
- 液面
- 物体
- 浸入部分
- 排开液体体积
- 浮力和重力箭头

**Step 4: 增加图像**

显示浮力随排开液体体积变化的图像。完全浸没后强调平台段。

**Step 5: 增加训练题**

至少 3 道：

- 浮力计算
- 浮沉条件
- 深度误区判断

**Step 6: 验证**

手动检查：

- 浸没前浮力随浸入比例增加。
- 浸没后浮力不随深度继续增加。
- 漂浮、悬浮、下沉判断正确。

**Step 7: Commit**

```bash
git add modules/buoyancy.html shared/styles.css tests
git commit -m "feat: implement buoyancy classroom module"
```

## Task 7: 统一训练和错题体验

**Files:**

- Modify: `shared/ui.js`
- Modify: `shared/storage.js`
- Modify: `modules/lens.html`
- Modify: `modules/electricity.html`
- Modify: `modules/buoyancy.html`

**Step 1: 建立通用题目渲染**

支持：

- 单选题
- 判断题
- 简答提示题

**Step 2: 建立错因分类**

统一错因字段：

```text
变量关系错误
模型识别错误
公式代入错误
单位错误
图像读取错误
生活情境迁移错误
```

**Step 3: 建立错题区**

错题区必须能：

- 按模块显示错题。
- 显示错因。
- 显示正确解释。
- 一键回到模型预设。

**Step 4: 验证**

每个模块故意做错 1 题，错题区必须出现记录。

**Step 5: Commit**

```bash
git add shared/ui.js shared/storage.js modules
git commit -m "feat: unify practice and mistake flows"
```

## Task 8: 视觉 polish 和教师模式

**Files:**

- Modify: `shared/styles.css`
- Modify: `shared/ui.js`
- Modify: `index.html`
- Modify: `modules/lens.html`
- Modify: `modules/electricity.html`
- Modify: `modules/buoyancy.html`

**Step 1: 实现教师模式**

教师模式要求：

- 放大主视觉和关键数值。
- 隐藏次要说明。
- 保留重置、阶段切换、板书总结。

**Step 2: 实现响应式布局**

检查：

- 1440x900
- 1920x1080
- 390x844

**Step 3: 优化板书总结**

每个模块板书必须一屏读完：

- 关键图像
- 公式
- 条件
- 易错点
- 答题句式

**Step 4: 验证**

手动截图或浏览器检查，确认没有文本溢出和控件重叠。

**Step 5: Commit**

```bash
git add shared/styles.css shared/ui.js index.html modules
git commit -m "feat: polish classroom presentation mode"
```

## Task 9: 可选依赖本地化

**Files:**

- Modify: `README.md`
- Modify: `vendor/README.md`
- Optional Modify: `shared/formula.js`
- Optional Modify: `modules/lens.html`
- Optional Modify: `modules/buoyancy.html`

**Step 1: 判断是否需要依赖**

优先不引入。如果公式显示、3D 或动画确实明显提升课堂效果，再引入。

候选：

- KaTeX：公式。
- Three.js：3D。
- GSAP：动画。

**Step 2: 本地化依赖**

把浏览器可加载文件复制到：

```text
vendor/katex/
vendor/three/
vendor/gsap/
```

**Step 3: 加载时降级**

任何依赖缺失时，页面必须仍能运行核心教学功能。

**Step 4: README 更新**

写清：

- 要装什么。
- 为什么装。
- 放在哪里。
- 不装时会怎样。

**Step 5: Commit**

```bash
git add README.md vendor shared modules
git commit -m "docs: document optional local vendor dependencies"
```

## Task 10: 最终验证和交付

**Files:**

- Modify: `README.md`
- Modify: `docs/specs/quality-gates.md` if validation process changes

**Step 1: 运行静态检查**

```bash
rg "https?://" index.html modules shared vendor
```

Expected:

- 不存在 CDN 或远程运行时依赖。

**Step 2: 打开模块**

逐个双击或用浏览器打开：

```text
index.html
modules/lens.html
modules/electricity.html
modules/buoyancy.html
```

Expected:

- 均可运行。

**Step 3: 走完教学闭环**

每个模块检查：

- 导入
- 实验
- 规律
- 公式
- 误区
- 中考
- 错题
- 板书

**Step 4: 验证 Git 状态**

```bash
git status -sb
```

Expected:

- 只有预期改动或工作树干净。

**Step 5: Commit**

```bash
git add README.md docs index.html modules shared vendor tests
git commit -m "chore: finalize physics html classroom phase one"
```

## 子代理拆分建议

适合子代理：

- 训练题草稿。
- 错因分类草稿。
- 板书总结文案。
- 模块 HTML 初稿。
- 静态验证报告。

不适合子代理：

- 最终架构变更。
- 共享状态机重构。
- 依赖策略调整。
- GitHub 发布。
- 最终验收。

推荐调度：

```bash
claude -p --agent codex-testdata-generator --permission-mode bypassPermissions "为凸透镜模块生成 6 道河北中考方向训练题草稿，必须包含答案、解析、错因分类和模型跳转建议，输出到 working/tmp/draft/generated/lens-exercises.md。"
```

```bash
claude -p --agent codex-small-fix-worker --permission-mode bypassPermissions "只实现 Task 4 中凸透镜模块的纯计算函数和基础控件，不改其他模块。完成后汇报修改文件和手动验证结果。"
```

```bash
claude -p --agent codex-validation-runner --permission-mode bypassPermissions "按 docs/specs/quality-gates.md 验证三个模块，输出失败项、复现步骤和建议修复，不要改文件。"
```

## Plan complete

Plan complete and saved to `docs/plans/2026-05-27-physics-html-implementation.md`.

Two execution options:

1. Subagent-Driven：本会话继续调度新子代理逐任务执行，Codex 每步审查。
2. Parallel Session：另开会话使用 executing-plans，批量执行并设置检查点。

本仓库建议选择 Subagent-Driven，因为教学内容、物理正确性和视觉呈现需要主工程负责人频繁验收。
