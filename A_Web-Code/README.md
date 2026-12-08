# RUC Papers Web

本目录只保存 Web 代码、自动生成的目录索引和开发文档。论文资料继续留在仓库根目录的 `01 小论文/`、`02 大论文/`，构建时根据 Git 已跟踪文件生成索引，不复制资料。

## 本地开发

需要 Node.js 20+：`npm ci`、`npm run dev`、`npm run build`、`npm run preview`。

网页支持搜索、分类浏览、展开目录和直接下载。部署工作流位于仓库根目录 `.github/workflows/deploy.yml`，推送 `main` 后自动发布到 GitHub Pages。首次发布需在 GitHub 仓库 Settings → Pages 选择 GitHub Actions。

公开发布会使被索引且已跟踪的资料可通过网页访问和下载。发布前请确认文件的分享权限、隐私信息和版权范围。
