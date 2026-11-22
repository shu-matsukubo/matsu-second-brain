---
id: k-a9b0faffeeed8800
title: Issueは現在の実装に照合してから設計する
type: principle
topic: development-process
topic_label: 開発プロセス
tags:
  - Issue
  - 設計
  - 実装確認
updated: 2026-11-22
support_streak: 0
opposition_streak: 0
history_status: unknown
related:
  - k-5c5789a9053c209a
  - k-b6bac51054c079bf
  - k-faeac1f2745de751
opposes: []
evidence:
  - origin: ai
    source_id: report/restore-issue-implementation-principle-provenance.md
    input_digest: 5c602714b6f5593d84aa88d4e1890f9cca039cbbd0b0fce40b6ba2734a93e476
    direction: none
    counted: false
    background: 処理済み旧入力・成立時の日次レポート・移行対応表を照合し、現在の判断内容と関連リンクを保って由来を追記する。登録日時を実発言時刻、保存文を元会話の逐語原文とは扱わない。今回のAI整理・旧レポート・旧入力の再確認を新たな人間の支持・反対へ計数しない。
history:
  - from: principle
    to: principle
    at: 2026-11-22
    reason: 判断内容と関連リンクを保ち、旧入力・成立記録・移行対応の由来と不明な範囲を追記した。
    previous_body: "\r

      # Issueは現在の実装に照合してから設計する\r

      \r

      Issueは作成時点の要求や前提を記録したスナップショットであり、絶対的な仕様とは限らない。IssueからTaskへ進む前に現在のコードを確認し、実装済み、前提の変化、他の変更との競合、Issueの想定が成立しない可能性を検出する。\r

      \r

      Issueへの忠実さより、現在の状態との整合性を優先して設計する。\r

      \r

      ## 関連\r

      \r

      - [改善バックログは現在状態から再評価する](k-5c5789a9053c209a.md)\r

      - [AIに設計を依頼するときは現在の構成を共有する](k-b6bac51054c079bf.md)\r

      - [不採用アーキテクチャは前提が変わったら再評価する](k-faeac1f2745de751.md)\r\n"
    previous_path: knowledge/principles/development-process/k-a9b0faffeeed8800.md
sources:
  - source_ref: daily/2026/08/27-120628.md
    registered_at: 2026-08-27 12:06:28
    timestamp_kind: legacy_registration
    file_digest: 17d9b740d3420fd11576c80b1672630f5b557831c8d5e9ea1469e0ae5f2abe4c
    quote: "## Issueを現在の実装に照合してから設計する\r

      \r

      Issueは絶対的な仕様ではなく、\r

      作成時点の要求・前提のスナップショットとして扱う。\r

      \r

      Issue → Task の間で現在のコードを確認し、\r

      \r

      - すでに実装済み\r

      - 前提となる構造が変わった\r

      - 別変更と競合する\r

      - Issueの想定自体が成立しない\r

      \r

      といった差異を検出する。\r

      \r

      AIはIssueへの忠実さより、現在の状態との整合性を優先する。"
  - source_ref: report/archive/reports/daily/2026/08-30.md
    file_digest: ada0d4ba47c39204c5199c9087be4a192f0570366924c5a2daba7a83bcc98d95
    role: legacy_creation_record
    recorded_creation_commit: 9b815bf
  - source_ref: report/archive/migration-map.json
    file_digest: 9856582aa52190966cfa8bd8bdca142340409efeb07c5c1ec7b04fa06bcf7b16
    role: legacy_path_migration
    old_path: knowledge/02-principles/開発プロセス/Issueは現在の実装に照合してから設計する.md
    stable_id: k-a9b0faffeeed8800
---
# 内容

Issueは作成時点の要求や前提を記録したスナップショットであり、絶対的な仕様とは限らない。IssueからTaskへ進む前に現在のコードを確認し、実装済み、前提の変化、他の変更との競合、Issueの想定が成立しない可能性を検出する。

Issueへの忠実さより、現在の状態との整合性を優先して設計する。

## 関連リンク

- [改善バックログは現在状態から再評価する](k-5c5789a9053c209a.md)
- [AIに設計を依頼するときは現在の構成を共有する](k-b6bac51054c079bf.md)
- [不採用アーキテクチャは前提が変わったら再評価する](k-faeac1f2745de751.md)

# 根拠・思考の履歴

- 元記録: [保全済みの旧入力](../../../daily/2026/08/27-120628.md)
- 入力登録日時（旧dailyの保存値）: 2026-08-27 12:06:28
- 日時・原文の制約: 登録日時のタイムゾーンと実際の会話の発言時刻は未確認。以下は旧入力に保存された文であり、元会話の逐語原文と確認できたものではない。会話IDも未確認。
- 成立経緯: [2026-08-30の日次レポート](../../../report/archive/reports/daily/2026/08-30.md)は、commit 9b815bfで同じ旧入力をprocessedにし、この原則を作成し、関連knowledgeとIndexを整合させたと記録している。9b815bfは同レポートが記す成立commitであり、元会話の発言時刻を確定する情報とは区別する。
- 移行経緯: [移行対応表](../../../report/archive/migration-map.json)は、旧パス「knowledge/02-principles/開発プロセス/Issueは現在の実装に照合してから設計する.md」と現在の安定ID k-a9b0faffeeed8800 を対応付けている。
- 今回の主対象: report/restore-issue-implementation-principle-provenance.md
- 追記日: 2026-11-22
- 判断と計数: 処理済み旧入力・成立時の日次レポート・移行対応表を照合し、現在の判断内容と関連リンクを保って由来を追記する。登録日時を実発言時刻、保存文を元会話の逐語原文とは扱わない。今回のAI整理・旧レポート・旧入力の再確認を新たな人間の支持・反対へ計数しない。 支持・反対は0/0、過去の支持履歴は不明のままとする。

旧入力に保存された文

```text
## Issueを現在の実装に照合してから設計する

Issueは絶対的な仕様ではなく、
作成時点の要求・前提のスナップショットとして扱う。

Issue → Task の間で現在のコードを確認し、

- すでに実装済み
- 前提となる構造が変わった
- 別変更と競合する
- Issueの想定自体が成立しない

といった差異を検出する。

AIはIssueへの忠実さより、現在の状態との整合性を優先する。
```
