<p align="center">
  <a href="https://socialexport.app/"><img src="docs/assets/readme/logo.png" width="88" height="88" alt="SocialExport"></a>
</p>

<h1 align="center">SocialExport 社群資料匯出助手</h1>

<p align="center"><strong>匯出社群資料，保存網頁內容</strong></p>
<p align="center">支援 20 個社群媒體平台、12 個主流 AI 平台，以及各類網頁和線上文件。<br>整理成試算表、Markdown 或原始媒體檔，直接下載到本機，或同步至 Feishu（飛書）、Notion 和 Obsidian。</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/socialexport/bnboaealgpnnlimhgfbklbabbppefkea">安裝到 Chrome</a> &nbsp;·&nbsp;
  <a href="https://microsoftedge.microsoft.com/addons/detail/akejopapfblpjpnmmpbjbnppliecpahh">安裝到 Edge</a> &nbsp;·&nbsp;
  <a href="https://addons.mozilla.org/firefox/addon/socialexport/">安裝到 Firefox</a>
</p>

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> ·
  <strong>繁體中文</strong> ·
  <a href="README.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt.md">Português</a>
</p>

<p align="center"><a href="https://socialexport.app/">官方網站</a> · <a href="#start">快速上手</a> · <a href="#social">支援平台</a> · <a href="#examples">匯出範例</a> · <a href="https://socialexport.app/guides/getting-started">安裝指南</a></p>

