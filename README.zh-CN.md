<p align="center">
  <a href="https://socialexport.app/"><img src="docs/assets/readme/logo.png" width="88" height="88" alt="SocialExport 社媒导出助手"></a>
</p>

<h1 align="center">SocialExport 社媒导出助手</h1>

<p align="center"><strong>导出社媒数据，留存网页内容</strong></p>
<p align="center">支持 20 个社媒平台、12 个主流 AI 客户端，以及各类网页和在线文档。<br>导出为表格、Markdown 或原始媒体，直接下载到本地，或同步进飞书、Notion 和 Obsidian。</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/socialexport/bnboaealgpnnlimhgfbklbabbppefkea">安装到 Chrome</a> &nbsp;·&nbsp;
  <a href="https://microsoftedge.microsoft.com/addons/detail/akejopapfblpjpnmmpbjbnppliecpahh">安装到 Edge</a> &nbsp;·&nbsp;
  <a href="https://addons.mozilla.org/zh-CN/firefox/addon/socialexport/">安装到 Firefox</a>
</p>

<p align="center">
  <strong>简体中文</strong> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt.md">Português</a>
</p>

<p align="center"><a href="https://socialexport.app/">官方网站</a> · <a href="#start">快速上手</a> · <a href="#social">支持平台</a> · <a href="#examples">导出示例</a> · <a href="https://socialexport.app/guides/getting-started">安装指南</a></p>

