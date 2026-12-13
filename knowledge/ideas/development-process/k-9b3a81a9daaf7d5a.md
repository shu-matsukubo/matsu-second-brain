---
id: k-9b3a81a9daaf7d5a
title: ドキュメントを読者と参照頻度で分ける案
type: idea
topic: development-process
topic_label: 開発プロセス
tags:
  - ドキュメント設計
  - 情報設計
updated: 2026-12-13
support_streak: 2
opposition_streak: 0
history_status: known
related: []
opposes: []
evidence:
  - direction: support
    background: 入力では、READMEを利用者向け、AGENTS.mdを開発時に常時必要なルール、docsを必要時に読む詳細設計に分け、入口を軽くして必要な情報へ辿る認知コストを下げる考えが示されている。初回入力のためideaとして保持し、継続的なprincipleへの昇格は今後の人間入力に委ねる。
    source_id: daily/2026/09/28-013303.md
    origin: user
    input_digest: 9550268778e460685d7f626e9b8d460789b084628a65d7defa0a6c4aa144e63c
    counted: true
  - direction: support
    background: Repositoryの知識を設計資料とAgentの実行時知識へ分け、後者も入口・詳細reference・再利用assetsに分ける考えを示した。配置を読者だけでなく利用目的と参照タイミングから判断する既存案を具体化している。
    source_id: daily/2026/10/05-011649.md
    origin: user
    input_digest: 322c005752f7f99a98dc4415b62bb84e890c758f7be96849af9e643f452a6d38
    counted: true
  - origin: ai
    source_id: report/restore-document-readership-idea-provenance.md
    input_digest: 8780c50360d6c5c310b32d289e08e09b49ff7fabe32c5b61d861f204bc153f73
    direction: none
    counted: false
    background: 処理済み旧入力二件と反映台帳の対応を確認し、現在の未確定案と配置目的の補足を保って由来を追記するAI整理。既存の人間由来evidence・支持数・履歴状態knownを保持し、旧入力の再確認を追加の支持・反対に数えない。登録日時は実発言時刻、保存文は元会話の逐語原文として確認したものではない。
history:
  - from: idea
    to: idea
    at: 2026-11-04
    reason: 人間のdailyから、設計を説明するdocsとAgentの実行時知識の分離、および入口・reference・assetsの役割を追記した。
  - from: idea
    to: idea
    at: 2026-12-13
    reason: 読者・参照頻度・利用目的による入口と文書の配置、設計知識とAgentの実行知識、references/assetsと重複回避の現在の案、既存支持と履歴を保ち、保存文・登録日時・確認できる反映記録と不明範囲を追記した。
    previous_body: "\r

      # ドキュメントを読者と参照頻度で分ける案\r

      \r

      Repository内の文書を、読者と読み込み頻度に応じて別の入口へ配置する案。READMEには利用者向け情報、AGENTS.mdには作業時に繰り\
      返し必要な規則、docsには必要なとき参照する詳細設計を置く。入口には頻出情報と詳細への導線を保ち、情報量ではなく必要情報へ到達する認知コストを下\
      げる。\r

      \r

      ## 配置目的とAgentの実行知識\r

      \r

      Repositoryの知識はすべてdocsへ集約せず、「なぜその設計なのか」を説明する資料と、Agentが作業時に参照する振る舞い・生成・検証の知\
      識を用途で分ける。Agent向け知識は入口を薄く保ち、詳細手順はreferences、再利用する雛形はassetsへ分ける。同じ内容をdocsとA\
      gent Instructionsへ重複させず、いつ何のために使うかに沿って配置する。\r\n"
    previous_path: knowledge/ideas/development-process/k-9b3a81a9daaf7d5a.md
sources:
  - source_ref: daily/2026/09/28-013303.md
    registered_at: 2026-09-28 01:33:03
    timestamp_kind: legacy_registration
    file_digest: 9acaabb128ad1726b0bba4a19d7b74979f585816c3be42f7ec892482b86aad44
    quote: "## ドキュメントは読者と読み込み頻度で分ける\r

      \r

      Repository内の情報を\r

      すべて同じ入口へ集約しない。\r

      \r

      例えば、\r

      \r

      - README: 利用者向け\r

      - AGENTS.md: 開発時に常時必要なルール\r

      - docs: 必要時に参照する詳細設計\r

      \r

      のように責務を分ける。\r

      \r

      入口には毎回必要な情報だけを置き、\r

      詳細情報への導線を持たせる。\r

      \r

      ドキュメント設計では\r

      「何を書くか」だけでなく、\r

      「誰が・いつ読む必要があるか」を設計する。\r

      \r

      情報量ではなく、\r

      必要な情報へ到達する認知コストを最小化する。"
  - source_ref: daily/2026/10/05-011649.md
    registered_at: 2026-10-05 01:16:49
    timestamp_kind: legacy_registration
    file_digest: 350058746b0de1fbce7f6176e38a4574ba8275ba5abddbc7eea7302db6058cc2
    quote: "## 設計知識とAgentの実行知識を分離する\r

      \r

      Agent前提のRepositoryでは、\r

      すべての知識をdocsへ集約しない。\r

      \r

      設計・配布・責務など、\r

      「なぜそうなっているか」を理解する情報は\r

      設計資料としてdocsへ置く。\r

      \r

      生成ルール・検証手順・レビュー観点など、\r

      「作業時にどう振る舞うか」を決める情報は\r

      Agentが実行時に参照できる場所へ置く。\r

      \r

      さらに実行知識も入口を薄く保ち、\r

      詳細はreferences、\r

      再利用する雛形はassetsへ分離する。\r

      \r

      同じ内容をdocsとAgent Instructionsへ重複させず、\r

      情報を「何について書いているか」ではなく\r

      「いつ・何のために使うか」で配置する。"
  - source_ref: state/applied-daily.json
    role: legacy_application_record
    records:
      - record_key: daily/2026/09/28-013303.md
        source_digest: 9550268778e460685d7f626e9b8d460789b084628a65d7defa0a6c4aa144e63c
        operation_digest: d2a5e3c56e7eb5705bb30adf9a34e3139bddea4fb7c2bac43c54401746fc7592
      - record_key: daily/2026/10/05-011649.md
        source_digest: 322c005752f7f99a98dc4415b62bb84e890c758f7be96849af9e643f452a6d38
        operation_digest: fd46b9f6ac6431a3142d8f4c3e371663179f66d5b8a0d414227cad4f69b80cce
    file_digest: 5733ba4fbe6ad64e35550a7e5f6d4ccedb86fa6a8f441a44b76988bff7917561
