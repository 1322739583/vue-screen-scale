# vue-screen-scale

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VSCode](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```

---

## 大屏展示 Demo 说明

访问路由 `/big-screen` 即可进入大屏展示页面。

- 左上区域：销售趋势柱状图
- 右侧区域：用户来源饼图
- 左下区域：活跃度折线图
- 响应式缩放，兼容多屏幕
- 代码结构规范，易扩展

如需扩展更多区域或图表，建议在 `src/views/BigScreen.vue` 按区域拆分组件。
