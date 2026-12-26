# 纯静态零服务器生成 GitHub 贡献图指南

通过 **GitHub Actions + GitHub Pages** 搭配开源工作流 [Platane/snk](https://github.com)，可以实现每天定时将 GitHub 贡献图渲染为静态 SVG 并托管。该方案完全依托 GitHub 基础设施，零成本、零维护，且通过全球 CDN 分发，加载速度远超免费动态 API（彻底告别冷启动等待）。

---

## 第一步：准备专用仓库

可以直接使用 **GitHub 个人主页仓库**（仓库名与用户名相同，例如 `username/username`），或者新建一个专门存放静态图表的公开仓库（如 `github-charts`）。

1. 登录 GitHub，进入目标仓库。
2. 点击顶部菜单栏的 **Settings** -> 左侧栏的 **Actions** -> **General**。
3. 向下滚动找到 **Workflow permissions**，勾选 **Read and write permissions**，然后点击 **Save**（用于允许 Action 将生成的 SVG 提交回仓库）。

---

## 第二步：创建 GitHub Actions 工作流

在仓库中新建文件 `.github/workflows/generate-chart.yml`（可直接在网页端点击 **Add file** -> **Create new file** 创建），粘贴以下配置：

```yaml
name: Generate GitHub Contribution Chart

on:
  # 每天 UTC 时间 00:00（北京时间 08:00）自动运行一次
  schedule:
    - cron: "0 0 * * *"
  # 支持在 Actions 页面手动触发测试
  workflow_dispatch:
  # 每次向 main 分支推送代码时触发（可选）
  push:
    branches:
      - main

jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Generate SVG Chart
        uses: Platane/snk/svg-only@v3
        with:
          # 自动获取当前仓库拥有者的用户名，也可手动替换为具体用户名
          github_user_name: ${{ github.repository_owner }}
          # 输出的 SVG 文件路径及配色配置
          outputs: |
            dist/github-contribution-grid.svg
            dist/github-contribution-grid-dark.svg?palette=github-dark

      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
          # 强制覆盖历史记录，避免仓库体积随时间膨胀
          force_orphan: true
```

---

## 第三步：开启 GitHub Pages 托管

1. 回到仓库顶部的 **Actions** 标签页，在左侧找到 **Generate GitHub Contribution Chart**，点击右侧的 **Run workflow** 手动运行一次。
2. 等待约 30 秒变成绿色对勾后，仓库会自动生成一个名为 `gh-pages` 的分支。
3. 进入仓库的 **Settings** -> 左侧栏的 **Pages**。
4. 在 **Build and deployment** 下方：
   - **Source** 选择 `Deploy from a branch`。
   - **Branch** 选择 `gh-pages` 和 `/ (root)`，点击 **Save**。

---

## 第四步：引用生成的静态图片

等待约 1 分钟部署生效后，即可在任何网页、个人博客或 README 中通过以下链接直接引用（将 `<你的用户名>` 和 `<仓库名>` 替换为实际名称）：

- **GitHub Pages 直链（支持自定义域名）**：
  - 浅色主题：`https://kangwuyi.github.io/githubchart/github-contribution-grid.svg`
  - 深色主题：`https://kangwuyi.github.io/githubchart/github-contribution-grid-dark.svg`
- **jsDelivr 全球 CDN 加速链接**：
  - `https://jsdelivr.net<你的用户名>/<仓库名>@gh-pages/github-contribution-grid.svg`

---

## 视觉风格说明与小贴士

- **样式差异**：`Platane/snk` 默认会在贡献热力图上生成一条“贪吃蛇”吃掉提交方格的动态 SVG 动画。如果更偏好原版 `githubchart-api` 的**纯静态、无动画标准热力图网格**，只需将上述 YAML 中的 `Platane/snk/svg-only@v3` 替换为 `jamesgeorge007/github-activity-readme` 或 `isogram/github-contribution-chart` 等纯静态生成器即可。
- **自定义颜色**：`snk` 支持通过输出路径参数自定义颜色，例如：
  ```text
  dist/custom.svg?color_snake=orange&color_dots=#ebedf0,#9be9a8,#40c463,#30a14e,#216e39
  ```
