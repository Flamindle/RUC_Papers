# RUC Papers Web

`A_Web-Code/` 是 `RUC_Papers` 的静态网页工程，用于检索和下载论文阶段相关资料。网页代码与资料分开维护：代码、样式、构建脚本和文档放在本目录；原始资料仍保存在仓库根目录 `01 小论文/`、`02 大论文/`。

## 功能

- 按资料类别浏览文件夹和文件，并显示文件大小。
- 按文件名或路径关键词搜索。
- 下载链接指向 GitHub 仓库中对应的原始文件。
- 构建时读取 Git 已跟踪的资料文件生成目录索引，不将资料复制进网页工程。

## 本地运行

环境要求：Node.js 20 或更高版本、npm、Git。

从本目录执行：

```bash
npm ci
npm run dev
```

Vite 会打印本地访问地址。开发服务器启动前会自动生成 `public/catalog.json`。生产构建与本地预览：

```bash
npm run build
npm run preview
```

`catalog.json` 和 `dist/` 是生成文件，已在仓库 `.gitignore` 中排除。

## 发布到 GitHub Pages

仓库根目录的 `.github/workflows/deploy.yml` 会在 `main` 分支上的网页或资料变更时构建并发布。首次启用时，在 GitHub 仓库 **Settings → Pages → Build and deployment** 将来源设为 **GitHub Actions**。部署完成后，站点地址通常为 `https://flamindle.github.io/RUC_Papers/`。

访客下载资料要求网页与 GitHub 原始文件地址对其可访问。若仓库为私有，访客通常无法直接下载仓库文件；公开发布前应确认每份资料的分享权限、隐私信息和版权范围。

## 文档

- [架构说明](docs/ARCHITECTURE.md)：代码与数据边界、索引生成方式。
- [开发指南](docs/DEVELOPMENT.md)：本地开发和维护步骤。
- [下载设计](docs/DOWNLOAD-DESIGN.md)：目录数据与文件下载链接的工作方式。
- [部署说明](docs/DEPLOYMENT.md)：GitHub Pages 配置及常见问题。
