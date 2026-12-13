---
id: k-20bf6db73d8aa7b6
title: Git worktreeは独立案の比較に使う
type: principle
topic: git
topic_label: Git
tags:
  - Git worktree
  - 案の比較
  - 開発フロー
updated: 2026-12-13
support_streak: 1
opposition_streak: 0
history_status: unknown
related:
  - k-cace147d56d039c9
opposes: []
evidence:
  - direction: support
    background: 複数の実装案を比べる際、同じWorking
      Treeを書き換えるのではなく、同じ起点のworktreeへ案ごとに分ける考えを明示した。比較条件を揃え、干渉を防ぎ、状態管理を環境へ持たせることを重視している。
    source_id: daily/2026/10/02-071301.md
    origin: user
    input_digest: ed13f5d05178d7ec5b43a10a02a3ba5c5e877fd9d5e6cbd230272f7daf30ab6d
    counted: true
  - origin: ai
    source_id: report/restore-worktree-principle-provenance.md
    input_digest: a9705c37f84bf4a12683674a599a16d0b89924c23223f9223db3a48fee3c6e7e
    direction: none
    counted: false
    background: 処理済み旧入力二件・成立を記録する旧レポート・移行対応表を照合し、現在の使い分けと比較条件を保って由来を追記するAI整理。既存の人間由来evidenceと支持数を保持し、旧入力の再確認を追加の支持・反対に数えない。登録日時は実発言時刻、保存文は元会話の逐語原文として確認したものではない。
history:
  - from: principle
    to: principle
    at: 2026-11-04
    reason: 人間のdailyから、同一起点のworktreeで案を隔離する利点と比較時の状態管理を補足した。
  - from: principle
    to: principle
    at: 2026-12-13
    reason: 独立案の比較と普段の直接編集の使い分け、同一起点・干渉防止・比較状態を環境に保持する説明、既存の関連リンクと支持履歴を保ち、保存文・登録日時・成立と補足の経緯・不明範囲を追記した。
    previous_body: "\r

      # Git worktreeは独立案の比較に使う\r

      \r

      Git
      worktreeは、複数の実装案を作業領域ごと分けて並行に検討するときに使う。日常の開発では、分離が必要な理由がなければ既存workspaceを直\
      接編集する。\r

      \r

      worktreeを使うかは習慣で決めず、案を隔離して比較する価値があるかで判断する。\r

      \r

      ## 関連\r

      \r

      -
      [マルチエージェントの並列度はタスク構造で決める](../development-process/k-cace147d56d039c9.md)\r

      \r

      実装案を比較するときは、同じ起点から案ごとのworktreeを用意する。作業の干渉を防いで同じ条件で比較でき、比較状態を人の記憶ではなく作業環境に\
      保持できる。\r\n"
    previous_path: knowledge/principles/git/k-20bf6db73d8aa7b6.md
sources:
  - source_ref: daily/2026/08/31-192734.md
    registered_at: 2026-08-31 19:27:34
    timestamp_kind: legacy_registration
    file_digest: 23b4eaa5f41072bb4ffc87dc111c429b0e90293d578f3d810ba8053c5a65b4dd
    quote: "workツリーは案だしに使う(複数の案をワークスペースを汚さず作成可能\r

      ただ普段の開発では基本的にワークスペース直編集で良さそう"
  - source_ref: daily/2026/10/02-071301.md
    registered_at: 2026-10-02 07:13:01
    timestamp_kind: legacy_registration
    file_digest: bd042b3010d9beac7562a7e5cec2a054a47c4d6b412fc18f4614f14b640c83c7
    quote: "## Git worktreeを独立案の比較環境として使う\r

      \r

      複数の実装案を比較するとき、\r

      同じWorking Treeを順番に書き換えない。\r

      \r

      同じ起点からworktreeを作り、\r

      \r

      - 案A\r

      - 案B\r

      \r

      を独立した環境として保持する。\r

      \r

      これにより、\r

      \r

      - 実装同士が干渉しない\r

      - 同じ条件から比較できる\r

      - 両方を同時にテスト・レビューできる\r

      - 状態の切り替えを人間が覚えなくてよい\r

      \r

      という利点がある。\r

      \r

      worktreeは並列開発のためだけではなく、\r

      「比較対象を隔離する仕組み」として使える。\r

      \r

      比較の状態管理を人間の記憶ではなく\r

      環境そのものへ持たせる。"
  - source_ref: report/archive/reports/daily/2026/10-01.md
    role: legacy_creation_record
    recorded_creation_commit: e9326fa
    file_digest: 10d9fae2c741d0fdf700ef62e6fbaee772ca3b19da5f3d2c14b72c9550fcd90c
  - source_ref: report/archive/migration-map.json
    role: legacy_path_migration
    old_path: knowledge/02-principles/Git/Git worktreeは独立案の比較に使う.md
    stable_id: k-20bf6db73d8aa7b6
    file_digest: 9856582aa52190966cfa8bd8bdca142340409efeb07c5c1ec7b04fa06bcf7b16
