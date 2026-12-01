# 在线简历（GitHub Pages）

本目录用于托管在线版简历，开启 GitHub Pages 后的访问地址：

```
https://ethan-li25.github.io/resume/
```

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 在线简历（桌面 / 手机自适应，支持浏览器打印为 A4 PDF） |
| `李晨泽-AI应用-通用版.pdf` | 与 `index.html` 内容一致的 A4 版，适合直接发送或附在邮件中 |

## 部署步骤（一次性）

1. 在 GitHub 新建仓库 `resume`（Public）。
2. 本地推送：
   ```bash
   cd resume
   git remote add origin git@github.com:Ethan-Li25/resume.git
   git push -u origin main
   ```
3. 仓库 **Settings → Pages**：Source 选 `Deploy from a branch`，Branch 选 `main` / `root`，保存。
4. 约 1 分钟后访问 `https://ethan-li25.github.io/resume/`。

## 更新简历

改 `index.html`（或替换 PDF）后：

```bash
git add -A && git commit -m "docs: update resume" && git push
```

Pages 会自动重新构建，通常 1 分钟内生效。

## 打印为 A4 PDF

Chrome / Edge 打开页面 → `Ctrl+P` → 目标打印机选「另存为 PDF」→
纸张 A4、边距「默认」、勾选「背景图形」→ 保存。样式已做打印适配，不会出现分页截断标题的情况。
