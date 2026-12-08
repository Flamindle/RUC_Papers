# 架构说明

## 目录边界

```text
RUC_Papers/
├── 01 小论文/                 # 小论文相关资料（数据）
├── 02 大论文/                 # 大论文相关资料（数据）
├── .github/workflows/         # GitHub Pages 自动部署
└── A_Web-Code/                # 静态网页（代码）
    ├── index.html
    ├── src/                    # TypeScript 与 CSS
    ├── scripts/                # 构建时脚本
    ├── public/                 # 静态资源及生成索引
    └── docs/                   # 项目文档
```

原始文件保留在原有资料目录。网页工程只保存用于显示文件目录的元数据，不复制资料内容。

## 索引生成

`scripts/generate-file-catalog.mjs` 在开发服务器启动和生产构建前运行。脚本使用 `git ls-files` 读取 `01 小论文/`、`02 大论文/` 下已纳入版本控制的文件，排除隐藏路径和 `.DS_Store`，再读取文件大小并按目录层级生成 `public/catalog.json`。

因此，新资料需先加入 Git 跟踪，才会出现在目录中。生成的 JSON 不提交，`.gitignore` 已忽略它；GitHub Actions 检出资料和代码后会重新生成。

## 网页端

`src/main.ts` 加载索引，渲染分类筛选、搜索、可展开目录树和下载链接。`src/style.css` 定义页面布局和响应式样式。项目使用 Vite 与 TypeScript，`vite.config.ts` 的相对资源基址支持 GitHub Pages 项目站点路径。

## 公开范围

部署为静态站点，不包含后端、账号系统或访问控制。索引只控制网页列出哪些已跟踪文件，并不会为私有仓库文件建立公开代理。发布前须检查资料授权、隐私和仓库可见性。
