<p align="center">
  <a href="https://socialexport.app/en"><img src="docs/assets/readme/logo.png" width="88" height="88" alt="SocialExport"></a>
</p>

<h1 align="center">SocialExport</h1>

<p align="center"><strong>소셜 미디어 데이터를 내보내고 웹 콘텐츠를 깔끔하게 보관하세요</strong></p>
<p align="center">20개 소셜 플랫폼, 12개 주요 AI 채팅, 웹 문서와 온라인 문서를 지원합니다.<br>CSV, Markdown, 원본 미디어로 로컬에 저장하거나 Feishu, Notion, Obsidian으로 바로 동기화할 수 있습니다.</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/socialexport/bnboaealgpnnlimhgfbklbabbppefkea">Chrome에 추가</a> &nbsp;·&nbsp;
  <a href="https://microsoftedge.microsoft.com/addons/detail/akejopapfblpjpnmmpbjbnppliecpahh">Edge에 추가</a> &nbsp;·&nbsp;
  <a href="https://addons.mozilla.org/firefox/addon/socialexport/">Firefox에 추가</a>
</p>

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <strong>한국어</strong> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt.md">Português</a>
</p>

<p align="center"><a href="https://socialexport.app/en">공식 웹사이트</a> · <a href="#start">빠른 시작</a> · <a href="#social">지원 플랫폼</a> · <a href="#examples">출력 예시</a> · <a href="https://socialexport.app/en/guides/getting-started">설치 가이드</a></p>