---
# 内容

Repository内の文書を、読者と読み込み頻度に応じて別の入口へ配置する案。READMEには利用者向け情報、AGENTS.mdには作業時に繰り返し必要な規則、docsには必要なとき参照する詳細設計を置く。入口には頻出情報と詳細への導線を保ち、情報量ではなく必要情報へ到達する認知コストを下げる。

## 配置目的とAgentの実行知識

Repositoryの知識はすべてdocsへ集約せず、「なぜその設計なのか」を説明する資料と、Agentが作業時に参照する振る舞い・生成・検証の知識を用途で分ける。Agent向け知識は入口を薄く保ち、詳細手順はreferences、再利用する雛形はassetsへ分ける。同じ内容をdocsとAgent Instructionsへ重複させず、いつ何のために使うかに沿って配置する。

# 根拠・思考の履歴

## 読者と参照頻度で入口を分ける背景

旧入力の登録日時は2026-09-28 01:33:03。保存されていた文は次のとおり。

```text
## ドキュメントは読者と読み込み頻度で分ける

Repository内の情報を
すべて同じ入口へ集約しない。

例えば、

- README: 利用者向け
- AGENTS.md: 開発時に常時必要なルール
- docs: 必要時に参照する詳細設計

のように責務を分ける。

入口には毎回必要な情報だけを置き、
詳細情報への導線を持たせる。

ドキュメント設計では
「何を書くか」だけでなく、
「誰が・いつ読む必要があるか」を設計する。

情報量ではなく、
必要な情報へ到達する認知コストを最小化する。
```

[この旧入力](../../../daily/2026/09/28-013303.md) は処理済みである。README・AGENTS.md・docsの役割を分け、入口を軽くして必要な情報へ到達する認知コストを下げる背景が保存されている。

## 配置目的とAgentの実行知識の補足

別の旧入力の登録日時は2026-10-05 01:16:49。保存されていた文は次のとおり。

```text
## 設計知識とAgentの実行知識を分離する

Agent前提のRepositoryでは、
すべての知識をdocsへ集約しない。

設計・配布・責務など、
「なぜそうなっているか」を理解する情報は
設計資料としてdocsへ置く。

生成ルール・検証手順・レビュー観点など、
「作業時にどう振る舞うか」を決める情報は
Agentが実行時に参照できる場所へ置く。

さらに実行知識も入口を薄く保ち、
詳細はreferences、
再利用する雛形はassetsへ分離する。

同じ内容をdocsとAgent Instructionsへ重複させず、
情報を「何について書いているか」ではなく
「いつ・何のために使うか」で配置する。
```

[この旧入力](../../../daily/2026/10/05-011649.md) も処理済みである。設計を説明する資料とAgentが作業時に使う知識を用途で分け、入口・references・assetsの役割を整理して重複を避ける背景が保存されている。既存historyは2026-11-04にこの配置目的の補足を追記したと記録する。

## 反映記録と確認できない範囲

[反映台帳](../../../state/applied-daily.json) は、次のキーと処理digestの対応を記録する。各source_digestは対応する既存evidenceのinput_digestと一致する。

- `daily/2026/09/28-013303.md`: source_digest `9550268778e460685d7f626e9b8d460789b084628a65d7defa0a6c4aa144e63c`、operation_digest `d2a5e3c56e7eb5705bb30adf9a34e3139bddea4fb7c2bac43c54401746fc7592`。
- `daily/2026/10/05-011649.md`: source_digest `322c005752f7f99a98dc4415b62bb84e890c758f7be96849af9e643f452a6d38`、operation_digest `fd46b9f6ac6431a3142d8f4c3e371663179f66d5b8a0d414227cad4f69b80cce`。

既存evidenceは二件を人間由来の支持として計数済みである。今回の再確認では支持を追加計数せず、支持数2・反対数0、idea分類と履歴状態knownを維持する。履歴状態の既存値を、今回の確認範囲を超える完全な履歴の証明には使わない。

二件の登録日時は実際の発言時刻として確認したものではなく、保存文が元会話の逐語原文であるかも確認していない。元会話の参照先・実発言時刻、知識の成立日時・成立commitは今回確認していない。台帳も処理対応の確認に限り、原文や成立日時を確認した証拠にしない。今回の追記は保存済みの文と反映記録から由来と不明範囲を示すAI整理であり、未確定案を実際の文書再配置・Skillや運用方針の変更指示には変えない。
