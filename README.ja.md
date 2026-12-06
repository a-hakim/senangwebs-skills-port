---
name: senangwebs
description: Entry-point skill for the SenangWebs family of 26 vanilla JavaScript UI libraries (senangwebs-animations through senangwebs-zero, globals SWA–SWZ, data-swa-* through data-swz-* attributes). Use it whenever you build with, debug, or change any senangwebs-* package. It tells you which library fits a task and links to that library's own SKILLS.md.
---

# SenangWebs Skills

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> この翻訳は機械翻訳を利用しています。[英語版 README](README.md) を正式な参照元としてください。コード例と API 識別子は原文のままです。

これは SenangWebs ライブラリの主要なスキルです APIの詳細を繰り返さない. 適切なライブラリを選び そのライブラリの `SKILLS.md`に 送ります

<a id="how-to-use-this-skill"></a>
## このスキルを どう使うか

1. **図書館を探して** パッケージ名を使用する (`senangwebs-*`),世界 (`SWM`, `SWN`, ...),属性前記 (`data-swm-*`),またはCSSプレフィックス (`swm-`). 課題から始めている場合は, [任務によって選択する](#choose-by-task).
2. **オープン `SKILLS.md`** 及び [カタログ](#library-catalog). 必要なスキルだけ加え
3. **そのスキルを身につけ** 異なる場合 [共同会議](#shared-conventions) 図書室の `SKILLS.md` 勝った

<a id="naming-scheme"></a>
## 名付け制度

アルファベットの各文字には1つのライブラリがあり,それぞれのプレフィックスは `sw`とライブラリの名前の最初の文字です.

| パーツ | パターン | 例 (モデル) |
|---|---|---|
| パッケージ / レポ | `senangwebs-<name>` | `senangwebs-modals` |
| 略名 / 全球 | `SW` + 最初の文字 | `SWM` |
| HTML属性 | `data-sw<letter>-*` | `data-swm-btn` |
| CSSクラス | `sw<letter>-*` | `.swm-overlay` |
| DOMイベント | `sw<letter>:<event>` | `swn:open`, `swe:tick`, `swf:change` |
| Distファイル | `dist/sw<letter>.js`, `.min.js`, `.css` | `dist/swm.js` |

例外は[ZXKnown quirks](#known-quirks) に記載されています.

<a id="library-catalog"></a>
## 図書館カタログ

**Skill** セルが GitHub の `SKILLS.md` にリンクしています.

| 鍵 | 図書館 | 入場 / 全球 | 使う | 技能 |
|---|---|---|---|---|
| A | アニメーション | `SWA.init()` | データ属性を使って,画面にスクロールする際に要素をアニメ化 | [スキルズ.md](https://github.com/a-hakim/senangwebs-animations/blob/main/SKILLS.md) |
| B | 購入する | `SWB.refresh()` | WhatsAppショップ:製品カタログ,カート,フィルタリング,数店舗,チェックアウト | [スキルズ.md](https://github.com/a-hakim/senangwebs-buy/blob/main/SKILLS.md) |
| C | チャットボット | `new SWC.SenangWebsChatbot()` | キーワードで回答するウェブサイトチャットボット,OpenRouter対応AIを通じて,または両方 | [スキルズ.md](https://github.com/a-hakim/senangwebs-chatbot/blob/main/SKILLS.md) |
| D | デッキ | `new SWD()` | HTML,MarkdownまたはJSONからスライドプレゼンテーション,テーマ,移行および輸出 | [スキルズ.md](https://github.com/a-hakim/senangwebs-deck/blob/master/SKILLS.md) |
| E | 時代 | `new SWE()` | 日付,時間及びライブ時計の倒数 | [スキルズ.md](https://github.com/a-hakim/senangwebs-epoch/blob/main/SKILLS.md) |
| F | フレーム | `new SWF()` | 触覚に優しい carousel/slider 自動プレイとブレイクポイント | [スキルズ.md](https://github.com/a-hakim/senangwebs-frame/blob/main/SKILLS.md) |
| G | ギャラリー | `new SWG()` | 字幕付きの可用画像ライトボックス keyboard/swipe 航行 | [スキルズ.md](https://github.com/a-hakim/senangwebs-gallery/blob/main/SKILLS.md) |
| H | 群れ | `new SWH()` | 需要に応じて iframes のページをロードし,開いたタブを記憶するタブマネージャ | [スキルズ.md](https://github.com/a-hakim/senangwebs-herd/blob/master/SKILLS.md) |
| I | インデックス | `new SWI()` | JSON から作成された検索可能,ページ化 HTML リスト | [スキルズ.md](https://github.com/a-hakim/senangwebs-index/blob/master/SKILLS.md) |
| J | ロープ | `SWJ.init()` | クリックしてコピーするボタンは copied/failed 返信 | [スキルズ.md](https://github.com/a-hakim/senangwebs-jot/blob/main/SKILLS.md) |
| K | 炉 | `new SWK()` | 3Dモデリングエディタを3js (形,変換,輸出) で構築する GLTF/GLB/STL) | [スキルズ.md](https://github.com/a-hakim/senangwebs-kiln/blob/master/SKILLS.md) |
| L | 積載 | 自動発射のみ | 全ページのロードスクリーン (スピナー,パルスまたは画像) | [スキルズ.md](https://github.com/a-hakim/senangwebs_loading/blob/main/SKILLS.md) |
| M | モダル | `SWM.createModal()` | モダルのダイアログは,マークアップまたはJSで定義されている | [スキルズ.md](https://github.com/a-hakim/senangwebs-modals/blob/main/SKILLS.md) |
| N | 通知 | `new SWN()` | 約束に基づいた警告,確認および即時対話,トースト,並列 | [スキルズ.md](https://github.com/a-hakim/senangwebs-notices/blob/main/SKILLS.md) |
| O | 1つ | `new SWO()` | 埋め込み可能なライブ HTML/CSS/JS 砂箱のプレビューとコンソールを持つエディタ | [スキルズ.md](https://github.com/a-hakim/senangwebs-one/blob/master/SKILLS.md) |
| P | フォトブック | `new SWP()` | レイヤー,ブレンドモード,ツール,フィルターを持つブラウザ画像編集器 | [スキルズ.md](https://github.com/a-hakim/senangwebs-photobooth/blob/master/SKILLS.md) |
| Q | クイズ | `SWQ.init()` | 5つの質問タイプ,3つのフィードバックモードとタイマーによるクイズ | [スキルズ.md](https://github.com/a-hakim/senangwebs-quiz/blob/main/SKILLS.md) |
| R | ロール | `new SWR()` | リールまたはショートスタイルの垂直,スワイプ可能なメディアフィード | [スキルズ.md](https://github.com/a-hakim/senangwebs-roll/blob/master/SKILLS.md) |
| S | 物語 | `new SWS()` | ビジュアル小説:シーン,キャラクター,タイプライター・ダイアログ | [スキルズ.md](https://github.com/a-hakim/senangwebs-story/blob/master/SKILLS.md) |
| T | ツアー | `new SWT.Tour()` | 360° 仮想ツアー (A-Frame),および視覚的なコードなしのエディタ | [スキルズ.md](https://github.com/a-hakim/senangwebs-tour/blob/master/SKILLS.md) |
| U | 展開する | `new SWU()` | JSON フローチャートビューヤーとエディタが原始テキストと同期し続けます | [スキルズ.md](https://github.com/a-hakim/senangwebs-unfold/blob/master/SKILLS.md) |
| V | 節 | `data-swv-player` (A・フレーム構成要素) | 3人目のプレーヤーのコントロール A-Frame/WebXR シーンは | [スキルズ.md](https://github.com/a-hakim/senangwebs-verse/blob/main/SKILLS.md) |
| W | ホワイトボード | `SWW.init()` | 矢量図を描くためのデジタルホワイトボード,層と輸出 | [スキルズ.md](https://github.com/a-hakim/senangwebs-whiteboard/blob/master/SKILLS.md) |
| X | 経験 | `new SWX()` | グリッドベースのゲーム,チュートリアル,ソコバンのようなパズル | [スキルズ.md](https://github.com/a-hakim/senangwebs-xperience/blob/master/SKILLS.md) |
| Y | 生産性 | `SWY.initBarChart()` … | 依存関係のないバー・パイ・ライン・チャート | [スキルズ.md](https://github.com/a-hakim/senangwebs-yield/blob/main/SKILLS.md) |
| Z | ゼロ | `new SWZ()` | ページの部分をステップごとに強調するオンボードウォークパス | [スキルズ.md](https://github.com/a-hakim/senangwebs-zero/blob/master/SKILLS.md) |

<a id="extra-skill-files"></a>
### 追加技能ファイル

センガベブズツアーには 詳細なエージェントガイドもあります

- [建築概要](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/architecture.md): 視聴者 (`SWT.Tour`) と編集者が合っている
- [Tour作成と設定](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/tour_creation.md):ツアーのためのJSONフォーマット
- [編集者開発](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/editor_development.md):視覚編集者を変更または拡張する方法

<a id="choose-by-task"></a>
## 任務によって選択する

| 必要なのは... | 使用 |
|---|---|
| 自分のマークアップやコンテンツを表示するダイアログ | **モダル** (M) |
| `alert` / `confirm` / `prompt` 代替品,トースト,または待たせられた結果 | **通知** (N) |
| ページが読み込まれるまで残る全ページロード | **積載** (L) |
| ロールするときに動かす要素 | **アニメーション** (A) |
| コピー・トゥ・クリップボードのボタンは | **ロープ** (J) |
| 自分のUIのステップバイ・ステップウォークアウト | **ゼロ** (Z). これはツアーじゃない |
| 360°のパノラマツアー | **ツアー** (T). これはゼロじゃない |
| スライドの水平カルーセル | **フレーム** (F) |
| クリックして拡大する画像ライトボックス | **ギャラリー** (G) |
| 全画面の垂直スイップフィード | **ロール** (R) |
| スライドショーのプレゼンテーション | **デッキ** (D) |
| 交互的な物語と対話 | **物語** (S) |
| JSONから検索可能なページ列表 | **インデックス** (I) |
| グラフ | **生産性** (Y) |
| JSON構造をグラフとして表示または編集する方法 | **展開する** (U) |
| 倒計,タイムや時計 | **時代** (E) |
| WhatsAppでチェックアウトするショップ | **購入する** (B) |
| スクリプトやAIでサポートされているチャットウィジェット | **チャットボット** (C) |
| クイズまたは評価 | **クイズ** (Q) |
| 1つのシェルの内にあるタブで複数のページ | **群れ** (H) |
| ライブコード遊び場 | **1つ** (O) |
| 画像編集 | **フォトブック** (P) |
| フリーハンド・drawing, diagramming またはホワイトボード | **ホワイトボード** (W) |
| 3Dモデリング | **炉** (K) |
| 歩ける 3D/WebXR アバター | **節** (V) |
| A 2D tile/grid ゲームやパズル | **経験** (X) |

<a id="shared-conventions"></a>
## 共同会議

これらの規則は,独自の`SKILLS.md`が異論を述べない限り,すべての図書館に適用されます.

<a id="workflow"></a>
### ワークフロー

- 各ライブラリは独自のGitリポジトリ (`github.com/a-hakim/senangwebs-<name>`) です. 作業,コマンドを実行し そのリポジトリの内部にコミットします 一つのリポジトリで
- 編集する前に読む `README.md`, `package.json` そして,あなたが触れるソースファイル. 既存のスタイルに一致する 図書館は枠組みを使わない. ほとんどはヴァニラJSで書かれています. ゼロとワンはTypeScriptで書かれています
- デフォルトブランチは異なる:一部のレポジトリは `main`を使用し,他のものは `master` を使用します. 右側のカタログの点に GitHubのリンクがあります

<a id="compatibility"></a>
### 同性

- 文書化されたAPIは HTML属性,方法署名,輸出名,イベント名,CSSクラス,distファイル名などに逆向対応するようにしてください.
- 公共のAPIや行動が変化すると,`README.md`とそのライブラリの`SKILLS.md`も更新し,例をコピーペースト可能にしておく.

<a id="build-and-release"></a>
### 作り出し 放出する

- `dist/`は公開された文物です ソースや CSS の変更後,`npm run build` を実行します.
- また,一部の図書館にはパッケージチェックなどがあります `check:package`, `verify:package`, `test:package` または `npm pack --dry-run`. 入口点や `package.json`.
- Npmに自動的に公開することはありません.

<a id="testing"></a>
### テスト

- **ユニットテストを実行する前に尋ねる** このセッションでユーザが既に許可した場合を除き, これはテストを呼び出すスクリプトを含みます `prepublishOnly`, `check` または `release`. すべての `SKILLS.md` このルールで終わります
- 図書室の**Validation**セクションの `SKILLS.md` のコマンドを実行します.
- ブラウザのレンダリングライブラリを目で見て確認します 通過するビルドは何も描いていないので:
  - 炉 (WebGLキャンバス)
  - フォトブースとホワイトボード (2Dキャンバス)
  - ツアーと文 (A・フレームシーン)
  - 1 (iframeプレビューとコンソール)
  - ロール (ビデオ再生とタッチ)

<a id="security"></a>
### セキュリティ

- `createElement` / `textContent`で動的な DOM を構築し,インライン処理器ではなくデレガードされたリスナーを使用します.
- HTML を 採用するオプション (`html: true`, `data-swm-content-mode="html"`, `data-swz-tour`信頼性のあるコンテンツのみ. シンプルテキストは安全なデフォルトです
- デックとチャットボットはDOMPurifyでHTMLを消毒します そのままにして
- ユーザーデータがリンクになる `http`/`https` URL をのみ許可する (Buy の `isSafeUrl()` を参照).
- サーバー (チャットボット) に実際のAPIキーを保持します.

<a id="lifecycle"></a>
### ライフサイクル

- ほとんどのライブラリが `data-sw*` コンテナが準備中だ 後で追加されたコンテンツについては, `refresh()` / `init()` / `autoInit()` ページを再スキャンする
- `destroy()` は,作成されたインスタンスのすべてのリスナー,タイマー,オブザーバー,アニメーションフレームおよびWebGLリソースを削除する必要があります. 図書室で文書化されている場合,`destroy()` は無効であり,その後,要素を再初期化することができます.

<a id="shared-dependency"></a>
### 共有依存

- アイコンは `@bookklik/senangstart-icons`から来ました 購入とギャラリーが使用するアイコンを 自分のソースにコピーし キルン,ワン,フォトボース,ツアー,ホワイトボードはパッケージに依存します アイコンを追加する際の アトリビューションを保存します

<a id="known-quirks"></a>
## 知られた怪物

これを外さないで 古いコードが機能し続けるためしか存在しません

- **経験** 格子と位置付け属性を `data-swx-cols`, `data-swx-rows`, `data-swx-unit`, `data-swx-position` そして `data-swx-size` 1.0.4から 古い人 `data-swc-*` 文字 (チャットボットの前音) は依然として後回互換性のために読み取れます. 書く `data-swx-*` 新しいマークアップで文脈を読み,古い `data-swc-*` Chatbot に属している.
- **Whiteboard**は `SWW.init()`から始まる. 小文字の世界的な`sww`は,古いコードのために保持された `SWW`のニックネームです.
- **ゼロ** 定義する `SWZ` (製造者) は 0.9.4 から輸出 `SWZ` 偽名として `SenangWebsZero`. 古い名前空間グローバル `swz` (`new swz.SenangWebsZero()`) はまだ有効です. ファイルの最後は `swz.umd.js`.
- **購入する** 共有されたインスタンスを自動的に作成します. 1.4.1から,その方法を `SWB` グローバル (`SWB.refresh()`, `SWB.addToCart()`, ...), そしてインスタンスを `SWB.getInstance()`. 事件はまた, `window.swb`歳をとって `window.swb.refresh()` コードはまだ機能している
- **Verse**は,A-Frame構成要素 `data-swv-player`を登録します. A-Frame属性構文で設定され,個々のデータ属性ではありません.
- **ツアー** そして **チャットボット** 名前帯のコンストラクタを使用する: `SWT.Tour` そして `SWC.SenangWebsChatbot`.

<a id="skillsmd-format"></a>
## SKILLS.mdフォーマット

各図書館の`SKILLS.md`は 同じレイアウトで 代理人が同じ情報を見つけることができます

1. **前面物質** と正確に `name` (`senangwebs-<name>`), `description` (一つの文) `version` (等しくなければならない) `package.json`) と `package`.
2. **Title**: `# SenangWebs <Name> (SW<Letter>)`
3. **`## Quick Reference`**: 弾丸 `Purpose`, `Entry` (ソース → 公開されたファイル) `Global`, `Types` (申告が発送された場合のみ) `Dependencies` (実行時間) と `Scripts` (すべての脚本に `package.json`順番で オプション `Node.js (development)` 弾丸が最後だ
4. **`## Workflow`**: "リポジトリのルーツから作業する"で始まる. 地元ファイルパスがありません.
5. **`## HTML Data Attributes`**: 図書館が読んでいる時のみ `data-sw<letter>-*` 属性について
6. **`## JavaScript API`**, と `###` メソッド,イベント,オプションまたはライフサイクルなどのサブセクション.
7. 選択的なライブラリ専用セクション,例えば コントロールまたはデータモデル,ここに配置されます.
8. **`## Focus Areas`**そして **`## Implementation Guidance`**.
9. **`## Validation`** 最後の: `bash` コマンドブロック,スクリプトがユニットテストを実行するメモ,そしてこの終了行:
   > このセッションで既に許可されていない場合,実行するスクリプトを含むユニットテストを実行する前にユーザに尋ねる.

<a id="maintaining-this-index"></a>
## この指数を維持する

図書館を追加したり,改名したり,リタイアしたりすると:

1. 列を追加または更新する [カタログ](#library-catalog),正しい GitHub 支部と, [任務によって選択する](#choose-by-task).
2. [SKILLS.md 形式](#skillsmd-format) をフォローする `SKILLS.md` が root にあることを確認してください.
3. 各図書館のバージョン番号を保存する `SKILLS.md`この指数は時代遅れではないので
