# 🏠 OmniMirror Hub · Wiki ホーム

> 全自動 · 高耐障害 · レジューム可能なオープンソース資産の災害復旧とマルチソースミラー制御エンジン

> 言語 / Language：[简体中文](Home) · [繁體中文](Home-TW) · [English](Home-EN) · **日本語** · [한국어](Home-KO)

OmniMirror Hub は GitHub Actions 上で動作する**全量漸進型の災害復旧制御システム**です。上流リポジトリの**ソースコード、Wiki、全 Release バイナリ、マルチアーキテクチャコンテナイメージ**を継続的にミラーへ蓄積し、上流の削除・添付の消去・サイズ超過・イメージ取得制限に対して自動フォールバックと全網レスキューを提供します。

---

## システム全体構成

```mermaid
flowchart TD
    A["トリガー：定時 / 手動 / マニフェスト変更"] --> B["repos.txt + sync_state.json"]
    B --> C{"グローバル同時実行ロック"}
    C --> D["ソース & Wiki<br/>clone + push 二重成功ゲート"]
    C --> E["Release<br/>基準分割 · 1.9GB 分割 · 検証"]
    C --> F["コンテナイメージ<br/>token · tags/list · imagetools"]
    E --> G["フォールバック<br/>404 レスキュー / アーカイブ"]
    D --> H["safe_jq 台帳 + コミット"]
    E --> H
    F --> H
    G --> H
```

---

## 6 つの中核機能

| # | 機能 | 実装 |
| :--- | :--- | :--- |
| 1 | **二重トラック制御** | `baseline_time` で分割。新規は無制限、履歴は `BATCH_SIZE` ずつ |
| 2 | **1.9GB 分割** | `split -b 1900M -d -a 3` と `cat` / `copy /b` の復元手順を自動生成 |
| 3 | **数学的検証** | `release_is_complete` がアセット名とサイズから分割数 N を算出 |
| 4 | **Anti-404** | 403/429 と 404 を区別。保管済み資産を保護し、全網レスキュー |
| 5 | **クロスレジストリ** | 匿名 Bearer Token + `/v2/.../tags/list` + Buildx Imagetools |
| 6 | **エンジニアリング耐性** | 同時実行ロック、`safe_jq`、5h カットオフ、5h40m レッドライン、キープアライブ |

---

## 状態台帳

各プロジェクトは `sync_state.json` で独立したライフサイクルを維持します：

- `baseline_time` — 初回作成時刻。新規/履歴の境界
- `synced_releases` — 検証・保管済みの Release タグ
- `failed_releases` — 一時的な失敗キュー。フォールバックで再試行
- `archived_dead` — 全網で消失が確認されたリリース
- `synced_images` — イメージタグ → `{digest, sync_time}`

詳細 → [トラブルシューティングと運用（中文）](Troubleshooting-and-Maintenance)

---

## ドキュメント

| ドキュメント | 内容 |
| :--- | :--- |
| [📘 ヘルプマニュアル](Help-JA) | クイックスタートと索引 |
| [⚙️ 設定ガイド（中文）](Configuration-Guide) | `repos.txt`、トークン権限、スケジュール |
| [🏗️ アーキテクチャとアルゴリズム（中文）](Architecture-and-Algorithms) | 二重トラック、分割計算、Anti-404 |
| [🚑 トラブルシューティング](Troubleshooting-JA) | 診断と復旧 |

---

## 設計思想

1. **進捗を失わない** — 状態はアトミックに保存・コミットされ、中断しても再開可能。
2. **誤判定しない** — 完了 = アセット名レベルの検証であり、単なる存在確認ではない。
3. **誤削除しない** — 保管済み資産は保護。再構築可能な不完全 Release のみ削除。
4. **暴走しない** — 同時実行ロック、時間カットオフ、クォータ配慮。
