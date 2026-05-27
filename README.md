# Physics HTML

面向初中物理课堂演示的可视化、可交互 HTML 教学项目。第一阶段聚焦人教版初中物理重难点中的三个样板模块：

- 凸透镜成像
- 电学综合
- 浮力计算

项目目标不是先做一个题库网页，而是做一个老师上课能直接打开、投屏、操作、讲清楚概念和公式变化的教学软件。

## 当前状态

本仓库当前是 **agent-ready planning scaffold**：已经包含工程规则、教学设计、模块契约、实施计划和质量门禁。后续 OpenCode / ohmyopencode / Claude Code agent 可以直接按这些文档执行实现。

入口文件规划：

```text
index.html
modules/lens.html
modules/electricity.html
modules/buoyancy.html
shared/
vendor/
```

每个模块必须能独立双击打开，例如：

```text
modules/lens.html
modules/electricity.html
modules/buoyancy.html
```

`index.html` 只是课堂入口页，不是唯一运行入口。

## 运行原则

优先级从高到低：

1. 运行时零依赖：原生 HTML / CSS / JavaScript / Canvas / SVG。
2. 本地 vendor 增强：允许 KaTeX、Three.js、GSAP 等库，但必须放在 `vendor/` 并用相对路径引用。
3. 开发期工具：允许 Node.js、Vite、Playwright 等工具提升开发和验证效率，但课堂运行不能依赖 dev server。

课堂使用时的目标是：

- 无网络也能运行。
- 点击 HTML 文件即可打开。
- 模块之间教学逻辑一致，但交互形式和内容表达有区别。
- 适合老师投屏演示，优先把抽象概念、公式、变量关系变成可操作实验。

## 可选依赖

运行时默认不需要安装依赖。若实现阶段决定启用增强显示，建议把浏览器可直接加载的文件放进 `vendor/`：

```text
vendor/katex/
vendor/three/
vendor/gsap/
```

建议用途：

- `KaTeX`：LaTeX 公式渲染，适合欧姆定律、电功率、浮力公式、透镜成像公式。
- `Three.js`：可选 3D 光具座、容器、物体浸入演示。
- `GSAP`：更顺滑的课堂动画、状态切换、粒子流动。

开发期可选安装：

```bash
npm install -D @playwright/test vite
npm install katex three gsap
```

注意：这些依赖只能服务开发或本地 vendor 复制。最终课堂打开的 HTML 不能依赖 CDN、网络或后台服务。

## 文档入口

- [AGENTS.md](./AGENTS.md)：OpenCode / ohmyopencode / Claude Code agent 工作规则。
- [产品与教学设计](./docs/plans/2026-05-27-physics-html-design.md)：第一阶段设计方向、模块教学结构、交互原则。
- [实施计划](./docs/plans/2026-05-27-physics-html-implementation.md)：可执行任务拆解、文件路径、验收命令。
- [模块契约](./docs/specs/module-contract.md)：每个教学模块必须满足的数据、界面、交互、错题规范。
- [质量门禁](./docs/specs/quality-gates.md)：交付前必须通过的运行、教学、视觉、代码和代理验收标准。

## 第一阶段完成定义

第一阶段完成时，仓库至少应包含：

```text
index.html
modules/lens.html
modules/electricity.html
modules/buoyancy.html
shared/styles.css
shared/core.js
shared/ui.js
shared/formula.js
shared/storage.js
README.md
AGENTS.md
```

每个模块都必须包含：

- 现象导入
- 可操作实验
- 变量变化
- 规律显形
- 公式落地
- 典型误区
- 河北中考方向训练
- 错题显示与错因记录
- 板书式总结

## Agent 快速开始

1. 先读 `AGENTS.md`。
2. 再读 `docs/plans/2026-05-27-physics-html-design.md`。
3. 按 `docs/plans/2026-05-27-physics-html-implementation.md` 从 Task 1 开始执行。
4. 每个任务完成后按 `docs/specs/quality-gates.md` 自检。
5. 低风险、机械化内容可以输出到 `working/tmp/draft/generated/`，由 Codex 最终验收后再合并进正式文件。

Claude Code 子代理优先命令模板：

```bash
claude -p --agent codex-batch-worker --permission-mode bypassPermissions "阅读 AGENTS.md 和 docs/plans/2026-05-27-physics-html-implementation.md，只执行指定 Task，输出产物、验证结果、修复记录。"
```
