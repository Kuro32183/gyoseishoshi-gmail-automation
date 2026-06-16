# 🏛️ 行政書士事務所向け Gmail 自動分類・通知ワークフロー

> **受信メールをAIが自動で仕分け → Notionに記録 → Slackに即時通知**
> 問い合わせ対応の見落としゼロ・返信漏れゼロを実現するn8n自動化ワークフロー

---

## 📺 デモ

### Notion 問い合わせログ（自動記録）
![Notion デモ](./notion.png)

### Slack リアルタイム通知
![Slack デモ](./slack.png)

---

## 🔍 概要

行政書士事務所に届く問い合わせメールを **Claude API（AI）** が自動で5カテゴリに分類し、Notionデータベースへの記録とSlackへのリアルタイム通知を行うワークフローです。

- **分類精度**：Claude APIによる自然言語処理で文脈を理解した高精度な分類
- **処理速度**：メール受信から通知まで約5〜10秒
- **対応メール量**：Gmail受信トリガーで24時間365日自動監視

---

## ✨ 主な機能

| カテゴリ | 自動アクション |
|---|---|
| 📧 **営業メール** | Gmailラベル自動付与（受信トレイを整理） |
| 🆕 **新規相談** | Slack通知 ＋ AIが作成した返信下書きをGmailに保存 |
| 📄 **書類依頼** | Slack通知 ＋ 返信下書きをGmailに保存 |
| 📅 **スケジュール確認** | Slack通知 ＋ 返信下書きをGmailに保存 |
| 💴 **費用確認** | Slack通知 ＋ AIが作成した返信下書きをGmailに保存 |

- ✅ 全メールを **Notionデータベースに自動記録**（件名・送信者・本文要約・受信日時・対応ステータス）
- ✅ 対応ステータスを **未対応 / 対応中 / 完了 / 保留** で管理
- ✅ 営業メールフィルター（`noreply` / `no-reply` / `Re:` / `【` を自動除外）

---

## 🔄 ワークフロー構成

```
Gmail Trigger
  └─► Code（メール情報整形）
        └─► HTTP Request（Claude API で分類・下書き生成）
              └─► Code（レスポンス解析）
                    └─► Notion（問い合わせログ記録）
                          └─► Switch（5分岐）
                                ├─► 営業メール    → Gmail ラベル付与
                                ├─► 新規相談      → Gmail 転送 + Slack 通知
                                ├─► 書類依頼      → Gmail 下書き保存 + Slack 通知
                                ├─► スケジュール確認 → Gmail 下書き保存 + Slack 通知
                                └─► 費用確認      → Gmail 転送 + Slack 通知
```

---

## 🛠️ 技術スタック

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=anthropic&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail_API-EA4335?style=flat&logo=gmail&logoColor=white)
![Notion](https://img.shields.io/badge/Notion_API-000000?style=flat&logo=notion&logoColor=white)
![Slack](https://img.shields.io/badge/Slack_Webhook-4A154B?style=flat&logo=slack&logoColor=white)

| ツール | 用途 |
|---|---|
| **n8n** | ワークフロー自動化エンジン（セルフホスト） |
| **Claude API** `claude-sonnet-4-6` | メール分類・返信下書き生成 |
| **Gmail API** | メール受信トリガー・ラベル付与・下書き保存 |
| **Notion API** | 問い合わせログの自動記録・ステータス管理 |
| **Slack Incoming Webhook** | リアルタイム通知 |

---

## 📁 ファイル構成

```
.
├── workflow.json    # n8n ワークフロー定義（APIキー・Webhook URLは除去済み）
├── notion.png       # Notion デモスクリーンショット
├── slack.png        # Slack デモスクリーンショット
└── README.md
```

---

## ⚙️ セットアップ

### 必要なもの
- n8n（セルフホストまたはn8n Cloud）
- Claude API キー（Anthropic）
- Gmail アカウント（Google Cloud OAuth設定済み）
- Notion インテグレーション + データベース
- Slack Incoming Webhook URL

### 手順
1. `workflow.json` をn8nにインポート
2. 各ノードのクレデンシャルを設定（Gmail / Notion / Claude API / Slack）
3. Notionデータベースに以下のプロパティを作成：
   - `件名`（Title）、`送信者`（Text）、`カテゴリ`（Select）、`本文要約`（Text）、`受信日時`（Text）、`対応ステータス`（Select）
4. ワークフローをActivateして完了

---

## 🔧 カスタマイズ・導入について

このワークフローは**行政書士事務所向けのテンプレート**ですが、以下のような業種・用途にも応用可能です：

- 司法書士・社労士・税理士事務所
- 不動産会社・医療クリニックの問い合わせ管理
- ECサイトのカスタマーサポート自動化

**導入支援・カスタマイズのご依頼はこちら：**
- [Lancers](https://www.lancers.jp/) / [CrowdWorks](https://crowdworks.jp/) にて承ります
- GitHub: [@Kuro32183](https://github.com/Kuro32183)

---

## 📄 ライセンス

MIT License — 商用利用可。クレデンシャルの取り扱いには十分ご注意ください。