[![SocialExport 浏览器扩展工作台界面：支持社媒数据、AI 对话、通用网页采集，并导出到本地、Notion 或飞书](docs/assets/readme/extension-hero.png)](https://socialexport.app/)

## 它能帮你做什么

| 常见场景 | 怎么用 | 导出结果 |
| :--- | :--- | :--- |
| 做选题、复盘爆款 | 采集帖子数据、博主资料或主页作品列表 | CSV 表格、飞书多维表格或 Notion 数据库，方便筛选排序 |
| 存无水印素材 | 下载视频、音频、原图、封面或实况图 | 本地高清媒体文件或图片压缩包 |
| 翻评论区挖需求 | 导出作品评论和楼中楼回复 | 保留正文、作者、点赞和回复关系的评论表 |
| 建达人 / 竞品库 | 采集创作者主页资料及作品清单 | 按账号归档的资料表，方便横向对比 |
| 留存 AI 问答 | 采集当前 AI 对话或粘贴分享链接 | 保留代码、公式、思考过程的 Markdown 笔记 |
| 剪藏长文防失效 | 提取网页正文、公开在线文档或粘贴 Markdown | 排版干净的 Markdown 文件，或直接存进知识库 |

提取和本地导出都在浏览器内完成，不用注册 SocialExport 账号。如果原平台页面本身需要登录才能查看，先在浏览器里登录原平台即可；导出到飞书、Notion 或 Obsidian 前，在扩展设置中连接自己的工作区就行。

<a id="destinations"></a>

## 支持的导出方式

同一份资料，既可以直接下载到本地，也可以同步到你常用的表格和笔记工具。

| 导出目标 | 社媒内容 | 网页、文档、AI 对话 | 配置指南 |
| :---: | :--- | :--- | :--- |
| <img src="docs/assets/readme/markdown.svg" width="24" alt="本地文件"><br>**本地文件** | UTF-8 BOM 格式的 `.csv`（Excel 打开不乱码）；无水印视频 `.mp4`、音频 `.mp3`、原图或图片 ZIP | 单个 `.md` 文件，或连同正文图片一起打包的 Markdown ZIP | [本地 Markdown](https://socialexport.app/guides/save-webpage-as-markdown) · [Excel 打开 CSV](https://socialexport.app/guides/open-csv-in-excel) |
| <img src="docs/assets/readme/feishu.webp" width="24" height="24" alt="飞书"><br>**飞书** | 飞书多维表格：按作品、评论、创作者整理成数据表 | 飞书云文档：保留标题、列表、代码块等排版结构 | [配置飞书](https://socialexport.app/guides/feishu-setup) |
| <img src="docs/assets/readme/notion.svg" width="24" height="24" alt="Notion"><br>**Notion** | Notion 数据库：直接写入你指定的目标数据库 | Notion 页面：将文章和对话保存为独立页面 | [配置 Notion](https://socialexport.app/guides/notion-setup) |
| <img src="docs/assets/readme/obsidian.svg" width="24" height="24" alt="Obsidian"><br>**Obsidian** | 社媒表格可先导出 CSV，再按需整理进库 | 通过 Obsidian URI 直接把 Markdown 写入指定库和目录 | [配置 Obsidian](https://socialexport.app/guides/obsidian-setup) |

本地导出怎么选：要做数据分析就导 CSV，想阅读或二次编辑就导 Markdown；视频、音频和原图可以单独保存。文章配图较多时，选 Markdown ZIP 会把正文和图片一并打包。

<a id="social"></a>

## 支持 20 个社媒平台，覆盖 5 类数据

涵盖短视频、图文社区、社交长帖和播客平台。点击任意平台，可以查看对应支持的页面类型、导出字段和使用说明。

<table>
  <tr>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/xiaohongshu"><img src="docs/assets/readme/xiaohongshu.webp" width="28" height="28" alt="小红书"><br>小红书</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/douyin"><img src="docs/assets/readme/douyin.webp" width="28" height="28" alt="抖音"><br>抖音</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/kuaishou"><img src="docs/assets/readme/kuaishou.webp" width="28" height="28" alt="快手"><br>快手</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/bilibili"><img src="docs/assets/readme/bilibili.webp" width="28" height="28" alt="B站"><br>B站</a></td>
  </tr>
  <tr>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/weibo"><img src="docs/assets/readme/weibo.webp" width="28" height="28" alt="微博"><br>微博</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/zhihu"><img src="docs/assets/readme/zhihu.webp" width="28" height="28" alt="知乎"><br>知乎</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/douban"><img src="docs/assets/readme/douban.webp" width="28" height="28" alt="豆瓣"><br>豆瓣</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/jike"><img src="docs/assets/readme/okjike.svg" width="28" height="28" alt="即刻"><br>即刻</a></td>
  </tr>
  <tr>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/xiaoyuzhou"><img src="docs/assets/readme/xiaoyuzhou.webp" width="28" height="28" alt="小宇宙"><br>小宇宙</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/youtube"><img src="docs/assets/readme/youtube.webp" width="28" height="28" alt="YouTube"><br>YouTube</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/twitter"><img src="docs/assets/readme/x.webp" width="28" height="28" alt="X（Twitter）"><br>X（Twitter）</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/tiktok"><img src="docs/assets/readme/tiktok.webp" width="28" height="28" alt="TikTok"><br>TikTok</a></td>
  </tr>
  <tr>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/instagram"><img src="docs/assets/readme/instagram.webp" width="28" height="28" alt="Instagram"><br>Instagram</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/pinterest"><img src="docs/assets/readme/pinterest.webp" width="28" height="28" alt="Pinterest"><br>Pinterest</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/reddit"><img src="docs/assets/readme/reddit.webp" width="28" height="28" alt="Reddit"><br>Reddit</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/threads"><img src="docs/assets/readme/threads.webp" width="28" height="28" alt="Threads"><br>Threads</a></td>
  </tr>
  <tr>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/facebook"><img src="docs/assets/readme/facebook.webp" width="28" height="28" alt="Facebook"><br>Facebook</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/linkedin"><img src="docs/assets/readme/linkedin.webp" width="28" height="28" alt="LinkedIn"><br>LinkedIn</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/bluesky"><img src="docs/assets/readme/bluesky.webp" width="28" height="28" alt="Bluesky"><br>Bluesky</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/substack"><img src="docs/assets/readme/substack.svg" width="28" height="28" alt="Substack"><br>Substack</a></td>
  </tr>
</table>

各平台支持的采集维度会因页面结构不同而有所差异，实际范围以扩展界面当前显示的入口为准。

| 采集维度 | 导出内容 | 常见用途 |
| :--- | :--- | :--- |
| **作品媒体** | 无水印视频、音频、原图和封面；部分平台还支持实况图片段和背景音乐 | 保存高清素材，整理本地素材库 |
| **作品数据** | 作品 ID、标题、正文、作者、链接、发布时间及对应平台的互动数据 | 整理选题、筛选高互动内容、复盘表现 |
| **作品评论** | 评论正文、评论者、发布时间、点赞数，以及楼中楼回复关系和评论配图 | 收集用户痛点、高频问题和真实反馈 |
| **创作者资料** | 昵称、账号 ID、主页链接、简介、认证状态，以及粉丝、关注和作品数 | 建立达人或竞品账号库，横向对比数据 |
| **创作者作品** | 博主主页或合集中的批量作品列表，沿用完整的作品数据字段 | 批量分析同一创作者的选题方向、更新节奏和互动表现 |

**社媒长文剪藏**：遇到小红书图文、知乎回答、X 长推文、Substack 专栏等社媒帖子，除了导表格，也能按文章格式剪藏为 Markdown 并附带原文出处，方便日后回看。

字段会按各平台自身特点保留，不会硬套同一套模板。比如 B站保留投币和弹幕，豆瓣条目有评分，小宇宙的创作者表对应播客信息。

<a id="ai"></a>

## 导出 12 个主流 AI 平台的对话

可以直接采集浏览器中打开的当前对话，也可以粘贴分享链接导入，把有用的回答、代码和推导过程保存成笔记，方便后续检索和复用。

<table>
  <tr>
    <td align="center" width="180"><a href="https://chatgpt.com"><img src="docs/assets/readme/chatgpt.webp" width="28" height="28" alt="ChatGPT"><br>ChatGPT</a></td>
    <td align="center" width="180"><a href="https://claude.ai"><img src="docs/assets/readme/claude.webp" width="28" height="28" alt="Claude"><br>Claude</a></td>
    <td align="center" width="180"><a href="https://gemini.google.com"><img src="docs/assets/readme/gemini.webp" width="28" height="28" alt="Gemini"><br>Gemini</a></td>
    <td align="center" width="180"><a href="https://aistudio.google.com"><img src="docs/assets/readme/aistudio.webp" width="28" height="28" alt="Google AI Studio"><br>Google AI Studio</a></td>
  </tr>
  <tr>
    <td align="center" width="180"><a href="https://chat.deepseek.com"><img src="docs/assets/readme/deepseek.webp" width="28" height="28" alt="DeepSeek"><br>DeepSeek</a></td>
    <td align="center" width="180"><a href="https://www.kimi.com"><img src="docs/assets/readme/kimi.webp" width="28" height="28" alt="Kimi"><br>Kimi</a></td>
    <td align="center" width="180"><a href="https://www.doubao.com/chat/"><img src="docs/assets/readme/doubao.webp" width="28" height="28" alt="豆包"><br>豆包</a></td>
    <td align="center" width="180"><a href="https://yuanbao.tencent.com"><img src="docs/assets/readme/yuanbao.webp" width="28" height="28" alt="腾讯元宝"><br>腾讯元宝</a></td>
  </tr>
  <tr>
    <td align="center" width="180"><a href="https://chat.qwen.ai/"><img src="docs/assets/readme/qwen.webp" width="28" height="28" alt="千问"><br>千问</a></td>
    <td align="center" width="180"><a href="https://chatglm.cn/"><img src="docs/assets/readme/zhipu.webp" width="28" height="28" alt="智谱清言"><br>智谱清言</a></td>
    <td align="center" width="180"><a href="https://grok.com"><img src="docs/assets/readme/grok.webp" width="28" height="28" alt="Grok"><br>Grok</a></td>
    <td align="center" width="180"><a href="https://www.perplexity.ai"><img src="docs/assets/readme/perplexity.webp" width="28" height="28" alt="Perplexity"><br>Perplexity</a></td>
  </tr>
</table>

- **排版完整保留**：自动区分提问和回答角色，保留标题、列表、表格、链接、代码块和 LaTeX 数学公式。
- **深度思考可选**：支持保留 DeepSeek、Claude、ChatGPT、Gemini 等模型的思考过程，导出时可按需开关。
- **多端同步**：支持一键复制 Markdown、下载 `.md` 或 ZIP，也可以直接写入 Notion、飞书和 Obsidian。

需要登录才能查看的对话，请先在原 AI 平台登录；扩展只提取当前浏览器页面可见的内容。

## 网页剪藏

刷到值得反复看的文章或在线文档，不用只留一个迟早失效的书签。SocialExport 可以把公开网页正文和在线文档转成干净的 Markdown，也支持直接粘贴 Markdown，在工作台里编辑后再导出。

| 来源类型 | 导出效果 |
| :--- | :--- |
| 公开网页（博客、新闻、长文） | 提取正文，保留标题层级、链接、列表、表格、代码块和公式 |
| 公开在线文档（如飞书 Docx / Wiki） | 转换为可编辑内容，继续导出到本地或其他知识库 |
| 手动粘贴的 Markdown | 在扩展工作台内预览和微调，统一导出到本地、Notion、飞书或 Obsidian |

[查看网页剪藏指南](https://socialexport.app/guides/save-webpage-as-markdown)

<a id="examples"></a>

## 导出的表格长什么样

下面用示意数据展示常见字段结构（所有账号、正文和数字均为示例）。为了方便阅读，表格只列出常用列，实际导出字段会随平台和页面类型变化。

### 作品数据

| 标题 | 类型 | 作者 | 发布时间 | 点赞 | 收藏 | 评论 |
| :--- | :---: | :--- | :---: | ---: | ---: | ---: |
| 示例笔记 A：选题整理方法 | 图文 | 示例创作者 A | 2026-12-01 | 128 | 64 | 12 |
| 示例笔记 B：阅读资料归档 | 图文 | 示例创作者 A | 2026-12-03 | 96 | 42 | 8 |
| 示例视频 C：笔记工作流 | 视频 | 示例创作者 B | 2026-12-05 | 240 | 88 | 23 |

除互动数据外，作品表通常还包含作品 ID、原文链接、正文、作者主页、话题标签、媒体链接和采集时间，方便回溯原帖。

### 评论数据

| 层级 | 评论内容 | 评论者 | 一级评论 ID | 所属作品 ID | 点赞 |
| :---: | :--- | :--- | :--- | :--- | ---: |
| 一级评论 | 示例：请问表格模板方便分享吗？ | 示例用户 A | - | post_demo_01 | 16 |
| 回复 | 示例：模板链接已经放在正文末尾了。 | 示例创作者 A | comment_demo_01 | post_demo_01 | 5 |

视平台能力，还会附带评论 ID、回复对象、评论时间、IP 属地、评论配图和来源链接。操作细节见[评论导出指南](https://socialexport.app/guides/export-comments)。

### 创作者资料

| 昵称 | 平台账号 | 粉丝数 | 关注数 | 作品数 | 采集时间 |
| :--- | :--- | ---: | ---: | ---: | :---: |
| 示例创作者 A | demo_creator_a | 3,200 | 180 | 42 | 2026-12-08 |
| 示例创作者 B | demo_creator_b | 8,600 | 95 | 76 | 2026-12-08 |

**创作者作品**会单独生成一张作品列表，每行对应一条作品，沿用作品数据字段，方便把「账号信息」和「作品明细」分开维护。

### 不同平台的专属字段

| 平台 | 特色字段举例 |
| :--- | :--- |
| 小红书 | 小红书号、收藏数、话题标签、实况图链接 |
| B站 | 分区、投币、弹幕、播放量、投稿数 |
| 豆瓣 | 豆瓣评分、评价人数、演职员 / 出版信息 |
| Reddit | 好评率、发帖 Karma、评论 Karma |
| 小宇宙 | 所属播客、音频链接、订阅数、单集数、主播 |

> 实际可采集的入口、字段、回复层级和媒体文件取决于具体平台和页面类型，以插件当前可用选项和[平台目录](https://socialexport.app/platforms)为准。

<a id="start"></a>

## 三步上手

1. **安装扩展**：前往 [Chrome 应用商店](https://chromewebstore.google.com/detail/socialexport/bnboaealgpnnlimhgfbklbabbppefkea)、[Edge 扩展商店](https://microsoftedge.microsoft.com/addons/detail/akejopapfblpjpnmmpbjbnppliecpahh) 或 [Firefox 附加组件商店](https://addons.mozilla.org/zh-CN/firefox/addon/socialexport/) 安装，建议把图标固定到浏览器工具栏。
2. **打开目标页面**：进入想保存的帖子、创作者主页、AI 对话或文章页面，打开 SocialExport，在左侧切换到「社媒数据」「AI 对话」或「通用网页」开始采集。
3. **预览并导出**：第一次使用可以先点「导出到本地」看效果；需要同步到知识库时，再去设置里绑定 [飞书](https://socialexport.app/guides/feishu-setup)、[Notion](https://socialexport.app/guides/notion-setup) 或 [Obsidian](https://socialexport.app/guides/obsidian-setup)。

<details>
<summary><strong>需要离线安装，或使用其他 Chromium 浏览器？</strong></summary>

可从 [GitHub Releases](https://github.com/morsoli/social-media-export/releases/latest) 下载离线安装包：

| 浏览器 | 安装包 |
| :--- | :--- |
| Chrome | [Chrome ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-chrome.zip) |
| Microsoft Edge | [Edge ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-edge.zip) |
| Firefox | [Firefox ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-firefox.zip) |
| 360 极速、360 安全、夸克、猎豹、QQ 等 Chromium 浏览器 | [通用 Chromium ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-chromium.zip) |

Chrome、Edge 及其他 Chromium 浏览器需支持加载已解压的 Manifest V3 扩展。Firefox 离线 ZIP 仅用于临时加载，重启浏览器后需要重新载入，日常使用建议优先选择官方商店版。

[查看完整安装步骤](https://socialexport.app/guides/getting-started)

</details>

## 使用指南

| 想了解什么 | 对应文档 |
| :--- | :--- |
| 安装插件并完成第一次导出 | [快速开始](https://socialexport.app/guides/getting-started) |
| 绑定飞书、Notion 或 Obsidian | [飞书](https://socialexport.app/guides/feishu-setup) · [Notion](https://socialexport.app/guides/notion-setup) · [Obsidian](https://socialexport.app/guides/obsidian-setup) |
| 分析社媒数据 | [导出评论](https://socialexport.app/guides/export-comments) · [保存作品到 Notion](https://socialexport.app/guides/save-posts-to-notion) · [Excel 打开 CSV](https://socialexport.app/guides/open-csv-in-excel) |
| 保存网页文章和 AI 对话 | [网页转 Markdown](https://socialexport.app/guides/save-webpage-as-markdown) |
| 查看更新或提交反馈 | [更新日志](https://socialexport.app/changelog) · [问题反馈](https://socialexport.app/support) |

---

<p align="center"><strong>挑一条帖子、一段 AI 对话或一篇文章试试看</strong><br><a href="https://socialexport.app/guides/getting-started">安装 SocialExport，导出第一份资料</a></p>

<p align="center"><a href="https://socialexport.app/">官方网站</a> · <a href="https://github.com/morsoli/social-media-export/releases/latest">版本下载</a> · <a href="https://socialexport.app/privacy">隐私政策</a> · <a href="https://socialexport.app/terms">使用条款</a></p>
