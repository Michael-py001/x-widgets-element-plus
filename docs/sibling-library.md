# 姊妹库：x-widgets-antdv

`x-widgets-antdv` 是同一套 widget 家族的姊妹库，面向 **Ant Design Vue 4**。它与本包（`x-widgets-element-plus`，面向 Element Plus 2）共享同一套「schema 优先」的 API 设计：字段声明一次，由组件桥接渲染成表单与表格。

两个包面向不同 UI 框架，是分别构建、独立发布的库。

## 如何选择

- 已有项目使用 **Element Plus** 技术栈 → 选择本包 `x-widgets-element-plus`。
- 已有项目使用 **Ant Design Vue** 技术栈 → 选择姊妹库 `x-widgets-antdv`。
- 同屏混用两个框架的插件与样式并不能获得 API 一致性，反而会带来冲突，请勿这样做。

## 名称与行为不可互换

虽然概念相通，但组件名、schema 字段支持、表格与插槽约定遵循各自框架的原生契约。例如本包导出 `Autocomplete`，Ant Design Vue 包拼写为 `AutoComplete`；表格分别使用 `data`/`TableColumn` 与 `dataSource`/columns。迁移时请按目标包的导出清单与类型逐一核对，不要静默映射不受支持的 props。详见[跨库兼容性](/components/compatibility)。

## 安装姊妹库

```sh
npm install x-widgets-antdv vue ant-design-vue @ant-design/icons-vue vue-router
```

## 姊妹库文档

- 文档站点：https://michael-py001.github.io/x-widgets-antdv/
