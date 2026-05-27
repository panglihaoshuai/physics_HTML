# AGENTS.md

本文件定义 OpenCode / ohmyopencode / Claude Code agent 在本仓库中的工作规则。所有 agent 必须优先阅读本文件，再阅读 `docs/plans/` 和 `docs/specs/`。

## 总目标

搭建一个面向初中物理课堂演示的 HTML 教学软件。第一阶段完成三个样板模块：

1. 凸透镜成像
2. 电学综合
3. 浮力计算

核心要求：

- 不同模块拆成不同 HTML 文件运行。
- 每个模块都能双击 HTML 独立打开。
- 优先零依赖；确需增强效果时，依赖必须本地化到 `vendor/`。
- 教学框架一致，表现形式区分明显。
- 课堂演示优先，训练和错题为辅助但必须闭环。

## 项目负责人职责

Codex 是主工程负责人和技术负责人，负责：

- 需求澄清、架构设计、任务拆解、文档生成
- 子代理调度与协调
- 核心实现、复杂 debug、质量门禁、最终验收
- GitHub 上传、PR、CI/CD、部署管理
- 调用 Superpowers skill 完成流程自动化、计划和验收

Claude Code 子代理负责：

- 低风险、可验证、可批量化、机械化任务
- 题型草稿、错因表、文案初稿、样例数据、模块局部实现
- 自校验、自修复，并输出清晰汇报

Claude Code 子代理不负责：

- 架构定型
- 核心状态机
- 最终合并
- 依赖策略变更
- 发布和部署决策

## 优先 Agent

默认优先使用：

- `codex-project-scanner`
- `codex-batch-worker`
- `codex-batch-reviewer`
- `codex-doc-drafter`
- `codex-testdata-generator`
- `codex-small-fix-worker`
- `codex-validation-runner`

优先命令模板：

```bash
claude -p --agent {agent-name} --permission-mode bypassPermissions "{明确任务说明}"
```

示例：

```bash
claude -p --agent codex-project-scanner --permission-mode bypassPermissions "阅读 README.md、AGENTS.md、docs/plans 和 docs/specs，输出当前实现状态、缺口清单、下一步建议。不要改文件。"
```

```bash
claude -p --agent codex-testdata-generator --permission-mode bypassPermissions "只为 docs/plans/2026-05-27-physics-html-implementation.md 中指定的电学 Task 生成河北中考方向训练题草稿，输出到 working/tmp/draft/generated/electricity-exercises.md，并附错因分类。"
```

```bash
claude -p --agent codex-validation-runner --permission-mode bypassPermissions "根据 docs/specs/quality-gates.md 验证 modules/lens.html、modules/electricity.html、modules/buoyancy.html，输出通过项、失败项、复现步骤。不要自动修改。"
```

## 工作流

每轮任务必须按以下顺序推进：

1. 明确任务范围。
2. 读取相关文档和当前代码。
3. 判断是否需要子代理。
4. 子代理只输出到 `working/tmp/draft/generated/` 或明确指定的低风险文件。
5. Codex 审查子代理产出。
6. Codex 合并正式实现。
7. 运行质量门禁。
8. 汇报使用的 agent / skill、产出、自校验、修复、最终验收和是否更新规则。

## 教学设计硬约束

每个模块必须遵守同一节奏：

```text
现象导入 -> 变量操控 -> 规律显形 -> 公式落地 -> 易错暴露 -> 中考迁移 -> 错题沉淀 -> 板书总结
```

每个模块必须包含：

- 至少一个可操作实验区域
- 至少三个可调变量
- 变量变化导致的即时可视化反馈
- 公式或数量关系的动态呈现
- 典型误区说明
- 至少三道河北中考方向训练题
- 错题显示、错因记录、重新训练入口
- 一屏板书式总结

禁止：

- 只做静态文字说明
- 只堆题目不做实验演示
- 模块之间 UI 和节奏完全割裂
- 依赖 CDN
- HTML 打开后必须依赖 dev server 才能运行

## 技术架构约束

运行时优先使用：

- HTML
- CSS
- 原生 JavaScript
- Canvas
- SVG
- localStorage

增强依赖允许使用：

- KaTeX：公式渲染
- Three.js：3D 演示
- GSAP：高级动画

依赖规则：

- 默认实现必须能在没有第三方库时降级运行。
- 若引用依赖，必须从 `vendor/` 相对路径加载。
- README 必须写清依赖名称、用途、放置目录和离线运行方式。
- 不允许从 CDN 引入运行时脚本或样式。

## 文件结构约定

目标结构：

```text
index.html
modules/
  lens.html
  electricity.html
  buoyancy.html
shared/
  styles.css
  core.js
  ui.js
  formula.js
  storage.js
vendor/
docs/
  plans/
  specs/
working/
  tmp/
    draft/
      generated/
```

正式代码只放在：

- `index.html`
- `modules/`
- `shared/`
- `vendor/`
- `tests/`
- `docs/`

草稿和子代理中间产物放在：

- `working/tmp/draft/generated/`

## 模块边界

### 凸透镜成像

必须实现：

- 物距滑块
- 焦距滑块
- 物体高度滑块
- 光线追迹
- 像距、放大率、正倒、虚实显示
- 照相机、投影仪、放大镜迁移
- 透镜成像公式展示

### 电学综合

必须实现：

- 串联、并联、混联切换
- 开关、开路、支路控制
- 电压、电阻、电流调节
- 电流路径可视化
- 电压分配、电流分配、功率计算
- 故障判断训练

### 浮力计算

必须实现：

- 液体密度调节
- 物体密度调节
- 物体体积调节
- 浸入深度调节
- 排开液体体积显示
- 浮力、重力、支持力或拉力受力图
- 浮沉状态判断

## 质量门禁

任何实现合并前必须满足：

- 三个模块 HTML 都能独立打开。
- 断网可运行。
- 没有控制台阻塞错误。
- 主要交互控件可用。
- 公式、数值、图形变化一致。
- 错题流程可走通。
- 投屏宽屏布局可用。
- README 依赖说明准确。

详细标准见 `docs/specs/quality-gates.md`。

## 汇报格式

每轮结束必须汇报：

```text
使用的子代理 / agent / skill:
产出内容:
自校验和修复结果:
Codex 最终验收结果:
是否更新规则、门禁或文档:
未完成事项:
```

如果未调用子代理，也必须说明“未调用子代理，原因是当前任务属于核心设计或最终验收”。
