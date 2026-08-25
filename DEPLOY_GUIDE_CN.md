# 快速部署拿公网链接

这个项目是纯静态网页，部署后面试官访问的是托管平台服务器，不需要你的电脑开机，也不需要你的电脑联网。

## 最推荐：GitHub Pages

1. 登录 GitHub。
2. 新建仓库：`rtos-insight-lab`。
3. 把本文件夹里的所有文件上传到仓库根目录：
   - `index.html`
   - `src/styles.css`
   - `src/app.js`
   - `README.md`
   - `.nojekyll`
   - `PROJECT_FOR_INTERVIEW_CN.md`
4. 进入仓库 `Settings`。
5. 点击左侧 `Pages`。
6. `Source` 选择 `Deploy from a branch`。
7. `Branch` 选择 `main`，目录选择 `/root`。
8. 保存后等待 1 到 3 分钟。

最终链接格式：

```text
https://你的GitHub用户名.github.io/rtos-insight-lab/
```

## 备用：Vercel

1. 登录 Vercel。
2. `Add New Project`。
3. 导入你的 GitHub 仓库。
4. Framework 选择 `Other` 或保持默认。
5. Build Command 留空。
6. Output Directory 留空或填 `.`。
7. Deploy。

## 给面试官发链接时可以这样说

这是我做的一个嵌入式软件方向 AI 项目：RTOS Insight Lab。它是一个纯前端在线工具，可以模拟 RTOS 固定优先级调度，并用本地轻量 AI 分类器分析固件日志，识别 watchdog、heap、stack、bus timeout、audio underrun、hardfault 等问题。

