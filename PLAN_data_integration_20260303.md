# PLAN_data_integration_20260303.md

## ゴールと成功判定

**ゴール：** モックデータを実APIに置き換え、各画面の数値が実際のクライアントデータを反映するようにする。

**成功判定：**
- 各画面の数値が毎日自動更新される
- 担当PMが手動でデータを入力しなくてよい
- 接続できないデータは「手動入力欄」として明示的にUIに残す

---

## データソース一覧

### 外部API（自動取得可能）

| データ | API | 更新頻度 | 接続難度 |
|--------|-----|---------|---------|
| 検索流入数・順位 | Google Search Console API v1 | 日次 | 低 |
| GA4 セッション・CV数 | Google Analytics Data API v1 | 日次 | 低 |
| 広告インプレッション・CPC・CPA | Google Ads API v16 | 日次 | 中 |
| 広告費実績 | Google Ads API v16 | 日次 | 中 |

### 社内入力（手動）

| データ | 入力タイミング | 担当 |
|--------|-------------|------|
| 契約金額・契約期間 | 受注時 | 営業 |
| KPI目標値（月次） | 月初 | PM |
| 稼働工数（実績） | 週次 | PM |
| 案件ステータス変更 | 都度 | 担当者 |

---

## 画面別データマッピング

### prototype-dashboard.html

| 表示項目 | データソース | API / 入力元 |
|---------|------------|------------|
| 月間売上 | 社内DB | contracts テーブル（手動） |
| 件数継続率 | 算出 | contracts テーブルから自動計算 |
| 売上継続率 | 算出 | contracts テーブルから自動計算 |
| 解約リスクスコア | 算出 | 残日数（contracts）+ KPI達成率（目標値/GA4） |
| 月次売上推移 | 社内DB | contracts テーブル |
| 案件パイプライン件数 | 社内DB | projects テーブル（手動） |

### prototype-clients.html

| 表示項目 | データソース | API / 入力元 |
|---------|------------|------------|
| 解約リスクスコア | 算出 | 残日数（contracts）+ KPI達成率（目標値/GA4） |
| KPI達成率 | 算出 | GA4 実績 ÷ 目標値（手動入力） |
| 次のアクション | 社内DB | actions テーブル（手動） |
| 対応履歴タイムライン | 社内DB | activity_logs テーブル |

### prototype-report.html

| 表示項目 | データソース | API / 入力元 |
|---------|------------|------------|
| 検索流入数・前月比 | Google Search Console API | 自動 |
| KPI達成率 | GA4 / GSC + 目標値 | 半自動（目標値は手動） |
| キーワード順位 | Google Search Console API | 自動 |
| 広告成果（CPC/CPA） | Google Ads API | 自動 |
| 所見・次月提案 | 手動入力 | PM |

### prototype-alerts.html

| 表示項目 | データソース |
|---------|------------|
| 残日数 | contracts テーブル（契約終了日 - today） |
| リスクスコア | 算出（残日数 + KPI達成率） |
| 更新成功率 | contracts テーブルから算出 |

### prototype-pipeline.html

| 表示項目 | データソース |
|---------|------------|
| パイプライン総額・件数 | projects テーブル（手動） |
| 転換率 | projects テーブルから自動算出 |
| 受注確度 | projects テーブル（手動入力） |
| 勝因・敗因 | projects テーブル（手動タグ付け） |

### prototype-team.html

| 表示項目 | データソース |
|---------|------------|
| 計画工数 | projects テーブル（手動） |
| 実績工数 | worklogs テーブル（週次手動入力） |
| 稼働率 | 実績 ÷ 計画（自動算出） |

### prototype-portal.html

| 表示項目 | データソース |
|---------|------------|
| SEO指標 | Google Search Console API（社内データと同期） |
| KPI達成率 | 同上 |
| レポートPDFリンク | prototype-report.html の出力から生成 |

---

## データベース設計（最小構成）

