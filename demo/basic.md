# markdown 基本语法

## 📝 标题和列表图标

### 使用 Emoji 图标

#### 在标题中使用 Emoji

## 🚀 快速开始
## 📦 安装
## ⚙️ 配置
## 💡 提示和技巧
## ⚠️ 注意事项
## ✅ 完成

#### 在列表中使用 Emoji

- 📌 重要项目
- ✨ 新特性
- 🐛 Bug修复
- 📚 文档更新
- 🔥 热门功能
- 💻 代码示例
- 🎨 样式调整
- 🔧 工具配置

#### 常用 Emoji 分类

**状态类：**
- ✅ 完成
- ❌ 失败
- ⚠️ 警告
- ℹ️ 信息
- 🔴 错误
- 🟢 成功
- 🟡 警告
- 🔵 信息

**开发类：**
- 💻 代码
- 🐛 Bug
- 🔧 工具
- 📦 包
- 🚀 部署
- 🔒 安全
- 🔑 密钥
- 📝 文档

**方向类：**
- ➡️ 右箭头
- ⬅️ 左箭头
- ⬆️ 上箭头
- ⬇️ 下箭头
- 🔄 循环
- ↩️ 返回

### 使用 HTML 图标

#### Font Awesome 图标（需要引入CDN）

<i class="fa fa-home"></i> 首页
<i class="fa fa-user"></i> 用户
<i class="fa fa-cog"></i> 设置

#### 使用 SVG 图标

<svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
  <path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/>
</svg> SVG图标示例

### 自定义列表样式

通过CSS自定义列表图标，在 `custom.css` 中添加：

```css
/* 自定义无序列表图标 */
.custom-list {
  list-style: none;
  padding-left: 0;
}

.custom-list li::before {
  content: "✨ ";
  margin-right: 8px;
}

/* 彩色圆点列表 */
.color-list li:nth-child(1)::marker {
  color: #ff6b6b;
}
.color-list li:nth-child(2)::marker {
  color: #4ecdc4;
}
.color-list li:nth-child(3)::marker {
  color: #45b7d1;
}
```

使用：

<ul class="custom-list">
  <li>自定义图标项目1</li>
  <li>自定义图标项目2</li>
  <li>自定义图标项目3</li>
</ul>

### 任务列表（带复选框）

- [x] 已完成的任务
- [x] 另一个已完成的任务
- [ ] 未完成的任务
- [ ] 待处理的任务

```markdown
- [x] 已完成的任务
- [ ] 未完成的任务
```

### 带图标的有序列表

1. 🥇 第一步
2. 🥈 第二步
3. 🥉 第三步
4. 4️⃣ 第四步
5. 5️⃣ 第五步

### 徽章式图标

使用 shields.io 或自定义徽章：

<span style="display: inline-block; padding: 2px 8px; background: #42b983; color: white; border-radius: 3px; font-size: 12px;">新功能</span>
<span style="display: inline-block; padding: 2px 8px; background: #e74c3c; color: white; border-radius: 3px; font-size: 12px;">重要</span>
<span style="display: inline-block; padding: 2px 8px; background: #3498db; color: white; border-radius: 3px; font-size: 12px;">提示</span>

### 图标按钮样式

<a href="#" style="display: inline-flex; align-items: center; padding: 8px 16px; background: #42b983; color: white; text-decoration: none; border-radius: 4px;">
  📥 下载
</a>
<a href="#" style="display: inline-flex; align-items: center; padding: 8px 16px; background: #3498db; color: white; text-decoration: none; border-radius: 4px; margin-left: 8px;">
  🔗 查看更多
</a>

### 使用容器图标

::: tip 💡 提示
这是带有灯泡图标的提示框
:::

::: warning ⚠️ 警告
这是带有警告图标的警告框
:::

::: danger 🚫 危险
这是带有禁止图标的危险警告框
:::

::: info ℹ️ 信息
这是带有信息图标的信息框
:::

### 表格中的图标

| 状态 | 功能 | 优先级 |
|------|------|--------|
| ✅ | 用户登录 | 🔴 高 |
| ✅ | 数据展示 | 🟡 中 |
| ⏳ | 导出功能 | 🟢 低 |
| ❌ | 高级搜索 | 🟡 中 |

### 常用 Emoji 快速参考

