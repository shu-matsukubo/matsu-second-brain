---
id: restore-document-readership-idea-provenance
fingerprint: knowledge:k-9b3a81a9daaf7d5a:restore-source-provenance
origin: ai
kind: knowledge
status: completed
created: 2026-12-13
updated: 2026-12-13
request: knowledge/ideas/development-process/k-9b3a81a9daaf7d5a.md（ドキュメントを読者と参照頻度で分ける案）は既存evidenceに旧入力二件への参照と支持背景、historyに2026-11-04の補足履歴を持つが、保存文・登録日時が本文末尾にない。knowledge-policy/policy.md「根拠、出典、関連リンク」に沿い、処理済み旧入力daily/2026/09/28-013303.mdとdaily/2026/10/05-011649.md、state/applied-daily.jsonの対応エントリを再確認し、この一件へ保存文・登録日時・確認できる反映記録と不明範囲を最小限追記する改善を検討する。読者と参照頻度で文書の入口を分ける案、README/AGENTS.md/docsの役割、必要情報へ到達する認知コスト、設計資料とAgentの実行知識およびreferences/assetsの用途、重複させず利用目的で配置する現在の内容、ID/title/idea分類/topic/related空/支持反対2/0/history_status
  knownを維持する。既存evidence/history/sourcesは保全して追記し、変更前本文全文を履歴へ残す。空の関連リンク見出しや同じtopicだけを理由とするリンクを追加しない。旧入力の再確認やAI評価を新たな支持・反対に数えず、既存支持数の再計算・昇格を行わない。登録日時を実発言時刻、保存文を元会話の逐語原文と断定せず、台帳はdigestの対応確認に限り、元会話原文や成立日時・commitの証明にしない。元会話探索・本人への手動補完依頼・旧daily再処理・Notion再登録は行わない。この未確定案の確認を根拠に実際の文書やSkillを再配置・統合・削除したり、policy/Skill/Workflow動作方針を変更したりしない。
result: |-
  2026-12-13 review-knowledgeで候補登録。Notion未処理ビューは実取得でresults空・has_more false。review-state changed true、fingerprint 90c2495754cde712fefd55c3f64b2eff37c8db97bfd2bfada8c23ff1ee125a8d。全144件（fact22/principle87/idea35）のメタデータ・配置・安定ID・related/opposes・昇降格閾値を確認し、ID重複・配置不一致・参照先欠落・閾値到達はない。validateとindex:check成功。既知の主題・分類・タイトル/topic評価を引き継ぎ、前回レビュー後のknowledge差分は完了済みSkill手続きの案一件のみ。

  対象全文と旧入力二件全文を確認。既存evidence二件はいずれもorigin user・counted true・direction support。既存historyは2026-11-04に設計を説明するdocsとAgentの実行知識、入口/reference/assetsの役割を追記したと記録する。現在の支持2/反対0・history_status knownを維持する。本文は未確定案と用途別配置を説明するが、保存文と日時がなく、evidenceにも原文・登録日時がない。見出しだけの形式変更ではなく、判断の背景を知識単体から追えるようにする候補である。

  旧入力daily/2026/09/28-013303.mdはprocessed、登録日時2026-09-28 01:33:03。READMEは利用者向け、AGENTS.mdは開発時に常時必要な規則、docsは必要時に読む詳細設計とし、入口を軽くして必要情報への認知コストを下げる保存文を持つ。旧入力daily/2026/10/05-011649.mdもprocessed、登録日時2026-10-05 01:16:49。設計知識とAgentの実行知識を分け、入口/references/assetsを用途で分け、docsとAgent Instructionsへ重複させない保存文を持つ。現在の二つの段落と補足履歴に対応する。登録日時は実発言時刻、保存文は元会話の逐語原文として確認したものではない。

  反映台帳の当該キーはdaily/2026/09/28-013303.md: source_digest 9550268778e460685d7f626e9b8d460789b084628a65d7defa0a6c4aa144e63c / operation_digest d2a5e3c56e7eb5705bb30adf9a34e3139bddea4fb7c2bac43c54401746fc7592; daily/2026/10/05-011649.md: source_digest 322c005752f7f99a98dc4415b62bb84e890c758f7be96849af9e643f452a6d38 / operation_digest fd46b9f6ac6431a3142d8f4c3e371663179f66d5b8a0d414227cad4f69b80cceを記録する。各source_digestは対応する既存evidenceのinput_digestと一致した。台帳は処理対応の確認に限り、元会話原文・成立日時・成立commitの記録と扱わない。history_status knownは既存値として保持し、今回の確認範囲を超える完全な履歴の証明には使わない。

  確認時SHA-256: knowledge/ideas/development-process/k-9b3a81a9daaf7d5a.md=c8aa7a696b8d80385e03aa62d9ba9c539147978be12ea79af4bde2c9d2fa4138; daily/2026/09/28-013303.md=9acaabb128ad1726b0bba4a19d7b74979f585816c3be42f7ec892482b86aad44; daily/2026/10/05-011649.md=350058746b0de1fbce7f6176e38a4574ba8275ba5abddbc7eea7302db6058cc2; state/applied-daily.json=5733ba4fbe6ad64e35550a7e5f6d4ccedb86fa6a8f441a44b76988bff7917561。構造化report65件とarchiveの関連言及を照合し、同じID/fingerprintの候補はない。既存反映台帳と補足履歴は保存文・日時の本文追記を記録するものではない。

  影響は本文から案の背景を確認できず、入力ファイルやメタデータ参照に依存すること。後続の一件処理で確認済みの保存文・日時と不明範囲を追記する。今回は候補reportのみを変更し、knowledge・daily・反映台帳・Notion・index・policy・Skillは変更しない。既存支持を再判定せず、未確定案を文書再配置・方針変更の指示に変えない。不備のあるNotion入力を対応不要とする方針を維持し、元会話探索・本人への手動補完依頼・補完待ちを再開しない。Skill改善の追加提案は不要。

  2026-12-13 handle-knowledge-reportで現在の知識・旧入力二件・反映台帳を再照合し、候補記録の四つのSHA-256が不変であること、台帳の各source_digestが対応する既存evidenceのinput_digestと一致することを確認した。保存文と登録日時2026-09-28 01:33:03/2026-10-05 01:16:49、既存補足履歴、確認できる反映対応と不明範囲を知識末尾へ追記した。読者・参照頻度・利用目的と設計知識/Agent実行知識の現在の未確定案、ID/title/idea分類/topic/related空/支持反対2/0/history_status knownを維持し、既存evidence/history/sourcesを保全して追記した。変更前本文全文をhistoryへ保全し、空の関連リンク見出しや新たな関連リンクは追加していない。追加evidenceはAI由来・direction none・counted falseで、既存支持の再計算・追加計数・昇格は行っていない。登録日時を実発言時刻、保存文を元会話の逐語原文と断定せず、台帳は処理対応の確認に限定した。history_status knownは既存値として保持し、完全な履歴と断定していない。実際の文書・Skillの再配置/統合/削除、policy/Skill/Workflow動作方針変更、元会話探索・本人への補完依頼・旧daily再処理・Notion再登録は行わず、不備入力を対応不要とする方針を維持した。内部リンク・metadata・index・完了台帳を検証して完了する。Skill改善の追加提案は不要。
---
