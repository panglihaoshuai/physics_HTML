# 模块契约

本文定义每个物理教学模块必须满足的结构、数据、交互和错题规范。任何新模块都必须遵守本契约。

## 文件契约

每个模块是一个可独立运行的 HTML 文件：

```text
modules/{module-id}.html
```

第一阶段模块：

```text
modules/lens.html
modules/electricity.html
modules/buoyancy.html
```

模块可以引用：

```text
../shared/styles.css
../shared/core.js
../shared/ui.js
../shared/formula.js
../shared/storage.js
../vendor/*
```

模块不得引用：

- CDN
- 远程图片
- 远程字体
- 必须通过 dev server 才能加载的资源

## 页面结构契约

每个模块必须包含以下区域：

```html
<main class="lesson-shell" data-module="module-id">
  <header class="lesson-header"></header>
  <section class="lesson-stage"></section>
  <aside class="lesson-controls"></aside>
  <section class="lesson-panel"></section>
  <section class="lesson-practice"></section>
</main>
```

语义可以调整，但必须保留等价功能：

- `lesson-header`：模块标题、导航、教师模式、重置。
- `lesson-stage`：主实验可视化。
- `lesson-controls`：变量控制。
- `lesson-panel`：公式、规律、误区、当前结论。
- `lesson-practice`：训练题、错题、板书总结。

## 教学状态契约

每个模块必须实现以下教学阶段：

```js
const lessonPhases = [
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

阶段说明：

- `hook`：现象导入。
- `explore`：变量操控。
- `pattern`：规律显形。
- `formula`：公式落地。
- `misconception`：易错暴露。
- `exam-transfer`：中考迁移。
- `mistake-book`：错题沉淀。
- `blackboard`：板书总结。

页面必须允许老师一键切换阶段，也允许学生顺序推进。

## 模块元数据契约

每个模块必须声明元数据：

```js
const moduleMeta = {
  id: "lens",
  title: "凸透镜成像",
  gradeBand: "初中物理",
  textbook: "人教版",
  examRegion: "河北中考方向",
  classroomPriority: true,
  runtime: {
    offline: true,
    standaloneHtml: true,
    optionalVendor: ["katex"]
  },
  learningGoals: [
    "能通过物距和焦距关系判断像的性质"
  ],
  misconceptions: [
    {
      id: "lens-real-virtual",
      title: "实像和虚像混淆",
      diagnosis: "把反向延长线交点当作实际光线会聚点"
    }
  ]
};
```

字段要求：

- `id` 必须与文件名一致。
- `learningGoals` 至少 3 条。
- `misconceptions` 至少 3 条。
- `runtime.offline` 必须为 `true`。

## 变量契约

每个模块必须声明变量列表：

```js
const controls = [
  {
    id: "objectDistance",
    label: "物距 u",
    type: "range",
    min: 5,
    max: 120,
    step: 1,
    value: 60,
    unit: "cm",
    teachingHint: "先观察 u 与 f、2f 的关系"
  }
];
```

要求：

- 每个模块至少 3 个变量。
- 每个变量必须有中文标签和单位。
- 控件变化必须触发图形、数值、结论更新。
- 变量不得只改变文字，不改变模型。

## 计算契约

每个模块必须把计算逻辑集中到纯函数中，避免散落在 DOM 操作里。

示例：

```js
function computeLensState(input) {
  const { objectDistance, focalLength, objectHeight } = input;
  return {
    imageDistance,
    magnification,
    imageType,
    orientation,
    teachingZone
  };
}
```

要求：

- 输入和输出用对象。
- 不直接读写 DOM。
- 可被测试脚本调用。
- 极端值要有清晰处理，例如 `u = f`。

## 可视化契约

每个模块必须提供一个主视觉模型。

凸透镜：

- 主视觉为光路图。
- 必须显示焦点、二倍焦点、物体、像、至少两条关键光线。

电学：

- 主视觉为电路图。
- 必须显示电源、开关、电阻或灯泡、支路、电流方向、电表或示数区域。

浮力：

- 主视觉为液体容器和物体。
- 必须显示浸入体积、排开液体、重力箭头、浮力箭头。

## 公式契约

公式必须支持两种模式：

1. 无依赖文本模式。
2. KaTeX 增强模式。

公式组件接口建议：

```js
renderFormula({
  target,
  latex: "F_{浮}=\\rho_{液}gV_{排}",
  fallback: "F浮 = ρ液 g V排",
  substitutions: [
    ["ρ液", "1000 kg/m³"],
    ["V排", "0.0008 m³"]
  ],
  result: "F浮 = 7.84 N"
});
```

若 KaTeX 不存在，必须显示 `fallback`，不能报错。

## 训练题契约

每个模块至少 3 道训练题：

```js
const exercises = [
  {
    id: "lens-q1",
    type: "single-choice",
    stem: "当 u > 2f 时，凸透镜所成的像是？",
    options: [
      "倒立缩小实像",
      "倒立放大实像",
      "正立放大虚像",
      "不成像"
    ],
    answer: 0,
    examFocus: "河北中考方向：成像规律判断",
    misconceptionId: "lens-zone-memory",
    explanation: "u > 2f 时，像在 f 与 2f 之间，倒立缩小，是照相机原理。",
    modelJump: {
      phase: "explore",
      preset: { objectDistance: 70, focalLength: 20 }
    }
  }
];
```

要求：

- 不得冒充真题。
- 可以标注“河北中考方向”。
- 每题必须有错因映射。
- 每题必须有回到模型的入口。

## 错题契约

错题记录结构：

```js
const mistakeRecord = {
  moduleId: "lens",
  exerciseId: "lens-q1",
  selected: 2,
  answer: 0,
  misconceptionId: "lens-zone-memory",
  createdAt: "2026-05-27T00:00:00.000Z",
  reviewCount: 0
};
```

存储建议：

```text
localStorage key: physics-html-mistakes-v1
```

要求：

- storage 失败时页面不能崩溃。
- 错题列表要按模块分组。
- 点击错题能看到解释和回到模型按钮。

## 教师模式契约

每个模块必须支持教师模式：

- 放大关键数值。
- 隐藏非必要说明。
- 提供一键重置。
- 提供一键板书总结。
- 适合 16:9 投屏。

教师模式不要求复杂权限，只是 UI 状态。

## 可访问性契约

最低要求：

- 控件有 label。
- 按钮能键盘聚焦。
- 颜色不是唯一信息来源。
- 关键结论有文字输出。
- 重要数值变化不只靠动画表达。
