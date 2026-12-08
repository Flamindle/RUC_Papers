# 开发指南

## 环境

- Node.js 20+
- npm
- Git（索引脚本通过 `git ls-files` 获取已跟踪文件）

## 安装与启动

在 `A_Web-Code/` 目录执行：

```bash
npm ci
npm run dev
```

`predev` 会先生成 `public/catalog.json`，然后启动 Vite 开发服务器。编辑 `src/main.ts`、`src/style.css` 或 `index.html` 后，Vite 会提供热更新。

## 构建与预览

```bash
npm run build
npm run preview
```

`prebuild` 先生成目录索引；`build` 随后运行 TypeScript 检查并由 Vite 输出静态站点到 `dist/`。`preview` 用于本地查看生产构建结果。

## 更新资料目录

1. 将文件放进仓库根目录 `01 小论文/` 或 `02 大论文/` 的合适位置。
2. 确认文件可分享、无不应公开的个人信息，并将文件纳入 Git 跟踪。
3. 运行 `npm run dev` 浏览目录，或运行 `npm run build` 检查生产构建。
4. 资料变更推送至 `main` 会触发 GitHub Actions 重新构建并部署。

文件夹只会在至少有一个已跟踪文件时出现在生成目录中。隐藏路径与 `.DS_Store` 会被排除。

## 维护约定

- 资料内容不要复制到 `A_Web-Code/`。
- `public/catalog.json`、`dist/`、`node_modules/` 为生成或依赖目录，不提交。
- 修改分类目录名称时，同步更新 `scripts/generate-file-catalog.mjs` 和根目录部署工作流的触发路径。
- 修改仓库名或默认分支时，同步更新目录生成脚本中的仓库信息与下载地址逻辑。
