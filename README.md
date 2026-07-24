# fnt-tools

FNT（Functional Neuro Training）用の単体ツール置き場。
1ファイル完結の静的HTMLを Vercel で配信する。フレームワーク・ビルド不要。

## 収録ツール

| パス | 内容 |
|---|---|
| `/`（`index.html`） | ランダムターゲット表示（VOR・インフィニティウォーク等の視覚トレ用。数字/文字/単語/矢印/回転ボール、テンポ・サイズ・色・数字範囲の設定、ストループ計算対応） |

## デプロイ（いつもの流れ）

1. GitHub Desktop でこのフォルダを初回コミット → `fnt-tools` として publish
2. Vercel で GitHub リポジトリ `fnt-tools` を Import
3. Framework Preset は **Other**（ビルドコマンド無し・そのまま静的配信）
4. デプロイ完了。`index.html` がルートで配信される

## 今後ツールを増やすとき

ルートは `index.html`（ランダムターゲット）を占有しているので、
新しいツールはサブフォルダに置く（例：`/reaction/index.html`）。
ルートにツール一覧のインデックスを置く形に変えるのは、2本目を足すときで良い。
