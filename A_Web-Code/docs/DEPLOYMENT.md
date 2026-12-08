# GitHub Pages 部署

## 自动部署

仓库根目录 `.github/workflows/deploy.yml` 使用 GitHub Actions 构建 `A_Web-Code/` 并发布 `A_Web-Code/dist/`。工作流在 `main` 分支上的以下内容变化时运行：

- `A_Web-Code/**`
- `.github/workflows/deploy.yml`
- `01 小论文/**`
- `02 大论文/**`

工作流使用 Node.js 20、`npm ci` 和 `npm run build`，随后上传 Pages 构建产物并部署。也可以从仓库 **Actions** 页面手动运行 `Deploy GitHub Pages`。

## 首次启用

1. 推送代码到 GitHub 仓库。
2. 打开仓库 **Settings → Pages**。
3. 将 **Build and deployment → Source** 设为 **GitHub Actions**。
4. 在 **Actions** 页面等待 `Deploy GitHub Pages` 完成。
5. 打开工作流输出的站点地址。项目站点地址通常为 `https://flamindle.github.io/RUC_Papers/`。

## 检查问题

- **工作流未触发**：确认分支为 `main` 且变更路径匹配触发规则。
- **部署权限错误**：检查 Pages 已选择 GitHub Actions，以及仓库 Actions/Pages 权限设置。
- **目录为空**：资料目录内必须存在 Git 已跟踪文件；检查 Actions checkout 后 `git ls-files` 可见的路径和分类名。
- **目录加载失败**：检查浏览器网络面板中的 `catalog.json` 请求及 Pages 子路径。
- **下载失败**：确认仓库、分支、文件路径和访客访问权限。私有仓库的文件链接通常不能匿名访问。

部署只负责发布静态网页和目录索引，不会改变资料仓库的可见性设置。
