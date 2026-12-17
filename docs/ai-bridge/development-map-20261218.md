# AI開発マップ（2026-12-18 / ラウンド game-maintenance-20261218-01）

> 中央受付 gusk2020/ai-work-bridge の Issue #11 による読み取り点検の結果。**このファイルだけが追加物**で、ゲームコード・設定・セーブ・公開版は変更していない。
> 事実＝実際に確認した内容、疑い／提案＝未検証の推測として区別する。トークン削減などの効果は**実測していないため断定しない**。

## 次のAIが最初に読む最小情報
- 既定ブランチ `main` @ `60d02b2`（2026-11-03, Stage 6.1 コード整理・挙動変更なし）= 遊べるビルドの公開物。ビルド不要の静的JS（約4.7k行, `app.js` 1111行, `engine19.js` 1045行, `game.js` 988行 ほか）。
- 研究・開発の正本は別repo **omega-codon**（`dev/*` ブランチ、PR #1〜#18）。こちらは公開用スナップショットで、履歴は「Update playable build」コミット中心。
- 古い段階の保全ブランチ: `safe-stage4.0-audit`, `safe-stage5.0-first`, `safe-stage5.1`, `safe-stage5.2`, `safe-stage6`。**削除・上書き禁止**。

## 所在と参照優先順
1. `README.md`（現行仕様・Stage 2.0 以降の説明）→ `index.html`（読込順）→ `game.js`/`engine19.js`
2. 描画: `views6.js`, `dishview.js`, `phylotree.js`、時間: `timemodel.js`, `earthhistory.js`
3. 仕様の根拠・実験記録は omega-codon の `dev/stage6.1` ブランチ（PR #18, head `c7b0ce6`）。

## 保護すべきもの
- `pages.yml` が main への push で公開デプロイ。セーブは README によればブラウザ内 localStorage のみ（キー名は今回**未確認**）。

## リスク
- 事実: テスト・CIが無い（pages.yml のみ）。
- 疑い: 大きな単一ファイル（1000行級）が多く、再読込コストが高い。提案: 先に README と omega-codon 側の仕様を見て、必要ファイルだけ読む。

## 計測の可否
- Pagesデプロイ成功履歴のみ取得可能。ゲーム内性能は未測定。

## 中央受付への参照
- 受付: https://github.com/gusk2020/ai-work-bridge （`docs/ROUTING-AND-SAFETY.md`、`docs/EXECUTION-METRICS.md`）
- 作業は ChatGPT での明示GO → 受付Issue → `ai-bridge-go` ラベル1回 → Claude 1回実行 → 最終コメント1件、の一往復。マージ・公開・削除・課金は個別承認が必要。

## 計測
- 本点検での使用量・トークン・費用は取得手段がなく**不明**（0ではない）。所要時間は受付Issueの最終コメントを参照。
