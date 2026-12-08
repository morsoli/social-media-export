<p align="center">
  <a href="https://socialexport.app/en"><img src="docs/assets/readme/logo.png" width="88" height="88" alt="SocialExport"></a>
</p>

<h1 align="center">SocialExport</h1>

<p align="center"><strong>Exportez vos données sociales, conservez vos contenus web</strong></p>
<p align="center">Compatible avec 20 réseaux sociaux, 12 plateformes d'IA, ainsi que les pages web et documents en ligne.<br>Téléchargez en CSV, Markdown ou médias d'origine, ou synchronisez directement vers Feishu, Notion et Obsidian.</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/socialexport/bnboaealgpnnlimhgfbklbabbppefkea">Ajouter à Chrome</a> &nbsp;·&nbsp;
  <a href="https://microsoftedge.microsoft.com/addons/detail/akejopapfblpjpnmmpbjbnppliecpahh">Ajouter à Edge</a> &nbsp;·&nbsp;
  <a href="https://addons.mozilla.org/firefox/addon/socialexport/">Ajouter à Firefox</a>
</p>

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <strong>Français</strong> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt.md">Português</a>
</p>

<p align="center"><a href="https://socialexport.app/en">Site officiel</a> · <a href="#start">Démarrage rapide</a> · <a href="#social">Plateformes</a> · <a href="#examples">Exemples</a> · <a href="https://socialexport.app/en/guides/getting-started">Guide d'installation</a></p>