```sql
-- クライアント
CREATE TABLE clients (
  id          UUID PRIMARY KEY,
  name        TEXT NOT NULL,
  industry    TEXT,          -- 金融/不動産/IT_EC/広告/インフラ
  created_at  TIMESTAMP DEFAULT now()
);

-- 契約
CREATE TABLE contracts (
  id              UUID PRIMARY KEY,
  client_id       UUID REFERENCES clients(id),
  monthly_amount  INTEGER,   -- 月額（円）
  start_date      DATE,
  end_date        DATE,      -- 契約終了日（残日数はここから算出）
  status          TEXT,      -- active / cancelled / renewed
  created_at      TIMESTAMP DEFAULT now()
);

-- 案件（パイプライン）
CREATE TABLE projects (
  id              UUID PRIMARY KEY,
  client_id       UUID REFERENCES clients(id),
  title           TEXT,
  stage           TEXT,      -- 商談中/提案済み/条件交渉中/受注/失注
  amount          INTEGER,
  win_probability INTEGER,   -- 0〜100
  assigned_pm     TEXT,
  close_date      DATE,
  win_reason      TEXT,      -- タグ形式
  lose_reason     TEXT,
  created_at      TIMESTAMP DEFAULT now()
);

-- KPI目標（月次）
CREATE TABLE kpi_targets (
  id          UUID PRIMARY KEY,
  client_id   UUID REFERENCES clients(id),
  month       DATE,          -- 月初日
  metric      TEXT,          -- cv_count / session / keyword_rank 等
  target      NUMERIC,
  created_at  TIMESTAMP DEFAULT now()
);

-- 工数ログ
CREATE TABLE worklogs (
  id          UUID PRIMARY KEY,
  project_id  UUID REFERENCES projects(id),
  member      TEXT,
  hours       NUMERIC,
  logged_date DATE,
  created_at  TIMESTAMP DEFAULT now()
);

-- 対応履歴
CREATE TABLE activity_logs (
  id          UUID PRIMARY KEY,
  client_id   UUID REFERENCES clients(id),
  action_type TEXT,          -- call / email / meeting / report_sent
  note        TEXT,
  created_by  TEXT,
  created_at  TIMESTAMP DEFAULT now()
);
```

---

## API接続実装方針

### Google Search Console / GA4（優先度：高）

```javascript
// サーバーサイド（Node.js）での実装例
// OAuth2認証 → 各クライアントのプロパティにアクセス

const { google } = require('googleapis');
const searchconsole = google.searchconsole('v1');

async function getSearchMetrics(siteUrl, startDate, endDate) {
  const auth = await getOAuthClient(); // サービスアカウント推奨
  const res = await searchconsole.searchanalytics.query({
    auth,
    siteUrl,
    requestBody: {
      startDate,
      endDate,
      dimensions: ['query', 'page'],
      rowLimit: 1000
    }
  });
  return res.data.rows;
}
```

**前提条件：**
- 各クライアントのGSCプロパティへのサービスアカウント追加が必要
- クライアントごとに `site_url` を `clients` テーブルに追加する

### Google Ads API（優先度：中）

- 開発者トークン取得が必要（審査あり、1〜2週間）
- OAuth2 or サービスアカウント
- クライアントの広告アカウントIDを `clients` テーブルに追加する

---

## 実装フェーズ計画

| フェーズ | 内容 | 工数目安 |
|---------|------|---------|
| 準備 | DBスキーマ設計・Supabaseセットアップ | 3日 |
| フェーズA | 手動入力画面の実装（契約・案件・工数） | 5日 |
| フェーズB | GSC API接続・KPI達成率の自動算出 | 5日 |
| フェーズC | Google Ads API接続 | 5日 |
| フェーズD | 全画面をDB読み込みに切り替え | 7日 |
| 合計 | — | 約25日 |

---

## 技術スタック推奨

| 役割 | 推奨 | 理由 |
|------|------|------|
| DB | Supabase（PostgreSQL） | APIが自動生成される、認証も内蔵 |
| バックエンド | Node.js + Hono | 軽量、TypeScript対応 |
| フロント | 現行HTMLをReact化 | コンポーネント再利用のため |
| 認証 | Supabase Auth | 社内ツールなのでGoogle OAuth SSO |
| デプロイ | Vercel + Supabase | フリープランで開始可能 |

---

## 注意事項・リスク

| リスク | 対策 |
|--------|------|
| GSCのデータ反映に1〜2日のラグがある | 「前日データ」と明記する |
| クライアントがサービスアカウントを追加してくれない | 手動入力欄をフォールバックとして残す |
| Google Ads APIの開発者トークン審査が長い | フェーズCを後回しにして先にBを完成させる |
| 社内DBに個人情報・契約情報が入る | Supabaseのアクセス制御でRow Level Securityを必ず有効化 |
