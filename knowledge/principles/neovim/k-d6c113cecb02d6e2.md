---
id: k-d6c113cecb02d6e2
title: キーマップを機能カテゴリ別のプレフィックスで整理する
type: principle
topic: neovim
topic_label: Neovim
tags:
  - Neovim
  - キーマップ
  - 操作設計
updated: 2026-12-12
support_streak: 0
opposition_streak: 0
history_status: unknown
related:
  - k-521ed05503772955
opposes: []
evidence:
  - origin: ai
    source_id: report/restore-keymap-principle-provenance.md
    input_digest: c623d0cc7af67065d1a8785273af31c082d0657a1b8412240a049f9b05490a82
    direction: none
    counted: false
    background: 処理済み旧入力三件・成立と追記を記録する週次レポート二件・移行対応表を照合し、現在の判断とキー配置例を維持して由来を追記するAI整理。登録日時を実発言時刻、保存文を元会話の逐語原文とは扱わない。AI評価や旧入力三件の再確認を新たな人間の支持・反対として数えない。
history:
  - from: principle
    to: principle
    at: 2026-12-12
    reason: 現在の判断内容・キー配置の具体例とコード・衝突や一貫性の確認・関連リンクと説明を維持し、旧入力三件の保存文と登録日時、成立と追記・移行の記録、不明な範囲を追記した。
    previous_body: "\r

      # キーマップを機能カテゴリ別のプレフィックスで整理する\r

      \r

      Neovim のキーマップは、機能カテゴリごとに共通のプレフィックスを割り当てると、個別の操作を丸暗記せずに候補を絞り込める。\r

      \r

      たとえば、検索やファイル選択を担う Telescope 系を `<leader>t`、Git 系を `<leader>g`、Markdown 系を `<leader>m`、Explorer やターミナルなどを開く操作を `<leader>o` で始める。続くキーには、カテゴリ内の具体的な操作を割り当てる。`<leader>oe` を Explorer に割り当てれば、`o` で「開く」、`e` で「Explorer」と段階的に思い出せる。\r

      \r

      ```text\r

      <leader>t*  Telescope 系\r

      <leader>g*  Git 系\r

      <leader>m*  Markdown 系\r

      <leader>o*  開く操作（例: <leader>oe で Explorer）\r

      ```\r

      \r

      新しいキーマップを追加するときは、まず既存のカテゴリへ配置できるか確認する。カテゴリに属する操作を同じプレフィックスへ集めることで、キーを「どのカテゴリの操作か」から段階的に思い出せるようになり、認知負荷を抑えられる。\r

      \r

      カテゴリは細かく分けすぎず、既存の割り当てとの衝突や一貫性も確認する。\r

      \r

      ## 関連ナレッジ\r

      \r

      - [Quickfixは一連の移動操作で覚える](k-521ed05503772955.md): 一連の操作を機能カテゴリとしてまとめる具体例。\r\n"
    previous_path: knowledge/principles/neovim/k-d6c113cecb02d6e2.md
sources:
  - source_ref: daily/2026/07/28-011324.md
    registered_at: 2026-07-28 01:13:24
    timestamp_kind: legacy_registration
    file_digest: 6cdcd8279f6bcde4903e27db8bf24ef6dd3ed8b915dbc966c246167b8c919ad5
    quote: "## キーマップ設計\r

      \r

      - 機能単位でプレフィックスを統一する。\r

      - 例:\r

      \  - `<leader>t*` : Telescope系\r

      \  - `<leader>g*` : Git系\r

      - 「何をするか」より「どのカテゴリか」で覚えられるため、認知負荷が下がる。"
  - source_ref: daily/2026/08/20-004908.md
    registered_at: 2026-08-20 00:49:08
    timestamp_kind: legacy_registration
    file_digest: d5c010788bd477185a01674666a03f3370aac0a10b182472f4b4dabf228393c1
    quote: "ねおびむ、きーまっぷ\r\nmはマークダウン系のプレフィックスにする"
  - source_ref: daily/2026/08/20-005027.md
    registered_at: 2026-08-20 00:50:27
    timestamp_kind: legacy_registration
    file_digest: a390cf0cfedb55b2befa3567540136fcc4bbde1242381295b1f3db2e995df224
    quote: "ねおびむ、oはオープン系を割り当てる\r

      oeがオープンエクスプローラー。オープンターミナルなど。"
  - source_ref: report/archive/reports/weekly/2026/08-02.md
    role: legacy_creation_record
    file_digest: 4c4d4601ac3e4bc1af49fd4a46b57089ef8a1a6f9b7a404d4f0c26ced02494b7
    background: キーマップ設計ノートとQuickfixノートの追加・相互リンクを記録する。具体的な成立commitは記載されていない。
  - source_ref: report/archive/reports/weekly/2026/08-22.md
    role: legacy_amendment_record
    file_digest: 8b88f09b99e697063716f19b0d3039965fde150e6af06ebc06fb59b806643433
    background: Markdown系・開く操作についてキーマップ方針を更新したと記録する。具体的な追記commitは記載されていない。
  - source_ref: report/archive/migration-map.json
    role: legacy_path_migration
    old_path: knowledge/02-principles/Neovim/キーマップを機能カテゴリ別のプレフィックスで整理する.md
    stable_id: k-d6c113cecb02d6e2
    file_digest: 9856582aa52190966cfa8bd8bdca142340409efeb07c5c1ec7b04fa06bcf7b16
