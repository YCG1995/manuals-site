# s.ycgi.top 网站说明

本仓库是静态单页站点集合，通过 EdgeOne Pages 自动部署，推送到 `main` 即上线。站点主域名：<https://s.ycgi.top>（根路径 `/` 不提供入口，访问返回 404）。

**一个子目录 = 一个网站**，子目录名即网址路径，入口固定为该子目录下的 `index.html`。

## 网站列表

| 网站 | 目录 | 访问地址 | 简介 |
| --- | --- | --- | --- |
| 猫 · 说明书 | `cat/` | <https://s.ycgi.top/cat> | 猫的说明书单页，预留品种、喂养、护理等章节（占位骨架） |
| GNSS 综合测试仪 · 说明书 | `gnss/` | <https://s.ycgi.top/gnss> | GNSS 综合测试仪产品说明书单页（占位骨架） |
| 3MF 表面标签（二维码 / 文字 / 图片） | `3mf-label/` | <https://s.ycgi.top/3mf-label> | 3MF 表面标签工具（表面换色/凸起/凹刻、二维码/文字/图片标签、多色 3MF 导出与印刷预检） |
| 钢网 + 3D 夹具生成器 · Gerber 直接出文件 | `stencil-fixture/` | <https://s.ycgi.top/stencil-fixture> | 导入 Gerber 直接生成 100×100 钢网 Gerber 与 120×120×2 夹具 STL 的离线单页工具，含工艺检查、屏蔽焊盘、3D 装配预览与一键交付包 |
| BRD Viewer · 离线 PCB 查看器 | `brd-viewer/` | <https://s.ycgi.top/brd-viewer> | 离线 Allegro PCB 查看器（单文件 HTML）：Canvas 2D 大板渲染、真 3D 预览、网络/元件/引脚搜索、高亮/着色/Shadow、叠层/图层/信息弹窗、Visibility 分组批量与图层单选、走线经过层、BOM/贴装坐标/装配图/网表/叠层导出、离线 DRC 自检、视图快照 |
| 幻彩广州塔 使用说明书 | `gztower/` | <https://s.ycgi.top/gztower> | 幻彩广州塔使用说明书（中英文切换、效果视频、闲鱼购买入口） |
| MarkEditor | `markeditor/` | <https://s.ycgi.top/markeditor> | 单文件、离线优先的 Markdown 所见即所得编辑器（压缩发布版） |
| 幻彩广州塔 · 蓝牙氛围灯 | `gztower-sale/` | <https://s.ycgi.top/gztower-sale> | 幻彩广州塔蓝牙氛围灯 闲鱼售卖展示页（横屏 1280×900，可直接截图） |

## 网站说明

### 猫 · 说明书（`cat/`）

- **访问地址**：<https://s.ycgi.top/cat>
- **仓库目录**：`cat/`
- **入口文件**：`cat/index.html`
- **页面标题**：猫 · 说明书
- **内容说明**：面向普通读者的猫说明书单页，当前为占位骨架，预留章节：品种简介、饲养环境、喂食指南、日常护理、常见问题。正式内容上线后将以性格、喂养、用品、健康照护、行为习惯等为主。
- **样式**：单文件自包含，暖黄色点缀的卡片式排版，适配手机与桌面。

### GNSS 综合测试仪 · 说明书（`gnss/`）

- **访问地址**：<https://s.ycgi.top/gnss>
- **仓库目录**：`gnss/`
- **入口文件**：`gnss/index.html`
- **页面标题**：GNSS 综合测试仪 · 说明书
- **内容说明**：GNSS 综合测试仪的说明书单页，当前为占位骨架，预留章节：产品概述、快速开始、接口与按键说明、操作指南、常见问题与故障排查。正式内容将覆盖概述、接线、配置、测试步骤与注意事项。
- **样式**：单文件自包含，蓝色点缀的卡片式排版，适配手机与桌面。

