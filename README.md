# 本地笔记 (Local Notes)

> 一款基于 Electron + React + TypeScript 的离线桌面笔记应用，安全、高效的个人知识管理工具。所有数据本地存储，无需网络连接。

## ✨ 功能特性

- **富文本编辑** — 基于 contentEditable 的所见即所得编辑器，支持加粗、斜体、下划线、对齐、列表等常用格式
- **分类管理** — 预设分类（工作、学习、生活）+ 自定义分类，支持按分类筛选和统计
- **多用户隔离** — 支持多用户注册登录，每个用户的数据完全独立存储
- **导入导出** — 支持导入 `.docx` 文件、导出笔记为 Word 文档、JSON 格式的数据备份与恢复
- **全文搜索** — 按标题和内容实时过滤笔记
- **批量操作** — 支持多选批量删除、批量导出
- **拖拽上传** — 支持拖拽文件到导入区域
- **快捷键驱动** — 丰富的键盘快捷键，高效操作无需鼠标
- **主题切换** — 支持浅色/深色主题
- **完全离线** — 无需后端服务，所有数据通过 localStorage 本地存储

## 🛠 技术栈

| 类别 | 技术 | 版本 |
|---|---|---|
| 桌面框架 | Electron | 39.x |
| UI 框架 | React | 19.x |
| 类型支持 | TypeScript | 5.8 |
| 构建工具 | Vite | 7.x |
| 样式方案 | TailwindCSS + CSS Modules | 3.4 |
| 路由 | react-router-dom (Hash 路由) | 7.x |
| 图标 | FontAwesome Free | 6.4 |
| 图表 | Chart.js | 4.5 |
| Word 导出 | docx | 9.5 |
| Word 导入 | mammoth | 1.11 |
| 文件下载 | file-saver | 2.0 |
| 打包工具 | electron-builder | 26.x |

## 📁 项目结构

```
note_app1.0/
├── main.js                    # Electron 主进程入口
├── index.html                 # HTML 入口
├── package.json               # 项目配置与依赖
├── vite.config.ts             # Vite 构建配置
├── tailwind.config.js         # TailwindCSS 主题配置
├── postcss.config.js          # PostCSS 配置
├── tsconfig.json              # TypeScript 配置
├── public/
│   └── icon.ico               # 应用图标
├── src/
│   ├── main.tsx               # 渲染进程入口
│   ├── App.tsx                # 根组件
│   ├── index.css              # 全局样式与 Tailwind 指令
│   ├── components/
│   │   └── ErrorBoundary.tsx  # React 错误边界
│   ├── router/
│   │   ├── index.tsx          # Hash 路由配置
│   │   ├── ErrorPage.tsx      # 通用错误页
│   │   └── NotFoundPage.tsx   # 404 页面
│   ├── pages/
│   │   ├── p-login/           # 登录 / 注册
│   │   ├── p-main/            # 主工作区（笔记编辑与管理）
│   │   ├── p-settings/        # 设置中心
│   │   ├── p-import_note/     # 导入笔记
│   │   ├── p-export_note/     # 导出笔记
│   │   ├── p-user_switch/     # 切换用户
│   │   └── p-password_change/ # 修改密码
│   ├── utils/
│   │   └── auth.ts            # 认证服务
│   └── types/
│       └── cssmodule.d.ts     # CSS Modules 类型声明
└── dist_electron/             # electron-builder 打包输出
```

## 🚀 快速开始

### 环境要求

- Node.js >= 18
- npm >= 9

### 安装依赖

```bash
npm install
```

### 开发模式

启动 Vite 开发服务器（热更新）：

```bash
npm run dev
```

启动 Electron 开发模式（Vite + Electron）：

```bash
npm run electron:dev
```

> 开发服务器默认运行在 `http://localhost:5174`

### 生产构建

```bash
# 构建前端资源
npm run build

# 构建并打包为 Windows 应用
npm run electron:build
```

构建产物输出到 `dist_electron/` 目录。

## ⌨️ 快捷键

### 笔记管理

| 快捷键 | 功能 |
|---|---|
| `Ctrl + N` | 新建笔记 |
| `Ctrl + S` | 保存当前笔记 |
| `Ctrl + Backspace` | 删除当前笔记 |
| `Ctrl + I` | 打开导入对话框 |
| `Ctrl + E` | 打开导出对话框 |
| `Ctrl + F` | 聚焦搜索框 |

### 文本格式化（编辑器焦点下）

| 快捷键 | 功能 |
|---|---|
| `Ctrl + B` | 加粗 |
| `Ctrl + Shift + I` | 斜体 |
| `Ctrl + U` | 下划线 |
| `Ctrl + Shift + L` | 左对齐 |
| `Ctrl + Shift + E` | 居中对齐 |
| `Ctrl + Shift + R` | 右对齐 |
| `Ctrl + Shift + 8` | 无序列表 |
| `Ctrl + Shift + 7` | 有序列表 |
| `Ctrl + Z` | 撤销 |
| `Ctrl + Y` | 恢复 |
| `Tab` | 插入缩进 |
| `Shift + Enter` | 插入换行 |

## 🔒 安全设计

- **本地存储** — 所有数据存储在用户本地的 localStorage 中，不上传任何服务器
- **Electron 安全配置** — `nodeIntegration: false`、`contextIsolation: true`、`sandbox: true`
- **用户隔离** — 不同用户的笔记数据按用户名独立存储
- **账户保护** — 连续 5 次登录失败后锁定账户 5 分钟

## 📦 数据存储

所有数据通过浏览器的 `localStorage` 存储，主要存储键：

| 存储键 | 说明 |
|---|---|
| `users` | 所有注册用户信息（用户名、密码哈希） |
| `currentUser` | 当前登录用户信息与认证令牌 |
| `notesData_{username}` | 用户的笔记数据 |
| `{userKey}_custom_categories` | 用户的自定义分类 |
| `settings_{username}` | 用户的应用设置 |

## 📄 许可证

MIT License

---

**本地笔记** — 让知识管理回归本地，安全、高效、可控。