---
# 内容

Neovim のキーマップは、機能カテゴリごとに共通のプレフィックスを割り当てると、個別の操作を丸暗記せずに候補を絞り込める。

たとえば、検索やファイル選択を担う Telescope 系を `<leader>t`、Git 系を `<leader>g`、Markdown 系を `<leader>m`、Explorer やターミナルなどを開く操作を `<leader>o` で始める。続くキーには、カテゴリ内の具体的な操作を割り当てる。`<leader>oe` を Explorer に割り当てれば、`o` で「開く」、`e` で「Explorer」と段階的に思い出せる。

```text
<leader>t*  Telescope 系
<leader>g*  Git 系
<leader>m*  Markdown 系
<leader>o*  開く操作（例: <leader>oe で Explorer）
```

新しいキーマップを追加するときは、まず既存のカテゴリへ配置できるか確認する。カテゴリに属する操作を同じプレフィックスへ集めることで、キーを「どのカテゴリの操作か」から段階的に思い出せるようになり、認知負荷を抑えられる。

カテゴリは細かく分けすぎず、既存の割り当てとの衝突や一貫性も確認する。

## 関連リンク

- [Quickfixは一連の移動操作で覚える](k-521ed05503772955.md): 一連の操作を機能カテゴリとしてまとめる具体例。

# 根拠・思考の履歴

次の日時は旧入力の登録日時であり、実際の会話の発言時刻は確認していない。保存文が元会話の逐語原文であるかも確認していない。

## 機能カテゴリ別の整理を残した旧入力

旧入力の登録日時: 2026-07-28 01:13:24。保存されていた文:

```text
## キーマップ設計

- 機能単位でプレフィックスを統一する。
- 例:
  - `<leader>t*` : Telescope系
  - `<leader>g*` : Git系
- 「何をするか」より「どのカテゴリか」で覚えられるため、認知負荷が下がる。
```

## Markdown系の配置を残した旧入力

旧入力の登録日時: 2026-08-20 00:49:08。保存されていた文:

```text
ねおびむ、きーまっぷ
mはマークダウン系のプレフィックスにする
```

## 開く操作の配置を残した旧入力

旧入力の登録日時: 2026-08-20 00:50:27。保存されていた文:

```text
ねおびむ、oはオープン系を割り当てる
oeがオープンエクスプローラー。オープンターミナルなど。
```

機能単位での共通プレフィックスとTelescope/Gitの例、Markdown系のm、開く操作のoとExplorerのoeという三つの背景が保存されている。これらは本人のキー配置に関する設計方針であり、Neovimや各プラグインの標準キー・現在の環境の実設定を確認した事実ではない。

## 成立と追記・移行の記録

[カテゴリ別整理の旧入力](../../../daily/2026/07/28-011324.md)、[Markdown系の旧入力](../../../daily/2026/08/20-004908.md)、[開く操作の旧入力](../../../daily/2026/08/20-005027.md) は、いずれも処理済みとして保存されている。[08-02週次レポート](../../../report/archive/reports/weekly/2026/08-02.md) は、同題のキーマップ設計ノートとQuickfixノートを追加し、相互リンクしたと記録する。[08-22週次レポート](../../../report/archive/reports/weekly/2026/08-22.md) は、Markdown系・開く操作についてキーマップ方針が更新されたと記録する。具体的な成立・追記commitは確認できていない。現在の本文全体を7月28日入力だけに帰属させない。

[移行対応表](../../../report/archive/migration-map.json) は旧パス「knowledge/02-principles/Neovim/キーマップを機能カテゴリ別のプレフィックスで整理する.md」を現在のパスと安定ID k-d6c113cecb02d6e2 に対応付ける。

今回の追記は既存の保存文と記録から由来と不明な範囲を明示するAI整理である。元会話の参照先・実発言時刻は確認しておらず、旧入力三件の再確認を新たな人間の支持・反対として数えない。従来の支持数0・反対数0・履歴不明を維持する。
