# manuals-site

静态网页说明书集合，配合 EdgeOne Pages 部署并随推送自动同步。

## 目录结构与 URL 映射

| 仓库路径 | 站点路径 | 说明 |
| --- | --- | --- |
| `gnss/index.html` | `/gnss` | GNSS 综合测试仪说明书 |
| `cat/index.html` | `/cat` | 猫的说明书 |

> 根目录**不放** `index.html`，因此访问站点根路径 `/` 返回 404（无法访问），符合预期。

## 如何新增一本说明书

1. 在仓库根目录新建子目录，例如 `foo/`；
2. 在其中放入 `foo/index.html`（页面入口）；
3. 推送后 EdgeOne 自动部署，即可通过 `/foo` 访问。

## EdgeOne 部署要点（后续）

- 导入本仓库，Production branch：`main`；
- Preset framework：`Other`；Root directory：`./`；构建/安装命令与输出目录留空；
- 绑定自定义域名 `s.ycgi.top`，子路径直接映射到对应子目录。

## 本地维护

```bash
git clone git@github.com:YCG1995/manuals-site.git
# 修改对应子目录下的 index.html
git add .
git commit -m "docs: 更新说明书"
git push
```
