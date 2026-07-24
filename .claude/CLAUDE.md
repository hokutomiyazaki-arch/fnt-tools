# fnt-tools 司令塔メモリ

> FNT（Functional Neuro Training）用の、1ファイル完結の静的HTMLツール置き場。
> REALPROOF(forte-mvp) とは無関係。**ここのルールはこのフォルダ限定**。

## 🚀 デプロイ方針（自動でよい）

- ここは **プロト段階の単体ツール**。本番の顧客データもDBも無い＝壊れてよい。
- したがって **公開リポジトリ作成・push・GitHub Pages有効化までは自動でOK**（再承認不要）。
  権限は `.claude/settings.local.json` に hokutomiyazaki-arch/fnt-tools 限定で付与済み。
- **人間ゲートは「配布（URLを人に渡す瞬間）」だけ**。デプロイ自体は止めない。
- 不具合が出たら報告 → 修正 → 再デプロイを回す。

### 標準デプロイ手順（CCが自動で実行してよい）
1. `git add -A && git commit`（main直コミット。ブランチは切らない）
2. 初回は `gh repo create hokutomiyazaki-arch/fnt-tools --public --source=. --push`
3. 以降は `git push`
4. GitHub Pages を使う場合：`gh api -X POST repos/hokutomiyazaki-arch/fnt-tools/pages` で有効化
   （独自ドメイン/Vercelに載せたい時だけ宮崎に確認）

## 🎨 ハウス標準（既存FNTアプリに揃える・最優先）

**新ツールを作る前に、必ず既存サンプルを見てから作る**（見ずに一から作らない）。
参照＝本番稼働中のFNTミニアプリ：
- https://hokutomiyazaki-arch.github.io/interoception/ （内受容覚テスト）
- https://hokutomiyazaki-arch.github.io/metrnome/ （メトロノーム）

そこから抽出したハウス標準：
- **配色**：ダークネイビー `--bg:#07111f / --bg-mid:#0b1a2e / --bg-card:#0f2040`、アクセント `--cyan:#06b6d4` `--blue:#3b82f6`、テキスト `#fff/#c0dff5/#7aafc8/#3a6080`、境界 `#1e3a5f`。
- **フォント**：`M PLUS Rounded 1c`（Google Fonts CDN）。※既存が全部CDNフォントなので、ここは「外部依存禁止」の例外＝CDNフォントOK（読めなければ Hiragino Maru Gothic 等にフォールバック）。
- **ロゴ**：`FNT512.png`（各アプリ同梱。github.io から取得可）。
- **スプラッシュ**：ロゴ(グロー pulse)＋"Functional Neuro Training"(cyan)＋タイトル＋著作権。**タップ不要で 1.8秒後に自動フェード**（`setTimeout(()=>splash.classList.add('hidden'),1800)`）。タップゲートにしない。
- **向き**：**縦横ロックしない**。既存アプリもしていない。「横向きにして」等の回転警告は付けない（過剰）。`viewport` は `user-scalable=no, viewport-fit=cover`。
- **PWA**：`manifest.webmanifest`（display:standalone）＋ apple-mobile-web-app 各メタ＋ FNT512.png アイコン。

## 🧱 ツールの作り方（鉄則）

- **1ツール = 1つの自己完結HTML**。外部CDN・外部フォント・外部fetchに依存しない
  （オフラインのタブレットでも動く前提。施術現場はネット不安定）。
- ルートの `index.html` は「ランダムターゲット」が占有。
  2本目以降はサブフォルダ（例：`/reaction/index.html`）。
  3本目を足すときにルートをツール一覧のハブへ切り替える。
- タブレット横向き・タッチ操作前提。文字/ボタンは大きく、誤タップしにくく。
- 設定は localStorage に保存し、次回起動時に復元する。

## 📚 神経科学の表記ルール

- 効果の断定表現（「〜が向上する」等）は使わない。**「〜という脳のはたらきを利用する狙い」まで**。
- 神経科学の記述は必ず一次情報で裏取りしてから書く（PubMed等）。捏造しない。
- 用語は正確に（例：セイリエンス・ネットワーク＝前部島皮質＋前帯状皮質背側部）。

## 収録ツール
| パス | 内容 |
|---|---|
| `/`（index.html） | ランダムターゲット表示（VOR/インフィニティウォーク用。数字/文字/単語/矢印/回転ボール、テンポ・サイズ・色・数字範囲、ストループ計算対応） |
