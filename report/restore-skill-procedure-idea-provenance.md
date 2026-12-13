---
id: restore-skill-procedure-idea-provenance
fingerprint: knowledge:k-f36bc045f746da9e:restore-source-provenance
origin: ai
kind: knowledge
status: completed
created: 2026-12-13
updated: 2026-12-13
request: knowledge/ideas/development-process/k-f36bc045f746da9e.md（独立した手続きにSkillを絞る案）は既存evidenceに旧入力への参照と支持背景を持つが、保存文・登録日時が本文末尾にない。knowledge-policy/policy.md「根拠、出典、関連リンク」に沿い、処理済み旧入力daily/2026/09/28-013311.mdとstate/applied-daily.jsonの対応エントリを再確認し、この一件へ保存文・登録日時・確認できる反映記録と不明範囲を最小限追記する改善を検討する。独立開始・明確な目的と完了条件・単独呼出しの価値、Workflow内の補助知識をReference等へ置く考え、トップレベルの選択コストを考慮する現在の案、ID/title/idea分類/topic/関連リンク二件/支持反対1/0/history_status
  knownを維持する。既存evidence/history/sourcesは保全して追記し、変更前本文全文を履歴へ残す。旧入力の再確認やAI評価を新たな支持・反対に数えず、既存支持数を再計算しない。登録日時を実発言時刻、保存文を元会話の逐語原文と断定せず、台帳はsource_digestとoperation_digestの対応確認に限り、原文や成立日時・commitを証明するものにしない。元会話探索・本人への手動補完依頼・旧daily再処理・Notion再登録は行わない。この未確定案の確認を根拠に既存Skillの分割・削除やpolicy/Skill/Workflowの動作方針を変更しない。
result: |-
  2026-12-13 review-knowledgeで候補登録。Notion未処理ビューは実取得でresults空・has_more false。review-state changed true、fingerprint e1c1ef501675dd6bed313db4c351182db44f7b0b2bc474858d095c4e7bb98465。全144件（fact22/principle87/idea35）のメタデータ・配置・安定ID・related/opposes・昇降格閾値を確認し、ID重複・配置不一致・参照先欠落・閾値到達はない。validateとindex:check成功。既知の主題・分類・タイトル/topic評価を引き継ぎ、前回レビュー後のknowledge差分は完了済みAIセキュリティ原則一件のみ。

  現在の対象全文と旧入力全文を確認。既存evidenceはdaily/2026/09/28-013311.mdをsource_idとし、origin user・counted true・direction support。historyとsourcesは空、支持1/反対0・history_status knownである。本文は未確定の案と判断条件を説明するが、保存文と日時がなく、evidenceにも原文・登録日時がない。見出しだけの形式変更ではなく、知識単体で背景を追えるようにする候補である。

  旧入力はprocessed、登録日時2026-09-28 01:33:11。「Skillは独立した手続きにだけ使う」と題し、再利用できる情報という理由だけでSkill化せず、独立開始・目的/完了条件・単独呼出しの価値で判断し、Workflow内の補助知識をReference等へ寄せ、選択コストを考える保存文がある。現在の案と二件の関連リンクの背景に対応する。登録日時は実発言時刻、保存文は元会話の逐語原文として確認したものではない。

  反映台帳state/applied-daily.jsonの当該キーはsource_digest 6ff75451465da00db799d36e33bd61113c4636f595ebb67250e0f6dc1086f76b、operation_digest 9a9f38a26a03afcf8c398e501a44ae0a671884df5cdd2974c0bde65bac1fd4d7を記録する。source_digestは既存evidenceのinput_digestと一致した。台帳はこの処理対応の確認に限り、元会話原文・成立日時・成立commitを確認した記録とは扱わない。history_status knownは既存値として保持し、今回の確認範囲を超える完全な履歴の証明には使わない。

  確認時SHA-256: knowledge/ideas/development-process/k-f36bc045f746da9e.md=abcf4c406efa91dfa44e4c84ba978ed0cab0f52090530d01ae1c45c340cca6f1; daily/2026/09/28-013311.md=5c5897b8426b2b8f7209146e842b891910034c3322528bd8bc77b7243480732d; state/applied-daily.json=5733ba4fbe6ad64e35550a7e5f6d4ccedb86fa6a8f441a44b76988bff7917561。構造化report64件とarchiveの関連言及を照合し、同じID/fingerprintの候補はない。既存反映台帳は保存文・日時の本文追記を記録するものではない。

  影響は本文から案の背景を確認できず、入力ファイルやメタデータ参照に依存すること。後続の一件処理で確認済みの保存文・日時と不明範囲を追記する。今回は候補reportのみを変更し、knowledge・daily・反映台帳・Notion・index・policy・Skillは変更しない。既存支持を再判定せず、現時点の採用・Skillの変更指示としても扱わない。不備のあるNotion入力を対応不要とする方針を維持し、元会話探索・本人への手動補完依頼・補完待ちを再開しない。Skill改善の追加提案は不要。

  2026-12-13 handle-knowledge-reportで現在の知識・旧入力・反映台帳を再照合し、候補記録の三つのSHA-256が不変であること、台帳のsource_digestが既存evidenceのinput_digestと一致することを確認した。旧入力の保存文と登録日時2026-09-28 01:33:11、確認できる反映対応と不明範囲を知識末尾へ追記した。現在の未確定案と独立開始・目的/完了条件・単独呼出し価値・内部参照知識・選択コストの検討条件、ID/title/idea分類/topic/関連リンク二件/支持反対1/0/history_status knownを維持し、既存evidence/history/sourcesを保全して追記した。変更前本文全文もhistoryへ保全した。追加evidenceはAI由来・direction none・counted falseで、既存の人間由来支持を再計算・追加計数していない。登録日時を実発言時刻、保存文を元会話の逐語原文と断定せず、反映台帳は処理対応の確認に限定して成立日時・commitの証明としない。history_status knownは既存値として保持し、確認範囲を超える完全な履歴と断定していない。Skill分割/削除・policy/Skill/Workflow動作方針の変更・元会話探索・本人への補完依頼・旧daily再処理・Notion再登録は行わず、不備入力を対応不要とする方針を維持した。内部リンク・metadata・index・完了台帳を検証して完了する。Skill改善の追加提案は不要。
---