**符号类：**
✅ ❌ ⚠️ ℹ️ ❓ ❗ 💡 🔔 🔕 🔒 🔓 🔑 🔍 🔎 ⭐ ✨ 💫

**手势类：**
👍 👎 👏 🙏 💪 ✊ 👊 ✋ 👋 👌 ✌️ 🤝 👆 👇 👈 👉

**表情类：**
😀 😃 😄 😁 😅 😂 🤣 😊 😇 🙂 😉 😍 😘 😗 😚 😋

**工作类：**
💼 📋 📌 📍 📎 📏 📐 📊 📈 📉 📧 📨 📩 💾 📁 📂

::: details 更多 Emoji 资源
- [Emojipedia](https://emojipedia.org/) - Emoji 百科全书
- [Emoji Copy](https://www.emojicopy.com/) - 快速复制 Emoji
- [GetEmoji](https://getemoji.com/) - Emoji 列表
- Windows: `Win + .` 打开 Emoji 面板
- Mac: `Cmd + Control + Space` 打开 Emoji 面板
:::

## 页面互相引用

### 内部链接（同站点）

链接到其他页面：
- [返回首页](/)
- [Markdown示例](/markdown-examples)
- [API示例](/api-examples)
- [当前页面标题](#表格)

### 链接语法格式

```markdown
[链接文字](/路径)
[链接到首页](/)
[链接到其他页面](/demo/basic)
[链接到标题锚点](#目录结构展示)
```

### 相对路径链接

当前在 `/demo/basic.md`：
- `[../index](../index)` - 上一级目录
- `[./other](./other)` - 同级目录
- `[/absolute/path](/absolute/path)` - 绝对路径

### 外部链接

[访问GitHub](https://github.com)
[VitePress官网](https://vitepress.dev)

外部链接会自动在新标签页打开。

### 页面内锚点链接

跳转到本页其他部分：
- [跳到表格](#表格)
- [跳到代码分组](#代码分组)
- [跳到流程图](#流程图和架构图mermaid)

::: tip 锚点规则
- 自动生成：标题会自动生成锚点ID
- 转换规则：中文和空格转为小写英文
- 手动指定：可以用 `## 标题 {#custom-id}` 自定义ID
:::

### 带自定义锚点的标题

```markdown
## 我的标题 {#my-custom-id}

然后用 [链接文字](#my-custom-id) 引用
```

## 表格


| 测试时间 | 电压 | 电流(A)|
|---------| :-----:| :------:|
| 10：12 | 1.2 | 2.68|
| 10：12 | 1.2 | 2.68|

:::details 点击查看代码
```c{3}
#include <stdio.h>
int main(void)
{
	printf("hello,world");
	return 0;
}
```
:::

## 代码分组

::: code-group

```js [config.js]
export default {
  name: 'VitePress',
  version: '1.0.0'
}
```

```ts [config.ts]
export default {
  name: 'VitePress',
  version: '1.0.0'
} as const
```

```python [config.py]
config = {
    'name': 'VitePress',
    'version': '1.0.0'
}
```

:::

## 控制台输出

输入命令：
```sh
$ npm install vitepress
$ npm run docs:dev
```

带输出结果：
```sh
$ npm run build
> build
> vitepress build

vitepress v1.0.0
✓ building client + server bundles...
✓ rendering pages...
build complete in 2.34s.
```

纯输出（无 $ 前缀）：
```
[vitepress] dev server running at:
  > Local: http://localhost:5173/
  > Network: use --host to expose
```

带高亮的错误输出：
```sh {2,4}
$ npm run dev
Error: Cannot find module 'vitepress'
    at Function.Module._resolveFilename
Error: Build failed
```

## 文字内容分组（需要安装插件）

如果要实现文字分组，需要安装 `vitepress-plugin-tabs` 插件：

::: code-group

```sh [npm]
npm install -D vitepress-plugin-tabs
```

```sh [yarn]
yarn add -D vitepress-plugin-tabs
```

```sh [pnpm]
pnpm add -D vitepress-plugin-tabs
```

:::

使用示例（安装插件后）：

```markdown
<!-- 使用 tabs 插件实现文字分组 -->
:::tabs
== Windows
在 Windows 系统上，使用以下步骤：
1. 打开命令提示符
2. 运行安装命令
3. 等待安装完成

== macOS
在 macOS 系统上，使用以下步骤：
1. 打开终端
2. 运行安装命令
3. 等待安装完成

== Linux
在 Linux 系统上，使用以下步骤：
1. 打开终端
2. 运行安装命令
3. 等待安装完成
:::
```

## 使用自定义容器实现简单分组

不需要插件的替代方案：

::: tip Windows 安装方式
1. 打开命令提示符（CMD）
2. 运行 `npm install`
3. 等待安装完成
:::

::: tip macOS 安装方式
1. 打开终端（Terminal）
2. 运行 `npm install`
3. 等待安装完成
:::

::: tip Linux 安装方式
1. 打开终端
2. 运行 `npm install`
3. 等待安装完成
:::

## 其他自定义容器类型

::: info 信息提示
这是一条信息提示
:::

::: warning 警告
这是一条警告信息
:::

::: danger 危险
这是一条危险警告
:::

::: details 点击展开更多
这里是隐藏的详细内容
:::

## 目录结构展示

### 方法1：使用纯文本
```
project/
├── src/
│   ├── components/
│   │   ├── Header.vue
│   │   └── Footer.vue
│   ├── views/
│   │   └── Home.vue
│   └── main.js
├── public/
│   └── index.html
├── package.json
└── README.md
```

### 方法2：使用 tree 命令输出
```sh
$ tree -L 2
.
├── .vitepress
│   ├── config.mts
│   └── theme
├── demo
│   └── basic.md
├── index.md
├── package.json
└── node_modules
```

### 方法3：带说明的目录结构
```
my-project/
├── .vitepress/          # VitePress 配置目录
│   ├── config.mts       # 站点配置文件
│   ├── theme/           # 主题自定义
│   │   ├── index.ts     # 主题入口
│   │   └── custom.css   # 自定义样式
│   └── cache/           # 构建缓存
├── demo/                # 示例文档
│   └── basic.md
├── index.md             # 首页
└── package.json         # 项目配置
```

### 方法4：高亮特定文件
```txt {4,8}
project/
├── src/
│   ├── components/
│   │   ├── Header.vue    # 重点关注
│   │   └── Footer.vue
│   └── main.js
├── public/
│   └── index.html        # 入口文件
└── package.json
```

### 方法5：折叠显示
::: details 查看完整目录结构
```
my-vitepress-site/
├── .vitepress/
│   ├── cache/
│   │   └── deps/
│   ├── config.mts
│   └── theme/
│       ├── custom.css
│       └── index.ts
├── demo/
│   └── basic.md
├── node_modules/
│   ├── vitepress/
│   └── vue/
├── api-examples.md
├── index.md
├── markdown-examples.md
├── package.json
└── package-lock.json
```
:::

## 流程图和架构图（Mermaid）

::: info 提示
VitePress 原生支持 Mermaid，直接使用 \`\`\`mermaid 代码块即可。
如果图表不显示，请确保已安装 mermaid 依赖：`npm install -D mermaid`
:::

### 流程图示例

```mermaid
flowchart TD
    A[开始] --> B{判断条件}
    B -->|是| C[执行操作1]
    B -->|否| D[执行操作2]
    C --> E[结束]
    D --> E
```

### 系统架构图

```mermaid
graph TB
    subgraph 前端层
        A[Web浏览器] --> B[Vue.js应用]
        B --> C[VitePress文档]
    end
    
    subgraph API层
        D[API Gateway]
        E[认证服务]
        F[业务服务]
    end
    
    subgraph 数据层
        G[(MySQL数据库)]
        H[(Redis缓存)]
        I[(MongoDB)]
    end
    
    B --> D
    D --> E
    D --> F
    F --> G
    F --> H
    F --> I
```

### 时序图

```mermaid
sequenceDiagram
    participant 用户
    participant 前端
    participant 后端
    participant 数据库
    
    用户->>前端: 发起请求
    前端->>后端: API调用
    后端->>数据库: 查询数据
    数据库-->>后端: 返回结果
    后端-->>前端: 响应数据
    前端-->>用户: 显示结果
```

### 类图

```mermaid
classDiagram
    class User {
        +String name
        +String email
        +login()
        +logout()
    }
    
    class Admin {
        +String role
        +manageUsers()
    }
    
    class Database {
        +connect()
        +query()
    }
    
    User <|-- Admin
    Admin --> Database
```

### 状态图

```mermaid
stateDiagram-v2
    [*] --> 未登录
    未登录 --> 已登录: 登录成功
    已登录 --> 已登录: 刷新Token
    已登录 --> 未登录: 登出
    已登录 --> [*]
```

### ER图（实体关系图）

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "ordered in"
    
    USER {
        int id PK
        string name
        string email
    }
    
    ORDER {
        int id PK
        int user_id FK
        datetime created_at
    }
    
    PRODUCT {
        int id PK
        string name
        decimal price
    }
```

### 甘特图（项目进度）

```mermaid
gantt
    title 项目开发计划
    dateFormat YYYY-MM-DD
    section 需求分析
    需求收集           :a1, 2025-01-01, 7d
    需求评审           :after a1, 3d
    section 开发阶段
    前端开发           :2025-01-11, 20d
    后端开发           :2025-01-11, 25d
    section 测试阶段
    单元测试           :2025-02-05, 10d
    集成测试           :2025-02-15, 5d
```

### 饼图

```mermaid
pie title 技术栈占比
    "Vue.js" : 35
    "TypeScript" : 25
    "Node.js" : 20
    "Python" : 15
    "其他" : 5
```

::: tip Mermaid 使用说明
如果图表显示为代码块而不是图形：
1. 确保已安装 mermaid：`npm install -D mermaid`
2. 重启开发服务器
3. 如果还不行，可能需要更新 VitePress 到最新版本
:::

## 导出 PDF

VitePress 不直接支持 PDF 导出，以下是几种实现方案：

### 方案1：使用浏览器打印（最简单）

1. 在浏览器中打开需要导出的页面
2. 按 `Ctrl + P`（Windows）或 `Cmd + P`（Mac）
3. 选择"另存为 PDF"
4. 调整页面设置后保存

::: tip 打印优化
可以在 `custom.css` 中添加打印样式：

```css
@media print {
  /* 隐藏导航栏和侧边栏 */
  .VPNav,
  .VPSidebar,
  .VPFooter {
    display: none !important;
  }
  
  /* 优化内容区域 */
  .VPContent {
    max-width: 100% !important;
    padding: 0 !important;
  }
  
  /* 代码块分页优化 */
  pre {
    page-break-inside: avoid;
  }
}
```
:::

### 方案2：使用 Puppeteer（自动化）

安装依赖：
```sh
npm install -D puppeteer
```

创建导出脚本 `export-pdf.js`：
```js
const puppeteer = require('puppeteer');

(async () => {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  
  // 访问本地文档页面
  await page.goto('http://localhost:5173/demo/basic.html', {
    waitUntil: 'networkidle0'
  });
  
  // 导出为 PDF
  await page.pdf({
    path: 'output.pdf',
    format: 'A4',
    printBackground: true,
    margin: {
      top: '20mm',
      right: '20mm',
      bottom: '20mm',
      left: '20mm'
    }
  });
  
  await browser.close();
  console.log('PDF 导出完成！');
})();
```

运行：
```sh
node export-pdf.js
```

### 方案3：使用 vitepress-pdf 插件

安装插件：
```sh
npm install -D vitepress-pdf
```

在 `package.json` 添加脚本：
```json
{
  "scripts": {
    "docs:pdf": "vitepress-pdf"
  }
}
```

配置 `vitepress-pdf.config.js`：
```js
module.exports = {
  routePatterns: ['/demo/basic'],
  outputPath: './dist/pdf',
  pdfOptions: {
    format: 'A4',
    printBackground: true
  }
}
```

### 方案4：使用在线转换工具

- **网页转PDF在线工具**：
  - https://www.ilovepdf.com/html-to-pdf
  - https://smallpdf.com/html-to-pdf
  
- **浏览器扩展**：
  - Print Friendly & PDF
  - Save as PDF

### 方案5：Markdown 转 PDF（保留格式）

安装 `markdown-pdf`：
```sh
npm install -D markdown-pdf
```

导出单个 Markdown 文件：
```sh
npx markdown-pdf demo/basic.md -o output.pdf
```

::: warning 注意事项
- 浏览器打印方案最简单，但样式可能需要调整
- Puppeteer 方案最灵活，可自定义样式和布局
- 插件方案可批量导出，但需要额外配置
- Mermaid 图表在 PDF 中可能需要特殊处理
:::

## GitHub 状态徽章

### 使用 Shields.io 徽章

#### Stars 数量
![GitHub stars](https://img.shields.io/github/stars/vuejs/vitepress?style=social)

```markdown
![GitHub stars](https://img.shields.io/github/stars/用户名/仓库名?style=social)
```

#### Forks 数量
![GitHub forks](https://img.shields.io/github/forks/vuejs/vitepress?style=social)

#### Issues 数量
![GitHub issues](https://img.shields.io/github/issues/vuejs/vitepress)

#### License
![GitHub license](https://img.shields.io/github/license/vuejs/vitepress)

#### 最新版本
![GitHub release](https://img.shields.io/github/v/release/vuejs/vitepress)

#### CI 状态
![Build Status](https://img.shields.io/github/actions/workflow/status/vuejs/vitepress/ci.yml?branch=main)

### 多个徽章组合

![Stars](https://img.shields.io/github/stars/vuejs/vitepress?style=flat-square)
![Forks](https://img.shields.io/github/forks/vuejs/vitepress?style=flat-square)
![Issues](https://img.shields.io/github/issues/vuejs/vitepress?style=flat-square)
![License](https://img.shields.io/github/license/vuejs/vitepress?style=flat-square)

```markdown
![Stars](https://img.shields.io/github/stars/user/repo?style=flat-square)
![Forks](https://img.shields.io/github/forks/user/repo?style=flat-square)
![Issues](https://img.shields.io/github/issues/user/repo?style=flat-square)
![License](https://img.shields.io/github/license/user/repo?style=flat-square)
```

### 不同的徽章样式

#### Flat 风格
![Flat](https://img.shields.io/github/stars/vuejs/vitepress?style=flat)

#### Flat-square 风格
![Flat-square](https://img.shields.io/github/stars/vuejs/vitepress?style=flat-square)

#### Plastic 风格
![Plastic](https://img.shields.io/github/stars/vuejs/vitepress?style=plastic)

#### Social 风格
![Social](https://img.shields.io/github/stars/vuejs/vitepress?style=social)

### 其他常用徽章

#### NPM 版本
![npm version](https://img.shields.io/npm/v/vitepress)

#### NPM 下载量
![npm downloads](https://img.shields.io/npm/dm/vitepress)

#### 代码大小
![Bundle size](https://img.shields.io/bundlephobia/minzip/vitepress)

#### 最后提交时间
![Last commit](https://img.shields.io/github/last-commit/vuejs/vitepress)

#### 贡献者数量
![Contributors](https://img.shields.io/github/contributors/vuejs/vitepress)

### 自定义徽章

使用 shields.io 创建自定义徽章：

![Custom](https://img.shields.io/badge/自定义-文字-blue)
![Status](https://img.shields.io/badge/状态-活跃-green)
![Version](https://img.shields.io/badge/版本-v1.0.0-orange)

```markdown
![Custom](https://img.shields.io/badge/标签-内容-颜色)
![Status](https://img.shields.io/badge/状态-活跃-green)
```

### 可点击的徽章

[![GitHub stars](https://img.shields.io/github/stars/vuejs/vitepress?style=social)](https://github.com/vuejs/vitepress)

```markdown
[![徽章描述](徽章URL)](链接URL)
```

### 动态GitHub数据

如果需要更复杂的GitHub数据展示，可以使用Vue组件：

::: tip 高级用法
可以创建自定义Vue组件，使用GitHub API获取实时数据：
- 仓库统计信息
- 贡献者列表
- 最新Release
- Issue统计
:::

::: details 示例：创建GitHub Stats组件
```vue
<template>
  <div class="github-stats">
    <div v-if="stats">
      <p>⭐ Stars: {{ stats.stargazers_count }}</p>
      <p>🔀 Forks: {{ stats.forks_count }}</p>
      <p>👁 Watchers: {{ stats.watchers_count }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const stats = ref(null)

onMounted(async () => {
  const res = await fetch('https://api.github.com/repos/vuejs/vitepress')
  stats.value = await res.json()
})
</script>
```
:::

### Shields.io 徽章生成器

访问 [shields.io](https://shields.io) 可以：
1. 选择徽章类型
2. 自定义样式和颜色
3. 生成Markdown代码
4. 直接复制使用

### 常用颜色

- `brightgreen` - 亮绿色
- `green` - 绿色
- `yellow` - 黄色
- `orange` - 橙色
- `red` - 红色
- `blue` - 蓝色
- `lightgrey` - 浅灰色


