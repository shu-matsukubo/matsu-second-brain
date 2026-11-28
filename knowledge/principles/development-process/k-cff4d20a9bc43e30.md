---
id: k-cff4d20a9bc43e30
title: AIの実行場所は責務から決める
type: principle
topic: development-process
topic_label: 開発プロセス
tags:
  - AIエージェント
  - 実行環境
  - 最小権限
updated: 2026-11-28
support_streak: 0
opposition_streak: 0
history_status: unknown
related:
  - k-f1b6da308d1daaf7
  - k-c2677cc313efd69a
opposes: []
evidence:
  - origin: ai
    source_id: report/restore-execution-environment-principle-provenance.md
    input_digest: e185a961788559ec7cf115879079d07912660aff71fbf8b3ee2cd626cec8945b
    direction: none
    counted: false
    background: 処理済み旧入力・成立を記録する旧レポート・移行対応表を照合し、現在の判断基準と分類を維持して由来を追記するAI整理。登録日時を実発言時刻、保存文を元会話の逐語原文とは扱わない。AI評価や旧入力の再確認を新たな人間の支持・反対として数えない。
history:
  - from: principle
    to: principle
    at: 2026-11-28
    reason: 現在の判断内容・判断の基準・責務ごとの最小権限・二件の関連リンクを維持し、旧入力の保存文と登録日時、成立と移行の記録、不明な範囲を追記した。
    previous_body: "\r

      # AIの実行場所は責務から決める\r

      \r

      AI処理をCloudかLocalかで一律に決めず、担当する責務と必要な制約から実行場所を選ぶ。\r

      \r

      ## 判断の基準\r

      \r

      - ネットワーク権限\r

      - ローカルコンテキストへのアクセス\r

      - セキュリティ境界\r

      - 自動化の必要性\r

      \r

      実装はLocal、限定的なレビューや集計はCloudのように、責務ごとに必要最小限の権限を持つ環境へ配置する。\r

      \r

      ## 関連\r

      \r

      - [エージェントのモデルは責務に応じて選ぶ](k-f1b6da308d1daaf7.md)\r

      - [AIセキュリティは入力経路と実行権限をセットで考える](k-c2677cc313efd69a.md)\r\n"
    previous_path: knowledge/principles/development-process/k-cff4d20a9bc43e30.md
sources:
  - source_ref: daily/2026/08/27-120512.md
    registered_at: 2026-08-27 12:05:12
    timestamp_kind: legacy_registration
    file_digest: 55dac5e748df9ffe43c50643e48f1289a5d8633eef27a0216b65400ac2a66157
    quote: "## AIの実行場所は責務から決める\r

      \r

      Cloud / Local を一律に選択しない。\r

      \r

      必要な\r

      - ネットワーク権限\r

      - ローカルコンテキスト\r

      - セキュリティ境界\r

      - 自動化の必要性\r

      \r

      から実行場所を決める。\r

      \r

      実装はLocal、限定的なレビューや集計はCloudなど、\r

      責務ごとに最小限の権限を持つ環境へ配置する。"
  - source_ref: report/archive/reports/daily/2026/08-30.md
    role: legacy_creation_record
    recorded_creation_commit: 4b7c612
    file_digest: ada0d4ba47c39204c5199c9087be4a192f0570366924c5a2daba7a83bcc98d95
  - source_ref: report/archive/migration-map.json
    role: legacy_path_migration
    old_path: knowledge/02-principles/開発プロセス/AIの実行場所は責務から決める.md
    stable_id: k-cff4d20a9bc43e30
    file_digest: 9856582aa52190966cfa8bd8bdca142340409efeb07c5c1ec7b04fa06bcf7b16
---
# 内容

AI処理をCloudかLocalかで一律に決めず、担当する責務と必要な制約から実行場所を選ぶ。

## 判断の基準

- ネットワーク権限
- ローカルコンテキストへのアクセス
- セキュリティ境界
- 自動化の必要性

実装はLocal、限定的なレビューや集計はCloudのように、責務ごとに必要最小限の権限を持つ環境へ配置する。

## 関連リンク

- [エージェントのモデルは責務に応じて選ぶ](k-f1b6da308d1daaf7.md)
- [AIセキュリティは入力経路と実行権限をセットで考える](k-c2677cc313efd69a.md)

# 根拠・思考の履歴

## 旧入力に残る判断の背景

旧入力の登録日時は2026-08-27 12:05:12。保存されていた文は次のとおり。登録日時は実際の発言時刻として確認したものではなく、この保存文が元会話の逐語原文であるかは確認していない。

```text
## AIの実行場所は責務から決める

Cloud / Local を一律に選択しない。

必要な
- ネットワーク権限
- ローカルコンテキスト
- セキュリティ境界
- 自動化の必要性

から実行場所を決める。

実装はLocal、限定的なレビューや集計はCloudなど、
責務ごとに最小限の権限を持つ環境へ配置する。
```

Cloud/Localを一律に決めず、ネットワーク権限、ローカルコンテキスト、セキュリティ境界、自動化の必要性を踏まえ、責務ごとに最小限の権限を持つ環境へ配置する判断が保存されている。実装はLocal、限定的なレビューや集計はCloudという記述は配置例であり、特定環境の現在の仕様・互換性・安全性を確認した事実ではない。

## 成立と移行の記録

旧入力は [daily/2026/08/27-120512.md](../../../daily/2026/08/27-120512.md) に処理済みとして保存されている。[08-30日次レポート](../../../report/archive/reports/daily/2026/08-30.md) は、4b7c612でこの入力を処理し、同題の原則を作成して関連knowledgeとIndexを整合したと記録する。成立commitは旧レポートによる記録であり、元会話を確認した証拠ではない。

[移行対応表](../../../report/archive/migration-map.json) は旧パス「knowledge/02-principles/開発プロセス/AIの実行場所は責務から決める.md」を現在のパスと安定ID k-cff4d20a9bc43e30 に対応付ける。

今回の追記は既存の保存文と記録から由来と不明な範囲を明示するAI整理である。元会話の参照先・実発言時刻は確認しておらず、旧入力の再確認を新たな人間の支持・反対として数えない。従来の支持数0・反対数0・履歴不明を維持する。