[![Interface de l'extension SocialExport affichant Social Data, AI Chats, Web Pages, les 20 plateformes prises en charge et les destinations d'export](docs/assets/readme/extension-hero-en.png)](https://socialexport.app/en)

## Ce que vous pouvez faire

| Besoin | Comment faire | Résultat |
| :--- | :--- | :--- |
| Trouver des sujets, analyser les hits | Collectez les publications, profils de créateurs ou listes de posts | Tableaux CSV, tables Feishu Base ou bases Notion prêts à filtrer et trier |
| Enregistrer des médias sans filigrane | Téléchargez vidéos, audio, images d'origine, couvertures ou Live Photos | Fichiers multimédias haute qualité ou archive ZIP d'images |
| Repérer les attentes dans les commentaires | Exportez les commentaires avec leurs réponses imbriquées | Tableau conservant texte, auteur, J'aime et filiation des réponses |
| Suivre créateurs / concurrents | Collectez profils de créateurs et listes de publications | Tableaux classés par compte pour comparer facilement |
| Conserver les réponses d'IA | Capturez un chat IA ouvert ou collez un lien de partage | Notes Markdown préservant code, formules et raisonnement |
| Sauvegarder des articles durables | Extrayez pages web publiques, docs en ligne ou Markdown collé | Fichiers Markdown propres ou notes enregistrées dans votre base |

L'extraction et l'export local s'exécutent entièrement dans votre navigateur, sans compte SocialExport. Si une page exige une connexion, connectez-vous d'abord sur le site d'origine dans votre navigateur. Pour synchroniser vers Feishu, Notion ou Obsidian, reliez votre espace de travail dans les paramètres de l'extension.

<a id="destinations"></a>

## Destinations d'export

Gardez une copie sur votre ordinateur ou envoyez directement les données vers vos tableurs et outils de prise de notes habituels.

| Destination | Contenus sociaux | Pages web, docs, chats IA | Configuration |
| :---: | :--- | :--- | :--- |
| <img src="docs/assets/readme/markdown.svg" width="24" alt="Fichiers locaux"><br>**Fichiers locaux** | `.csv` UTF-8 BOM (compatible Excel sans problème d'encodage) ; vidéos `.mp4` sans filigrane, audio `.mp3`, images d'origine ou ZIP d'images | Fichier `.md` unique ou archive ZIP Markdown incluant les images de l'article | [Markdown local](https://socialexport.app/en/guides/save-webpage-as-markdown) · [Ouvrir un CSV dans Excel](https://socialexport.app/en/guides/open-csv-in-excel) |
| <img src="docs/assets/readme/feishu.webp" width="24" height="24" alt="Feishu"><br>**Feishu** | Feishu Base : tableaux dédiés aux publications, commentaires et créateurs | Feishu Docs : conserve les titres, listes, blocs de code et la mise en page | [Configurer Feishu](https://socialexport.app/en/guides/feishu-setup) |
| <img src="docs/assets/readme/notion.svg" width="24" height="24" alt="Notion"><br>**Notion** | Bases de données Notion : ajoute directement les lignes dans la base choisie | Pages Notion : enregistre articles et conversations sous forme de pages indépendantes | [Configurer Notion](https://socialexport.app/en/guides/notion-setup) |
| <img src="docs/assets/readme/obsidian.svg" width="24" height="24" alt="Obsidian"><br>**Obsidian** | Exportez d'abord les tableaux sociaux en CSV pour les exploiter selon vos besoins | Enregistre le Markdown directement dans votre coffre et dossier via Obsidian URI | [Configurer Obsidian](https://socialexport.app/en/guides/obsidian-setup) |

Bien choisir le format local : utilisez CSV pour l'analyse sur tableur et Markdown pour la lecture ou l'édition. Les vidéos, pistes audio et images se téléchargent séparément ; pour les articles illustrés, Markdown ZIP regroupe le texte et les images dans une seule archive.

<a id="social"></a>

## 20 réseaux sociaux, 5 dimensions de collecte

Des vidéos courtes aux communautés visuelles, en passant par les publications longues et les podcasts. Cliquez sur une plateforme pour voir les pages prises en charge, les champs exportés et le mode d'emploi.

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

Les dimensions disponibles dépendent de chaque plateforme et du type de page ouvert. Référez-vous aux options affichées dans l'extension.

| Dimension | Contenu exporté | Usages courants |
| :--- | :--- | :--- |
| **Media** | Vidéos sans filigrane, audio, images d'origine et couvertures ; clips Live Photo et musiques de fond selon la plateforme | Archiver des médias en haute qualité dans vos dossiers locaux |
| **Post Data** | ID, titre, texte, auteur, URL, date de publication et indicateurs d'engagement | Veille éditoriale, tri des publications performantes et bilans |
| **Comments** | Texte du commentaire, auteur, date, J'aime, réponses imbriquées et images jointes | Recenser les questions fréquentes, freins et retours utilisateurs |
| **Creator** | Nom, identifiant, URL du profil, bio, badge de vérification, abonnés, abonnements et nombre de publications | Constituer une base de créateurs ou de concurrents et comparer les comptes |
| **Creator Works** | Liste complète des publications d'un profil ou d'une collection, avec les champs Post Data | Étudier les thèmes, le rythme de publication et l'engagement d'un créateur |

**Capture de posts longs** : les publications sociales détaillées (notes Rednote, réponses Zhihu, fils X, essais Substack) peuvent aussi être capturées en Markdown au format article, avec le lien d'origine conservé.

Les colonnes s'adaptent aux spécificités de chaque réseau plutôt que d'imposer un modèle unique : Bilibili conserve les pièces et danmaku, Douban inclut les notes, et Xiaoyuzhou associe le profil créateur aux détails du podcast.

<a id="ai"></a>

## Archiver les conversations de 12 plateformes d'IA

Capturez la conversation ouverte dans votre navigateur ou collez un lien de partage pour transformer réponses, extraits de code et raisonnements en notes faciles à retrouver.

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

- **Structure préservée** : conserve les rôles (utilisateur/assistant), titres, listes, tableaux, liens, blocs de code et formules LaTeX.
- **Blocs de réflexion en option** : choisissez d'inclure ou non les étapes de raisonnement (DeepSeek, Claude, ChatGPT, Gemini, etc.).
- **Synchronisation souple** : copiez en Markdown en un clic, téléchargez en `.md` / ZIP, ou envoyez vers Notion, Feishu et Obsidian.

Pour les conversations privées, connectez-vous d'abord à la plateforme d'IA dans votre navigateur. SocialExport lit uniquement le contenu visible dans votre session active.

## Capture web

Plutôt que de garder un simple favori qui risque de disparaître, sauvegardez le contenu lui-même. SocialExport convertit pages web publiques et documents en ligne en Markdown propre, et permet aussi de coller du Markdown pour le prévisualiser et l'exporter.

| Source | Résultat |
| :--- | :--- |
| Pages web publiques (blogs, médias, articles) | Extrait le corps de l'article avec titres, liens, listes, tableaux, blocs de code et formules |
| Documents en ligne publics (ex. Feishu Docx / Wiki) | Convertit en contenu éditable à exporter en local ou vers un autre outil |
| Markdown collé | Prévisualisez et ajustez dans l'extension, puis exportez vers un fichier local, Notion, Feishu ou Obsidian |

[Consulter le guide de capture web](https://socialexport.app/en/guides/save-webpage-as-markdown)

<a id="examples"></a>

## Aperçu des tableaux exportés

Les tableaux ci-dessous présentent des données fictives pour illustrer la structure des colonnes. Seules les colonnes principales sont affichées ici ; le schéma réel varie selon la plateforme et la page.

### Publications (Post Data)

| Titre | Type | Auteur | Date | J'aime | Enregistrements | Commentaires |
| :--- | :---: | :--- | :---: | ---: | ---: | ---: |
| Exemple A : Méthode de veille éditoriale | Image | Sample Creator A | 2026-12-01 | 128 | 64 | 12 |
| Exemple B : Archiver ses lectures | Image | Sample Creator A | 2026-12-03 | 96 | 42 | 8 |
| Exemple C : Flux de prise de notes | Vidéo | Sample Creator B | 2026-12-05 | 240 | 88 | 23 |

En plus des statistiques, le tableau contient l'ID, l'URL d'origine, le texte, le lien du profil auteur, les hashtags, les URL des médias et la date de collecte pour retrouver facilement chaque source.

### Commentaires (Comments)

| Niveau | Commentaire | Auteur | ID commentaire parent | ID publication | J'aime |
| :---: | :--- | :--- | :--- | :--- | ---: |
| Principal | Exemple : pouvez-vous partager le modèle de tableau ? | Sample User A | - | post_demo_01 | 16 |
| Réponse | Exemple : le lien du modèle se trouve en fin d'article. | Sample Creator A | comment_demo_01 | post_demo_01 | 5 |

Selon la plateforme, l'export inclut aussi l'ID du commentaire, le destinataire de la réponse, l'horodatage, la région, les images jointes et l'URL source. Voir le [guide d'export des commentaires](https://socialexport.app/en/guides/export-comments).

### Profil créateur (Creator)

| Nom | Identifiant | Abonnés | Abonnements | Publications | Collecté le |
| :--- | :--- | ---: | ---: | ---: | :---: |
| Sample Creator A | demo_creator_a | 3,200 | 180 | 42 | 2026-12-08 |
| Sample Creator B | demo_creator_b | 8,600 | 95 | 76 | 2026-12-08 |

**Creator Works** génère un tableau distinct à raison d'une ligne par publication, avec les colonnes de Post Data, afin de séparer clairement les informations de compte et l'historique des publications.

### Champs propres à chaque plateforme

| Plateforme | Exemples de champs |
| :--- | :--- |
| Rednote | ID Rednote, enregistrements, hashtags, liens Live Photo |
| Bilibili | Catégorie, pièces, danmaku, vues, total des vidéos publiées |
| Douban | Note Douban, nombre d'avis, distribution / édition |
| Reddit | Taux de votes positifs, karma de publication, karma de commentaire |
| Xiaoyuzhou | Nom du podcast, URL audio, abonnés, épisodes, animateurs |

> Les points d'entrée, champs, niveaux de réponse et médias disponibles dépendent de chaque plateforme et type de page. Consultez les options actives dans l'extension et l'[annuaire des plateformes](https://socialexport.app/en/platforms).

<a id="start"></a>

## Démarrer en 3 étapes

1. **Installer l'extension** : installez SocialExport depuis le [Chrome Web Store](https://chromewebstore.google.com/detail/socialexport/bnboaealgpnnlimhgfbklbabbppefkea), [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/akejopapfblpjpnmmpbjbnppliecpahh) ou [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/socialexport/), puis épinglez-la dans la barre d'outils.
2. **Ouvrir le contenu à sauvegarder** : affichez une publication, un profil, un chat IA ou un article, ouvrez SocialExport et sélectionnez **Social Data**, **AI Chats** ou **Web Pages**.
3. **Prévisualiser et exporter** : commencez par **Export Locally** pour vérifier le rendu. Pour synchroniser vers votre base de connaissances, connectez [Feishu](https://socialexport.app/en/guides/feishu-setup), [Notion](https://socialexport.app/en/guides/notion-setup) ou [Obsidian](https://socialexport.app/en/guides/obsidian-setup) dans les paramètres.

<details>
<summary><strong>Besoin d'un package hors ligne ou d'un autre navigateur Chromium ?</strong></summary>

Téléchargez les archives ZIP hors ligne depuis [GitHub Releases](https://github.com/morsoli/social-media-export/releases/latest) :

| Navigateur | Archive |
| :--- | :--- |
| Chrome | [Chrome ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-chrome.zip) |
| Microsoft Edge | [Edge ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-edge.zip) |
| Firefox | [Firefox ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-firefox.zip) |
| Brave, Arc, Vivaldi, Opera et autres navigateurs Chromium | [Chromium ZIP](https://github.com/morsoli/social-media-export/releases/latest/download/social-export-chromium.zip) |

Chrome, Edge et les autres navigateurs Chromium doivent prendre en charge le chargement d'extensions Manifest V3 non empaquetées. L'archive Firefox hors ligne n'est pas signée et ne se charge que temporairement jusqu'au redémarrage ; privilégiez le store officiel au quotidien.

[Voir les étapes d'installation complètes](https://socialexport.app/en/guides/getting-started)

</details>

## Guides

| Sujet | Liens |
| :--- | :--- |
| Installation, premier export | [Premiers pas](https://socialexport.app/en/guides/getting-started) |
| Connecter Feishu, Notion ou Obsidian | [Feishu](https://socialexport.app/en/guides/feishu-setup) · [Notion](https://socialexport.app/en/guides/notion-setup) · [Obsidian](https://socialexport.app/en/guides/obsidian-setup) |
| Analyser des données sociales | [Exporter les commentaires](https://socialexport.app/en/guides/export-comments) · [Enregistrer dans Notion](https://socialexport.app/en/guides/save-posts-to-notion) · [Ouvrir un CSV dans Excel](https://socialexport.app/en/guides/open-csv-in-excel) |
| Sauvegarder articles, chats IA | [Enregistrer une page web en Markdown](https://socialexport.app/en/guides/save-webpage-as-markdown) |
| Mises à jour, assistance | [Journal des modifications](https://socialexport.app/en/changelog) · [Assistance](https://socialexport.app/en/support) |

---

<p align="center"><strong>Essayez avec une publication, un chat IA ou un article</strong><br><a href="https://socialexport.app/en/guides/getting-started">Installer SocialExport et lancer votre premier export</a></p>

<p align="center"><a href="https://socialexport.app/en">Site officiel</a> · <a href="https://github.com/morsoli/social-media-export/releases/latest">Téléchargements</a> · <a href="https://socialexport.app/en/privacy">Politique de confidentialité</a> · <a href="https://socialexport.app/en/terms">Conditions d'utilisation</a></p>
