<p align="center">
  <a href="https://socialexport.app/en"><img src="docs/assets/readme/logo.png" width="88" height="88" alt="SocialExport"></a>
</p>

<h1 align="center">SocialExport</h1>

<p align="center"><strong>SNSデータを書き出し、Webコンテンツを手元に残す</strong></p>
<p align="center">20のSNSプラットフォーム、12のAIチャットサービス、Web記事やオンラインドキュメントに対応。<br>CSV・Markdown・メディアファイルとしてローカル保存できるほか、Feishu・Notion・Obsidianへ直接同期できます。</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/socialexport/bnboaealgpnnlimhgfbklbabbppefkea">Chrome に追加</a> &nbsp;·&nbsp;
  <a href="https://microsoftedge.microsoft.com/addons/detail/akejopapfblpjpnmmpbjbnppliecpahh">Edge に追加</a> &nbsp;·&nbsp;
  <a href="https://addons.mozilla.org/firefox/addon/socialexport/">Firefox に追加</a>
</p>

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.md">English</a> ·
  <strong>日本語</strong> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt.md">Português</a>
</p>

<p align="center"><a href="https://socialexport.app/en">公式サイト</a> · <a href="#start">クイックスタート</a> · <a href="#social">対応プラットフォーム</a> · <a href="#examples">出力サンプル</a> · <a href="https://socialexport.app/en/guides/getting-started">インストールガイド</a></p>

