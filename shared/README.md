# shared

本目录放置模块共享的样式和原生 JavaScript。

目标文件：

```text
styles.css
core.js
ui.js
formula.js
storage.js
```

原则：

- 物理计算逻辑与 DOM 更新分离。
- 通用 UI 不复制到每个模块。
- 运行时优先零依赖。
