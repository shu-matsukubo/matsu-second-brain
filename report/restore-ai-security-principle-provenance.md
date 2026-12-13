---
id: restore-ai-security-principle-provenance
fingerprint: knowledge:k-c2677cc313efd69a:restore-legacy-source-provenance
origin: ai
kind: knowledge
status: completed
created: 2026-12-13
updated: 2026-12-13
request: knowledge/principles/development-process/k-c2677cc313efd69a.md（AIセキュリティは入力経路と実行権限をセットで考える）は既存evidenceに2026-10-01の旧入力への参照と支持背景、historyに2026-11-04の補足と変更前本文を持つが、保存文・登録日時・成立経緯が本文末尾にない。knowledge-policy/policy.md「根拠、出典、関連リンク」に沿い、処理済み旧入力daily/2026/09/01-070840.mdとdaily/2026/10/01-161832.md、成立を記録するreport/archive/reports/daily/2026/10-05.md、report/archive/migration-map.jsonを再確認し、この一件へ保存文・登録日時・成立と補足の経緯、不明範囲を最小限追記する改善を検討する。現在の入力経路と実行権限を組み合わせる判断、入力フィルタだけに依存しないこと、AIを直ちにRoot
  Causeとせず情報アクセス・操作可能性・影響範囲を確認する補足、最小権限・情報境界・Blast
  Radiusの観点、ID/title/principle分類/topic/関連リンク三件/支持反対1/0/history_status
  unknownを維持する。既存evidence/history/sourcesは保全して追記し、変更前本文全文を新たな履歴へ残す。旧入力の再確認やAI評価を新たな支持・反対に数えず、既存支持数を再計算しない。登録日時を実発言時刻、保存文を元会話の逐語原文と断定せず、成立commitは旧レポートに帰属させる。元会話探索・本人への手動補完依頼・旧daily再処理・Notion再登録は行わない。実際の事故原因の断定・現在の外部セキュリティ仕様調査・権限や環境設定・Skill/Workflow動作方針の変更には広げない。
result: |-
  2026-12-13 review-knowledgeで候補登録。Notion未処理ビューは実取得でresults空・has_more false。review-state changed true、fingerprint 5786a8bd42d4f812e0dbf88da9005cc33f2dbee37b6ff2129dd8b3a37d46137e。全144件（fact22/principle87/idea35）のメタデータ・配置・安定ID・related/opposes・昇降格閾値を確認し、ID重複・配置不一致・参照先欠落・閾値到達はない。validateとindex:check成功。既知の主題・分類・タイトル/topic評価を引き継ぎ、前回レビュー後のknowledge差分は完了済みworktree原則一件のみ。

  対象全文を確認。既存evidenceはdaily/2026/10/01-161832.mdをsource_idとしorigin user・counted true・direction support。既存historyは2026-11-04にAI事故のRoot Cause調査と安全境界を補足したと記録し、変更前本文全文とパスも保持する。現在の支持1/反対0・履歴不明を維持する。本文は判断基準と補足を説明するが保存文と日時がなく、evidenceにも原文・登録日時がない。見出しだけの形式変更ではなく、本人の判断の由来を知識単体から追えるようにする候補である。

  処理済み旧入力daily/2026/09/01-070840.md（登録日時2026-09-01 07:08:40）は、誰がどこから入力できるか、AIの扱い、副作用の範囲を組み合わせ、入力フィルタだけに依存せず後段のGit/API/公開処理へ伝播する範囲を設計する保存文を持つ。10-05日次レポートは97e31bcでこの入力を処理し、AIセキュリティprincipleとIndex・実行場所principleとの相互リンクを追加したと記録する。成立commitは旧レポートによる記録として扱い、元会話確認の証拠としない。

  処理済み旧入力daily/2026/10/01-161832.md（登録日時2026-10-01 16:18:32）は、AIが実行した事故を直ちにAIの暴走とせず、情報アクセス・操作可能性・影響範囲を確認し、最小権限・情報境界・Blast Radiusで制御する判断を保存する。現在の既存evidence/historyと本文末尾の補足に対応する。移行対応表は旧パス「knowledge/02-principles/開発プロセス/AIセキュリティは入力経路と実行権限をセットで考える.md」と現在IDを対応付ける。登録日時は実発言時刻、保存文は元会話の逐語原文として確認したものではない。特定の事故の原因を認定するものではない。

  確認時SHA-256: knowledge/principles/development-process/k-c2677cc313efd69a.md=d527ebb82eecb61a231895bb2c46ff3eb297c7443a38bec079cb668a6a210382; daily/2026/09/01-070840.md=846df030102382549977a4b423b7fa65c20e252937a2297bd267dbc7c9f97eb4; daily/2026/10/01-161832.md=2b16c2ec4ab3a7b26b5f51e4d52346647894c1bc4311a892f9e5c75b5e4b689b; report/archive/reports/daily/2026/10-05.md=67c4a1335f1b216c4937a638374adabdc3c092dd89bbf4ebfa910f9e8a7d58e3; report/archive/migration-map.json=9856582aa52190966cfa8bd8bdca142340409efeb07c5c1ec7b04fa06bcf7b16。構造化report63件とarchiveの関連言及を照合し、同じID/fingerprintの候補はない。過去の成立・関連リンクの評価は今回の保存文・日時の本文追記を扱っていない。

  影響は本文から判断の背景を確認できず、入力ファイルやメタデータ参照に依存すること。後続の一件処理で確認済みの由来と不明範囲を追記する。今回は候補reportのみを変更し、knowledge・daily・archive・Notion・index・policy・Skillは変更しない。既存支持・原則の意味を再判定しない。不備のあるNotion入力を対応不要とする方針を維持し、元会話探索や本人への手動補完依頼・補完待ちを再開しない。Skill改善の追加提案は不要。

  2026-12-13 handle-knowledge-reportで現在の知識と四つの出典を再照合し、候補記録の五つのSHA-256が不変であることを確認した。旧入力二件の保存文と登録日時、旧レポートによる成立記録97e31bc、既存evidenceと2026-11-04の補足履歴、移行対応と不明範囲を知識末尾へ追記した。現在の判断基準と安全境界・事故分析の補足、ID/title/principle分類/topic/関連リンク三件/支持反対1/0/history_status unknownを維持し、既存evidence/history/sourcesとhistory内の旧本文・旧パスを保全して追記した。現在の変更前本文全文も新たなhistoryへ保全した。追加evidenceはAI由来・direction none・counted falseで、既存の人間由来支持を再計算・追加計数していない。登録日時を実発言時刻、保存文を元会話の逐語原文と断定せず、成立commitは旧レポートの記録に帰属させた。実際の事故原因を認定せず、現行仕様調査・権限や環境設定・Skill/Workflow動作方針の変更・元会話探索・本人への補完依頼・旧daily再処理・Notion再登録は行わず、不備入力を対応不要とする方針を維持した。内部リンク・metadata・index・完了台帳を検証して完了する。Skill改善の追加提案は不要。
---
