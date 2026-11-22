---
id: k-faeac1f2745de751
title: 不採用アーキテクチャは前提が変わったら再評価する
type: principle
topic: development-process
topic_label: 開発プロセス
tags:
  - アーキテクチャ
  - 設計判断
  - 前提条件
updated: 2026-11-22
support_streak: 0
opposition_streak: 0
history_status: unknown
related:
  - k-a9b0faffeeed8800
opposes: []
evidence:
  - origin: ai
    source_id: report/restore-architecture-reevaluation-principle-provenance.md
    input_digest: c1f8e6bdb19a8fd13e8f65d1fcc884b86c2a4018ee64df03457d9ace4ede08b2
    direction: none
    counted: false
    background: 処理済み旧入力・成立時の日次レポート・移行対応表を照合し、現在の判断内容と関連リンクを保って由来を追記する。登録日時を実発言時刻、保存文を元会話の逐語原文とは扱わない。今回のAI整理・旧レポート・旧入力の再確認を新たな人間の支持・反対へ計数しない。
history:
  - from: principle
    to: principle
    at: 2026-11-22
    reason: 判断内容と関連リンクを保ち、旧入力・成立記録・移行対応の由来と不明な範囲を追記した。
    previous_body: "\r

      # 不採用アーキテクチャは前提が変わったら再評価する\r

      \r

      以前不採用にした構成は、その判断理由となった制約が解消されたときに再評価する。\r

      \r

      専用Integrationの必要性、APIへのアクセス可否、認証方式、利用可能な環境など、判断を制約した条件を記録する。標準プロトコルや共通インターフェースが使えるようになるなど、前提が変わった場合は、過去の結論をそのまま適用せず現在の条件で判断し直す。\r

      \r

      ## 関連\r

      \r

      - [Issueは現在の実装に照合してから設計する](k-a9b0faffeeed8800.md)\r\n"
    previous_path: knowledge/principles/development-process/k-faeac1f2745de751.md
sources:
  - source_ref: daily/2026/09/02-225608.md
    registered_at: 2026-09-02 22:56:08
    timestamp_kind: legacy_registration
    file_digest: c67e3c5dd6a9a316dbc5b194839335f11c665bee4e480303ebce306aef11db03
    quote: "## 不採用アーキテクチャは前提条件が変わったら再評価する\r

      \r

      過去に不採用とした構成でも、\r

      不採用理由となった制約が解消された場合は再評価する。\r

      \r

      特に、\r

      \r

      - 専用Integrationが必要だった\r

      - APIへ直接アクセスできなかった\r

      - 認証方式が対応していなかった\r

      - 特定環境でしか利用できなかった\r

      \r

      といった外部境界が理由なら、\r

      標準プロトコルや共通インターフェースの登場で判断が変わる可能性がある。\r

      \r

      「以前ダメだった構成」ではなく、\r

      「どの前提条件によってダメだったか」を残しておく。"
  - source_ref: report/archive/reports/daily/2026/10-07.md
    file_digest: e449642189b61ea75b0e8277f96035ae559437502062e2dbd41903637723ad6e
    role: legacy_creation_record
    recorded_creation_commit: 02bda9d
  - source_ref: report/archive/migration-map.json
    file_digest: 9856582aa52190966cfa8bd8bdca142340409efeb07c5c1ec7b04fa06bcf7b16
    role: legacy_path_migration
    old_path: knowledge/02-principles/開発プロセス/不採用アーキテクチャは前提が変わったら再評価する.md
    stable_id: k-faeac1f2745de751
---
# 内容

以前不採用にした構成は、その判断理由となった制約が解消されたときに再評価する。

専用Integrationの必要性、APIへのアクセス可否、認証方式、利用可能な環境など、判断を制約した条件を記録する。標準プロトコルや共通インターフェースが使えるようになるなど、前提が変わった場合は、過去の結論をそのまま適用せず現在の条件で判断し直す。

## 関連リンク

- [Issueは現在の実装に照合してから設計する](k-a9b0faffeeed8800.md)

# 根拠・思考の履歴

- 元記録: [保全済みの旧入力](../../../daily/2026/09/02-225608.md)
- 入力登録日時（旧dailyの保存値）: 2026-09-02 22:56:08
- 日時・原文の制約: 登録日時のタイムゾーンと実際の会話の発言時刻は未確認。以下は旧入力に保存された文であり、元会話の逐語原文と確認できたものではない。会話IDも未確認。
- 成立経緯: [2026-10-07の日次レポート](../../../report/archive/reports/daily/2026/10-07.md)は、commit 02bda9dで同じ旧入力をprocessedにし、この原則・開発プロセスのIndex項目・Issueの設計原則との相互リンクを追加したと記録している。02bda9dは同レポートが記す成立commitであり、元会話の発言時刻を確定する情報とは区別する。
- 移行経緯: [移行対応表](../../../report/archive/migration-map.json)は、旧パス「knowledge/02-principles/開発プロセス/不採用アーキテクチャは前提が変わったら再評価する.md」と現在の安定ID k-faeac1f2745de751 を対応付けている。
- 今回の主対象: report/restore-architecture-reevaluation-principle-provenance.md
- 追記日: 2026-11-22
- 判断と計数: 処理済み旧入力・成立時の日次レポート・移行対応表を照合し、現在の判断内容と関連リンクを保って由来を追記する。登録日時を実発言時刻、保存文を元会話の逐語原文とは扱わない。今回のAI整理・旧レポート・旧入力の再確認を新たな人間の支持・反対へ計数しない。 支持・反対は0/0、過去の支持履歴は不明のままとする。

旧入力に保存された文

```text
## 不採用アーキテクチャは前提条件が変わったら再評価する

過去に不採用とした構成でも、
不採用理由となった制約が解消された場合は再評価する。

特に、

- 専用Integrationが必要だった
- APIへ直接アクセスできなかった
- 認証方式が対応していなかった
- 特定環境でしか利用できなかった

といった外部境界が理由なら、
標準プロトコルや共通インターフェースの登場で判断が変わる可能性がある。

「以前ダメだった構成」ではなく、
「どの前提条件によってダメだったか」を残しておく。
```
