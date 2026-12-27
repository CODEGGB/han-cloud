# 汉云科技 · Han Cloud Technology

汉云科技（Han Cloud Technology）的公开品牌宣传站，面向国内外访客介绍我们的服务、交付方法与官网改版洞察。
Official brand microsite for Han Cloud Technology — services, delivery approach and practical insights for Chinese and international visitors.

- **站点地址 / Live site:** https://codeggb.github.io/han-cloud/
- **官方网站 / Official website:** https://han-cloud.com/
- **邮箱 / Email:** yun@han-cloud.com
- **电话 / Phone:** +86 186 3160 2760
- **地址 / Address:** 河北省廊坊市安次区四季花语 #21-1-930

> 本仓库为汉云科技品牌宣传站，并非官方网站。正式服务信息、公开案例与联系渠道以 [han-cloud.com](https://han-cloud.com/) 为准。

## 我们做什么 / What we do

汉云科技成立于 2019 年，位于河北廊坊，专注于网站建设与数字化交付。

- **网站定制 / Custom websites** — HTML5 响应式品牌官网的规划、设计与开发
- **H5 / 小程序 / 流应用** — H5 页面、小程序与流应用的移动端定制
- **云产品 / Cloud services** — 云服务器 ECS 购买、托管、维护，CDN 加速、NAS 文件存储、多版本数据库搭建与维护
- **代码工厂 / Code factory** — 代码开发、托管与维护，规范的需求分析与交付流程

官网公开信息显示，汉云科技已服务各行业客户 200 多个，公开项目覆盖金融、制造、文娱与医疗等领域。

品牌主张：**只做有灵魂的设计，与有温度的代码。**

## 页面 / Pages

- `index.html` — 品牌首页：服务、交付方法、洞察与联系方式（中英双语）
- `insights/website-redesign-checklist.html` — 指南文章《网站该不该重做？改版前先回答这 5 个问题》/ *Before You Rebuild Your Website: 5 Questions to Ask*

## 目录结构 / Structure

```text
.
├── index.html
├── 404.html
├── favicon.svg
├── robots.txt
├── sitemap.xml
├── .nojekyll
├── README.md
├── QA.md                              # 本地检查记录（发布时可保留或排除）
└── insights/
    └── website-redesign-checklist.html
```

## 本地预览 / Preview locally

站点为纯静态文件，无构建步骤、无外部字体、CDN 或追踪脚本。直接打开 `index.html`，或在当前目录启动本地服务器：

```bash
python3 -m http.server 8000
```

然后访问 http://localhost:8000/ 。

## 部署说明 / Deployment

- 通过 GitHub Pages 从本目录发布；`.nojekyll` 已包含，无需构建流程。
- `robots.txt` 与 `sitemap.xml` 指向 `https://codeggb.github.io/han-cloud/`。
- 如果更换域名或仓库路径，请同步更新 `index.html` 与文章页的 `canonical`、Open Graph URL、JSON-LD，以及 `robots.txt`、`sitemap.xml` 中的地址。
- 站点在 `https://codeggb.github.io/han-cloud/` 子路径下使用相对链接；请保持文件相对位置不变。

## 版权与内容 / Copyright

© 2026 Han Cloud Technology / 汉云科技. All rights reserved.

站内品牌名称、标识、文案与版式版权归汉云科技所有。页面代码仅供本站点展示与部署使用；未授予复制品牌内容或作商业再用的许可。
