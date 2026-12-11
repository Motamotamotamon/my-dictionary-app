# Database monitor status

実際に取得した監視結果を記録する運用履歴。アプリの個人データは取得・記録しない。

## 2026-12-11

- 確認日時: 2026-12-11 09:35 JST（2026-12-11 00:35 UTC）。
- 対象: `Motamotamotamon/my-dictionary-app`、既定ブランチ `main`。
- ワークフロー: [Database availability check](https://github.com/Motamotamotamon/my-dictionary-app/blob/main/.github/workflows/database-check.yml)（ID: 414551647）。
- GitHub API が返した状態: `active`。無活動による停止は確認されず、再開操作は不要だった。
- 定期実行設定: `23 0,12 * * *`（日本時間 09:23 / 21:23）。
- 取得できた直近の `schedule` 実行: [run #52 / 48464046700](https://github.com/Motamotamotamon/my-dictionary-app/actions/runs/48464046700)、開始 2026-12-10 12:23:56 JST、状態 `completed`、結果 `success`、更新 12:24:04 JST。
- 同実行の `check` ジョブと `Check production database connection` ステップも `success`。
- 注意: 確認時点の取得履歴には、上記より新しい定期実行がなかった。12月10日21:23および12月11日09:23に相当する実行の完了は確認できていない。ワークフローは有効だが、毎回の予定時刻どおりの実行までは確認済みとしない。原因は未確認。
- 本番の直接確認: [GET /api/health/database](https://my-dictionary-app-nu.vercel.app/api/health/database)。2026-12-11 09:35:10 JST、`Cache-Control: no-cache` を付けてリクエストし、HTTP `200`、JSON `{"ok":true}` を確認。レスポンスの `Cache-Control` は `private, no-store`。
- 確認開始前のリポジトリ最終 push（GitHub `pushed_at`）: 2026-11-11 19:37:52 JST。既定ブランチの最新コミットも同時刻の [979b5f5](https://github.com/Motamotamotamon/my-dictionary-app/commit/979b5f5c7959443b239d3ff7c8089e66d9431162)（PR #19 のマージ）。リポジトリメタデータの `updated_at` は 2026-11-11 20:37:57 JST。Actions の最終実行日時とは区別する。
- 対応: この実測記録を追加するPRで、リポジトリに内容のある更新を残す。アプリ機能・ワークフロー設定の変更や空コミットは行わない。マージ結果は当該PRの履歴を参照。
- 保存単語・Book名・認証情報は取得・外部送信していない。ヘルスチェックの結果と公開リポジトリの運用情報だけを記録した。