---
# 内容

Git worktreeは、複数の実装案を作業領域ごと分けて並行に検討するときに使う。日常の開発では、分離が必要な理由がなければ既存workspaceを直接編集する。

worktreeを使うかは習慣で決めず、案を隔離して比較する価値があるかで判断する。

## 関連リンク

- [マルチエージェントの並列度はタスク構造で決める](../development-process/k-cace147d56d039c9.md)

実装案を比較するときは、同じ起点から案ごとのworktreeを用意する。作業の干渉を防いで同じ条件で比較でき、比較状態を人の記憶ではなく作業環境に保持できる。

# 根拠・思考の履歴

## 案の比較と普段の開発を分ける背景

旧入力の登録日時は2026-08-31 19:27:34。保存されていた文は次のとおり。

```text
workツリーは案だしに使う(複数の案をワークスペースを汚さず作成可能
ただ普段の開発では基本的にワークスペース直編集で良さそう
```

案を隔離して比較する用途と、普段はworkspaceを直接編集するという使い分けが保存されている。[旧入力](../../../daily/2026/08/31-192734.md) は処理済みである。[10-01日次レポート](../../../report/archive/reports/daily/2026/10-01.md) は、e9326faでこの入力を処理し、同題のprincipleとGit Index項目・逆リンクを作成したと記録する。成立commitは旧レポートによる記録であり、元会話を確認した証拠ではない。

## 比較条件と状態管理の補足

別の旧入力の登録日時は2026-10-02 07:13:01。保存されていた文は次のとおり。

```text
## Git worktreeを独立案の比較環境として使う

複数の実装案を比較するとき、
同じWorking Treeを順番に書き換えない。

同じ起点からworktreeを作り、

- 案A
- 案B

を独立した環境として保持する。

これにより、

- 実装同士が干渉しない
- 同じ条件から比較できる
- 両方を同時にテスト・レビューできる
- 状態の切り替えを人間が覚えなくてよい

という利点がある。

worktreeは並列開発のためだけではなく、
「比較対象を隔離する仕組み」として使える。

比較の状態管理を人間の記憶ではなく
環境そのものへ持たせる。
```

[この旧入力](../../../daily/2026/10/02-071301.md) も処理済みである。同じ起点から案を隔離し、干渉を防いで比較条件をそろえ、比較状態を人の記憶ではなく環境に保持する背景が保存されている。既存evidenceはこの入力を人間由来の支持として計数済みで、既存historyは2026-11-04に比較時の状態管理を補足したと記録する。今回の再確認では支持を追加計数しない。

## 移行と確認できない範囲

[移行対応表](../../../report/archive/migration-map.json) は旧パス「knowledge/02-principles/Git/Git worktreeは独立案の比較に使う.md」を現在のパスと安定ID k-20bf6db73d8aa7b6 に対応付ける。

二件の登録日時は実際の発言時刻として確認したものではなく、保存文が元会話の逐語原文であるかも確認していない。元会話の参照先は未確認である。今回の追記は保存済みの文と記録から由来を示すAI整理であり、既存の原則・支持数1・反対数0・履歴不明を維持する。旧入力の再確認や旧レポートの評価を新たな人間の支持・反対として数えない。Gitの現行仕様の検証やworktreeを使う比較実演は行っていない。
