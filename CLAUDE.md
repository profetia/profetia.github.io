# 项目笔记

- 站点使用 Hugo Bear Blog，当前保留上游示例内容和默认样式。
- 本地 Hugo 通过 Homebrew 安装。用 `hugo server` 预览，用 `hugo --minify` 验证构建。
- 站点域名为 `mpi.run`，CNAME 在 `static/CNAME`，GitHub Pages 工作流在 `.github/workflows/deploy.yml`。
- 临时产物放到仓库根目录的 `.claude/`，该目录由 `.git/info/exclude` 忽略。
