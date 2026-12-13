---
id: restore-judgment-branch-testing-idea-provenance
fingerprint: knowledge:k-68d79effd0909df6:restore-source-provenance
origin: ai
kind: knowledge
status: pending
created: 2026-12-13
updated: 2026-12-13
request: knowledge/ideas/development-process/k-68d79effd0909df6.md（AI判断とWorkflow分岐を分けてテストする案）は既存evidenceに旧入力への参照と支持背景を持つが、保存文・登録日時が本文末尾にない。knowledge-policy/policy.md「根拠、出典、関連リンク」に沿い、処理済み旧入力daily/2026/09/29-040611.mdとstate/applied-daily.jsonの対応エントリを再確認し、この一件へ保存文・登録日時・確認できる反映記録と不明範囲を最小限追記する改善を検討する。モデルの判断品質とWorkflowの分岐後の制御品質を分け、Escalation・差戻し・追加質問などでは判断結果を固定して制御動作を決定論的に確認する現在の案、ID/title/idea分類/topic/関連リンク一件/支持反対1/0/history_status
  knownを維持する。既存evidence/history/sourcesは保全して追記し、変更前本文全文を履歴へ残す。旧入力の再確認やAI評価を新たな支持・反対に数えず、既存支持数の再計算・昇格を行わない。登録日時を実発言時刻、保存文を元会話の逐語原文と断定せず、台帳はdigestの対応確認に限り、元会話原文や成立日時・commitの証明にしない。元会話探索・本人への手動補完依頼・旧daily再処理・Notion再登録は行わない。この未確定案の確認を根拠に実際のモデル評価やWorkflow実験を開始したり、テスト設計・policy/Skill/Workflow動作方針を変更したりしない。
result: |-
  2026-12-13 review-knowledgeで候補登録。Notion未処理ビューは実取得でresults空・has_more false。review-state changed true、fingerprint fedcca966d405bcbff58a3dfa0804cb3141e37e00e3876ae434101f6e526ad94。全144件（fact22/principle87/idea35）のメタデータ・配置・安定ID・related/opposes・昇降格閾値を確認し、ID重複・配置不一致・参照先欠落・閾値到達はない。validateとindex:check成功。既知の主題・分類・タイトル/topic評価を引き継ぎ、前回レビュー後のknowledge差分は完了済み文書の読者と参照頻度の案一件のみ。

  現在の対象全文と旧入力全文を確認。既存evidenceはdaily/2026/09/29-040611.mdをsource_idとし、origin user・counted true・direction support。historyとsourcesは空、支持1/反対0・history_status knownである。本文は未確定の案と検証対象の分離を説明するが、保存文と日時がなく、evidenceにも原文・登録日時がない。見出しだけの形式変更ではなく、知識単体で案の背景を追えるようにする候補である。

  旧入力はprocessed、登録日時2026-09-29 04:06:11。「AIの判断とWorkflowの分岐を別々にテストする」と題し、異常系で特定判断の自然発生だけに依存せず、Agentの判断品質と判断後の制御動作を分け、必要なら判断結果を人工的に作って分岐後を検証する保存文がある。現在の案と能力・制御の責務分離principleへの関連に対応する。登録日時は実発言時刻、保存文は元会話の逐語原文として確認したものではない。

  反映台帳state/applied-daily.jsonの当該キーはsource_digest 517f7aec55ccce542374452d97eaaf25482a70fb18d3545bcb88ce9e0a389c37、operation_digest 6f0e105e4a3ec2c94794cf0fb17448f6b430ac5a00dbe8a4be6e645c97e2912fを記録する。source_digestは既存evidenceのinput_digestと一致した。台帳は処理対応の確認に限り、元会話原文・成立日時・成立commitを確認した記録とは扱わない。history_status knownは既存値として保持し、今回の確認範囲を超える完全な履歴の証明には使わない。

  確認時SHA-256: knowledge/ideas/development-process/k-68d79effd0909df6.md=0822ede8c9a303693513cd46379af449369a8bca5f15e8c48aef3518e4199c05; daily/2026/09/29-040611.md=45f5e590b0d25028c89afa08faa7fa1d9ea4447f9c3022b59b0451ae2e08c673; state/applied-daily.json=5733ba4fbe6ad64e35550a7e5f6d4ccedb86fa6a8f441a44b76988bff7917561。構造化report66件とarchiveの関連言及を照合し、同じID/fingerprintの候補はない。既存反映台帳は保存文・日時の本文追記を記録するものではない。

  影響は本文から案の背景を確認できず、入力ファイルやメタデータ参照に依存すること。後続の一件処理で確認済みの保存文・日時と不明範囲を追記する。今回は候補reportのみを変更し、knowledge・daily・反映台帳・Notion・index・policy・Skillは変更しない。既存支持を再判定せず、実モデル評価やWorkflow実験・テスト方針変更の指示にも変えない。不備のあるNotion入力を対応不要とする方針を維持し、元会話探索・本人への手動補完依頼・補完待ちを再開しない。Skill改善の追加提案は不要。
---