[![SocialExport 브라우저 확장 프로그램 워크스페이스 화면: Social Data, AI Chats, Web Pages 메뉴, 지원 플랫폼 20개 및 내보내기 대상](docs/assets/readme/extension-hero-en.png)](https://socialexport.app/en)

## 이런 작업에 유용합니다

| 활용 상황 | 사용 방법 | 결과물 |
| :--- | :--- | :--- |
| 주제 리서치·인기 게시물 분석 | 게시물 데이터, 크리에이터 프로필, 게시물 목록 수집 | 필터와 정렬이 편한 CSV, Feishu Base, Notion 데이터베이스 |
| 워터마크 없는 소재 저장 | 영상, 오디오, 원본 이미지, 커버, 라이브 포토 다운로드 | 고화질 로컬 미디어 파일 또는 이미지 ZIP |
| 댓글에서 사용자 니즈 파악 | 댓글과 대댓글을 함께 내보내기 | 본문, 작성자, 좋아요, 답글 관계가 유지된 댓글 표 |
| 크리에이터·경쟁 계정 정리 | 크리에이터 프로필과 게시물 목록을 일괄 수집 | 계정별로 정리해 한눈에 비교하는 자료표 |
| AI 답변 보관 | 열려 있는 AI 대화 추출 또는 공유 링크 붙여넣기 | 코드, 수식, 사고 과정이 유지된 Markdown 노트 |
| 아티클 링크 유실 방지 | 공개 웹페이지, 온라인 문서 추출 또는 Markdown 붙여넣기 | 깔끔하게 정리된 Markdown 파일 또는 지식 베이스 노트 |

추출과 로컬 내보내기는 모두 브라우저 안에서 처리되므로 SocialExport 계정에 가입할 필요가 없습니다. 로그인이 필요한 페이지는 브라우저에서 해당 사이트에 먼저 로그인해 두세요. Feishu, Notion, Obsidian으로 동기화하려면 확장 프로그램 설정에서 워크스페이스를 연결하면 됩니다.

<a id="destinations"></a>

## 지원하는 내보내기 대상

같은 자료를 내 컴퓨터에 저장할 수도 있고, 평소 쓰는 스프레드시트와 노트 앱으로 바로 보낼 수도 있습니다.

| 내보내기 대상 | 소셜 콘텐츠 | 웹페이지·문서·AI 대화 | 설정 가이드 |
| :---: | :--- | :--- | :--- |
| <img src="docs/assets/readme/markdown.svg" width="24" alt="로컬 파일"><br>**로컬 파일** | UTF-8 BOM `.csv`(Excel에서 한글 깨짐 없음), 워터마크 없는 `.mp4`, `.mp3`, 원본 이미지 또는 이미지 ZIP | 단일 `.md` 파일 또는 본문 이미지를 함께 묶은 Markdown ZIP | [로컬 Markdown](https://socialexport.app/en/guides/save-webpage-as-markdown) · [Excel에서 CSV 열기](https://socialexport.app/en/guides/open-csv-in-excel) |
| <img src="docs/assets/readme/feishu.webp" width="24" height="24" alt="Feishu"><br>**Feishu** | Feishu Base: 게시물, 댓글, 크리에이터별 구조화 테이블 생성 | Feishu Docs: 제목, 목록, 코드 블록 등 문서 구조 유지 | [Feishu 연동](https://socialexport.app/en/guides/feishu-setup) |
| <img src="docs/assets/readme/notion.svg" width="24" height="24" alt="Notion"><br>**Notion** | Notion 데이터베이스: 지정한 데이터베이스에 바로 행 추가 | Notion 페이지: 아티클과 대화를 독립 페이지로 저장 | [Notion 연동](https://socialexport.app/en/guides/notion-setup) |
| <img src="docs/assets/readme/obsidian.svg" width="24" height="24" alt="Obsidian"><br>**Obsidian** | 소셜 데이터는 CSV로 먼저 내보낸 뒤 필요에 따라 정리 | Obsidian URI로 지정한 Vault와 폴더에 Markdown 바로 저장 | [Obsidian 연동](https://socialexport.app/en/guides/obsidian-setup) |

로컬 형식 선택 팁: 데이터 분석에는 CSV, 읽기 및 편집에는 Markdown이 적합합니다. 영상, 오디오, 원본 이미지는 미디어 파일로 따로 저장할 수 있으며, 이미지가 많은 글은 Markdown ZIP으로 본문과 이미지를 한 번에 보관할 수 있습니다.

<a id="social"></a>

## 20개 소셜 플랫폼, 5가지 수집 영역

숏폼 영상, 이미지 커뮤니티, 장문 피드, 팟캐스트까지 폭넓게 지원합니다. 아래 플랫폼을 클릭하면 지원 페이지 유형, 내보내기 필드, 사용 방법을 확인할 수 있습니다.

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

지원되는 수집 옵션은 플랫폼과 페이지 구조에 따라 다릅니다. 현재 열려 있는 페이지에서 확장 프로그램에 표시되는 항목을 기준으로 확인하세요.

| 수집 영역 | 내보내기 내용 | 주요 활용 |
| :--- | :--- | :--- |
| **Media (미디어)** | 워터마크 없는 영상, 오디오, 원본 이미지, 커버(지원 시 라이브 포토 클립 및 배경 음악 포함) | 고화질 레퍼런스 자료를 로컬 폴더에 정리 |
| **Post Data (게시물 데이터)** | 게시물 ID, 제목, 본문, 작성자, URL, 게시일, 플랫폼별 반응 지표 | 콘텐츠 기획, 반응 좋은 게시물 선별, 성과 분석 |
| **Comments (댓글)** | 댓글 내용, 작성자, 작성 시간, 좋아요, 대댓글 계층 구조, 첨부 이미지 | 사용자 불편 사항, 자주 묻는 질문, 실제 피드백 정리 |
| **Creator (크리에이터)** | 이름, 계정 ID, 프로필 URL, 소개, 인증 여부, 팔로워·팔로잉·게시물 수 | 크리에이터 및 경쟁 계정 리스트 구축과 비교 |
| **Creator Works (게시물 목록)** | 지원 프로필이나 컬렉션의 게시물을 일괄 수집(Post Data 필드 그대로 적용) | 특정 크리에이터의 주제, 업로드 주기, 반응 추이 파악 |

**소셜 장문 클립**: Rednote 노트, Zhihu 답변, X 긴 글, Substack 글 같은 소셜 게시물은 표 내보내기뿐 아니라 원본 출처를 포함한 Markdown 아티클로도 저장할 수 있습니다.

모든 플랫폼을 하나의 고정된 틀에 맞추지 않고 각 플랫폼의 고유 필드를 그대로 살립니다. 예를 들어 Bilibili는 코인과 탄막, Douban은 평점, Xiaoyuzhou는 팟캐스트 프로그램 정보를 지원합니다.

<a id="ai"></a>

## 12개 주요 AI 플랫폼 대화 저장

브라우저에 열려 있는 대화를 바로 추출하거나 공유 링크를 붙여넣어 가져올 수 있습니다. 유용한 답변, 코드, 추론 과정을 검색 가능한 노트로 보관하세요.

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

- **문서 구조 유지**: 질문·답변 역할, 제목, 목록, 표, 링크, 코드 블록, LaTeX 수식을 그대로 보존합니다.
- **사고 과정 선택 포함**: DeepSeek, Claude, ChatGPT, Gemini 등의 추론(Thinking) 블록을 포함할지 자유롭게 설정할 수 있습니다.
- **다양한 내보내기**: 원클릭 Markdown 복사, `.md` / ZIP 다운로드뿐 아니라 Notion, Feishu, Obsidian으로 바로 저장할 수 있습니다.

로그인이 필요한 대화는 브라우저에서 해당 AI 서비스에 먼저 로그인해 두세요. 현재 브라우저 세션에서 보이는 내용만 읽어 옵니다.

## 웹 클리핑

다시 읽고 싶은 긴 글이나 문서는 언제든 깨질 수 있는 북마크 대신 본문 자체를 저장해 두세요. SocialExport는 공개 웹페이지와 온라인 문서를 깔끔한 Markdown으로 변환하며, Markdown을 직접 붙여넣어 미리 보고 내보낼 수도 있습니다.

| 출처 | 결과 |
| :--- | :--- |
| 공개 웹페이지(블로그, 뉴스, 아티클) | 제목 계층, 링크, 목록, 표, 코드 블록, 수식을 살려 본문 추출 |
| 공개 온라인 문서(Feishu Docx / Wiki 등) | 편집 가능한 형식으로 변환해 로컬이나 다른 지식 베이스로 내보내기 |
| 붙여넣은 Markdown | 확장 프로그램 워크스페이스에서 미리 보고 다듬은 뒤 로컬, Notion, Feishu, Obsidian으로 내보내기 |

[웹 클리핑 가이드 보기](https://socialexport.app/en/guides/save-webpage-as-markdown)

<a id="examples"></a>

## 내보낸 표 예시

아래 표는 열 구성을 보여 주기 위한 샘플 데이터입니다(계정, 텍스트, 숫자는 모두 예시). 읽기 편하도록 핵심 열만 표시했으며, 실제 열 구성은 플랫폼과 페이지 유형에 따라 달라집니다.

### 게시물 데이터 (Post Data)

| 제목 | 유형 | 작성자 | 게시일 | 좋아요 | 저장 | 댓글 |
| :--- | :---: | :--- | :---: | ---: | ---: | ---: |
| 샘플 게시물 A: 콘텐츠 주제 리서치 | 이미지 | Sample Creator A | 2026-12-01 | 128 | 64 | 12 |
| 샘플 게시물 B: 읽기 자료 아카이빙 | 이미지 | Sample Creator A | 2026-12-03 | 96 | 42 | 8 |
| 샘플 영상 C: 노트 정리 워크플로 | 동영상 | Sample Creator B | 2026-12-05 | 240 | 88 | 23 |

반응 지표 외에도 게시물 ID, 원본 URL, 본문, 작성자 프로필 URL, 해시태그, 미디어 링크, 수집 시간이 함께 기록되어 원본 게시물을 쉽게 다시 찾을 수 있습니다.

### 댓글 (Comments)

| 구분 | 댓글 내용 | 작성자 | 상위 댓글 ID | 게시물 ID | 좋아요 |
| :---: | :--- | :--- | :--- | :--- | ---: |
| 원댓글 | 샘플: 스프레드시트 템플릿을 공유해 주실 수 있나요? | Sample User A | - | post_demo_01 | 16 |
| 대댓글 | 샘플: 템플릿 링크는 본문 하단에 올려 두었습니다. | Sample Creator A | comment_demo_01 | post_demo_01 | 5 |

플랫폼이 지원하는 경우 댓글 ID, 답글 대상, 작성 시간, 지역, 첨부 이미지, 출처 URL도 함께 포함됩니다. 자세한 내용은 [댓글 내보내기 가이드](https://socialexport.app/en/guides/export-comments)를 참고하세요.

### 크리에이터 프로필 (Creator)

| 이름 | 계정 | 팔로워 | 팔로잉 | 게시물 | 수집일 |
| :--- | :--- | ---: | ---: | ---: | :---: |
| Sample Creator A | demo_creator_a | 3,200 | 180 | 42 | 2026-12-08 |
| Sample Creator B | demo_creator_b | 8,600 | 95 | 76 | 2026-12-08 |

**Creator Works**는 게시물 1건당 1행의 별도 표로 내보내며 Post Data와 동일한 열을 사용해, 계정 정보와 개별 게시물 목록을 깔끔하게 분리해 관리할 수 있습니다.

### 플랫폼별 고유 필드 예시

| 플랫폼 | 고유 필드 예시 |
| :--- | :--- |
| Rednote | Rednote ID, 저장 수, 해시태그, 라이브 포토 링크 |
| Bilibili | 카테고리, 코인, 탄막, 조회수, 총 업로드 수 |
| Douban | Douban 평점, 평가 수, 출연진 / 출판 정보 |
| Reddit | 추천 비율, 게시물 Karma, 댓글 Karma |
| Xiaoyuzhou | 팟캐스트 제목, 오디오 URL, 구독자 수, 에피소드 수, 진행자 |

> 지원하는 진입점, 필드, 답글 깊이, 미디어 파일은 플랫폼과 페이지 유형에 따라 달라집니다. 확장 프로그램의 현재 옵션과 [플랫폼 디렉터리](https://socialexport.app/en/platforms)를 참고하세요.

<a id="start"></a>

## 3단계로 시작하기

1. **확장 프로그램 설치**: [Chrome 웹 스토어](https://chromewebstore.google.com/detail/socialexport/bnboaealgpnnlimhgfbklbabbppefkea), [Microsoft Edge 추가 기능](https://microsoftedge.microsoft.com/addons/detail/akejopapfblpjpnmmpbjbnppliecpahh) 또는 [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/socialexport/)에서 설치한 뒤 브라우저 툴바에 고정하세요.
2. **저장할 페이지 열기**: 게시물, 크리에이터 프로필, AI 대화 또는 아티클 페이지에서 SocialExport를 열고 **Social Data**, **AI Chats**, **Web Pages** 중 원하는 탭을 선택해 수집을 시작합니다.
3. **미리 보기 및 내보내기**: 처음에는 **Export Locally**로 결과를 확인해 보세요. 지식 베이스에 동기화하려면 설정에서 [Feishu](https://socialexport.app/en/guides/feishu-setup), [Notion](https://socialexport.app/en/guides/notion-setup) 또는 [Obsidian](https://socialexport.app/en/guides/obsidian-setup)을 연결하면 됩니다.

<details>
<summary><strong>오프라인 설치 파일이나 다른 Chromium 브라우저가 필요하신가요?</strong></summary>

[GitHub Releases](https://github.com/morsoli/social-media-export/releases/latest)에서 오프라인 ZIP 패키지를 다운로드할 수 있습니다.

| 브라우저 | 패키지 |
| :--- | :--- |
| Chrome | [Chrome ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-chrome.zip) |
| Microsoft Edge | [Edge ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-edge.zip) |
| Firefox | [Firefox ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-firefox.zip) |
| Brave, Arc, Vivaldi, Opera 및 기타 Chromium 브라우저 | [Chromium ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-chromium.zip) |

Chrome, Edge 및 기타 Chromium 브라우저는 압축 해제된 Manifest V3 확장 프로그램 로드를 지원해야 합니다. 오프라인 Firefox ZIP은 서명되지 않아 임시 로드만 가능하며 브라우저 재시작 후 다시 불러와야 합니다. 일상적인 사용에는 공식 스토어 버전을 권장합니다.

[전체 설치 가이드 보기](https://socialexport.app/en/guides/getting-started)

</details>

## 가이드

| 주제 | 문서 |
| :--- | :--- |
| 설치·첫 내보내기 | [시작하기](https://socialexport.app/en/guides/getting-started) |
| Feishu, Notion, Obsidian 연동 | [Feishu](https://socialexport.app/en/guides/feishu-setup) · [Notion](https://socialexport.app/en/guides/notion-setup) · [Obsidian](https://socialexport.app/en/guides/obsidian-setup) |
| 소셜 데이터 분석 | [댓글 내보내기](https://socialexport.app/en/guides/export-comments) · [Notion에 게시물 저장](https://socialexport.app/en/guides/save-posts-to-notion) · [Excel에서 CSV 열기](https://socialexport.app/en/guides/open-csv-in-excel) |
| 웹 아티클·AI 대화 저장 | [웹페이지를 Markdown으로 저장](https://socialexport.app/en/guides/save-webpage-as-markdown) |
| 업데이트·문의 | [변경 로그](https://socialexport.app/en/changelog) · [지원 및 피드백](https://socialexport.app/en/support) |

---

<p align="center"><strong>게시물 하나, AI 대화 하나, 아티클 하나로 가볍게 시작해 보세요</strong><br><a href="https://socialexport.app/en/guides/getting-started">SocialExport 설치하고 첫 자료 내보내기</a></p>

<p align="center"><a href="https://socialexport.app/en">공식 웹사이트</a> · <a href="https://github.com/morsoli/social-media-export/releases/latest">릴리스 다운로드</a> · <a href="https://socialexport.app/en/privacy">개인정보 처리방침</a> · <a href="https://socialexport.app/en/terms">이용약관</a></p>