### 3MF 表面标签（二维码 / 文字 / 图片）（`3mf-label/`）

- **访问地址**：<https://s.ycgi.top/3mf-label>
- **仓库目录**：`3mf-label/`
- **入口文件**：`3mf-label/index.html`
- **页面标题**：3MF 表面标签（二维码 / 文字 / 图片）
- **内容说明**：3MF 表面标签工具（表面换色/凸起/凹刻、二维码/文字/图片标签、多色 3MF 导出与印刷预检）

### 钢网 + 3D 夹具生成器 · Gerber 直接出文件（`stencil-fixture/`）

- **访问地址**：<https://s.ycgi.top/stencil-fixture>
- **仓库目录**：`stencil-fixture/`
- **入口文件**：`stencil-fixture/index.html`
- **页面标题**：钢网 + 3D 夹具生成器 · Gerber 直接出文件
- **内容说明**：导入 Gerber 直接生成 100×100 钢网 Gerber 与 120×120×2 夹具 STL 的离线单页工具，含工艺检查、屏蔽焊盘、3D 装配预览与一键交付包

### BRD Viewer · 离线 PCB 查看器（`brd-viewer/`）

- **访问地址**：<https://s.ycgi.top/brd-viewer>
- **仓库目录**：`brd-viewer/`
- **入口文件**：`brd-viewer/index.html`
- **页面标题**：BRD Viewer · 离线 PCB 查看器
- **内容说明**：离线 Allegro PCB 查看器（单文件 HTML）：Canvas 2D 大板渲染、真 3D 预览、网络/元件/引脚搜索、高亮/着色/Shadow、叠层/图层/信息弹窗、Visibility 分组批量与图层单选、走线经过层、BOM/贴装坐标/装配图/网表/叠层导出、离线 DRC 自检、视图快照

### 幻彩广州塔 使用说明书（`gztower/`）

- **访问地址**：<https://s.ycgi.top/gztower>
- **仓库目录**：`gztower/`
- **入口文件**：`gztower/index.html`
- **页面标题**：幻彩广州塔 使用说明书
- **内容说明**：幻彩广州塔使用说明书（中英文切换、效果视频、闲鱼购买入口）

### MarkEditor（`markeditor/`）

- **访问地址**：<https://s.ycgi.top/markeditor>
- **仓库目录**：`markeditor/`
- **入口文件**：`markeditor/index.html`
- **页面标题**：MarkEditor
- **内容说明**：单文件、离线优先的 Markdown 所见即所得编辑器（压缩发布版）

### 幻彩广州塔 · 蓝牙氛围灯（`gztower-sale/`）

- **访问地址**：<https://s.ycgi.top/gztower-sale>
- **仓库目录**：`gztower-sale/`
- **入口文件**：`gztower-sale/index.html`
- **页面标题**：幻彩广州塔 · 蓝牙氛围灯
- **内容说明**：幻彩广州塔蓝牙氛围灯 闲鱼售卖展示页（横屏 1280×900，可直接截图）

## 目录约定

- 网站名/目录名使用小写字母、数字、`-`、`_`，最长 40 字符；
- 每个网站目录必须包含 `index.html`，同目录可放图片、样式、脚本等静态资源；
- 页面内资源请使用相对路径（如 `./style.css`、`img/a.png`），不要以 `/` 开头，否则在子路径下会加载失败；
- 根目录不放 `index.html`，因此 <https://s.ycgi.top/> 固定 404，属于预期行为。

## 新增或更新网站

1. 在仓库根目录新建子目录（如 `tools/`），放入该网站的 `index.html` 及相关资源；
2. 推送到 `main`，EdgeOne 约 10 秒内自动部署，即可通过 `https://s.ycgi.top/<目录名>` 访问；
3. 同步更新本 README 的「网站列表」与「网站说明」。

使用 `publish-html` 技能可一步完成：`publish_html.py push <name> <本地 html 或目录>`。
