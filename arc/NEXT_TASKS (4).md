# NEXT_TASKS.md

最終更新: 2026-03-03

> セッション開始時に最初に読むファイル。CLAUDE.md と tasks/todo.md も合わせて確認すること。

---

## 直近の作業概要（完了）

**コンポーネント整理**
- `_common.css` を440行の完全版デザインシステムに拡張
- 全11画面に `<link rel="_common.css">` を適用し、重複CSSを除去
- 定義済みコンポーネント：CSS変数・サイドバー・トップバー・btn・panel・KPIカード・badge・data-table・f-chip・form-input・toggle・risk-scoring・ユーティリティ

**実データ接続設計**
- `docs/plans/PLAN_data_integration_20260303.md` を作成（244行）
- 外部API（GSC v1 / GA4 / Google Ads v16）と社内手動入力の分類を完了
- 全画面のデータマッピング表（どの数値をどのAPIから取るか）を定義
- DBスキーマ（clients / contracts / projects / kpi_targets / worklogs / activity_logs）
- 技術スタック推奨：Supabase + Node.js Hono + Vercel
- 実装フェーズ計画（準備3日 + A〜D 各5〜7日 = 合計約25日）

**社内フィードバック収集**
- `prototype-feedback.html` を作成（TOOL-01）
- 5セクション構成：役割選択 → 画面別★評価+使用頻度 → 改善優先度チェック → 自由記述 → NPS
- 各画面に「→ 開く」リンク付き（実際に触りながら回答できる）
- 送信後の完了画面・リセット機能付き

---

## ✅ 完成済み全ファイル

| ファイル | 概要 |
|---------|------|
| prototype-dashboard.html | KPI・継続率・リスクダッシュボード |
| prototype-projects.html | 案件カンバンボード |
| prototype-clients.html | クライアント詳細・リスクスコア |
| prototype-report.html | レポート自動生成（3ステップ） |
| prototype-alerts.html | 契約更新アラート管理 |
| prototype-library.html | 提案書・資料ライブラリ |
| prototype-pipeline.html | 商談パイプライン分析・受注予測 |
| prototype-team.html | 工数・稼働管理 |
| prototype-portal.html | クライアントポータル（閲覧専用） |
| prototype-feedback.html | 社内フィードバック収集フォーム |
| prototype-index.html | インデックス・ロードマップ |
| _common.css | 共通デザインシステム（440行） |
| docs/plans/PLAN_data_integration_20260303.md | 実データ接続設計書 |

---

## 次にやること（実装着手の判断基準）

**今すぐできること**
1. `prototype-feedback.html` を社内メンバーに配布して回答を集める
   → 回答結果をもとに実装優先度を再確認する

**回答収集後にやること**
2. フィードバックを `tasks/todo.md` に追記し優先度付け
3. `PLAN_data_integration_20260303.md` の「フェーズA」着手
   → まず Supabase セットアップ + 手動入力画面の実装

---

## ブロッカー・懸念点

- 全数値はまだモック（本番化にはフェーズA〜D実装が必要）
- Google Ads API の開発者トークン取得は審査1〜2週間が必要（先に申請推奨）

---

## スキル一覧（.claude/skills/）

- report-generation/SKILL.md — レポート生成フロー
- risk-scoring/SKILL.md — リスクスコア算出ロジック（確定定義 2026-03-02）
