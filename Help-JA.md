# 📘 ヘルプマニュアル · Help Manual

> 言語 / Language：[简体中文](Help) · [繁體中文](Help-TW) · [English](Help-EN) · **日本語** · [한국어](Help-KO)

OmniMirror Hub のドキュメント概要です。「デプロイから習得まで」の順に整理しています。

---

## 1. クイックスタート

| 手順 | 内容 | 入口 |
| :--- | :--- | :--- |
| ① | `MIRROR_TOKEN` を作成 | [設定ガイド §1（中文）](Configuration-Guide#1-访问凭证-mirror_token) |
| ② | `repos.txt` を記述 | [設定ガイド §2（中文）](Configuration-Guide#2-repostxt-格式) |
| ③ | ワークフローを実行（定時 / 手動） | [クイックスタート](Home-JA) |

> 最小構成：`repo`、`workflow`、`write:packages` 権限の Secret と、4 列のマニフェスト。

---

## 2. 設定

- **トークン権限** — Classic / Fine-grained の最小権限；
- **マニフェスト 4 列** — `GitHub ソース | コンテナイメージ源 | ターゲットリポジトリ | 保持する最近のタグ数`；
- **典型シナリオ** — ソース + イメージ + Release、イメージのみ、ソースのみ、Docker Hub 公式、同一プロジェクトの分割出力；
- **スケジュール** — `batch_size`、メインステージのカットオフ、グローバルレッドライン。

詳細 → [設定ガイド（中文）](Configuration-Guide)

---

## 3. アーキテクチャとアルゴリズム

| トピック | 概要 |
| :--- | :--- |
| 二重トラック | `baseline_time` で分割。新規は無制限、履歴は `BATCH_SIZE` |
| 1.9GB 分割 | `split -b 1900M`、復元手順を自動生成 |
| 検証 | `release_is_complete` が分割数 N を算出 |
| Anti-404 | 403/429 と 404 を区別、保管済み資産を保護、全網レスキュー |
| クロスレジストリ | 匿名 Bearer Token + `/v2/.../tags/list` + imagetools |
| 耐性 | 同時実行ロック、`safe_jq`、時間カットオフ、キープアライブ |

詳細 → [アーキテクチャとアルゴリズム（中文）](Architecture-and-Algorithms)

---

## 4. 応用

- **分割の復元** — `cat`（Linux/macOS）または `copy /b`（Windows）で結合；
- **状態台帳** — `baseline_time`、`synced_releases`、`failed_releases`、`archived_dead`、`synced_images`；
- **履歴監査** — `synced_releases` を `failed_releases` に戻して再検証；
- **カットオフ** — 18000s メイン、20400s グローバル、60 日キープアライブ。

参照：[トラブルシューティング](Troubleshooting-JA)、[運用（中文）](Troubleshooting-and-Maintenance)。

---

## 5. ナビゲーション

- [🏠 Wiki ホーム](Home-JA)
- [⚙️ 設定ガイド（中文）](Configuration-Guide)
- [🏗️ アーキテクチャとアルゴリズム（中文）](Architecture-and-Algorithms)
- [🚑 トラブルシューティング](Troubleshooting-JA)
- [🛠️ 運用（中文）](Troubleshooting-and-Maintenance)
- [リポジトリホームへ](../)
