# core-ui

一套基于 Vue 3 + TypeScript 的企业级 UI 组件库。

## 特性

- **Vue 3 原生支持**：基于 Vue 3.2+ 和 Composition API 开发
- **TypeScript 支持**：完整的类型定义
- **按需引入**：支持按需加载，减少打包体积
- **主题定制**：支持 CSS 变量主题定制
- **丰富的组件**：包含 30+ 常用组件

## 安装

```bash
npm install core-ui
```

## 快速开始

### 全局引入

```typescript
import { createApp } from 'vue'
import App from './App.vue'
import CoreUI from 'core-ui'
import 'core-ui/dist/style.css'

const app = createApp(App)
app.use(CoreUI)
app.mount('#app')
```

### 按需引入

```typescript
import { mButton, mInput } from 'core-ui'
import 'core-ui/dist/style.css'

app.component('mButton', mButton)
app.component('mInput', mInput)
```

## 组件列表

### 基础组件

| 组件 | 说明 |
|------|------|
| Button 按钮 | 触发操作 |
| Icon 图标 | 图标组件 |
| Space 间距 | 间距组件 |
| Badge 徽标 | 徽标组件 |
| Divider 分割线 | 分割线组件 |

### 布局组件

| 组件 | 说明 |
|------|------|
| Layout 布局 | 栅格布局（Row / Col） |

### 表单组件

| 组件 | 说明 |
|------|------|
| Input 输入框 | 文本输入 |
| Textarea 文本域 | 多行文本输入 |
| Select 选择器 | 下拉选择 |
| Checkbox 多选框 | 多选 |
| Radio 单选框 | 单选 |
| Switch 开关 | 开关切换 |
| DatePicker 日期选择器 | 日期选择 |
| ColorPicker 颜色选择器 | 颜色选择 |
| Optfile 文件选择 | 文件上传 |

### 导航组件

| 组件 | 说明 |
|------|------|
| Menu 菜单 | 导航菜单 |
| DropDown 下拉菜单 | 下拉菜单 |
| Tabs 标签页 | 标签页切换 |
| Breadcrumb 面包屑 | 面包屑导航 |
| Pagination 分页 | 分页器 |

### 数据展示

| 组件 | 说明 |
|------|------|
| Table 表格 | 数据表格 |
| Tree 树形控件 | 树形数据展示 |
| Collapse 折叠面板 | 折叠展开内容 |
| Progress 进度条 | 进度展示 |

### 反馈组件

| 组件 | 说明 |
|------|------|
| Modal 对话框 | 模态对话框 |
| Drawer 抽屉 | 侧滑抽屉 |
| Message 消息提示 | 全局消息 |
| Confirm 确认框 | 二次确认弹窗 |
| Popover 气泡弹出 | 气泡提示 |
| Loading 加载 | 加载指示器 |
| Backtop 回到顶部 | 回到顶部按钮 |

## 开发

### 环境要求

- Node.js 18+
- npm 7+

### 启动开发

```bash
# 安装依赖
npm install

# 启动开发服务器（端口 3002）
npm run dev

# 启动文档站点
npm run docs:dev

# 构建组件库
npm run build

# 运行测试
npm run test
```

## 项目结构

```
core-ui/
├── docs/                 # VitePress 文档站点
│   └── components/       # 各组件文档页
├── packages/             # 组件源码
│   ├── button/           # 按钮组件
│   ├── input/            # 输入框组件
│   ├── ...               # 其他组件
│   └── index.js          # 组件库入口
├── src/                  # 开发预览应用
├── dist/                 # 构建产物
└── package.json
```

## LICENSE

MIT
