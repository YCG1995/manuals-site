# manuals-site

静态单页站点集合，通过 EdgeOne Pages 部署并随推送自动同步。仓库不限于放置说明书，任何**单网页**（HTML/CSS/JS 静态内容）都可以按子目录收录。

站点地址：<https://s.ycgi.top>

## 目录结构与 URL 映射

**一个子目录 = 一个站点，子目录名即 URL 路径**，入口固定为该子目录下的 `index.html`：

| 仓库路径 | 站点路径 | 说明 |
| --- | --- | --- |
| `gnss/index.html` | `/gnss` | GNSS 综合测试仪说明书 |
| `cat/index.html` | `/cat` | 猫的说明书 |
| `<name>/index.html` | `/<name>` | 任意单页站点（说明书、工具页、介绍页、演示页等） |

> 根目录**不放** `index.html`，因此访问站点根路径 `/` 返回 404（无法访问），符合预期。

## 如何新增一个单页站点

1. 在仓库根目录新建子目录，目录名用小写英文/数字（如 `tools/`、`promo/`）；
2. 在其中放入 `index.html` 作为入口；如果页面依赖同目录的图片、样式或脚本，一并放在该目录内，并使用**相对路径**引用（如 `./style.css`、`img/a.png`），不要写以 `/` 开头的绝对路径，否则在子路径下可能加载失败；
3. 推送到 `main`，EdgeOne 自动部署，即可通过 `/<目录名>` 访问。

单文件自包含（CSS/JS 内联）时最省心；多文件时同样可放在同一子目录内。

## EdgeOne 部署要点

- 导入本仓库，Production branch：`main`；
- Preset framework：`Other`；Root directory：`./`；构建/安装命令与输出目录留空；
- 自定义域名 `s.ycgi.top`，URL 子路径直接映射到仓库子目录；
- 加速区域：Global (MLC excluded)；
- 推送 `main` 即触发自动部署（纯静态，约 10 秒）。

## 本地维护

```bash
git clone git@github.com:YCG1995/manuals-site.git
cd manuals-site
# 修改 / 新增子目录下的 index.html
git add .
git commit -m "docs: 更新单页站点"
git push
```
