# 🚑 トラブルシューティング · Troubleshooting

> 言語 / Language：[简体中文](Troubleshooting) · [繁體中文](Troubleshooting-TW) · [English](Troubleshooting-EN) · **日本語** · [한국어](Troubleshooting-KO)

症状から素早く特定し、詳細なランブックへ進みます。

---

## 1. クイック診断

| 症状 | 主な原因 | 対応 |
| :--- | :--- | :--- |
| `docker login` 401 | トークンとユーザー名の不一致 | トークンの所有者を確認。スクリプトは `gh api user -q .login` で取得 |
| ログに `403 / 429` | GitHub API レート制限 | 次回自動再試行。`batch_size` を下げる |
| `already exists` で失敗が続く | 旧版の不完全 Release | 新検証が削除・再構築。必要なら履歴監査 |
| ソースが同期されない | リポジトリ不正 or 読み取り権限なし | 1 列目とトークン権限を確認 |
| イメージが更新されない | レジストリパス誤り or タグ未変更 | 2 列目を確認。非標準は `latest` / `stable` にフォールバック |
| `archived_dead` に格納された | ソース 404 かつ公開バックアップなし | 誤判定なら下記「復旧」を実施 |

---

## 2. 状態台帳のフィールド

| フィールド | 意味 |
| :--- | :--- |
| `baseline_time` | 初回作成時刻。新規/履歴の境界 |
| `synced_releases` | 検証・保管済みの Release タグ |
| `failed_releases` | 一時失敗キュー。フォールバックで再試行 |
| `archived_dead` | 全網で消失が確認されたリリース |
| `synced_images` | イメージタグ → `{digest, sync_time}` |
| `last_repo_push` | 最後に成功したソースの `pushed_at` |
| `repo_dead` | ソース 404 マーカー（毎回再確認） |
| `history_completed` | 履歴を全件保管済みかの表示用フラグ |

> スキップ判定に使うのは `synced_releases` と `archived_dead` のみ。`history_completed` は表示用。

---

## 3. 履歴「偽成功」の無損失監査

旧版が不完全な Release を完了として記録した疑いがある場合：

```bash
cp sync_state.json "sync_state.json.bak.$(date +%Y%m%d%H%M%S)"
jq 'with_entries(.value |= (
  .failed_releases = ((.failed_releases // []) + ((.synced_releases // []) | map({"tag": .}))) | unique_by(.tag)
  | .synced_releases = []
  | .history_completed = false
))' sync_state.json > tmp.json && mv tmp.json sync_state.json
```

- 完全なリリース：即座に合格し `synced_releases` へ戻る；
- 不完全：自動削除して再構築；
- ソース不可読：保守的にスキップ（削除・アーカイブしない）。

---

## 4. `archived_dead` からの復旧

```bash
jq 'with_entries(.value |= if (.archived_dead // []) | length > 0
  then .failed_releases = (((.failed_releases // []) + (.archived_dead | map({"tag": .tag}))) | unique_by(.tag))
       | .archived_dead = []
  else . end)' sync_state.json > tmp.json && mv tmp.json sync_state.json
```

---

## 5. クォータと時間

| 制限 | 値 |
| :--- | :--- |
| REST API | ~5000 回/時（認証時） |
| メインステージ | 18000s（5h） |
| グローバルレッドライン | 20400s（5h40m） |
| Job 上限 | 355 分 |

負荷軽減：`batch_size` を下げる、必要なプロジェクトのみ監査、大規模履歴を複数回に分ける。

---

## 6. 詳細

- [トラブルシューティングと運用（完全版・中文）](Troubleshooting-and-Maintenance)
- [状態台帳フィールド](Troubleshooting-and-Maintenance#1-sync_statejson-字段详解)
- [よくある障害](Troubleshooting-and-Maintenance#2-常见故障速查)
- [監査と復旧](Troubleshooting-and-Maintenance#3-历史假成功无损体检)
- [API クォータと時間](Troubleshooting-and-Maintenance#4-api-配额与时间预算)

---

## 7. ナビゲーション

- [🏠 Wiki ホーム](Home-JA)
- [📘 ヘルプマニュアル](Help-JA)
- [⚙️ 設定ガイド（中文）](Configuration-Guide)
- [🏗️ アーキテクチャとアルゴリズム（中文）](Architecture-and-Algorithms)
- [リポジトリホームへ](../)