[![SocialExport ブラウザ拡張機能のワークスペース画面：Social Data、AI Chats、Web Pages、対応20プラットフォームと各エクスポート先](docs/assets/readme/extension-hero-en.png)](https://socialexport.app/en)

## できること

| 目的 | 使い方 | 得られるデータ |
| :--- | :--- | :--- |
| ネタ調査・ヒット投稿の分析 | 投稿データ・クリエイター情報・投稿一覧を取得 | フィルタや並び替えがしやすい CSV、Feishu Base、Notion データベース |
| 透かしなし素材の保存 | 動画・音声・元画像・カバー・ライブ写真をダウンロード | 高画質なローカルメディアファイルや画像 ZIP |
| コメント欄からニーズ発掘 | 投稿コメントと返信スレッドをまとめて書き出し | 本文・投稿者・いいね数・返信の親子関係を保ったコメント一覧 |
| クリエイター・競合リスト作成 | クリエイター情報とプロフィール内の投稿一覧を取得 | アカウント単位で横並び比較できる整理済みテーブル |
| AI の回答をノート化 | 開いている AI チャットを取得、または共有リンクを貼り付け | コード・数式・思考ブロックを保った Markdown ノート |
| 記事をリンク切れ前に保存 | 公開 Web ページ・オンラインドキュメント・Markdown を取り込み | 読みやすく整った Markdown ファイル、またはナレッジベースのノート |

抽出とローカル保存はすべてブラウザ内で完結するため、SocialExport のアカウント登録は不要です。閲覧にログインが必要なページは、あらかじめブラウザで対象サイトにログインしてください。Feishu・Notion・Obsidian へ書き出す場合は、拡張機能の設定画面からご自身のワークスペースを連携します。

<a id="destinations"></a>

## エクスポート先

同じデータをローカルに保存することも、普段お使いの表計算ツールやノートアプリへそのまま送ることもできます。

| エクスポート先 | SNSコンテンツ | Webページ・ドキュメント・AIチャット | 設定ガイド |
| :---: | :--- | :--- | :--- |
| <img src="docs/assets/readme/markdown.svg" width="24" alt="ローカルファイル"><br>**ローカルファイル** | UTF-8 BOM 付き `.csv`（Excel で文字化けしません）、透かしなしの `.mp4`・`.mp3`・元画像・画像 ZIP | 単一の `.md` ファイル、または本文画像を含めた Markdown ZIP | [ローカル Markdown](https://socialexport.app/en/guides/save-webpage-as-markdown) · [Excel で CSV を開く](https://socialexport.app/en/guides/open-csv-in-excel) |
| <img src="docs/assets/readme/feishu.webp" width="24" height="24" alt="Feishu"><br>**Feishu** | Feishu Base：投稿・コメント・クリエイターごとに構造化テーブルを作成 | Feishu Docs：見出し・箇条書き・コードブロックなどの構成を維持 | [Feishu 連携ガイド](https://socialexport.app/en/guides/feishu-setup) |
| <img src="docs/assets/readme/notion.svg" width="24" height="24" alt="Notion"><br>**Notion** | Notion データベース：指定したデータベースへレコードを直接追加 | Notion ページ：記事やチャットを独立したページとして保存 | [Notion 連携ガイド](https://socialexport.app/en/guides/notion-setup) |
| <img src="docs/assets/readme/obsidian.svg" width="24" height="24" alt="Obsidian"><br>**Obsidian** | SNSテーブルはまず CSV で書き出し、必要に応じて保管庫で整理 | Obsidian URI 経由で指定の Vault・フォルダへ Markdown を直接保存 | [Obsidian 連携ガイド](https://socialexport.app/en/guides/obsidian-setup) |

ローカル形式の使い分け：データ分析には CSV、閲覧や編集には Markdown が向いています。動画・音声・画像はメディアファイルとして個別に保存でき、画像が多い記事は Markdown ZIP でまとめてアーカイブできます。

<a id="social"></a>

## 20のSNSプラットフォームと5つの取得軸

ショート動画、画像コミュニティ、長文SNS、ポッドキャストまで幅広く対応しています。各プラットフォームをクリックすると、対応ページや取得項目、手順を確認できます。

<table>
  <tr>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/xiaohongshu"><img src="docs/assets/readme/xiaohongshu.webp" width="28" height="28" alt="Rednote"><br>Rednote</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/douyin"><img src="docs/assets/readme/douyin.webp" width="28" height="28" alt="Douyin"><br>Douyin</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/kuaishou"><img src="docs/assets/readme/kuaishou.webp" width="28" height="28" alt="Kuaishou"><br>Kuaishou</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/bilibili"><img src="docs/assets/readme/bilibili.webp" width="28" height="28" alt="Bilibili"><br>Bilibili</a></td>
  </tr>
  <tr>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/weibo"><img src="docs/assets/readme/weibo.webp" width="28" height="28" alt="Weibo"><br>Weibo</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/zhihu"><img src="docs/assets/readme/zhihu.webp" width="28" height="28" alt="Zhihu"><br>Zhihu</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/douban"><img src="docs/assets/readme/douban.webp" width="28" height="28" alt="Douban"><br>Douban</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/jike"><img src="docs/assets/readme/okjike.svg" width="28" height="28" alt="Jike"><br>Jike</a></td>
  </tr>
  <tr>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/xiaoyuzhou"><img src="docs/assets/readme/xiaoyuzhou.webp" width="28" height="28" alt="Xiaoyuzhou"><br>Xiaoyuzhou</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/youtube"><img src="docs/assets/readme/youtube.webp" width="28" height="28" alt="YouTube"><br>YouTube</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/twitter"><img src="docs/assets/readme/x.webp" width="28" height="28" alt="Twitter (X)"><br>Twitter (X)</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/tiktok"><img src="docs/assets/readme/tiktok.webp" width="28" height="28" alt="TikTok"><br>TikTok</a></td>
  </tr>
  <tr>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/instagram"><img src="docs/assets/readme/instagram.webp" width="28" height="28" alt="Instagram"><br>Instagram</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/pinterest"><img src="docs/assets/readme/pinterest.webp" width="28" height="28" alt="Pinterest"><br>Pinterest</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/reddit"><img src="docs/assets/readme/reddit.webp" width="28" height="28" alt="Reddit"><br>Reddit</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/threads"><img src="docs/assets/readme/threads.webp" width="28" height="28" alt="Threads"><br>Threads</a></td>
  </tr>
  <tr>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/facebook"><img src="docs/assets/readme/facebook.webp" width="28" height="28" alt="Facebook"><br>Facebook</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/linkedin"><img src="docs/assets/readme/linkedin.webp" width="28" height="28" alt="LinkedIn"><br>LinkedIn</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/bluesky"><img src="docs/assets/readme/bluesky.webp" width="28" height="28" alt="Bluesky"><br>Bluesky</a></td>
    <td align="center" width="180"><a href="https://socialexport.app/en/platforms/substack"><img src="docs/assets/readme/substack.svg" width="28" height="28" alt="Substack"><br>Substack</a></td>
  </tr>
</table>

取得できる項目はプラットフォームやページ構造によって異なります。実際に利用可能なメニューは、拡張機能の画面上に表示される項目をご確認ください。

| 取得軸 | 書き出される内容 | 主な活用例 |
| :--- | :--- | :--- |
| **Media（メディア）** | 透かしなしの動画・音声・元画像・カバー画像。対応サイトではライブ写真クリップやBGMも取得 | 高画質な素材をローカルフォルダに整理して保管 |
| **Post Data（投稿データ）** | 投稿ID、タイトル、本文、投稿者、URL、投稿日時、各プラットフォームの反応指標 | 企画リサーチ、高エンゲージメント投稿の抽出、振り返り |
| **Comments（コメント）** | コメント本文、投稿者、日時、いいね数、返信の階層関係、添付画像 | ユーザーの悩み・よくある質問・生の声の集計 |
| **Creator（クリエイター）** | 表示名、ID、プロフィールURL、自己紹介、認証状態、フォロワー・フォロー・投稿数 | クリエイターや競合アカウントの一覧化・横並び比較 |
| **Creator Works（投稿一覧）** | 対応プロフィールやコレクション内の投稿を一覧化（Post Data と同じ項目構成） | 特定クリエイターの投稿テーマ・頻度・反応の推移を分析 |

**SNS長文クリップ**：Rednote のノート、Zhihu の回答、X の長文ポスト、Substack 記事などの SNS 投稿は、テーブル出力に加えて出典付きの Markdown 記事としても保存できます。

すべてのSNSを無理に共通テンプレートへ押し込めず、プラットフォーム固有の指標もそのまま保持します。たとえば Bilibili はコイン数と弾幕、Douban は評価スコア、Xiaoyuzhou はポッドキャスト番組情報に対応しています。

<a id="ai"></a>

## 12の主要AIチャットを保存

ブラウザで開いている会話をそのまま取得するほか、共有リンクを貼り付けて読み込むこともできます。役立つ回答・コード・思考プロセスをノートとして残せます。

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
    <td align="center" width="180"><a href="https://www.doubao.com/chat/"><img src="docs/assets/readme/doubao.webp" width="28" height="28" alt="Doubao"><br>Doubao</a></td>
    <td align="center" width="180"><a href="https://yuanbao.tencent.com"><img src="docs/assets/readme/yuanbao.webp" width="28" height="28" alt="Tencent Yuanbao"><br>Tencent Yuanbao</a></td>
  </tr>
  <tr>
    <td align="center" width="180"><a href="https://chat.qwen.ai/"><img src="docs/assets/readme/qwen.webp" width="28" height="28" alt="Qwen"><br>Qwen</a></td>
    <td align="center" width="180"><a href="https://chatglm.cn/"><img src="docs/assets/readme/zhipu.webp" width="28" height="28" alt="Zhipu (ChatGLM)"><br>Zhipu (ChatGLM)</a></td>
    <td align="center" width="180"><a href="https://grok.com"><img src="docs/assets/readme/grok.webp" width="28" height="28" alt="Grok"><br>Grok</a></td>
    <td align="center" width="180"><a href="https://www.perplexity.ai"><img src="docs/assets/readme/perplexity.webp" width="28" height="28" alt="Perplexity"><br>Perplexity</a></td>
  </tr>
</table>

- **構成をそのまま維持**：ユーザーとAIの発言ロール、見出し、リスト、表、リンク、コードブロック、LaTeX 数式をきれいに保ちます。
- **思考ブロックの切り替え**：DeepSeek・Claude・ChatGPT・Gemini などの推論（Thinking）部分を出力に含めるか選択できます。
- **複数ツールへ出力**：ワンクリックでの Markdown コピー、`.md` / ZIP ダウンロードのほか、Notion・Feishu・Obsidian への直接保存に対応します。

非公開のチャットを保存する場合は、あらかじめブラウザで対象の AI サービスにログインしてください。現在のブラウザセッションで表示できる内容のみを読み取ります。

## Web クリップ

あとで読み返したい記事やドキュメントは、リンク切れの心配があるブックマークだけでなく本文ごと保存できます。公開 Web ページやオンラインドキュメントをクリーンな Markdown に変換でき、Markdown を直接貼り付けてプレビュー・書き出しすることも可能です。

| ソース | 出力イメージ |
| :--- | :--- |
| 公開 Web ページ（ブログ・ニュース・記事） | 本文を抽出し、見出し階層・リンク・リスト・表・コードブロック・数式を維持 |
| 公開オンラインドキュメント（Feishu Docx / Wiki など） | 編集可能な形式へ変換し、ローカルや別のナレッジベースへ書き出し |
| 貼り付けた Markdown | 拡張機能のワークスペース上でプレビュー・微調整し、ローカル・Notion・Feishu・Obsidian へ出力 |

[Webクリップガイドを読む](https://socialexport.app/en/guides/save-webpage-as-markdown)

<a id="examples"></a>

## 書き出されるテーブルのサンプル

以下は列構成を示すためのダミーデータです（アカウント名・本文・数値はすべてサンプル）。見やすさのため主要な列のみを表示しています。実際の列はプラットフォームとページ種別によって決まります。

### 投稿データ（Post Data）

| タイトル | 種別 | 投稿者 | 投稿日 | いいね | 保存 | コメント |
| :--- | :---: | :--- | :---: | ---: | ---: | ---: |
| サンプル投稿 A：企画リサーチの手順 | 画像 | Sample Creator A | 2026-12-01 | 128 | 64 | 12 |
| サンプル投稿 B：読書ノートの整理術 | 画像 | Sample Creator A | 2026-12-03 | 96 | 42 | 8 |
| サンプル動画 C：メモ活用ワークフロー | 動画 | Sample Creator B | 2026-12-05 | 240 | 88 | 23 |

反応指標に加えて、投稿ID・元URL・本文・投稿者プロフィールURL・ハッシュタグ・メディアURL・取得日時も出力されるため、元の投稿へいつでも戻れます。

### コメント（Comments）

| 階層 | コメント本文 | 投稿者 | 親コメント ID | 対象投稿 ID | いいね |
| :---: | :--- | :--- | :--- | :--- | ---: |
| 親コメント | サンプル：スプレッドシートのテンプレートを共有できますか？ | Sample User A | - | post_demo_01 | 16 |
| 返信 | サンプル：記事の最後にリンクを載せています。 | Sample Creator A | comment_demo_01 | post_demo_01 | 5 |

プラットフォームが対応している場合、コメントID・返信先・投稿日時・地域・添付画像・出典URLも含まれます。詳しくは[コメント出力ガイド](https://socialexport.app/en/guides/export-comments)をご覧ください。

### クリエイター情報（Creator）

| 名前 | アカウント | フォロワー | フォロー中 | 投稿数 | 取得日 |
| :--- | :--- | ---: | ---: | ---: | :---: |
| Sample Creator A | demo_creator_a | 3,200 | 180 | 42 | 2026-12-08 |
| Sample Creator B | demo_creator_b | 8,600 | 95 | 76 | 2026-12-08 |

**Creator Works** は1投稿1行の別テーブルとして書き出され、Post Data と同じ列構成を使うため、アカウント情報と投稿明細をきれいに分けて管理できます。

### プラットフォーム固有のフィールド例

| プラットフォーム | 固有フィールド例 |
| :--- | :--- |
| Rednote | Rednote ID、保存数、ハッシュタグ、ライブ写真リンク |
| Bilibili | カテゴリ、コイン、弾幕、再生数、総投稿数 |
| Douban | Douban 評価、評価件数、キャスト / 出版情報 |
| Reddit | 高評価率、投稿 Karma、コメント Karma |
| Xiaoyuzhou | 番組名、音声URL、購読者数、エピソード数、ホスト |

> 利用可能な取得メニュー、項目、返信階層、メディアはプラットフォームとページ種別により異なります。最新の対応状況は拡張機能画面と[プラットフォーム一覧](https://socialexport.app/en/platforms)をご確認ください。

<a id="start"></a>

## 3ステップで始める

1. **拡張機能をインストール**：[Chrome ウェブストア](https://chromewebstore.google.com/detail/socialexport/bnboaealgpnnlimhgfbklbabbppefkea)、[Microsoft Edge アドオン](https://microsoftedge.microsoft.com/addons/detail/akejopapfblpjpnmmpbjbnppliecpahh)、または [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/socialexport/) から追加し、ツールバーにピン留めします。
2. **保存したいページを開く**：投稿、プロフィール、AIチャット、またはWeb記事を開いた状態で SocialExport を起動し、**Social Data**・**AI Chats**・**Web Pages** から対象を選びます。
3. **プレビューして書き出す**：最初は **Export Locally** で出力内容を確認するのがおすすめです。ナレッジベースへ同期したい場合は、設定画面から [Feishu](https://socialexport.app/en/guides/feishu-setup)・[Notion](https://socialexport.app/en/guides/notion-setup)・[Obsidian](https://socialexport.app/en/guides/obsidian-setup) を連携してください。

<details>
<summary><strong>オフライン版パッケージや他の Chromium ブラウザをお使いの場合</strong></summary>

[GitHub Releases](https://github.com/morsoli/social-media-export/releases/latest) からオフライン ZIP をダウンロードできます。

| ブラウザ | パッケージ |
| :--- | :--- |
| Chrome | [Chrome ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-chrome.zip) |
| Microsoft Edge | [Edge ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-edge.zip) |
| Firefox | [Firefox ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-firefox.zip) |
| Brave・Arc・Vivaldi・Opera など Chromium 系ブラウザ | [Chromium ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-chromium.zip) |

Chrome・Edge およびその他の Chromium ブラウザは、パッケージ化されていない Manifest V3 拡張機能の読み込みに対応している必要があります。Firefox 向けオフライン ZIP は未署名のため一時読み込み専用（再起動後に再読み込みが必要）です。普段使いには公式ストア版をおすすめします。

[詳しいインストール手順を見る](https://socialexport.app/en/guides/getting-started)

</details>

## ガイド

| テーマ | リンク |
| :--- | :--- |
| インストール・初回エクスポート | [はじめに](https://socialexport.app/en/guides/getting-started) |
| Feishu・Notion・Obsidian 連携 | [Feishu](https://socialexport.app/en/guides/feishu-setup) · [Notion](https://socialexport.app/en/guides/notion-setup) · [Obsidian](https://socialexport.app/en/guides/obsidian-setup) |
| SNSデータの分析 | [コメントを書き出す](https://socialexport.app/en/guides/export-comments) · [投稿を Notion へ保存](https://socialexport.app/en/guides/save-posts-to-notion) · [Excel で CSV を開く](https://socialexport.app/en/guides/open-csv-in-excel) |
| 記事・AIチャットの保存 | [Webページを Markdown 保存](https://socialexport.app/en/guides/save-webpage-as-markdown) |
| 更新履歴・サポート | [更新履歴](https://socialexport.app/en/changelog) · [サポート](https://socialexport.app/en/support) |

---

<p align="center"><strong>まずは投稿1件、AIチャット1件、記事1本から試してみてください</strong><br><a href="https://socialexport.app/en/guides/getting-started">SocialExport をインストールして最初のデータを書き出す</a></p>

<p align="center"><a href="https://socialexport.app/en">公式サイト</a> · <a href="https://github.com/morsoli/social-media-export/releases/latest">リリース一覧</a> · <a href="https://socialexport.app/en/privacy">プライバシーポリシー</a> · <a href="https://socialexport.app/en/terms">利用規約</a></p>