[![SocialExport 瀏覽器擴充功能工作台介面，支援社群資料、AI 對話、網頁剪藏，並可匯出至本機、Notion 或飛書](docs/assets/readme/extension-hero-en.png)](https://socialexport.app/)

## 它能幫你做什麼

| 常見情境 | 操作方式 | 匯出結果 |
| :--- | :--- | :--- |
| 做選題、追蹤爆款 | 擷取貼文資料、創作者資訊或主頁作品清單 | CSV 試算表、飛書多維表格或 Notion 資料庫，方便篩選排序 |
| 存無浮水印素材 | 下載影片、音訊、原圖、封面或實況照片 | 本機高畫質媒體檔或圖片壓縮包 |
| 翻留言區找需求 | 匯出貼文留言和多層回覆 | 保留內文、作者、按讚數和回覆關係的留言表 |
| 建創作者 / 競品庫 | 擷取創作者主頁資料及作品清單 | 依帳號歸檔的資料表，方便橫向比較 |
| 留存 AI 問答 | 擷取當前 AI 對話或貼上分享連結 | 保留程式碼、公式、思考過程的 Markdown 筆記 |
| 剪藏長文防失效 | 擷取網頁內文、公開線上文件或貼上 Markdown | 排版清楚的 Markdown 檔案，或直接存入知識庫 |

擷取和本機匯出都在瀏覽器內完成，不需要註冊 SocialExport 帳號。若原平台頁面需要登入才能瀏覽，請先在瀏覽器中登入原平台；同步到飛書、Notion 或 Obsidian 前，先在擴充功能設定中連結自己的工作區即可。

<a id="destinations"></a>

## 支援的匯出方式

同一份資料，既可以直接下載到本機，也能同步到你平時使用的試算表和筆記工具。

| 匯出目標 | 社群內容 | 網頁、文件、AI 對話 | 設定指南 |
| :---: | :--- | :--- | :--- |
| <img src="docs/assets/readme/markdown.svg" width="24" alt="本機檔案"><br>**本機檔案** | UTF-8 BOM 格式的 `.csv`（用 Excel 開啟不亂碼）；無浮水印影片 `.mp4`、音訊 `.mp3`、原圖或圖片 ZIP | 單一 `.md` 檔案，或連同內文圖片一併打包的 Markdown ZIP | [本機 Markdown](https://socialexport.app/guides/save-webpage-as-markdown) · [Excel 開啟 CSV](https://socialexport.app/guides/open-csv-in-excel) |
| <img src="docs/assets/readme/feishu.webp" width="24" height="24" alt="飛書"><br>**飛書（Feishu）** | 飛書多維表格：依貼文、留言、創作者整理為資料表 | 飛書雲端文件：保留標題、清單、程式碼區塊等排版結構 | [設定飛書](https://socialexport.app/guides/feishu-setup) |
| <img src="docs/assets/readme/notion.svg" width="24" height="24" alt="Notion"><br>**Notion** | Notion 資料庫：直接寫入指定的目標資料庫 | Notion 頁面：將文章和對話儲存為獨立頁面 | [設定 Notion](https://socialexport.app/guides/notion-setup) |
| <img src="docs/assets/readme/obsidian.svg" width="24" height="24" alt="Obsidian"><br>**Obsidian** | 社群資料可先匯出 CSV，再依需求整理進庫 | 透過 Obsidian URI 直接將 Markdown 寫入指定 Vault 和資料夾 | [設定 Obsidian](https://socialexport.app/guides/obsidian-setup) |

本機匯出怎麼選：做資料分析選 CSV，閱讀或二次編輯選 Markdown；影片、音訊和原圖可單獨下載保存。如果文章配圖較多，選 Markdown ZIP 會把內文和圖片一起打包。

<a id="social"></a>

## 支援 20 個社群平台，涵蓋 5 類資料

涵蓋短影音、圖文社群、長文貼文和 Podcast 平台。點擊下方任一平台，可查看支援的頁面類型、匯出欄位和操作說明。

<table>
  <tr>
    <td align="center" width="180"><a href="https://socialexport.app/platforms/xiaohongshu"><img src="docs/assets/readme/xiaohongshu.webp" width="28" height="28" alt="小紅書"><br>小紅書</a></td>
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

各平台支援的擷取維度會依頁面結構有所不同，實際範圍以擴充功能介面當下顯示的選項為準。

| 擷取維度 | 匯出內容 | 常見用途 |
| :--- | :--- | :--- |
| **作品媒體** | 無浮水印影片、音訊、原圖和封面；部分平台另支援實況照片片段和背景音樂 | 保存高畫質素材，建立本機素材庫 |
| **作品資料** | 作品 ID、標題、內文、作者、連結、發佈時間及該平台的互動指標 | 整理選題、篩選高互動貼文、檢視成效 |
| **作品留言** | 留言內容、留言者、發佈時間、按讚數，以及多層回覆關係和留言附圖 | 收集使用者痛點、常見問題和真實回饋 |
| **創作者資料** | 暱稱、帳號 ID、主頁連結、簡介、認證狀態，以及追蹤者、追蹤中和作品數 | 建立創作者或競品帳號清單，橫向比較表現 |
| **創作者作品** | 創作者主頁或合輯中的批次作品清單，沿用完整的作品資料欄位 | 批次分析同一創作者的選題方向、更新頻率和互動趨勢 |

**社群長文剪藏**：遇到小紅書圖文、知乎回答、X 長推文、Substack 專欄等社群貼文，除了匯出表格，也能按文章格式剪藏為 Markdown 並附帶原文出處，方便日後回看。

欄位會依各平台特性保留，不會硬套同一套格式。例如 B站保留投幣和彈幕、豆瓣條目有評分、小宇宙的創作者表對應 Podcast 節目資訊。

<a id="ai"></a>

## 匯出 12 個主流 AI 平台的對話

可直接擷取瀏覽器目前開啟的對話，或貼上分享連結匯入，把有價值的回答、程式碼和推理過程存成筆記，方便日後搜尋和複用。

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
    <td align="center" width="180"><a href="https://yuanbao.tencent.com"><img src="docs/assets/readme/yuanbao.webp" width="28" height="28" alt="騰訊元寶"><br>騰訊元寶</a></td>
  </tr>
  <tr>
    <td align="center" width="180"><a href="https://chat.qwen.ai/"><img src="docs/assets/readme/qwen.webp" width="28" height="28" alt="千問"><br>千問</a></td>
    <td align="center" width="180"><a href="https://chatglm.cn/"><img src="docs/assets/readme/zhipu.webp" width="28" height="28" alt="智譜清言"><br>智譜清言</a></td>
    <td align="center" width="180"><a href="https://grok.com"><img src="docs/assets/readme/grok.webp" width="28" height="28" alt="Grok"><br>Grok</a></td>
    <td align="center" width="180"><a href="https://www.perplexity.ai"><img src="docs/assets/readme/perplexity.webp" width="28" height="28" alt="Perplexity"><br>Perplexity</a></td>
  </tr>
</table>

- **完整保留排版**：自動區分提問和回答角色，保留標題、清單、表格、連結、程式碼區塊和 LaTeX 數學公式。
- **深度思考可選**：支援保留 DeepSeek、Claude、ChatGPT、Gemini 等模型的思考過程，匯出時可自由開關。
- **多端同步**：支援一鍵複製 Markdown、下載 `.md` 或 ZIP，也可直接寫入 Notion、飛書和 Obsidian。

需要登入才能查看的對話，請先在瀏覽器登入對應的 AI 平台；擴充功能只會擷取目前頁面可見的內容。

## 網頁剪藏

看到值得反覆閱讀的文章或線上文件，不必只留一個可能失效的書籤。SocialExport 能把公開網頁內文和線上文件轉成乾淨的 Markdown，也支援直接貼上 Markdown，在工作台微調後再匯出。

| 來源類型 | 匯出效果 |
| :--- | :--- |
| 公開網頁（部落格、新聞、長文） | 擷取內文，保留標題層級、連結、清單、表格、程式碼區塊和公式 |
| 公開線上文件（如飛書 Docx / Wiki） | 轉換為可編輯內容，繼續匯出到本機或其他知識庫 |
| 手動貼上的 Markdown | 在擴充功能工作台預覽和編輯，統一匯出到本機、Notion、飛書或 Obsidian |

[查看網頁剪藏指南](https://socialexport.app/guides/save-webpage-as-markdown)

<a id="examples"></a>

## 匯出的表格長什麼樣

以下使用示意資料展示常見欄位結構（所有帳號、文字和數字皆為範例）。為方便閱讀僅列出核心欄位，實際匯出欄位會隨平台和頁面類型變動。

### 作品資料

| 標題 | 類型 | 作者 | 發佈時間 | 按讚 | 收藏 | 留言 |
| :--- | :---: | :--- | :---: | ---: | ---: | ---: |
| 範例貼文 A：選題整理方法 | 圖文 | 範例創作者 A | 2026-12-01 | 128 | 64 | 12 |
| 範例貼文 B：閱讀資料歸檔 | 圖文 | 範例創作者 A | 2026-12-03 | 96 | 42 | 8 |
| 範例影片 C：筆記工作流程 | 影片 | 範例創作者 B | 2026-12-05 | 240 | 88 | 23 |

除了互動數據外，作品表通常還包含作品 ID、原文連結、內文、作者主頁、話題標籤、媒體連結和擷取時間，方便回頭查找原貼文。

### 留言資料

| 層級 | 留言內容 | 留言者 | 一級留言 ID | 所屬作品 ID | 按讚 |
| :---: | :--- | :--- | :--- | :--- | ---: |
| 一級留言 | 範例：請問方便分享表格範本嗎？ | 範例使用者 A | - | post_demo_01 | 16 |
| 回覆 | 範例：範本連結已經放在文章底部。 | 範例創作者 A | comment_demo_01 | post_demo_01 | 5 |

視平台支援情況，還會附帶留言 ID、回覆對象、留言時間、地區、留言附圖和來源連結。操作細節請見[留言匯出指南](https://socialexport.app/guides/export-comments)。

### 創作者資料

| 暱稱 | 平台帳號 | 追蹤者 | 追蹤中 | 作品數 | 擷取時間 |
| :--- | :--- | ---: | ---: | ---: | :---: |
| 範例創作者 A | demo_creator_a | 3,200 | 180 | 42 | 2026-12-08 |
| 範例創作者 B | demo_creator_b | 8,600 | 95 | 76 | 2026-12-08 |

**創作者作品**會另外生成一張作品清單表，每列對應一則作品並沿用作品資料欄位，方便把「帳號資訊」和「作品明細」分開管理。

### 不同平台的專屬欄位

| 平台 | 特色欄位舉例 |
| :--- | :--- |
| 小紅書 | 小紅書號、收藏數、話題標籤、實況照片連結 |
| B站 | 分區、投幣、彈幕、播放數、投稿數 |
| 豆瓣 | 豆瓣評分、評價人數、演職員 / 出版資訊 |
| Reddit | 好評率、發帖 Karma、留言 Karma |
| 小宇宙 | 所屬 Podcast、音訊連結、訂閱數、單集數、主持人 |

> 實際支援的擷取入口、欄位、回覆層級和媒體檔案取決於具體平台和頁面類型，請以擴充功能當下可用選項和[平台目錄](https://socialexport.app/platforms)為準。

<a id="start"></a>

## 三步驟快速上手

1. **安裝擴充功能**：前往 [Chrome 線上應用程式商店](https://chromewebstore.google.com/detail/socialexport/bnboaealgpnnlimhgfbklbabbppefkea)、[Microsoft Edge 附加元件](https://microsoftedge.microsoft.com/addons/detail/akejopapfblpjpnmmpbjbnppliecpahh) 或 [Firefox 附加元件](https://addons.mozilla.org/firefox/addon/socialexport/) 安裝，建議將圖示釘選到瀏覽器工具列。
2. **開啟目標頁面**：前往想保存的貼文、創作者主頁、AI 對話或文章頁面，開啟 SocialExport，切換至對應分頁（**Social Data** / **AI Chats** / **Web Pages**）即可開始擷取。
3. **預覽並匯出**：初次使用建議先點選「匯出到本機（Export Locally）」查看效果；需要同步到知識庫時，再到設定中連結 [飛書](https://socialexport.app/guides/feishu-setup)、[Notion](https://socialexport.app/guides/notion-setup) 或 [Obsidian](https://socialexport.app/guides/obsidian-setup)。

<details>
<summary><strong>需要離線安裝，或使用其他 Chromium 瀏覽器？</strong></summary>

可從 [GitHub Releases](https://github.com/morsoli/social-media-export/releases/latest) 下載離線安裝包：

| 瀏覽器 | 安裝包 |
| :--- | :--- |
| Chrome | [Chrome ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-chrome.zip) |
| Microsoft Edge | [Edge ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-edge.zip) |
| Firefox | [Firefox ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-firefox.zip) |
| Brave、Arc、Vivaldi、Opera 及其他 Chromium 瀏覽器 | [通用 Chromium ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-chromium.zip) |

Chrome、Edge 及其他 Chromium 瀏覽器需支援載入未封裝的 Manifest V3 擴充功能。Firefox 離線 ZIP 僅供暫時載入，重啟瀏覽器後需重新載入，日常使用建議優先選擇官方商店版本。

[查看完整安裝步驟](https://socialexport.app/guides/getting-started)

</details>

## 使用指南

| 想了解什麼 | 對應文件 |
| :--- | :--- |
| 安裝擴充功能並完成第一次匯出 | [快速開始](https://socialexport.app/guides/getting-started) |
| 連結飛書、Notion 或 Obsidian | [飛書](https://socialexport.app/guides/feishu-setup) · [Notion](https://socialexport.app/guides/notion-setup) · [Obsidian](https://socialexport.app/guides/obsidian-setup) |
| 分析社群資料 | [匯出留言](https://socialexport.app/guides/export-comments) · [儲存作品到 Notion](https://socialexport.app/guides/save-posts-to-notion) · [Excel 開啟 CSV](https://socialexport.app/guides/open-csv-in-excel) |
| 保存網頁文章和 AI 對話 | [網頁轉 Markdown](https://socialexport.app/guides/save-webpage-as-markdown) |
| 查看更新或提交回饋 | [更新日誌](https://socialexport.app/changelog) · [問題回饋](https://socialexport.app/support) |

---

<p align="center"><strong>先挑一則貼文、一段 AI 對話或一篇文章試試看</strong><br><a href="https://socialexport.app/guides/getting-started">安裝 SocialExport，匯出第一份資料</a></p>

<p align="center"><a href="https://socialexport.app/">官方網站</a> · <a href="https://github.com/morsoli/social-media-export/releases/latest">版本下載</a> · <a href="https://socialexport.app/privacy">隱私權政策</a> · <a href="https://socialexport.app/terms">使用條款</a></p>
